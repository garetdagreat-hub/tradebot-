"""
Flow Paper Bot (cloud version) -> Alpaca PAPER account only.
GitHub Actions runs this once every 5 minutes. Not financial advice;
the signal rule is untested and may lose money.
"""
import os, sys, math, statistics
from datetime import datetime, timedelta, timezone
from alpaca.trading.client import TradingClient
from alpaca.trading.requests import MarketOrderRequest
from alpaca.trading.enums import OrderSide, TimeInForce
from alpaca.data.historical import StockHistoricalDataClient, CryptoHistoricalDataClient
from alpaca.data.requests import StockBarsRequest, CryptoBarsRequest
from alpaca.data.timeframe import TimeFrame
from alpaca.data.enums import DataFeed

# ---- settings (change the numbers here) ----
MODE = os.getenv("MODE", "both")          # both | stocks | crypto
TRADE_SIZE = float(os.getenv("TRADE_SIZE", 10))   # dollars per trade
TP = float(os.getenv("TP_PCT", 1.5)) / 100        # take profit
SL = float(os.getenv("SL_PCT", 0.8)) / 100        # stop loss
MAX_POS = int(os.getenv("MAX_POSITIONS", 5))
MAX_DAILY_LOSS = float(os.getenv("MAX_DAILY_LOSS", 10))  # dollars
Z_MIN, WINDOW = 2.0, 5
STOCKS = ["AAPL", "MSFT", "NVDA", "AMZN", "AMD", "TSLA", "META"]
CRYPTO = ["BTC/USD", "ETH/USD", "SOL/USD", "XRP/USD", "DOGE/USD"]
# --------------------------------------------

norm = lambda s: s.replace("/", "")


def zscore(closes):
    if len(closes) < 30:
        return 0.0
    rets = [closes[i] / closes[i - 1] - 1 for i in range(1, len(closes))]
    sd = statistics.pstdev(rets)
    if sd == 0:
        return 0.0
    return (closes[-1] / closes[-1 - WINDOW] - 1) / (sd * math.sqrt(WINDOW))


def main():
    if os.getenv("LIVE", "false").lower() == "true":
        sys.exit("Live trading is disabled in this version. Paper only.")
    key, secret = os.environ["ALPACA_KEY"], os.environ["ALPACA_SECRET"]
    trading = TradingClient(key, secret, paper=True)

    if os.getenv("FLATTEN", "").lower() == "true":
        trading.cancel_orders()
        trading.close_all_positions(cancel_orders=True)
        print("FLATTENED: all orders cancelled, all positions closed")
        return

    acct = trading.get_account()
    daily = float(acct.equity) - float(acct.last_equity)
    print(f"equity ${float(acct.equity):,.2f} · today {daily:+.2f}")
    if daily <= -MAX_DAILY_LOSS:
        print("Daily loss limit hit. Closing everything and standing down.")
        trading.cancel_orders()
        trading.close_all_positions(cancel_orders=True)
        return

    positions = {norm(p.symbol): p for p in trading.get_all_positions()}
    for sym, p in list(positions.items()):
        r = float(p.unrealized_plpc)
        if r >= TP or r <= -SL:
            trading.close_position(sym)
            print(f"SELL {sym} {r*100:+.2f}% (${float(p.unrealized_pl):+.2f})")
            del positions[sym]

    start = datetime.now(timezone.utc) - timedelta(minutes=120)
    series = {}
    if MODE in ("both", "stocks") and trading.get_clock().is_open:
        bars = StockHistoricalDataClient(key, secret).get_stock_bars(StockBarsRequest(
            symbol_or_symbols=STOCKS, timeframe=TimeFrame.Minute, start=start,
            feed=DataFeed.IEX)).data
        series.update({s: [b.close for b in v] for s, v in bars.items()})
    if MODE in ("both", "crypto"):
        bars = CryptoHistoricalDataClient(key, secret).get_crypto_bars(CryptoBarsRequest(
            symbol_or_symbols=CRYPTO, timeframe=TimeFrame.Minute, start=start)).data
        series.update({s: [b.close for b in v] for s, v in bars.items()})

    for s, closes in series.items():
        if len(positions) >= MAX_POS:
            break
        if norm(s) in positions:
            continue
        z = zscore(closes)
        if z < Z_MIN:
            continue
        crypto = "/" in s
        trading.submit_order(MarketOrderRequest(
            symbol=s, notional=TRADE_SIZE, side=OrderSide.BUY,
            time_in_force=TimeInForce.GTC if crypto else TimeInForce.DAY))
        positions[norm(s)] = None
        print(f"BUY {s} ${TRADE_SIZE} z={z:.1f} price {closes[-1]}")
    print(f"done · watching {len(series)} symbols · open {len(positions)}")


if __name__ == "__main__":
    main()
