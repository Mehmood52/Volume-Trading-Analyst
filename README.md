# Volume Trading Analyst v1.0.1 (Experimental)

An open-source, read-only AI skill for evidence-based price and volume analysis. No standalone engine, local runtime installation, or exchange credentials are bundled or required for screenshot analysis.

## Install
Download [skill.zip](releases/skill.zip) and import it into a compatible AI skill host. Installation and market-data access depend on the host. For live Binance analysis, connect a supported read-only market-data connector if available. Alternatively, provide chart screenshots or historical OHLCV data. A screenshot cannot establish exact unseen indicator values or live prices.

## Five volume states
| Price | Volume | Interpretation |
| --- | --- | --- |
| Rising | Rising | Bullish participation |
| Rising | Falling | Weak bullish participation |
| Falling | Rising | Bearish participation |
| Falling | Falling | Weak bearish participation |
| Little progress | High | Possible absorption or churn |

## Capabilities
- Multi-timeframe analysis, volume spread analysis, support and resistance, and conditional trap detection.
- RVOL, delta, CVD, OBV, EMA, RSI, MACD, ATR and VWAP when sufficient data and host calculation capabilities exist.
- Binance spot and futures, gold and other markets with appropriate data sources.
- Bullish, bearish or inconclusive assessments with evidence, invalidation levels and limitations.

## Example prompts
- Analyze XAUUSDT on Binance futures using 5m, 15m and 1h closed candles.
- Analyze this daily gold chart using the five volume states.
- Check whether a support breakdown is a confirmed bear trap.

## Limitations
This is an instruction-based AI skill, not a trading bot or a validated strategy. It does not execute orders. No accuracy or profitability is guaranteed. Live data, calculations and historical validation depend on host capabilities. Tick volume is not centralized traded volume. See [DISCLAIMER.md](DISCLAIMER.md).

## Repository
`SKILL.md` is the entrypoint; `agents/` contains host metadata; `references/` contains methodology; `examples/` contains illustrative cases; `assets/` contains presentation resources; `releases/` contains the installable archive.

## License
[MIT](LICENSE). Copyright (c) 2026 Mehmood Ul Hassan.
