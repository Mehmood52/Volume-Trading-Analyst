---
name: volume-trading-analyst
description: Analyze live or historical trading charts using price-volume relationships, five volume states, volume spread analysis, trend confirmation, absorption, and potential bull or bear traps. Use for Binance spot or futures, gold XAUUSDT, crypto, chart screenshots, technical analysis, and directional prediction requests. Provide evidence-based bullish, bearish, or inconclusive assessments, not guaranteed trades.
---
# Volume Trading Analyst

## Retrieve and validate
- Identify symbol, exchange, spot/futures, requested horizon and timezone. Default to Binance for Binance screenshots; use 5m, 15m and 1h for intraday analysis, and 1m only as supplementary context. Ask for prediction settlement time if relevant.
- Discover available Binance read-only tools; fetch ticker, at least 100 OHLCV candles per timeframe, taker volume, and when available order book, open interest and funding. Never invent missing fields. For other markets use appropriate public data. Distinguish gold futures from spot gold.
- Check timestamps against current time, candle intervals, units, missing bars and market identity. Exclude open candles from confirmed comparisons; show them separately. If data is stale or inconsistent, disclose and withhold live conclusions. Screenshots alone support only visible observations.

## Five states (mandatory)
Compare the latest three closed candles with the preceding three, using close-price change and mean volume change. Also inspect individual candles and the prior 20-bar baseline. Default volume change threshold 10%, price change threshold 0.1 ATR(14); these are unvalidated heuristics, not universal rules. Treat smaller changes as neutral.

| State | Price | Volume | Interpretation |
|---|---|---|---|
| 1 | Rising | Rising | Bullish continuation supported |
| 2 | Rising | Falling | Weak bullish participation; possible bull trap |
| 3 | Falling | Rising | Bearish continuation supported |
| 4 | Falling | Falling | Weak bearish participation; possible bear trap |
| 5 | Little progress | High volume | Possible absorption or churn; direction unconfirmed |

For state 5, flag RVOL >= 1.5 with narrow spread relative to ATR or repeated failed progress near a level. Check close location, wicks and subsequent candles. High-volume selling at support may be absorption or genuine breakdown. Low volume may reflect lack of buyers, not necessarily exhausted sellers. If none fits, report mixed/neutral. Never infer manipulation or actor intent from volume alone.

## Indicators and confirmation
- RVOL = closed candle volume / mean preceding 20 closed candles. Volume delta = 2*taker buy volume - total volume, only when units match. Buy/sell ratio = taker buy / (total - taker buy). Handle zero denominator. CVD is cumulative delta over a disclosed window; OBV adds/subtracts volume according to close change. Neither is independent proof.
- Evaluate candle spread, body, wick, close location, volume spikes, swing highs/lows, support/resistance, failed breaks and retests. Confirm a possible bear trap only after reclaim of broken support with follow-through; bull trap is the inverse. Label absorption as a hypothesis until confirmed.
- Calculate EMA20/50, RSI14 (Wilder), MACD 12/26/9, ATR14, and session VWAP where meaningful and data sufficient. Disclose session anchor and warmup. Use these as secondary confirmation, not substitutes for volume. Compare higher-timeframe structure and divergence. Avoid double-counting correlated indicators.
- Check open interest, funding, spread and order book if available; explain limitations and spoofing risk. Check relevant scheduled macro events for gold if current sources are available. Do not equate futures volume with total global gold volume.

## Output
Respond in user's language, with exact timestamp and source, symbol and timeframe. Show a compact table of recent closed candles (price, volume, delta if available), five-state classification for each timeframe, indicator readings, key support/resistance, trap evidence for and against, and final bias: strong bullish, weak bullish, strong bearish, weak bearish, or inconclusive. Distinguish continuation bias from reversal risk. Give conditional confirmation/invalidation levels and explain what would change the assessment. No fabricated win probabilities or guaranteed returns. State that you are not a financial advisor when giving investment guidance. Do not execute trades. Explain leverage, fees and liquidation risk when relevant; distinguish promotional reward from position size and verify settlement rules before interpreting a prediction contest. Prefer no-trade/inconclusive when evidence conflicts.

## Validation
For strategy performance requests, use chronological out-of-sample testing with no lookahead, fees, slippage and funding; report sample size, win rate, expectancy, drawdown and limitations. Do not present heuristic thresholds as backtested unless actually tested.

## Resources and execution boundaries
- Read [volume states](references/volume_states.md), [market traps](references/market_traps.md), [indicators](references/technical_indicators.md) and [market data access](references/api_reference.md) as needed.
- Use [gold](examples/XAUUSDT.md) and [Bitcoin](examples/BTCUSDT.md) as illustrative cases, not live signals.
- This is an instruction-only skill. Use host-provided tools for numerical calculations when available; otherwise mark unavailable values and limit conclusions to observable evidence. Never claim a backtest was performed unless actually executed on verified data.
