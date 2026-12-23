# Volume Trading Analyst v1.0.0 (Experimental)
An open-source, read-only AI market analysis skill using five price-volume states. Install the release `skill.zip` in a compatible skill host. Binance connector availability depends on the host. No credentials are required for offline analysis.

## Local usage
Python 3.10+; standard library only. Supply chronological, closed candles with CSV columns `open,high,low,close,volume,taker_buy` in matching units. Verify timestamps and gaps before importing; CSV does not encode timestamps. Use at least 100 bars for indicator warmup.

```sh
python scripts/market_analysis.py candles.csv
python scripts/backtest.py candles.csv --cost-bps 10
python -m unittest discover -s tests -v
```
The offline engine computes five states, RVOL, delta, CVD, OBV, EMA, RSI, MACD, ATR and recent range levels. Live connector retrieval, VWAP, order book and trap confirmation are host-guided workflows in SKILL.md, not standalone script features. Backtest is a simple next-bar research baseline, not a validated trading system. No live orders. See DISCLAIMER.md.
