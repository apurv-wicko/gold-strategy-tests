# The rules we tested

Each strategy is a textbook version written from public sources. Below are its rules, then every variation tested. A variation changes one rule and keeps everything else the same. Numbers for each one are in `strategies.csv` and `variations.csv`.

## 200 EMA bounce (textbook)

Strategy id: `200-ema-bounce`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/200-ema-bounce/

On 5-minute candles, the 200 EMA is rising and the last 10 candles stayed above it. A candle dips to the line and closes back above it: buy at the next open. Stop at that candle's low, target 2x the risk, closed after 4 hours if neither is hit. Shorts are the mirror image.

Public sources for the rules:

- https://therighttrader.com/learn/indicator-strategies/200-ema
- https://beatmarket.com/blog/?p=2082

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip touches with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip touches with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `ema-50`: 50 EMA instead of 200
- `confirm-candle`: Touch candle must close in the trade's direction
- `stop-buffer-10atr`: Stop 10% of the typical daily move beyond the touch candle
- `trend-20`: 20 candles clear of the line before the touch, not 10

## ABCD pattern (textbook)

Strategy id: `abcd-pattern`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/abcd-pattern/

On 5-minute candles, find a swing high A, a swing low B, then a lower swing high C that retraces 61.8% to 78.6% of AB (3 candles each side for every swing). Once C is confirmed, place a limit buy at D, where the CD leg equals AB, valid 2 hours and cancelled if price goes back above C first. Stop 27.2% of AB below D, target 2x the risk. Bearish patterns are traded short the same way. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tmgm.com/en/academy/trading-academy/abcd-pattern
- https://www.tradingview.com/chart/GBPUSD/huShnYpe-How-to-Trade-the-AB-CD-Pattern/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip patterns with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip patterns with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `bc-382-886`: Accept a BC pullback of 38.2% to 88.6% of AB
- `cd-1272`: D where CD is 127.2% of AB
- `stop-1618`: Stop where CD would be 161.8% of AB
- `fill-4h`: Order live for 4 hours
- `swing-5`: Swings need 5 candles each side
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## Accelerator Oscillator (textbook)

Strategy id: `accelerator-oscillator`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/accelerator-oscillator/

On 5-minute candles with Bill Williams' Accelerator Oscillator (the Awesome Oscillator minus its own 5-candle average): buy at the next open after two rising columns above zero, or three rising columns below zero; sell short after two falling columns below zero, or three falling columns above zero. The stop is the recent swing: the lowest low (highest high for shorts) of the last 10 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.metatrader5.com/en/terminal/help/indicators/bw_indicators/ao
- https://www.luxalgo.com/library/concept/accelerator-oscillator/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `two-columns-anywhere`: Two columns on either side of zero (no third column)
- `with-zero-only`: Only the two-column trades on the indicator's side of zero
- `ao-confirm`: Only when the Awesome Oscillator agrees (above zero for buys)
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `stop-last20`: Stop at the low (high) of the last 20 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## ADX trend breakout (textbook)

Strategy id: `adx-trend`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/adx-trend/

On 5-minute candles with the 14-period ADX and its two direction lines: when ADX is above 25 and the +DI line crosses above the -DI line, buy at the next open. Stop at the low of the candle where the lines crossed, target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/average-directional-index-adx
- https://capital.com/en-gb/learn/technical-analysis/directional-indicators
- https://en.wikipedia.org/wiki/Average_directional_movement_index

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip signals with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip signals with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `adx-20`: ADX over 20 instead of 25
- `no-adx`: No ADX rule: take every DI cross
- `adx-rising`: ADX must also be rising on the signal candle
- `adx-cross`: Enter when ADX climbs through 25 with the DI lines already crossed
- `stop-last10`: Stop at the low (high) of the last 10 candles

## Aroon crossover (textbook)

Strategy id: `aroon-crossover`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/aroon-crossover/

On 5-minute candles with the 25-period Aroon: buy at the next open when Aroon Up closes above Aroon Down after being at or below it, sell short on the mirror cross. The textbook signal has no stop, so the stop is the lowest low (highest high for shorts) since the previous opposite cross. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/aroon
- https://www.investopedia.com/terms/a/aroon.asp
- https://www.tradingview.com/support/solutions/43000501801-aroon/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `length-14`: Shorter 14-period Aroon
- `strong-70-30`: Only crosses with the leading line at 70+ and the other at 30 or less
- `stop-last10`: Stop at the low (high) of the last 10 candles

## Asian range breakout

Strategy id: `asian-range-breakout`. Gold (XAUUSD), 5m candles. Entry: stop order that waits beyond a price level and fills the first minute price touches it. Full page: https://wicko.ai/strategies/asian-range-breakout/

Mark the high and low from 00:00 to 08:00 UTC (the Asian range). At 08:00 UTC place a buy stop $0.50 above the high and a sell stop $0.50 below the low. The first one price touches is the trade and the other is cancelled; if neither is touched by 13:00 UTC, both are cancelled. One trade a day. Stop at the other side of the range. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://fxnx.com/en/blog/master-asian-session-breakout-ultimate-set-forget-strategy
- https://newyorkcityservers.com/blog/asian-session-forex-strategy
- https://www.mql5.com/en/articles/17239
- https://fxnx.com/en/blog/asian-range-breakout-set-forget-strategy

Variations tested:

- `target-1r`: Target 1x risk (about one range width)
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only place the order on the side of the 1-hour 200 EMA trend
- `stop-mid`: Stop at the middle of the Asian range
- `buffer-0`: Orders exactly at the range high and low (no buffer)
- `buffer-10pips`: Orders $1 (10 pips) beyond the range
- `range-00-07`: Asian range 00:00 to 07:00 UTC
- `range-23-03`: Asian range 23:00 to 03:00 UTC
- `tf-1m`: 1-minute candles (48-minute time limit)
- `tf-15m`: 15-minute candles (12-hour time limit)

## Awesome Oscillator (textbook)

Strategy id: `awesome-oscillator`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/awesome-oscillator/

On 5-minute candles with Bill Williams' Awesome Oscillator (the 5-candle average of each candle's midpoint minus the 34-candle average): buy at the next open when it crosses above zero, sell short when it crosses below. The textbook signal has no stop, so the stop is the most common public one: the lowest low (highest high for shorts) of the last 10 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tradingview.com/support/solutions/43000501826-awesome-oscillator-ao/
- https://www.metatrader5.com/en/terminal/help/indicators/bw_indicators/awesome
- https://www.ig.com/en/trading-strategies/a-traders-guide-to-using-the-awesome-oscillator-200130

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `saucer`: Trade only the saucer signal
- `both`: Trade the zero cross and the saucer
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `stop-last20`: Stop at the low (high) of the last 20 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Bollinger band bounce (textbook)

Strategy id: `bollinger-band-bounce`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/bollinger-band-bounce/

On 5-minute candles with 20-period, 2 standard deviation Bollinger bands, a candle closes below the lower band and the next candle closes back inside it, still below the middle band: buy at the next open. Stop at the outside candle's low, target 2x the risk, closed after 4 hours if neither is hit. Shorts are the mirror image at the upper band.

Public sources for the rules:

- https://therighttrader.com/learn/indicator-strategies/bollinger-band-bounce
- https://therighttrader.com/learn/trading-strategies/bollinger-band-reversion
- https://crosstrade.io/learn/trading-strategies/bollinger-mean-reversion

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip bounces with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip bounces with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `touch-entry`: Trade a wick through the band that closes back inside (one candle)
- `std-2.5`: Bands at 2.5 standard deviations instead of 2
- `confirm-candle`: Back-inside candle must close in the trade's direction
- `stop-buffer-10atr`: Stop 10% of the typical daily move beyond the outside candle
- `time-limit-8`: Close after 8 candles (40 minutes) instead of 48

## Bollinger band breakout

Strategy id: `bollinger-band-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/bollinger-band-breakout/

On 5-minute candles with 20-period, 2 standard deviation Bollinger bands, buy at the next open when a candle closes above the upper band, and sell short when one closes below the lower band. Only the first close outside counts. Stop at the middle band, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.bollingerbands.com/bollinger-band-rules
- https://en.wikipedia.org/wiki/Bollinger_Bands
- https://www.oreilly.com/library/view/mechanical-trading-systems/9780471730972/chapter03-sec014.html
- https://www.tradingview.com/script/EBlgYNEe-Bollinger-Band-Breakout/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `std-1.5`: Narrower bands: 1.5 standard deviations instead of 2
- `std-2.5`: Wider bands: 2.5 standard deviations instead of 2
- `second-close`: Wait for a second close outside the band
- `stop-opposite`: Stop at the opposite band
- `stop-candle`: Stop beyond the breakout candle

## Bollinger bands + RSI (textbook)

Strategy id: `bollinger-rsi`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/bollinger-rsi/

On 5-minute candles with 20-period, 2 standard deviation Bollinger bands and the 14-period RSI: buy at the next open when a candle closes below the lower band while RSI is under 30, sell short when a candle closes above the upper band while RSI is over 70. Only the first candle of a run counts. Stop beyond the signal candle's low (high for shorts), target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://dhan.co/blog/technical-analysis/rsi-and-bollinger-bands-strategy/
- https://www.tradingview.com/script/uCV8I4xA-Bollinger-RSI-Double-Strategy-by-ChartArt-v1-1/
- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/bollinger-bands

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `back-inside`: Wait for the next candle to close back inside the band
- `touch-entry`: A wick reaching the band is enough, no close outside needed
- `zone-20`: Stricter RSI lines: 20 and 80
- `std-2.5`: Bands at 2.5 standard deviations instead of 2
- `stop-buffer-10atr`: Stop 10% of the typical daily move beyond the signal candle

## Bollinger band squeeze breakout

Strategy id: `bollinger-squeeze`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/bollinger-squeeze/

On 5-minute candles with 20-period, 2 standard deviation Bollinger bands, wait for a squeeze: the bands at their narrowest of the last 125 candles. If a candle then closes above the upper band within 10 candles, buy at the next open; if it closes below the lower band, sell short. One trade per squeeze. Stop at the middle band, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/trading-strategies-and-models/trading-strategies/bollinger-band-squeeze
- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/bollinger-bandwidth
- https://www.bollingerbands.com/bollinger-band-rules
- https://en.wikipedia.org/wiki/Bollinger_Bands
- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/ttm-squeeze

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `no-squeeze`: No squeeze needed: trade every fresh close outside a band
- `keltner-squeeze`: Squeeze = bands inside the Keltner channel (the TTM squeeze)
- `lookback-50`: Squeeze = narrowest bands of the last 50 candles instead of 125
- `window-3`: Break must come within 3 candles of the squeeze instead of 10
- `stop-opposite`: Stop at the opposite band

## Break and retest (textbook)

Strategy id: `break-and-retest`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/break-and-retest/

A 5-minute candle closes beyond the latest swing high or low (3 candles each side). Within the next hour price comes back, touches the level and the candle closes back on the breakout side. Enter at the next open, stop past that candle's wick, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/breakout-pullback-continuation/
- https://fxopen.com/blog/en/how-can-you-use-a-break-and-retest-strategy-in-trading/
- https://www.thepatternsite.com/ThrowPull.html

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `min-break-half-candle`: Break must close half an average candle past the level
- `retest-24`: Wait up to 24 candles for the retest
- `swing-5`: Swings need 5 candles each side
- `entry-limit`: Limit order at the level, no wait for the retest to hold
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Break of structure (textbook)

Strategy id: `break-of-structure`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/break-of-structure/

Gold is in a trend of higher highs and higher lows (swings of 3 candles each side on 5-minute candles), and a candle closes above the latest swing high (shorts mirrored). Enter at the next open in the trend direction, stop at the latest higher low, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/break-of-structure/
- https://fxopen.com/blog/en/what-is-a-break-of-structure/
- https://www.mql5.com/en/articles/15017
- https://www.tmgm.com/en/academy/trading-academy/break-of-structure

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `any-break`: Any close beyond the latest swing, no higher high and higher low check
- `entry-pullback`: Limit order half way back to the swing low, live 1 hour
- `stop-candle`: Stop at the break candle's low instead of the swing low
- `swing-5`: Swings need 5 candles each side
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Breaker block (textbook)

Strategy id: `breaker-block`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/breaker-block/

A 5-minute candle closes beyond the latest swing low or high (3 candles each side) and the last opposite candle in the 10 before it is an order block. If, within 48 candles, a candle closes back through the far side of that block, the block has failed and becomes a breaker. Limit entry at the breaker's near edge on the retest, in the new direction, valid 2 hours. Stop past the block's other edge, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/breaker-block/
- https://blueberrymarkets.com/market-analysis/breaker-block-trading-analyzing-institutional-price-moves
- https://www.mql5.com/en/blogs/post/773691

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip breakers with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip breakers with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `entry-mid`: Enter at the breaker's middle (the 50% level)
- `stop-swing`: Stop past the low (high) of the failed move
- `with-fvg`: The move through the block must leave a fair value gap
- `structure-shift`: The failure close must also break the latest swing
- `fail-12`: The block must fail within 12 candles
- `fill-4h`: Order live for 4 hours
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Camarilla pivot levels (textbook)

Strategy id: `camarilla-pivots`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/camarilla-pivots/

Camarilla levels from the previous day's high, low and close. On days that open between L3 and H3, a 5-minute candle dips to L3 and closes back above it: buy at the next open. Stop at L4, target 2x the risk, closed after 4 hours if neither is hit. Shorts are the mirror image at H3 with the stop at H4.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/camarilla/
- https://takeprofitapp.com/en/learn/camarilla-pivot-points
- https://www.barchart.com/education/technical-indicators/camarilla_pivots

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-close`: Target the previous day's close instead of 2x risk
- `min-stop-5atr`: Skip fades with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip fades with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `stop-candle`: Stop at the fade candle's low or high instead of L4 or H4
- `any-open`: Take fades whatever the day opened
- `breakout-h4l4`: Trade breakouts past H4 and L4 instead of fades at L3 and H3
- `first-touch`: Only the first fade on each side each day

## Candle range theory (CRT)

Strategy id: `candle-range-theory`. Gold (XAUUSD), 1h candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/candle-range-theory/

On 1-hour candles, candle 1 sets a range. Buy when the next candle trades below candle 1's low and closes back inside the range; sell short on the mirror image at candle 1's high. Enter at the next open, stop at candle 2's extreme, target 2x the risk. Closed after 48 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/candle-range-theory/
- https://tradingfinder.com/education/forex/ict-candle-range-theory/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-mid`: Target the middle of candle 1
- `target-range`: Target the far end of candle 1 (the textbook target)
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `confirm`: Wait for candle 3 to close past candle 2
- `london-ny`: Only setups during London and New York hours
- `tf-5m`: 5-minute candles
- `tf-15m`: 15-minute candles
- `tf-4h`: 4-hour candles

## CCI strategy (textbook)

Strategy id: `cci-strategy`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/cci-strategy/

On 5-minute candles with the 20-period CCI (Commodity Channel Index): buy at the next open when CCI moves above +100, sell short when it moves below -100. The textbook signal has no stop, so the stop is the most common public one: the lowest low (highest high for shorts) of the last 20 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/commodity-channel-index-cci
- https://www.tradingview.com/support/solutions/43000502001-commodity-channel-index-cci/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `zero-line`: Trade every cross of the zero line instead of the 100 lines
- `reversal`: Opposite reading: trade CCI coming back inside the 100 lines
- `level-200`: Stricter lines: +200 and -200
- `cci-14`: Faster CCI (14 candles)
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Chandelier exit flip (textbook)

Strategy id: `chandelier-exit`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/chandelier-exit/

On 5-minute candles with the default Chandelier Exit (ATR 22, multiplier 3, extremes from closes), the long line sits 3 ATR below the highest close of the last 22 candles and the short line 3 ATR above the lowest close. When a candle closes above the short line after a sell, buy at the next open. Stop at the long line, target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/chandelier-exit
- https://www.tradingview.com/script/AqXxNS7j-Chandelier-Exit/
- https://www.luxalgo.com/library/indicator/chandelier-exit/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `exit-flip`: No target: hold until the direction flips back (stop stays at the entry line)
- `min-stop-5atr`: Skip flips with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip flips with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `mult-2`: Multiplier 2 instead of 3 (lines closer to price)
- `mult-4`: Multiplier 4 instead of 3 (lines further from price)
- `atr-14`: ATR length and look-back 14 instead of 22
- `wicks`: Hang the lines from highs and lows instead of closes

## Change of character (CHoCH) reversal

Strategy id: `change-of-character`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/change-of-character/

On 5-minute candles, a downtrend: the latest swing high is below the one before (a lower high) and the latest swing low is below the one before (a lower low), using swing points with 3 candles each side, counted only once confirmed. The first candle that closes above the last lower high is a change of character: buy at the next open, stop at the lowest low since that lower high, target 2x the risk. Sell on the mirror break of an uptrend's last higher low. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://fxopen.com/blog/en/what-is-a-change-of-character-choch-and-how-can-you-trade-it/
- https://www.tmgm.com/en/academy/trading-academy/change-of-character-choch-in-trading
- https://www.tradingview.com/script/ZpHqSrBK-Market-Structure-CHoCH-BOS-Fractal-LuxAlgo/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `wick-break`: A wick past the level counts, no close needed
- `entry-retest`: Limit order back at the broken level, live 1 hour
- `trend-3-swings`: Trend needs two lower highs and two lower lows in a row
- `swing-5`: Swings need 5 candles each side
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Cup and handle

Strategy id: `cup-and-handle`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/cup-and-handle/

On 5-minute candles, a high, a rounded U-shaped dip and a return to about the same high 1 to 5 hours later (the cup), then a small pullback that stays in the top half of the cup (the handle). When a candle closes above the cup's right high, buy at the next open, stop at the handle's low, target 2x the risk. Sell on the mirror inverted cup. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns/cup-with-handle
- https://en.wikipedia.org/wiki/Cup_and_handle
- https://www.investopedia.com/terms/c/cupandhandle.asp

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-measured`: Target the cup's depth above the rim (measured move)
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `handle-third`: Handle stays in the top third of the cup
- `v-allowed`: Allow V-shaped cups (no rounded-bottom rule)
- `break-higher-rim`: Buy the break of the higher of the two rims
- `longs-only`: Cups only, no inverted cups (longs only)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## Mean reversion to daily open (textbook)

Strategy id: `daily-open-reversion`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/daily-open-reversion/

The daily open is the first price of the trading day (22:00 UTC). When a 5-minute candle closes at least half the typical daily move above it, sell at the next open to fade the move back toward the open; buy the mirror image below it. One trade per side per day. Stop at the day's high (low) so far, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tradingview.com/chart/GBPNZD/CzKedqGn-How-To-Trade-Frankfurt-London-Sessions-with-greater-success/
- https://www.edgeful.com/blog/posts/mean-reversion-strategy
- https://www.fxstreet.com/education/how-to-use-the-average-daily-range-when-trading-forex-201610051529

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-open`: Target the daily open instead of 2x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `stretch-quarter`: Fade a smaller stretch: a quarter of the typical daily move
- `stretch-full`: Fade only a full typical daily move from the open
- `confirm-turn`: Wait for a candle that touches the line and turns back
- `london-ny`: Only London and New York hours (07:00 to 21:00 UTC)
- `ny-midnight-open`: Use the New York midnight open instead of the 22:00 UTC open

## Dark cloud cover / piercing line (textbook)

Strategy id: `dark-cloud-piercing`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/dark-cloud-piercing/

On 5-minute candles: sell short at the next open when a tall up candle (body taller than the average of the 10 before it) that closed above its 20-period EMA is followed by a down candle that opens at or above its close and closes below the middle of its body but above its open (dark cloud cover). Buy on the mirror pattern after a fall (piercing line). Stop beyond the high (low for buys) of the two candles, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tradingview.com/support/solutions/43000592563-dark-cloud-cover-bearish/
- https://roboforex.com/blog/education/how-to-trade-piercing-pattern-and-dark-cloud-cover/
- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/candlestick-charts/candlestick-bearish-reversal-patterns
- https://thepatternsite.com/DarkCloudCover.html

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `no-prior-trend`: No prior move needed (any matching pair)
- `no-tall-rule`: First candle need not be larger than recent candles
- `open-beyond-extreme`: Second candle opens beyond the first candle's high (low for buys)
- `confirm-next`: Wait for the next candle to close beyond the second candle's close
- `confirm-break`: Wait for the next candle to close beyond the pattern's far end
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Darvas box breakout

Strategy id: `darvas-box`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/darvas-box/

On 5-minute candles, a Darvas box starts at a new high (above the previous 250 candles) that the next 3 candles do not beat. Its bottom is the lowest low after that, once 3 more candles hold above it. Buy at the next open when a candle closes above the box top; a close below the bottom first cancels the box. Shorts are the mirror image. Stop at the box bottom. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.angelone.in/knowledge-center/share-market/darvas-box-strategy
- https://www.fxstreet.com/education/darvas-box-traps-elusive-returns-201112120000
- https://www.tradingview.com/script/SeHcB4CF-Nicolas-Darvas-Box-Breakout-Jayadev-Rana/
- https://en.wikipedia.org/wiki/Nicolas_Darvas

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `long-only`: Longs only (Darvas's original)
- `no-new-high`: Box top need not be a new high
- `confirm-5`: 5 candles to confirm the top and bottom
- `stop-middle`: Stop at the box's middle
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## DeMarker 0.3/0.7 reversal (textbook)

Strategy id: `demarker`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/demarker/

On 5-minute candles with the 14-period DeMarker (which compares each candle's high and low with the one before): buy at the next open when DeMarker climbs back above 0.3 after being under it (oversold), sell short when it drops back below 0.7 after being over it (overbought). Stop beyond the recent swing: the lowest low (highest high for shorts) of the last 14 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.metatrader5.com/en/terminal/help/indicators/oscillators/demarker
- https://capital.com/en-gb/learn/technical-analysis/demarker-indicator
- https://roboforex.com/blog/2020/04/30/defining-the-market-state-and-possible-reversals-with-demarker-indicator/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `enter-zone`: Enter as DeMarker goes under 0.3 (over 0.7), no waiting for the turn
- `zone-02`: Stricter lines: 0.2 and 0.8
- `dem-13`: DeMark's own 13-candle setting
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `longs-only`: Oversold buys only (longs)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Doji reversal

Strategy id: `doji-reversal`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/doji-reversal/

On 5-minute candles, a doji is a candle whose body (open to close) is at most 10% of its range. After a fall (the candle before the doji closed below its 20-period EMA), the next candle must close above the doji's high. Buy at the next open, stop below the lower low of the two candles, target 2x the risk. Sell short on the mirror pattern (doji after a rise, next candle closing below its low). Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/candlestick-charts/introduction-to-candlesticks
- https://thepatternsite.com/SouthernDoji.html
- https://thepatternsite.com/NorthernDoji.html
- https://thepatternsite.com/LongLegDoji.html

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `confirm-close`: Looser confirmation: next candle only closes beyond the doji's close
- `no-confirm`: No confirmation: enter right after the doji
- `body-5`: Stricter doji: body at most 5% of the range
- `dragonfly-gravestone`: Only dragonfly dojis for buys and gravestone dojis for sells
- `long-legged`: Only dojis at least as tall as the average of the last 10 candles
- `prior-trend-ema10`: Shorter prior trend: candle before beyond its 10 EMA
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Donchian channel breakout

Strategy id: `donchian-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/donchian-breakout/

On 5-minute candles, the Donchian channel is the highest high and lowest low of the previous 20 candles. Buy at the next open when a candle closes above the channel's top, sell short when one closes below its bottom (the turtle 20-period breakout). Stop 2N away, where N is the 20-candle average true range. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://trendspider.com/learning-center/richard-dennis-turtle-trading-strategy/
- https://www.ig.com/en/trading-opportunities/turtle-trading--what-is-it-and-what-are-the-rules--180904
- https://en.wikipedia.org/wiki/Donchian_channel
- https://trendspider.com/learning-center/donchian-channel-trading-strategies/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `period-55`: 55-candle channel (turtle System 2)
- `period-10`: 10-candle channel
- `stop-opposite`: Stop at the other side of the channel
- `stop-middle`: Stop at the channel's middle line
- `skip-after-win`: Skip the next breakout after a winning one (turtle rule)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Double top / double bottom

Strategy id: `double-top-bottom`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/double-top-bottom/

On 5-minute candles, two swing highs at about the same price (within 20% of the pattern's height, at most 4 hours apart) with a dip between them. When a candle closes below the low of that dip (the neckline) within 2 hours, sell at the next open, stop at the higher peak, target 2x the risk. Buy on the mirror double bottom. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.babypips.com/school/double_bottom.html
- https://en.wikipedia.org/wiki/Double_top_and_double_bottom
- https://tastylive.com/concepts-strategies/double-top-chart-pattern

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-measured`: Target the pattern's height below the neckline (measured move)
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `stop-middle`: Stop halfway between the neckline and the peaks
- `entry-retest`: Limit order back at the neckline after the break, live 1 hour
- `peaks-10pct`: Peaks within 10% of the pattern's height
- `swing-5`: Peaks need 5 candles each side
- `depth-2x`: Dip between the peaks at least 2 average candles deep
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Elder impulse system (textbook)

Strategy id: `elder-impulse`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/elder-impulse/

Each 5-minute candle is coloured: green when the 13-period EMA and the MACD histogram (12, 26, 9) both rose from the candle before, red when both fell, blue otherwise. Buy at the next open on the first green candle after a candle that was not green; sell short on the first red candle after one that was not red. The textbook system has no stop, so the stop is the lowest low (highest high for shorts) of the last 10 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-types/elder-impulse-system
- https://doc.stocksharp.com/en/designer-gallery/Elder_Impulse
- https://www.tradingview.com/script/oCbEFfpg-Indicator-Elder-Impulse-System

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `from-red`: Only a red candle turning straight to green (and green straight to red)
- `htf-30m`: Skip trades against the 30-minute impulse colour
- `stop-last3`: Stop at the low (high) of the last 3 candles
- `stop-last20`: Stop at the low (high) of the last 20 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Elder ray bull and bear power (textbook)

Strategy id: `elder-ray`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/elder-ray/

On 5-minute candles, bull power is the high minus the 13-period EMA and bear power is the low minus it. Buy at the next open when the EMA is rising and bear power is below zero but rising; sell short when the EMA is falling and bull power is above zero but falling. Only the first candle of a run counts. Stop at the lowest low (highest high for shorts) of the last 10 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.metatrader5.com/en/terminal/help/indicators/oscillators/bears
- https://www.metatrader5.com/en/terminal/help/indicators/oscillators/bulls
- https://incrediblecharts.com/indicators/elder_ray_index.php
- https://capital.com/en-gb/learn/technical-analysis/elder-ray-indicator

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `any-power`: Drop the zero rule: bear power may be above zero for longs (bull power below for shorts)
- `rising-2`: Power must turn for 2 candles in a row
- `ema-21`: 21-period EMA instead of 13
- `stop-last3`: Stop at the low (high) of the last 3 candles
- `stop-last20`: Stop at the low (high) of the last 20 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## 20 EMA pullback (textbook)

Strategy id: `ema-20-pullback`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ema-20-pullback/

On 5-minute candles, the 20 EMA is above the 50 EMA and rising. A candle dips to the 20 EMA, then one of the next 3 candles closes back above it: buy at the next open. Stop at the lowest low of the dip, target 2x the risk, closed after 4 hours if neither is hit. Cancelled if a candle closes below the 50 EMA first. Shorts are the mirror image.

Public sources for the rules:

- https://therighttrader.com/learn/trading-strategies/ema-pullback-strategy
- https://www.tradingsim.com/day-trading/20-moving-average-pullback
- https://www.kotakneo.com/stockshaala/scalping-trading-strategies/ema-pullback-scalping/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip pullbacks with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip pullbacks with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `ema-9`: Pull back to the 9 EMA instead of the 20
- `confirm-break`: Trigger candle must also close beyond the previous candle's high or low
- `stop-50ema`: Stop at the 50 EMA instead of the dip's low
- `wait-1`: Only the very next candle can trigger, not the next 3

## 9/21 EMA crossover (textbook)

Strategy id: `ema-crossover-9-21`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ema-crossover-9-21/

On 5-minute candles: buy at the next open when the 9 EMA closes above the 21 EMA after being at or below it, sell short on the mirror cross. Stop below the lowest low (above the highest high for shorts) since the previous opposite cross, the recent swing. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://crosstrade.io/learn/trading-strategies/moving-average-crossover
- https://prathap.pages.dev/learn/9-21-ema-strategy/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `stop-atr`: Stop 1x the chart's average range beyond the 21 EMA
- `stop-last10`: Stop at the low (high) of the last 10 candles
- `confirm-break`: Cross candle must close beyond the last 10 candles' high (low)
- `ema-8-21`: 8 EMA instead of 9 (the 8/21 cross)

## Engulfing candle (textbook)

Strategy id: `engulfing-candle`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/engulfing-candle/

On 5-minute candles: buy at the next open when an up candle's body covers the body of the down candle before it (opens at or below its close, closes at or above its open, taller body), and that down candle closed below its 20-period EMA, so there was a decline to reverse. Sell short on the mirror pattern above the EMA. Stop beyond the low (high for shorts) of the two candles, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/candlestick-charts/candlestick-bullish-reversal-patterns
- https://thepatternsite.com/BullEngulfing.html
- https://thepatternsite.com/BearEngulfing.html
- https://www.investopedia.com/terms/b/bullishengulfingpattern.asp

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `no-prior-trend`: No prior trend needed (any engulfing pair)
- `prior-trend-ema10`: Shorter prior trend: first candle beyond its 10 EMA
- `engulf-wicks`: Engulfing candle must also cover the first candle's wicks
- `confirm-next`: Wait for the next candle to close beyond the engulfing close
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Fair value gap (textbook)

Strategy id: `fvg-textbook`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/fair-value-gap/

Three back-to-back 5-minute candles leave a gap. Limit entry at the gap's middle, valid 2 hours. Stop beyond the first candle. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/fair-value-gap/

Variations tested:

- `target-1r`: Target 1x risk
- `target-1.5r`: Target 1.5x risk
- `target-3r`: Target 3x risk
- `entry-near`: Enter at the gap's near edge
- `entry-far`: Enter at the gap's far edge
- `min-stop-5atr`: Skip gaps with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip gaps with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `fill-1h`: Order live for 1 hour
- `fill-4h`: Order live for 4 hours
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Fibonacci retracement 61.8% (textbook)

Strategy id: `fibonacci-retracement`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/fibonacci-retracement/

On 5-minute candles, draw Fibonacci levels over each new leg from a swing low to a swing high (3 candles each side). Place a limit buy at the 61.8% retracement once the swing high is confirmed, valid 2 hours. Stop at the swing low, target 2x the risk. Down legs are traded short the same way. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-annotation-tools/fibonacci-retracements
- https://www.investing.com/academy/analysis/how-to-use-fibonacci-retracements
- https://en.wikipedia.org/wiki/Fibonacci_retracement

Variations tested:

- `target-1r`: Target 1x risk (back to the swing high)
- `target-3r`: Target 3x risk (the 152.8% extension)
- `min-stop-5atr`: Skip legs with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip legs with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `entry-50`: Enter at the 50% level
- `entry-382`: Enter at the 38.2% level
- `entry-786`: Enter at the 78.6% level
- `stop-786`: Stop at the 78.6% level instead of the swing
- `swing-5`: Swings need 5 candles each side
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Fisher Transform cross (textbook)

Strategy id: `fisher-transform`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/fisher-transform/

On 5-minute candles with the Fisher Transform, length 9, on each candle's midpoint: buy at the next open when the Fisher line turns up through its trigger line (the previous candle's Fisher value), sell short when it turns down through it. The textbook signal has no stop, so the stop is the most common public one: the lowest low (highest high for shorts) of the last 9 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tradingview.com/support/solutions/43000589141-fisher-transform/
- https://www.investopedia.com/terms/f/fisher-transform.asp
- https://c.mql5.com/3/133/Using_The_Fisher_Transform.pdf

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `extreme-1.5`: Only crosses from beyond -1.5 or +1.5
- `zero-cross`: Trade the Fisher line crossing zero
- `length-20`: Slower setting: length 20
- `stop-last3`: Stop at the low (high) of the last 3 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Bull flag / bear flag breakout

Strategy id: `flag-pattern`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/flag-pattern/

On 5-minute candles, a flagpole is a move of at least 4 average candle sizes (14-candle ATR) inside 6 candles. The flag is the next 3 to 12 candles: they must not pass the pole's end or give back more than half of the pole. Buy at the next open when a candle closes above the flag's high (bull flag), sell short when one closes below the flag's low (bear flag). Stop at the other side of the flag. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns/flag-pennant
- https://www.ig.com/en-ch/trading-strategies/bull-flag-and-bear-flag-chart-patterns-explained-190816
- https://www.cmcmarkets.com/en/technical-analysis/bull-flag-pattern

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `retrace-25`: Flag may give back at most 25% of the pole
- `break-pole`: Enter on a close beyond the pole's end, not just the flag's edge
- `pole-3atr`: Weaker pole: at least 3 average candle sizes
- `pole-6atr`: Stronger pole: at least 6 average candle sizes
- `stop-flag-mid`: Stop at the middle of the flag
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Bill Williams fractal breakout

Strategy id: `fractal-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/fractal-breakout/

On 5-minute candles, an up fractal is a candle whose high is above the two candles before and after it, and a down fractal is the mirror image with lows. Once the two later candles have closed, buy at the next open when a candle closes above the latest up fractal, sell when one closes below the latest down fractal. Stop at the latest opposite fractal, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.metatrader5.com/en/terminal/help/indicators/bw_indicators/fractals
- https://www.investopedia.com/terms/f/fractal.asp
- https://www.tradingview.com/support/solutions/43000591663-williams-fractal/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `alligator-filter`: Only fractals outside the Alligator's teeth (Williams' own rule)
- `wick-break`: A wick beyond the fractal is enough, no close needed
- `stop-pattern`: Stop beyond the five candles that formed the fractal
- `side-3`: Wider fractal: 3 candles each side instead of 2

## Golden cross (textbook)

Strategy id: `golden-cross`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/golden-cross/

On 5-minute candles: buy at the next open when the 50-candle simple average of closes moves above the 200-candle simple average after being at or below it (golden cross), sell short on the mirror cross (death cross). Stop below the lowest low (above the highest high for shorts) since the previous opposite cross. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.investopedia.com/terms/g/goldencross.asp
- https://www.investopedia.com/terms/d/deathcross.asp
- https://en.wikipedia.org/wiki/Moving_average_crossover

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `stop-atr`: Stop 1x the chart's average range beyond the 200 average
- `stop-last20`: Stop at the low (high) of the last 20 candles
- `ema-50-200`: Exponential averages (50/200 EMA) instead of simple
- `confirm-close`: Cross candle must close beyond both averages
- `slow-rising`: 200 average must already point the trade's way
- `hold-24h`: Time limit 288 candles (24 hours) instead of 48

## Two-legged pullback, H2/L2 (textbook)

Strategy id: `h2-l2-pullback`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/h2-l2-pullback/

On 5-minute candles, the 20 EMA is rising and price pulls back in two legs: a candle goes above the previous candle's high once (High 1), price dips again, and a candle goes above the previous high a second time (High 2). Buy at the next open after that candle closes. Stop at the lowest low of the pullback, target 2x the risk, closed after 4 hours if neither is hit. Cancelled if price makes a new high first. Shorts (Low 2) are the mirror image.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/bar-counting-h1-h2/
- https://therighttrader.com/learn/trend-analysis/two-legged-pullback
- https://nexusfi.com/a/strategies/two-legged-pullback-trading

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `h1`: Trade the first leg (High 1 / Low 1) instead of the second
- `no-trend`: Count legs without the rising 20 EMA rule
- `stop-signal`: Stop beyond the signal candle instead of the pullback's extreme
- `confirm-close`: H2 candle must close beyond the signal candle's high or low

## HalfTrend flip (textbook)

Strategy id: `halftrend`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/halftrend/

On 5-minute candles with the default HalfTrend (amplitude 2, channel deviation 2), the line flips from above price to below it: buy at the next open. Stop at the bottom of the script's ATR channel (the line minus 1 ATR of the last 100 candles), target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://www.tradingview.com/script/U1SJ8ubc-HalfTrend/
- https://indie-script.github.io/indicators/HalfTrend%20Indicator/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `exit-flip`: No target: hold until the opposite flip (stop stays fixed)
- `min-stop-5atr`: Skip flips with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip flips with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `amp-3`: Amplitude 3 instead of 2 (slower line, fewer flips)
- `amp-5`: Amplitude 5 instead of 2 (much slower line)
- `stop-line`: Stop at the HalfTrend line itself, no ATR buffer
- `dev-1`: Channel deviation 1 (stop half an ATR beyond the line)

## Hammer and shooting star

Strategy id: `hammer-candle`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/hammer-candle/

On 5-minute candles, a hammer has a lower shadow at least 2x its body, almost no upper shadow (at most 10% of the range) and a body that is not zero, and the candle before it closed below its 20-period EMA, so price had been falling. The next candle must close above the hammer's high. Buy at the next open, stop below the lower low of the two candles, target 2x the risk. Sell short on the mirror pattern (shooting star after a rise, next candle closing below its low). Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://thepatternsite.com/Hammer.html
- https://thepatternsite.com/ShootingStar.html
- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/candlestick-charts/candlestick-bullish-reversal-patterns
- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/candlestick-charts/candlestick-bearish-reversal-patterns

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `confirm-close`: Looser confirmation: next candle only closes beyond the hammer's close
- `no-confirm`: No confirmation: enter right after the hammer
- `no-prior-trend`: No prior fall or rise needed
- `prior-trend-ema10`: Shorter prior trend: candle before beyond its 10 EMA
- `shadow-3x`: Stricter shape: long shadow at least 3x the body
- `other-shadow-25`: Looser shape: other shadow up to a quarter of the range
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Harami candle (textbook)

Strategy id: `harami-candle`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/harami-candle/

On 5-minute candles: buy at the next open when a large down candle (body taller than the average of the 10 before it) that closed below its 20-period EMA is followed by a smaller up candle whose body sits inside the large candle's body, a sign the selling has stalled. Sell short on the mirror pattern after a rise. Stop beyond the low (high for shorts) of the two candles, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/candlestick-charts/candlestick-bullish-reversal-patterns
- https://www.tradingview.com/support/solutions/43000583778
- https://www.babypips.com/forexpedia/harami

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `no-prior-trend`: No prior move needed (any harami pair)
- `no-tall-rule`: First candle need not be larger than recent candles
- `strict-inside`: Small body strictly inside, not touching the first candle's close
- `harami-cross`: Harami cross: the small candle is a near-doji
- `confirm-next`: Wait for the next candle to close beyond the small candle's close
- `confirm-first-open`: Wait for the next candle to close beyond the first candle's open
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Head and shoulders / inverse head and shoulders

Strategy id: `head-and-shoulders`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/head-and-shoulders/

On 5-minute candles, three swing highs in a row where the middle one (the head) is the highest and the two outer ones (the shoulders) are within 20% of the pattern's height of each other, all within 6 hours. The neckline runs through the lowest points between them. When a candle closes below the neckline within 2 hours of the right shoulder, sell at the next open, stop at the right shoulder, target 2x the risk. Buy on the mirror inverse head and shoulders. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.investopedia.com/terms/h/head-shoulders.asp
- https://en.wikipedia.org/wiki/Head_and_shoulders_(chart_pattern)
- https://www.babypips.com/learn/forex/head-and-shoulders

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-measured`: Target the head's height below the neckline (measured move)
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `stop-head`: Stop above the head instead of the right shoulder
- `entry-retest`: Limit order back at the neckline after the break, live 1 hour
- `neckline-flat`: Flat neckline at the lower of the two troughs
- `shoulders-40pct`: Shoulders within 40% of the pattern's height (looser)
- `swing-5`: Peaks need 5 candles each side
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## Heikin Ashi trend change (textbook)

Strategy id: `heikin-ashi`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/heikin-ashi/

On 5-minute Heikin Ashi candles (smoothed candles built from average prices), a candle turns green after a red one: buy at the next real open. Stop at the lowest real low of the red run and the flip candle, target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image. Entries, stops and targets use real prices, never the smoothed ones.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-types/heikin-ashi
- https://www.tradingview.com/support/solutions/43000619436-heikin-ashi/
- https://en.wikipedia.org/wiki/Candlestick_chart

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip colour changes with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip colour changes with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `run-3`: Only after at least 3 candles of the old colour
- `run-5`: Only after at least 5 candles of the old colour
- `no-wick`: Flip candle must have no wick on the losing side (a strong candle)
- `confirm-candle`: Wait for a second candle of the new colour before entering
- `stop-signal`: Stop at the flip candle's own low or high (tighter)

## Hikkake (inside bar fakey)

Strategy id: `hikkake-pattern`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/hikkake-pattern/

On 5-minute candles, an inside bar is a candle whose high is lower and whose low is higher than the candle before it. If the next candle makes a lower high and a lower low (a false break down) and, within 3 candles, a candle closes above the inside bar's high, buy at the next open with the stop at the false break's lowest low. Sells are the mirror image. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://en.wikipedia.org/wiki/Hikkake_pattern
- https://capital.com/en-gb/learn/technical-analysis/hikkake-pattern

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `confirm-1`: Confirmation must come on the very next candle
- `confirm-5`: Allow 5 candles for the confirmation, not 3
- `entry-reenter`: Early entry: first close back inside the inside bar
- `break-3`: The false break can come up to 3 candles after the inside bar
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Hull moving average turn (textbook)

Strategy id: `hull-ma`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/hull-ma/

On 5-minute candles, a 20-period Hull moving average of the close: buy at the next open when it turns up after falling, sell short when it turns down after rising. Stop below the lowest low (above the highest high for shorts) since the previous opposite turn. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://alanhull.com/hull-moving-average
- https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/hull-moving-average
- https://www.tradingview.com/support/solutions/43000589149-hull-moving-average/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `length-9`: Faster Hull average (9 candles)
- `length-55`: Slower Hull average (55 candles)
- `confirm-2`: Wait for a second candle in the new direction
- `hull-trend-80`: Only trade with the slope of an 80-candle Hull average
- `stop-last10`: Stop at the low (high) of the last 10 candles

## Ichimoku cloud breakout (textbook)

Strategy id: `ichimoku-cloud`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ichimoku-cloud/

On 5-minute candles with Ichimoku 9, 26, 52: buy at the next open when a candle closes above the top of the cloud after closing at or below it, with the Tenkan above the Kijun and the Chikou confirming (the close above the close 26 candles earlier). Sell short on the mirror break below the cloud. The cloud on each candle is the one drawn 26 candles earlier, so only closed candles are used. Stop at the Kijun, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/ichimoku-cloud
- https://www.oanda.com/us-en/skills-and-insights/education/technical-analysis/indicators-and-oscillators/ichimoku-cloud-trading-guide-key-strategies/
- https://articles.stockcharts.com/article/stockcharts-insider-the-missing-step-in-ichimoku-cloud-breakout-strategies
- https://www.binance.com/en/academy/articles/ichimoku-clouds-explained

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `no-chikou`: No Chikou confirmation
- `future-cloud`: Cloud ahead must agree (green for longs, red for shorts)
- `stop-cloud`: Stop at the far side of the cloud instead of the Kijun
- `settings-20-60-120-30`: Slower settings 20, 60, 120, 30
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Ichimoku Tenkan/Kijun cross (textbook)

Strategy id: `ichimoku-tk-cross`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ichimoku-tk-cross/

On 5-minute candles with Ichimoku 9, 26, 52: buy at the next open when the Tenkan line (middle of the last 9 candles' range) closes above the Kijun line (middle of the last 26) after being at or below it, sell short on the mirror cross. Every cross is taken, wherever the cloud is. The textbook signal has no stop, so the stop is the lowest low (highest high for shorts) since the previous opposite cross. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/ichimoku-cloud
- https://www.luxalgo.com/library/concept/ichimoku-signals/
- https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/Ichimoku-Cloud
- https://www.binance.com/en/academy/articles/ichimoku-clouds-explained

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `strong-only`: Only strong crosses (above the cloud for longs, below for shorts)
- `skip-weak`: Skip weak crosses (below the cloud for longs, above for shorts)
- `chikou`: Chikou must confirm (close beyond the close 26 candles earlier)
- `stop-kijun`: Stop at the Kijun line instead of the leg's swing point
- `settings-20-60-120-30`: Slower settings 20, 60, 120, 30
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## ICT 2022 model (sweep, structure shift, FVG)

Strategy id: `ict-2022-model`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/ict-2022-model/

On 5-minute candles, price trades past the latest swing high (swing points with 3 candles each side, counted only once confirmed). Within 12 candles a candle closes below the latest swing low (the structure shift), and the move leaves a bearish fair value gap no later than 5 candles after that close. Sell with a limit order at the gap's middle, live 1 hour, stop at the highest high since the raid, target 2x the risk. Buy on the mirror image. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/indicator/model-2022/
- https://www.tradingview.com/script/Doc312Ae/
- https://www.tradingview.com/script/YejmvDrr/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `entry-near`: Enter at the gap's near edge
- `killzones`: Raids only in the London and New York killzones
- `liquidity-day`: Previous day's high and low as the liquidity
- `shift-24`: Structure shift allowed up to 24 candles after the raid
- `swing-5`: Swings need 5 candles each side

## ICT optimal trade entry (textbook)

Strategy id: `ict-ote`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/ict-ote/

On 5-minute candles, wait for a displacement leg: a move from a swing low to a swing high (3 candles each side) that leaves a fair value gap and breaks the swing high before it. Once the high is confirmed, place a limit buy at the 70.5% pullback of the leg (the middle of the 62% to 79% optimal trade entry zone), valid 2 hours. Stop at the swing low, target 2x the risk. Down legs are traded short the same way. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/optimal-trade-entry/
- https://audacity.capital/trading-guides/optimal-trade-entry/
- https://chartinglens.com/blog/ict-optimal-trade-entry-ote

Variations tested:

- `target-1r`: Target 1x risk
- `target-swing`: Target about the leg's high (2.39x risk)
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip legs with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip legs with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `entry-62`: Enter at the zone's 62% edge
- `entry-79`: Enter at the zone's 79% edge
- `no-fvg`: Leg need not leave a fair value gap
- `no-bos`: Leg need not break the earlier swing
- `swing-5`: Swings need 5 candles each side
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## ICT silver bullet (textbook)

Strategy id: `ict-silver-bullet`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/ict-silver-bullet/

Between 10:00 and 11:00 New York time, a 5-minute candle trades past the high or low made since New York midnight. After it, the first fair value gap in the opposite direction inside the window sets the trade: a limit order at the gap's middle, live until 11:00, stop beyond the swing that made the sweep, target 2x the risk. One setup a day. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/blog/ict-silver-bullet-setup-trading-methods/
- https://fxopen.com/blog/en/what-is-the-ict-silver-bullet-strategy-and-how-does-it-work/
- https://tradingfinder.com/education/forex/ict-silver-bullet

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `entry-near`: Enter at the gap's near edge
- `stop-candle1`: Stop beyond the gap's first candle, not the swing
- `no-sweep`: No sweep needed: any gap in the window
- `window-london`: London window: 03:00 to 04:00 New York time
- `window-pm`: Afternoon window: 14:00 to 15:00 New York time
- `fill-1h`: Order live 1 hour, even past 11:00

## ICT unicorn model (textbook)

Strategy id: `ict-unicorn`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/ict-unicorn/

A 5-minute candle closes beyond the latest swing low or high (3 candles each side) and the last opposite candle in the 10 before it is an order block. If, within 48 candles, a candle closes back through the far side of that block and past the latest opposite swing, the block is a breaker. If that move left a fair value gap whose prices overlap the breaker's, a limit order goes at the overlap's near edge, valid 2 hours, in the new direction. Stop past the breaker's other edge, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/blog/ict-unicorn-model-strategy-how-to-use/
- https://www.writofinance.com/ict-unicorn-model/
- https://www.tradingview.com/chart/XAUUSD/zb6bDQzM-The-Unicorn-Model-Guide-to-ICT-s-Best-Standalone-setup/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `entry-mid`: Enter at the middle of the overlap
- `entry-gap`: Enter at the fair value gap's near edge (anywhere in the gap)
- `stop-swing`: Stop past the low (high) of the failed move
- `no-structure-shift`: Any close through the block counts (no higher high needed)
- `fail-12`: The block must fail within 12 candles
- `fill-4h`: Order live for 4 hours
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## Inside bar breakout

Strategy id: `inside-bar-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/inside-bar-breakout/

On 5-minute candles, an inside bar is a candle whose high is lower and whose low is higher than the candle before it (the mother bar). Buy at the next open when a later candle closes above the mother bar's high, sell short when one closes below its low. Stop at the other side of the mother bar. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://fxopen.com/blog/en/inside-bar-trading-strategy/
- https://capital.com/en-gb/learn/trading-strategies/inside-bar-trading-strategy
- https://trendspider.com/learning-center/the-inside-and-outside-bars-a-traders-guide/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `stop-mother-mid`: Stop at the middle of the mother bar
- `stop-inside`: Stop at the other side of the inside bar
- `break-inside`: Enter on a close beyond the inside bar, not the mother bar
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `tf-4h`: 4-hour candles

## Internal bar strength (IBS) mean reversion (textbook)

Strategy id: `internal-bar-strength`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/internal-bar-strength/

On 5-minute candles, internal bar strength is (close - low) / (high - low). When a candle closes with IBS under 0.2 (near its low), buy at the next open; over 0.8 (near its high), sell short. The public versions use no stop and hold one to a few candles; here the stop is 2x the 14-candle average true range, the target 2x the risk, and the trade is closed after 3 candles (15 minutes) if neither is hit. One trade at a time.

Public sources for the rules:

- https://www.tradingview.com/script/I3PUR2GA-Internal-Bar-Strength-IBS-Strategy/
- https://arxiv.org/abs/2306.12434

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `hold-1`: Hold 1 candle instead of 3
- `hold-48`: Hold up to 48 candles instead of 3
- `zone-0.1`: Stricter reading: IBS under 0.1 (over 0.9)
- `longs-only`: Buys only (longs)
- `stop-1atr`: Tighter stop: 1x ATR
- `stop-3atr`: Wider stop: 3x ATR
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Inverse fair value gap (textbook)

Strategy id: `inverse-fvg`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/inverse-fvg/

Three back-to-back 5-minute candles leave a fair value gap. If, within 48 candles, a candle closes past the gap's far side (a wick does not count), the gap has failed and flips role. Limit entry at the gap's near edge on the retest, in the opposite direction to the original gap, valid 2 hours. Stop at the gap's other edge, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/inversion-fvg/
- https://www.mql5.com/en/articles/16659
- https://www.equiti.com/uae-en/news/trading-ideas/inverse-fair-value-gap-ifvg-trading-guide/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip gaps with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip gaps with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `entry-mid`: Enter at the gap's middle (the 50% level)
- `stop-swing`: Stop past the low (high) of the whole move, not the gap edge
- `invert-12`: The gap must fail within 12 candles
- `fill-4h`: Order live for 4 hours
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Kaufman adaptive moving average (KAMA) turn (textbook)

Strategy id: `kama`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/kama/

On 5-minute candles, Kaufman's adaptive moving average KAMA(10, 2, 30) of the close: buy at the next open when it turns up after falling (the close moves above it), sell short when it turns down after rising. Stop below the lowest low (above the highest high for shorts) since the line last turned the other way. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/kaufmans-adaptive-moving-average-kama
- https://www.tradingview.com/support/solutions/43000773012/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `fast-5`: Smoother KAMA (10, 5, 30)
- `confirm-2`: Wait for a second candle in the new direction
- `kama-trend-5`: Only trade with the slope of a smoother KAMA (10, 5, 30)
- `stop-last10`: Stop at the low (high) of the last 10 candles

## Keltner channel breakout

Strategy id: `keltner-channel-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/keltner-channel-breakout/

On 5-minute candles, the Keltner channel's middle line is the 20-candle exponential average of closes and its outer lines sit 2 average candle ranges (ATR over 10 candles) above and below it. Buy at the next open when a candle closes above the upper line, sell short when one closes below the lower line. Stop at the middle line, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/keltner-channels
- https://en.wikipedia.org/wiki/Keltner_channel
- https://therighttrader.com/learn/indicator-strategies/keltner-channel-trading-strategy
- https://help.tradestation.com/10_00/eng/tradestationhelp/elanalysis/signal/keltner_channel_le_signal_.htm

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `mult-1.5`: Narrower channel: 1.5 ATR instead of 2
- `mult-2.5`: Wider channel: 2.5 ATR instead of 2
- `classic-1960`: Keltner's 1960 original: 10-candle typical price and average range
- `stop-opposite`: Stop at the other side of the channel

## Linear regression channel bounce (textbook)

Strategy id: `linear-regression-channel`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/linear-regression-channel/

On 5-minute candles, a straight line is fitted through the last 100 closes and two channel lines sit 2 standard deviations above and below it. When a candle's low touches the lower channel line and the candle closes back inside, still below the regression line, buy at the next open. Stop at that candle's low, target 2x the risk, closed after 4 hours if neither is hit. Shorts are the mirror image at the upper line.

Public sources for the rules:

- https://www.tradingview.com/support/solutions/43000644936/
- https://roboforex.com/blog/education/how-to-trade-linear-regression-indicator/
- https://www.esignal.com/publicdocs/esignal_linear.pdf

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip touches with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip touches with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `length-50`: Line fitted through 50 closes instead of 100
- `std-3`: Channel lines at 3 standard deviations instead of 2
- `close-trigger`: Wait for a close outside the channel, then a close back inside
- `with-slope`: Only buy when the line slopes up, only sell when it slopes down

## Liquidity sweep (textbook)

Strategy id: `liquidity-sweep`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/liquidity-sweep/

A 5-minute candle trades past the previous day's high or low and closes back inside. Only the first push past each level each day counts. Enter at the next open in the reversal direction, stop beyond the sweep candle, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/liquidity-sweep/
- https://www.tmgm.com/en/academy/trading-academy/liquidity-sweep
- https://crosstrade.io/learn/price-action/liquidity-sweeps

Variations tested:

- `target-1r`: Target 1x risk
- `target-1.5r`: Target 1.5x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip sweeps with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip sweeps with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `level-session`: Previous session's high and low instead of previous day's
- `every-sweep`: Every sweep of the level, not only the first push
- `entry-level`: Limit order back at the swept level, live 2 hours
- `london-ny`: Only setups during London and New York hours

## London breakout

Strategy id: `london-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/london-breakout/

Mark the high and low of the 5-minute candles from 00:00 to 07:00 UTC (the Asian range). Between 07:00 and 10:00 UTC, the first 5-minute candle that closes above the range is a buy and the first that closes below it is a sell, entered at the next candle's open. One trade a day. Stop at the other side of the range. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.dailyforex.com/forex-articles/london-breakout-strategy/210474
- https://therighttrader.com/learn/trading-strategies/london-breakout-strategy

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `stop-mid`: Stop at the middle of the Asian range
- `range-size-filter`: Skip days whose Asian range is under 25% or over 80% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `london-clock`: Follow London's clock (one hour earlier in UTC in British summer time)
- `window-1h`: Breakouts count only in London's first hour
- `window-5h`: Breakouts count for London's first 5 hours
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## London close reversal

Strategy id: `london-close-reversal`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/london-close-reversal/

Measure the day's move from the 08:00 London open to 15:00 London. If it is bigger than a quarter of the typical daily move, take the first 5-minute candle between 15:00 and 17:00 London that closes against it: a down candle after an up day is a sell, an up candle after a down day is a buy, entered at the next open. Stop beyond the day's high (or low) since 08:00. Target 2x the risk. One trade a day. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://papriceaction.blogspot.com/p/london-close-tactic.html
- https://www.tradingview.com/chart/GBPCAD/NA5xWAm3-Last-Two-Hours-Of-London-Session-Strategy/
- https://www.tradingview.com/chart/EURUSD/uH2ugvS5-WHAT-IS-THE-BEST-PAIR-TO-TRADE-LONDON-CLOSE/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `move-any`: Fade any day's move, however small
- `move-half-atr`: Only fade moves over half the typical daily move
- `no-confirm`: Enter at 15:00 London without waiting for a turn candle
- `stop-trigger`: Stop beyond the turn candle, not the day's extreme
- `window-1600-1730`: Window 16:00 to 17:30 London (11:00 to 12:30 New York)

## Moving average envelope bounce

Strategy id: `ma-envelope`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ma-envelope/

On 5-minute candles, the middle line is the simple average of the last 20 closes and the envelopes sit 0.3% above and below it (wide enough to hold about 95% of closes). When a candle closes below the lower envelope and the next candle closes back inside, still below the middle line, buy at the next open. Stop at the outside candle's low, target 2x the risk, closed after 4 hours if neither is hit. Shorts are the mirror image at the upper envelope.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/moving-average-envelopes
- https://en.wikipedia.org/wiki/Moving_average_envelope
- https://trendspider.com/learning-center/envelope-indicator-basics-a-practical-guide-for-technical-traders/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip bounces with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip bounces with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles (same 0.3% envelope)
- `tf-15m`: 15-minute candles (same 0.3% envelope)
- `tf-1h`: 1-hour candles (same 0.3% envelope)
- `width-0.2`: Narrower envelope: 0.2% instead of 0.3%
- `width-0.5`: Wider envelope: 0.5% instead of 0.3%
- `ema-middle`: Exponential 20-candle average as the middle line
- `touch-entry`: Trade a wick through the envelope that closes back inside (one candle)
- `stop-buffer-10atr`: Stop 10% of the typical daily move beyond the outside candle

## Moving average ribbon pullback (textbook)

Strategy id: `ma-ribbon`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ma-ribbon/

On 5-minute candles, the 8, 13, 21, 34 and 55 EMAs are lined up in order (8 on top for a buy). Price dips to the 21 EMA or below while the lines stay in order, then a candle closes back above the 8 EMA: buy at the next open. Stop at the low of the dip, target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://therighttrader.com/learn/indicator-strategies/moving-average-ribbon-trading-strategy
- https://in.tradingview.com/script/0yiSC6Ve-Crypto-EMA-Ribbon-Buy-Sell-Signals
- https://cn.tradingview.com/script/cDhCaA7Z-EMA-Ribbon-Convergence-Pullback-Long-Swing/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip pullbacks with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip pullbacks with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `pullback-13`: Shallow pullback: price only has to reach the 13 EMA
- `pullback-55`: Deep pullback: price has to reach the 55 EMA
- `fan`: Ribbon must be wider than 5 candles earlier
- `stop-slow`: Stop beyond the 55 EMA when it is further than the dip's low
- `ema200`: Only trade on the right side of the chart's 200 EMA

## MACD crossover (textbook)

Strategy id: `macd-crossover`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/macd-crossover/

On 5-minute candles with MACD 12, 26, 9: buy at the next open when the MACD line closes above the signal line after being at or below it, sell short on the mirror cross. The textbook signal has no stop, so the stop is the most common public one: the lowest low (highest high for shorts) of the leg since the previous opposite cross. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/macd-moving-average-convergence-divergence-oscillator
- https://www.macroption.com/macd-crossover/
- https://therighttrader.com/learn/indicator-strategies/macd-trading-strategy
- https://therighttrader.com/learn/indicator-strategies/macd-zero-line-crossover

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `zero-trend`: Longs only above the zero line, shorts only below
- `zero-reversal`: Longs only below the zero line, shorts only above
- `stop-last10`: Stop at the low (high) of the last 10 candles
- `settings-5-35-5`: Faster MACD settings 5, 35, 5
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## MACD divergence (textbook)

Strategy id: `macd-divergence`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/macd-divergence/

On 5-minute candles with MACD 12, 26, 9: price makes a lower swing low while the MACD line makes a higher low (bullish), or a higher swing high while the MACD line makes a lower high (bearish), with the two swings 5 to 60 candles apart. A swing needs 3 candles on each side. Enter at the next open once a candle closes beyond the highest high (lowest low) between the two swings, within 2 hours. Stop at the second swing. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/macd-moving-average-convergence-divergence-oscillator
- https://www.tradingview.com/support/solutions/43000502344-macd-moving-average-convergence-divergence/
- https://www.investopedia.com/terms/m/macd.asp

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `no-confirm`: Enter as soon as the divergence shows, no waiting for a close
- `histogram`: Use the MACD histogram instead of the MACD line
- `zero-zone`: Bullish only below the zero line, bearish only above
- `swing-5`: Swings need 5 candles on each side
- `longs-only`: Bullish divergence only (longs)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Marubozu continuation

Strategy id: `marubozu`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/marubozu/

On 5-minute candles, a marubozu has a body at least 90% of its high-to-low range (almost no wicks) and a range at least as big as the average of the 20 candles before it. Buy at the next open after a bullish one, sell short after a bearish one. Stop at the candle's far end. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://fxopen.com/blog/en/what-is-the-marubozu-candlestick-pattern-2/
- https://www.luxalgo.com/library/concept/marubozu/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `stop-mid`: Stop at the candle's midpoint
- `body-95`: Body at least 95% of the range
- `body-80`: Body at least 80% of the range
- `k-1.5`: Candle at least 1.5x the average range
- `k-0`: No size rule: shape alone
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Mitigation block (textbook)

Strategy id: `mitigation-block`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/mitigation-block/

On 5-minute candles (swings: 3 candles each side), price makes a swing high, a swing low, then a lower high that never takes out the first high: a failure swing. If a candle then closes below that swing low within 48 candles, the last up candle of the climb to the lower high is the mitigation block. Limit sell at the block's low on the climb back, valid 2 hours. Stop past the block's high, target 2x the risk. Closed after 4 hours if neither is hit. Longs are the mirror image.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/mitigation-block/
- https://tradingfinder.com/education/forex/ict-mitigation-block
- https://www.alphaexcapital.com/smart-money-concepts/mitigation-block-ict

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip blocks with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip blocks with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `entry-mid`: Enter at the block's middle (the 50% level)
- `entry-body`: Enter at the block candle's body (its open)
- `stop-swing`: Stop past the failed swing instead of the block
- `break-12`: The break must come within 12 candles
- `swing-5`: Swings need 5 candles each side
- `fill-4h`: Order live for 4 hours
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## Momentum candle breakout

Strategy id: `momentum-candle`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/momentum-candle/

On 5-minute candles, a momentum candle has a high-to-low range at least twice the average range of the 20 candles before it and a body at least 70% of its range. Buy at the next open after a bullish one, sell short after a bearish one. Stop at the candle's other end. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/wide-range-bar/
- https://in.tradingview.com/script/yV11ifDS-Elephant-Bar-by-Oliver-Velez
- https://blueberrymarkets.com/academy/what-are-wide-ranging-bars

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `k-1.5`: Candle at least 1.5x the average range
- `k-3`: Candle at least 3x the average range
- `avg-10`: Average range over 10 candles, not 20
- `body-any`: No body rule: size alone
- `entry-mid`: Limit order at the candle's midpoint, live 2 hours
- `stop-mid`: Stop at the candle's midpoint
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Morning star and evening star (textbook)

Strategy id: `morning-evening-star`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/morning-evening-star/

On 5-minute candles: buy at the next open after a morning star. A tall down candle (body bigger than the average of the last 10) that closed below its 20-period EMA, then a small-bodied star (at most a third of that body), then an up candle that closes at least halfway up the first candle's body. Sell short on the mirror evening star above the EMA. Stop beyond the lowest low (highest high for shorts) of the three candles, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://thepatternsite.com/MorningStar.html
- https://thepatternsite.com/EveningStar.html
- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/candlestick-charts/candlestick-bullish-reversal-patterns

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `no-prior-trend`: No prior trend needed (any three-candle star)
- `doji-star`: Star must be nearly a doji (body at most 10% of the first)
- `star-gap`: Star's body must sit beyond the first candle's close
- `close-full`: Third candle must close beyond the first candle's whole body
- `confirm-next`: Wait for the next candle to close beyond the third candle
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## New York opening range breakout

Strategy id: `new-york-opening-range-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/new-york-opening-range-breakout/

Mark the high and low of the first 15 minutes after New York opens (09:30 to 09:45 New York time, following US daylight saving). In the next 3 hours, the first 5-minute candle that closes above that range is a buy and the first that closes below it is a sell, entered at the next candle's open. One trade a day. Stop at the other side of the range. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://arongroups.co/forex-articles/opening-range-breakout/
- https://www.earnforex.com/forex-strategy/orb-strategy/
- https://in.tradingview.com/chart/XAUUSD/42Lg3Qn0-ORB-Opening-Range-Breakout

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `range-30m`: Opening range of the first 30 minutes (09:30 to 10:00 New York)
- `open-0800`: Opening range from 08:00 New York (the forex New York open)
- `stop-mid`: Stop at the middle of the opening range
- `window-1h`: Breakouts count only in the first hour after the range
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## NR7 breakout

Strategy id: `nr7-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/nr7-breakout/

On 5-minute candles, an NR7 candle is one whose high-to-low range is smaller than each of the 6 candles before it. Buy at the next open when a later candle closes above the NR7 candle's high, sell short when one closes below its low. Stop at the other side of the NR7 candle. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/trading-strategies-and-models/trading-strategies/narrow-range-day-nr7
- https://therighttrader.com/learn/trend-analysis/nr7
- https://tradingsetupsreview.com/nr7-trading-strategy

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `nr4`: NR4: narrowest of 4 candles instead of 7
- `nr7-inside`: NR7 that is also an inside bar (NR7 ID)
- `wait-7`: Setup expires if no breakout close within 7 candles
- `ema20-trend`: Only when the last 7 candles sit fully on one side of the 20 EMA
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `tf-4h`: 4-hour candles

## New York open sweep of the London high or low (textbook)

Strategy id: `ny-open-sweep`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ny-open-sweep/

Mark the high and low of the London session, 02:00 to 07:00 New York time. Between 07:00 and 10:00 New York, the first 5-minute candle that trades past either one is the sweep. The setup is the first candle after it that closes back inside the London range. Enter at the next open in the direction of the turn, stop beyond the sweep's extreme, target 2x the risk. One setup a day. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://fxnx.com/en/blog/ny-reset-sweep-strategy-unlocked
- https://arongroups.co/forex-articles/new-york-reversal/
- https://innercircletrader.net/tutorials/complete-ict-trading-strategy-2022/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `need-shift`: The close back inside must also break the last small swing
- `entry-mid`: Limit order halfway back along the turn, live 1 hour
- `range-overnight`: Use the whole night's range (from 20:00 New York), not only London
- `window-0700-0800`: Only the first New York hour, 07:00 to 08:00
- `window-0830-1100`: Window 08:30 to 11:00 New York (after the US data releases)

## 1-2-3 reversal

Strategy id: `one-two-three-reversal`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/one-two-three-reversal/

On 5-minute candles, point 1 is a swing low (3 candles each side) that is the lowest low of the previous 4 hours. Price bounces to point 2 (the highest high after it), then pulls back to point 3, a higher swing low that stays above point 1, all within 4 hours. When a candle closes above point 2 within 2 hours, buy at the next open, stop at point 3, target 2x the risk. Sell on the mirror 1-2-3 top. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/1-2-3-reversal/
- https://research.titanfx.com/column/123-pattern
- https://www.tradingview.com/chart/EURCAD/IQfaxnd1-1-2-3-REVERSAL-PATTERN-TREND-REVERSAL/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-measured`: Target point 2 plus the point 1 to point 2 distance (100% extension)
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `stop-point-1`: Stop at point 1 instead of point 3
- `entry-retest`: Limit order back at point 2 after the break, live 1 hour
- `fib-pullback`: Point 3 must pull back 38.2% to 61.8% of the point 1 to point 2 move
- `no-prior-fall`: Point 1 need not be a new 4-hour low
- `swing-5`: Swings need 5 candles each side
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## Order block (textbook)

Strategy id: `order-block`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/order-block/

A 5-minute candle closes beyond the latest swing high or low (3 candles each side). The last opposite candle in the 10 before it is the order block. Limit entry at the block's near edge, valid 2 hours. Stop past the block's far edge, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/order-block/
- https://www.cmcmarkets.com/en-gb/trading-strategies/order-block-trading-explained
- https://crosstrade.io/learn/price-action/order-blocks

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip blocks with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip blocks with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `entry-mid`: Enter at the block's middle (the 50% level)
- `entry-body`: Enter at the block's body edge (its open)
- `with-fvg`: The move must leave a fair value gap
- `swing-5`: Swings need 5 candles each side
- `fill-4h`: Order live for 4 hours
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Outside bar reversal

Strategy id: `outside-bar`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/outside-bar/

On 5-minute candles, an outside bar is a candle whose high is higher and whose low is lower than the candle before it (full ranges, bodies ignored). Buy at the next open when an outside bar closes above its open and the candle before it closed below its 20-period EMA, so there was a decline to reverse. Sell short on the mirror image above the EMA. Stop at the other end of the outside bar, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/outside-bar/
- https://trendspider.com/learning-center/the-inside-and-outside-bars-a-traders-guide/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `no-prior-trend`: No decline or rise needed first (any outside bar)
- `close-outer-third`: Outside bar must close in the outer third of its range
- `close-beyond-prior`: Outside bar must close beyond the previous candle's high or low
- `confirm-next`: Wait for the next candle to close beyond the outside bar
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `tf-4h`: 4-hour candles

## Parabolic SAR flip (textbook)

Strategy id: `parabolic-sar`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/parabolic-sar/

On 5-minute candles with the default Parabolic SAR (acceleration 0.02, step 0.02, maximum 0.20), price breaks through the dots and they flip from above price to below it: buy at the next open. Stop at the new SAR dot (the old trend's extreme), target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/parabolic-sar
- https://www.tradingview.com/support/solutions/43000502597-parabolic-sar-sar/
- https://en.wikipedia.org/wiki/Parabolic_SAR

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip flips with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip flips with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `af-0.01`: Acceleration 0.01 instead of 0.02 (slower dots, fewer flips)
- `af-max-0.1`: Maximum acceleration 0.10 instead of 0.20
- `close-confirm`: Flip only counts if the candle closes beyond the dot

## Pin bar reversal

Strategy id: `pin-bar-reversal`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/pin-bar-reversal/

On 5-minute candles, a bullish pin bar has a lower tail at least two thirds of the candle's range, with the small body in the top third, and its low sticks out below the lows of the previous 10 candles. Buy at the next open, stop at the end of the tail, target 2x the risk. Sell short on the mirror pattern. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/pin-bar/
- https://www.dailyforex.com/forex-articles/2012/09/getting-the-right-turn-with-a-pin-bar/14639

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `entry-break`: Enter on a break of the pin's other end (stop order, live 3 candles)
- `tail-75`: Stricter shape: tail at least three quarters of the range
- `wick-3x-body`: Tail also at least 3x the body
- `stick-out-1`: Tail only needs to stick out past the previous candle
- `no-stick-out`: No stick-out rule (any pin bar shape)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Daily pivot point bounce (textbook)

Strategy id: `pivot-point-bounce`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/pivot-point-bounce/

Classic daily pivot points from the previous day's high, low and close. A 5-minute candle dips to the first support level (S1) and closes back above it: buy at the next open. Stop at that candle's low, target 2x the risk, closed after 4 hours if neither is hit. Shorts are the mirror image at the first resistance level (R1).

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/pivot-points
- https://www.babypips.com/learn/forex/range-trading-with-pivot-points
- https://capital.com/en-au/learn/trading-strategies/pivot-point-trading

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-pivot`: Target the central pivot instead of 2x risk
- `min-stop-5atr`: Skip bounces with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip bounces with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `levels-s2r2`: Trade the outer levels (S2 and R2) instead of S1 and R1
- `levels-pivot`: Trade bounces off the central pivot itself
- `first-touch`: Only the first touch of each level each day
- `stop-next-level`: Stop beyond the next level (S2 or R2) instead of the candle
- `london-ny`: Only London and New York hours (07:00 to 21:00 UTC)

## Daily pivot point breakout (textbook)

Strategy id: `pivot-point-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/pivot-point-breakout/

Classic daily pivot points from the previous day's high, low and close. The first 5-minute candle of the day to close above the first resistance level (R1) is a buy at the next open; the first to close below the first support level (S1) is a sell. Stop at the far end of the breakout candle, target 2x the risk, closed after 4 hours if neither is hit. At most one buy and one sell a day.

Public sources for the rules:

- https://www.babypips.com/learn/forex/playing-the-breaks-with-pivot-points
- https://capital.com/en-eu/learn/trading-strategies/pivot-point-trading
- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/pivot-points

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-next-level`: Target the next pivot level (R2 or S2) instead of 2x risk
- `min-stop-5atr`: Skip breakouts with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip breakouts with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `levels-r2s2`: Trade breaks of the outer levels (R2 and S2) instead of R1 and S1
- `levels-pivot`: Trade closes through the central pivot itself
- `stop-pivot`: Stop at the central pivot instead of the breakout candle
- `every-break`: Trade every fresh close through the level, not only the day's first
- `london-ny`: Only London and New York hours (07:00 to 21:00 UTC)

## Previous day high/low breakout

Strategy id: `previous-day-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/previous-day-breakout/

Mark the previous day's high and low (a day runs 22:00 to 22:00 UTC). The first 5-minute candle of the day to close above the high is a buy at the next open; the first to close below the low is a sell. Stop at the far end of the breakout candle. Target 2x the risk. Closed after 4 hours if neither is hit. At most one buy and one sell a day.

Public sources for the rules:

- https://in.tradingview.com/script/G3WTAmKj-US-30-Daily-Breakout-Strategy
- https://forex.in.rs/one-rule-tradingview-strategy
- https://in.tradingview.com/chart/TATASTEEL/ACZlgLHE-A-simple-trading-strategy-with-ways-to-improve-the-winning-edge
- https://in.tradingview.com/chart/GOLD/AOpnhGdY-Gold-Trading-Strategy-for-18th-August-2025

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip breakouts with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip breakouts with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `stop-day-mid`: Stop at the middle of the previous day's range
- `stop-day-far`: Stop at the other side of the previous day's range
- `every-break`: Trade every fresh close beyond the level, not only the day's first
- `london-ny`: Only London and New York hours (07:00 to 21:00 UTC)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## QQE MOD cross (textbook)

Strategy id: `qqe-mod`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/qqe-mod/

On 5-minute candles with the QQE MOD defaults (RSI 6 smoothed by a 5-period EMA, QQE factor 3): buy at the next open when the smoothed RSI line crosses above its trailing line, sell short when it crosses below. Stop at the lowest low (highest high for shorts) of the signal candle and the 9 before it. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tradingview.com/script/TpUW4muw-QQE-MOD/
- https://indie-script.github.io/indicators/QQE%20MOD%20Indicator%20(Mihkel00%20Concept,%20Port)/
- https://www.luxalgo.com/library/indicator/0vn4HZ7O-quantitative-qualitative-estimation-qqe
- https://help.tradestation.com/10_00/eng/tradestationhelp/elanalysis/indicator/qqe_indicator_.htm

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `blue-red-bar`: Only when the QQE MOD bar is blue (buys) or red (sells)
- `side-of-50`: Only buys above 50 and sells below 50
- `factor-4.236`: Original QQE factor 4.236 (wider trailing line)
- `rsi-14`: Original QQE RSI length 14
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Quasimodo pattern (QML)

Strategy id: `quasimodo-pattern`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/quasimodo-pattern/

On 5-minute candles, a swing high (the left shoulder), a dip, then a higher swing high (the head) within 6 hours. When a candle closes below the dip's low within 2 hours of the head, place a sell limit back at the left shoulder's high (the QM line), live 2 hours. Stop at the head, target 2x the risk. Buy on the mirror pattern. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.mql5.com/en/articles/23141
- https://www.tradingview.com/script/7WpyJVvp/
- https://www.tradingview.com/chart/XAUUSD/9V3K7jLA-QML-Pattern/
- https://fxopen.com/blog/en/quasimodo-trading-pattern/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-ll`: Target the lower low that broke the pattern
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `break-wick`: A wick through the dip counts as the break (no close needed)
- `entry-market`: Enter at the next open after the break, no wait for the QM line
- `fill-1h`: Limit order live for 1 hour
- `fill-4h`: Limit order live for 4 hours
- `swing-5`: Peaks need 5 candles each side
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Range filter flip (textbook)

Strategy id: `range-filter`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/range-filter/

On 5-minute candles with the Range Filter Buy and Sell defaults (sampling period 100, multiplier 3), the range is 3x a smoothed average of the absolute change from one close to the next, and the filter line only steps when the close gets more than one range away from it. When the line steps up with the close above it, after a sell, buy at the next open. Stop at the low band (one range under the line), target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://www.tradingview.com/script/lut7sBgG-Range-Filter-DW/
- https://www.tradingview.com/script/J8GzFGfD-Range-Filter-Buy-and-Sell-5min/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `exit-flip`: No target: hold until the opposite signal (stop stays at the entry band)
- `min-stop-5atr`: Skip signals with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip signals with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `period-14`: Sampling period 14 instead of 100 (the original Range Filter's setting)
- `mult-2618`: Multiplier 2.618 instead of 3 (the original Range Filter's setting)
- `stop-filter`: Stop at the filter line instead of the band (one range closer)

## Rectangle (horizontal range) breakout

Strategy id: `rectangle-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/rectangle-breakout/

On 5-minute candles, a rectangle is a flat range with at least 2 swing highs at about the same top and 2 swing lows at about the same bottom (within 15% of the range's height), spanning at most 48 candles, no taller than 3 times the average candle range (14 candles), with every close inside it. Within 24 candles, the first close above the top buys at the next open and the first close below the bottom sells. Stop at the range's middle. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns/rectangle
- https://capital.com/en-gb/learn/technical-analysis/rectangle-chart-pattern

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `stop-far`: Stop beyond the opposite side of the range
- `touches-3`: 3 touches of each side
- `height-2atr`: Tighter range: at most 2x the average candle range
- `height-5atr`: Looser range: at most 5x the average candle range
- `retest`: Wait for a retest of the broken edge (limit order, 1 hour)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## ICT rejection block (textbook)

Strategy id: `rejection-block`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/rejection-block/

A 5-minute swing high or low (3 candles each side) whose wick on the swing side is at least 2x the candle's body. Limit entry where the body meets the wick, against the wick (sell at a swing high, buy at a swing low), placed when the swing is confirmed and valid 2 hours, cancelled if a candle closes past the wick tip first. Stop at the wick tip, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/rejection-block/
- https://www.equiti.com/uae-en/news/trading-ideas/ict-rejection-block-how-to-identify-and-trade/
- https://innercircletrader.net/tutorials/ict-rejection-block/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip blocks with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip blocks with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `entry-mid`: Enter at the wick's middle (the 50% level)
- `sweep`: The wick must take out the previous swing and close back inside
- `wick-1x`: Wick at least 1x the body
- `wick-3x`: Wick at least 3x the body
- `fill-4h`: Order live for 4 hours
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Renko brick reversal (textbook)

Strategy id: `renko-reversal`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/renko-reversal/

Renko bricks are built from 1-minute closes, each brick one 14-candle average true range of 5-minute candles, a size known before the brick forms. After 2 or more red bricks, the first green brick is a buy at the next minute's open (a sell after 2 or more green bricks). Stop at the bottom of the last red brick, two bricks back. Target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-types/renko-charts
- https://en.wikipedia.org/wiki/Renko_chart

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip reversals with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip reversals with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: Brick size from 1-minute candles
- `tf-15m`: Brick size from 15-minute candles
- `tf-1h`: Brick size from 1-hour candles
- `brick-half`: Bricks half the ATR (smaller)
- `brick-double`: Bricks twice the ATR (bigger)
- `run-3`: Only after at least 3 bricks of the old colour
- `run-1`: After a single brick of the old colour
- `confirm-brick`: Wait for a second brick of the new colour before entering
- `stop-brick`: Stop one brick back, at the new brick's own edge (tighter)

## Rate of change (momentum) zero cross (textbook)

Strategy id: `roc-momentum`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/roc-momentum/

On 5-minute candles with the 12-period rate of change (this close against the close 12 candles earlier, in percent): buy at the next open when it closes above zero after being at or below it, sell short when it closes below zero after being at or above it. The textbook signal has no stop, so the stop is the lowest low (highest high for shorts) of the last 10 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/rate-of-change-roc-and-momentum
- https://www.tradingview.com/support/solutions/43000502343-rate-of-change-roc/
- https://www.investopedia.com/terms/p/pricerateofchange.asp

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `roc-9`: Rate of change over 9 candles (TradingView default)
- `roc-25`: Slower rate of change over 25 candles
- `confirm-2`: Wait for a second close on the new side of zero
- `stop-last20`: Stop at the low (high) of the last 20 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Ross hook

Strategy id: `ross-hook`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ross-hook/

On 5-minute candles, a 1-2-3 bottom breaks out when a candle closes above point 2. The first later candle that fails to make a new high (an equal high counts) forms the hook at the highest high so far, within 2 hours of the breakout. When a candle closes above the hook within 2 hours, buy at the next open, stop at the lowest low of the dip since the hook, target 2x the risk. Trading below point 3 cancels. Sell on the mirror setup after a 1-2-3 top. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://therighttrader.com/learn/trading-strategies/ross-hook
- https://www.luxalgo.com/library/concept/1-2-3-reversal/
- https://www.tradingview.com/script/4zfdkTUK-Ross-Hook-Pattern-Expo/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `stop-point-3`: Stop at point 3 of the 1-2-3 instead of under the dip
- `hook-strict`: A double high does not count: the hook needs a lower high
- `entry-wait-4h`: Wait up to 4 hours for the close above the hook
- `no-prior-fall`: Point 1 need not be a new 4-hour low
- `swing-5`: Swings need 5 candles each side
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## Round number bounce (textbook)

Strategy id: `round-number-bounce`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/round-number-bounce/

On 5-minute candles, round numbers are every $10 of the gold price. The last 6 candles stayed above a round number; a candle then dips to it or through it and closes back above it: buy at the next open. Stop at that candle's low, target 2x the risk, closed after 4 hours if neither is hit. Shorts are the mirror image under a round number.

Public sources for the rules:

- https://fxnx.com/en/blog/xauusd-strategy-why-gold-respects-psychological-levels
- https://www.mql5.com/en/blogs/post/775454
- https://www.tradingview.com/script/5zL50iGH-TZ-Gold-Round-Levels-Strategy/
- https://atas.net/exchange-trading/the-magic-of-round-numbers

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip bounces with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip bounces with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `level-50`: Only $50 levels, not every $10
- `level-100`: Only $100 levels, not every $10
- `confirm-candle`: Touch candle must close in the trade's direction
- `stop-buffer-10atr`: Stop 10% of the typical daily move beyond the touch candle
- `clear-12`: 12 candles clear of the level before the touch, not 6

## Connors RSI-2 pullback (textbook)

Strategy id: `rsi-2-connors`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/rsi-2-connors/

On 5-minute candles: when the close is above its 200-candle simple average and the 2-period RSI drops under 10, buy at the next open; when the close is below the average and RSI(2) rises over 90, sell short. Connors uses no stop and exits on a close back past the 5-candle average; here the stop is 2x the 14-candle average true range and the target 2x the risk, like every other strategy tested. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/trading-strategies-and-models/trading-strategies/rsi-2
- https://www.mql5.com/en/articles/17636

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `zone-5`: Deeper dip: RSI(2) under 5 (over 95)
- `no-200-average`: No 200-candle average filter
- `average-50`: 50-candle average instead of 200
- `stop-1atr`: Tighter stop: 1x ATR
- `stop-3atr`: Wider stop: 3x ATR
- `longs-only`: Dip buys only (longs)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## RSI 50-line cross (textbook)

Strategy id: `rsi-50-cross`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/rsi-50-cross/

On 5-minute candles with the 14-period RSI: buy at the next open when RSI closes above 50 after being at or below it, sell short when it closes below 50 after being at or above it. Stop at the lowest low (highest high for shorts) of the signal candle and the 10 before it. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://therighttrader.com/learn/indicator-strategies/rsi-50-crossover
- https://wundertrading.com/journal/en/rsi-crossover
- https://www.luxalgo.com/library/concept/centerline-regime/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `confirm-2`: Wait for a second close on the new side of 50
- `buffer-45-55`: 45 to 55 buffer zone instead of the bare 50 line
- `rsi-7`: Faster RSI (7 candles)
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `longs-only`: Buys only (longs)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## RSI divergence (textbook)

Strategy id: `rsi-divergence`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/rsi-divergence/

On 5-minute candles, price makes a lower swing low while the 14-period RSI makes a higher low (bullish), or a higher swing high while RSI makes a lower high (bearish), with the two swings 5 to 60 candles apart. A swing needs 3 candles on each side. Enter at the next open once a candle closes beyond the highest high (lowest low) between the two swings, within 2 hours. Stop at the second swing. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tradingview.com/support/solutions/43000502338-relative-strength-index-rsi/
- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/relative-strength-index-rsi
- https://www.luxalgo.com/library/indicator/5fFcLNgg-divergence-rsi/
- https://thepatternsite.com/DivergenceTest.html

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `no-confirm`: Enter as soon as the divergence shows, no waiting for a close
- `rsi-zone`: First swing's RSI under 30 (over 70 for bearish)
- `min-rsi-diff-3`: RSI must differ by at least 3 points
- `swing-5`: Swings need 5 candles on each side
- `longs-only`: Bullish divergence only (longs)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## RSI + MACD combined (textbook)

Strategy id: `rsi-macd`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/rsi-macd/

On 5-minute candles with MACD 12, 26, 9 and the 14-period RSI: buy at the next open when the MACD line closes above its signal line and RSI was under 30 at some point in the last 10 candles; sell short on the mirror (MACD crosses below, RSI over 70 in the last 10 candles). Stop at the lowest low (highest high for shorts) of the last 10 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://wundertrading.com/journal/en/learn/article/combine-macd-and-rsi
- https://www.stockgro.club/blogs/trading/macd-rsi-strategy-explained/
- https://www.investing.com/academy/analysis/how-to-use-rsi-and-macd-together/
- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/macd-moving-average-convergence-divergence-oscillator
- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/relative-strength-index-rsi

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `rsi-mid50`: RSI on the trade's side of 50 at the cross instead of a recent 30/70
- `zone-35`: Looser RSI lines: 35 and 65
- `window-5`: RSI extreme within the last 5 candles
- `window-20`: RSI extreme within the last 20 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## RSI 30/70 reversal (textbook)

Strategy id: `rsi-overbought-oversold`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/rsi-overbought-oversold/

On 5-minute candles with the 14-period RSI: buy at the next open when RSI climbs back above 30 after being under it (oversold), sell short when it drops back below 70 after being over it (overbought). The textbook signal has no stop, so the stop is the most common public one: the lowest low (highest high for shorts) of the last 14 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tradingview.com/support/solutions/43000502338-relative-strength-index-rsi/
- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/relative-strength-index-rsi

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `enter-zone`: Enter as RSI goes under 30 (over 70), no waiting for the turn
- `zone-20`: Stricter lines: 20 and 80
- `rsi-7`: Faster RSI (7 candles)
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `longs-only`: Oversold buys only (longs)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Schaff trend cycle 25/75 (textbook)

Strategy id: `schaff-trend-cycle`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/schaff-trend-cycle/

On 5-minute candles with the Schaff trend cycle 23, 50, 10: buy at the next open when the line closes above 25 after being at or below it, sell short when it closes below 75 after being at or above it. The textbook signal has no stop, so the stop is the most common public one: the lowest low (highest high for shorts) of the last 10 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.earnforex.com/indicators/Schaff-Trend-Cycle/
- https://www.luxalgo.com/library/indicator/schaff-trend-cycle/
- https://www.oanda.com/us-en/skills-and-insights/education/technical-analysis/indicators-and-oscillators/advanced-cycle-trading-dpo-stc-indicators/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `confirm`: Schaff's filter: next candle must close beyond the trigger candle
- `levels-10-90`: Stricter levels: 10 and 90
- `settings-12-26-10`: Classic MACD lengths 12, 26 with a 10-candle cycle
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## SSL channel cross (textbook)

Strategy id: `ssl-channel`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ssl-channel/

On 5-minute candles, draw a 10-candle average of the highs and a 10-candle average of the lows. When a candle closes above the high average after the channel pointed down, the lines cross: buy at the next open. Stop at the low average, target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://www.tradingview.com/script/xzIoaIJC-SSL-channel/
- https://www.tradingview.com/script/6y9SkpnV-SSL-Channel/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `exit-flip`: No target: hold until the channel flips back (stop stays at the entry line)
- `min-stop-5atr`: Skip flips with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip flips with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `length-5`: 5-candle averages instead of 10 (more flips)
- `length-20`: 20-candle averages instead of 10 (fewer flips)
- `average-ema`: Exponential averages instead of plain ones
- `confirm-candle`: Wait one candle after the flip and enter only if it holds

## Stochastic crossover (textbook)

Strategy id: `stochastic-crossover`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/stochastic-crossover/

On 5-minute candles with the slow stochastic 14, 3, 3: buy at the next open when %K closes above %D after both lines were under 20 (oversold), sell short on the mirror cross after both were over 80 (overbought). The textbook signal has no stop, so the stop is the most common public one: the lowest low (highest high for shorts) of the last 14 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/stochastic-oscillator-fast-slow-and-full
- https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/slow-stochastic
- https://www.tradingview.com/support/solutions/43000502332-stochastic-stoch/
- https://www.oanda.com/us-en/skills-and-insights/education/trading-strategies/building-strategies/mastering-stochastic-oscillator-trading-strategies/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `zone-30`: Wider zones: under 30 and over 70
- `no-zone`: Take every cross, oversold or not
- `level-exit`: Enter when %K leaves the zone (back above 20 or below 80)
- `fast-stoch`: Fast stochastic (14, 1, 3)
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Stochastic momentum index cross (textbook)

Strategy id: `stochastic-momentum-index`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/stochastic-momentum-index/

On 5-minute candles with the stochastic momentum index (SMI) 10, 3, 3: buy at the next open when the SMI closes above its 3-candle signal line after being under -40, sell short on the mirror cross after being over +40. The textbook signal has no stop, so the stop is the recent swing: the lowest low (highest high for shorts) of the last 10 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tradingview.com/support/solutions/43000707882-stochastic-momentum-index-smi/
- https://www.luxalgo.com/library/concept/stochastic-momentum-index/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `zone-50`: Stricter zones: under -50 and over +50
- `no-zone`: Take every cross, wherever the SMI is
- `level-exit`: Enter when the SMI leaves the zone (back above -40 or below +40)
- `signal-9`: Slower signal line (9-candle average)
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `stop-last20`: Stop at the low (high) of the last 20 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Stochastic RSI cross (textbook)

Strategy id: `stochastic-rsi`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/stochastic-rsi/

On 5-minute candles with the Stochastic RSI 14, 14, 3, 3 (the stochastic formula run on the 14-period RSI instead of price): buy at the next open when %K closes above %D after both lines were under 20 (oversold), sell short on the mirror cross after both were over 80 (overbought). The textbook signal has no stop, so the stop is the most common public one: the lowest low (highest high for shorts) of the last 14 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/stochrsi
- https://www.tradingview.com/support/solutions/43000502333-stochastic-rsi-stoch-rsi/
- https://www.luxalgo.com/library/indicator/pHXGS6bW-stochastic-rsi-with-crossover-arrows/
- https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/stochrsi

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `zone-10`: Stricter zones: under 10 and over 90
- `no-zone`: Take every cross, oversold or not
- `level-exit`: Enter when %K leaves the zone (back above 20 or below 80)
- `raw-k`: Unsmoothed %K (14, 14, 1, 3)
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Supertrend flip (textbook)

Strategy id: `supertrend`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/supertrend/

On 5-minute candles with the default Supertrend (ATR 10, multiplier 3), the line flips from above price to below it: buy at the next open. Stop at the Supertrend line, target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/supertrend/
- https://therighttrader.com/learn/indicators/supertrend

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `exit-flip`: No target: hold until the line flips back (stop stays at the entry line)
- `min-stop-5atr`: Skip flips with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip flips with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `mult-2`: Multiplier 2 instead of 3 (tighter line, more flips)
- `mult-4`: Multiplier 4 instead of 3 (wider line, fewer flips)
- `atr-7`: ATR length 7 instead of 10
- `confirm-candle`: Wait one candle after the flip and enter only if it holds

## Three-bar reversal (textbook)

Strategy id: `three-bar-reversal`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/three-bar-reversal/

On 5-minute candles: buy at the next open after a bullish three-bar reversal. A down candle, then a candle with the lowest low of the three (no ties), then a candle that closes above that middle candle's high. Sell short on the mirror image: an up candle, a candle with the highest high, then a close below the middle candle's low. Stop just beyond the middle candle's low (high for shorts), target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tradingview.com/scripts/3-bar-reversal-pattern/
- https://www.luxalgo.com/library/concept/three-bar-reversal/
- https://www.tradingview.com/script/ct5E4FSn/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `any-first-bar`: First candle can be any colour
- `close-both`: Third candle must close beyond both earlier candles
- `prior-decline`: First candle must close below its 20 EMA (above for shorts)
- `confirm-next`: Wait for the next candle to close beyond the third candle's high or low
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Three line strike (textbook)

Strategy id: `three-line-strike`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/three-line-strike/

On 5-minute candles: three down candles in a row, each closing lower, then an up candle that opens at or below the third close and closes above the first candle's open. Buy at the next open (the reversal reading); sell short on the mirror pattern. Stop beyond the lowest low (highest high for shorts) of the four candles, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://fxopen.com/blog/en/spotting-and-trading-the-three-line-strike-candlestick-pattern/
- https://www.litefinance.org/blog/for-beginners/how-to-read-candlestick-chart/three-line-strike-pattern/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `continuation`: Continuation reading: trade with the three candles, against the strike
- `confirm-next`: Wait for the next candle to close beyond the strike's close
- `stop-strike`: Stop beyond the strike candle only
- `any-open`: Strike candle can open anywhere
- `strict-opens`: Each of the three candles must also open beyond the one before
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Three white soldiers and three black crows (textbook)

Strategy id: `three-soldiers-crows`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/three-soldiers-crows/

On 5-minute candles: buy at the next open after three white soldiers. Three up candles in a row, each closing higher than the last, each with a body bigger than the average of the 10 candles before the pattern and a close in the top quarter of its range, starting after a candle that closed below its 20-period EMA. Sell short on the mirror three black crows above the EMA. Stop beyond the lowest low (highest high for shorts) of the three candles, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://thepatternsite.com/ThreeWhiteSoldiers.html
- https://thepatternsite.com/ThreeBlackCrows.html
- https://www.investopedia.com/terms/t/three_white_soldiers.asp
- https://www.investopedia.com/terms/t/three_black_crows.asp

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `no-prior-trend`: No earlier move needed (any three soldiers or crows)
- `any-size`: Candles of any size (no tall-body rule)
- `any-close`: Candles can close anywhere in their range
- `open-inside`: Each candle must open inside the previous candle's body
- `stop-third`: Stop beyond the third candle only
- `entry-pullback`: Limit order at the middle of the third candle, live 12 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Trend Magic flip (textbook)

Strategy id: `trend-magic`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/trend-magic/

On 5-minute candles with the default Trend Magic (CCI 20, ATR 5, multiplier 1), the line turns from red to blue when the CCI moves from below zero to zero or above: buy at the next open. Stop at the line (the candle's low minus 1 ATR), target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://www.tradingview.com/script/kRIjThLZ-Trend-Magic/
- https://www.tradingview.com/script/64xgEdlW-Trend-Magic-Enhanced-AlgoAlpha/
- https://www.luxalgo.com/library/indicator/trend-magic/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `exit-flip`: No target: hold until the colour flips back (stop stays at the entry line)
- `min-stop-5atr`: Skip flips with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip flips with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `cci-50`: CCI length 50 instead of 20 (fewer, later flips)
- `cci-10`: CCI length 10 instead of 20 (more, earlier flips)
- `mult-2`: ATR multiplier 2 instead of 1 (line and stop twice as far)
- `atr-14`: ATR length 14 instead of 5

## Trendline breakout

Strategy id: `trendline-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/trendline-breakout/

On 5-minute candles, a downtrend line runs through the last two swing highs when the second is lower, and an uptrend line through the last two swing lows when the second is higher, the two points at most 4 hours apart. A candle that closes above a downtrend line within 2 hours is bought; a close below an uptrend line is sold. The trade opens at the next candle's open, stop at the last swing on the other side, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/trend-lines
- https://capital.com/en-int/learn/trading-strategies/trendline-trading

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `third-touch`: Wait for a third swing to touch the line before trading its break
- `break-half-candle`: The close must clear the line by half an average candle
- `swing-5`: Bigger swings: 5 candles each side instead of 3
- `only-long`: Only buy breaks of downtrend lines
- `only-short`: Only sell breaks of uptrend lines
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Triangle breakout (ascending, descending, symmetrical)

Strategy id: `triangle-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/triangle-breakout/

On 5-minute candles, the last two swing highs and last two swing lows form a triangle at most 4 hours wide: flat top and rising lows (ascending), flat bottom and falling highs (descending), or falling highs and rising lows (symmetrical). Flat means within 15% of the pattern's height. When a candle closes outside a line within 2 hours, trade that way at the next open, stop at the last swing on the other side, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns/ascending-triangle
- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns/descending-triangle
- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns/symmetrical-triangle
- https://en.wikipedia.org/wiki/Triangle_(chart_pattern)

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-measured`: Target the triangle's height from the broken line (measured move)
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `bias-textbook`: Ascending only long, descending only short
- `only-ascending`: Ascending triangles only
- `only-descending`: Descending triangles only
- `only-symmetrical`: Symmetrical triangles only
- `stop-middle`: Stop halfway between the broken line and the last swing
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## TRIX signal-line cross (textbook)

Strategy id: `trix`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/trix/

On 5-minute candles with TRIX 15 and a 9-period signal line: buy at the next open when TRIX (the 1-candle percent change of a triple-smoothed 15-period average of closes) closes above its signal line after being at or below it, sell short on the mirror cross. The textbook signal has no stop, so the stop is the lowest low (highest high for shorts) of the leg since the previous opposite cross. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/trix
- https://www.tradingview.com/support/solutions/43000502331-trix/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `zero-trend`: Longs only above the zero line, shorts only below
- `zero-reversal`: Longs only below the zero line, shorts only above
- `stop-last10`: Stop at the low (high) of the last 10 candles
- `settings-18-9`: Slower TRIX length 18 (TradingView default)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Turtle soup (false breakout)

Strategy id: `turtle-soup`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/turtle-soup/

On 5-minute candles, the old low is the lowest low of the previous 20 candles and it must be at least 4 candles old. Buy when a candle trades below the old low and closes back above it; sell short on the mirror image at the old 20-candle high. Enter at the next open, stop at the false breakout's extreme, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.luxalgo.com/library/concept/turtle-soup/
- https://www.quantvps.com/blog/turtle-soup-trading-strategy
- https://technical.traders.com/tradersonline/display.asp?art=2414

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `lookback-10`: 10-candle high or low
- `lookback-55`: 55-candle high or low
- `any-age`: No 4-candle rule: the old high or low can be any age
- `plus-one`: Turtle soup plus one: the reclaim comes on the next candle
- `london-ny`: Only setups during London and New York hours
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Tweezer top and bottom

Strategy id: `tweezer-candle`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/tweezer-candle/

On 5-minute candles: buy at the next open when a down candle that closed below its 20-period EMA is followed by an up candle with the same or nearly the same low (no further apart than 5% of the two candles' average range), a sign the same low held twice. Sell short on the mirror pattern after a rise: an up candle then a down candle with matching highs. Stop at the lower low of the two candles (higher high for shorts), target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://thepatternsite.com/TweezersBottom.html
- https://thepatternsite.com/TweezersTop.html
- https://alchemymarkets.com/education/candlesticks/tweezer-top/
- https://www.strike.money/technical-analysis/tweezer-top

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `exact-match`: The two lows (or highs) must be exactly equal
- `loose-match`: Looser match: lows (or highs) within 15% of the average range
- `any-colour`: The two candles can be any colour
- `no-prior-trend`: No prior fall or rise needed
- `tall-first`: First candle must be larger than recent candles
- `confirm-break`: Wait for the next candle to close beyond the pair
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Ultimate oscillator (Larry Williams)

Strategy id: `ultimate-oscillator`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ultimate-oscillator/

On 5-minute candles, the ultimate oscillator (7, 14, 28) blends buying pressure over three lengths into one 0 to 100 line. Buy when price makes a lower swing low while the oscillator makes a higher low, the oscillator was under 30 during that divergence, and it then closes above its highest value between the two lows, within 2 hours. Sells are the mirror image over 70. A swing needs 3 candles on each side and the two swings are 5 to 60 candles apart. Enter at the next open. Stop at the second swing. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/ultimate-oscillator
- https://en.wikipedia.org/wiki/Ultimate_oscillator

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `no-zone`: Any divergence, no under-30 / over-70 rule
- `zone-40`: Looser zone: under 40 / over 60
- `price-trigger`: Trigger on a price close past the high between the lows
- `no-confirm`: Enter as soon as the divergence shows, no trigger
- `swing-5`: Swings need 5 candles on each side
- `longs-only`: Bullish divergence only (longs)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## UT Bot alerts (textbook)

Strategy id: `ut-bot`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/ut-bot/

On 5-minute candles with the default UT Bot (key value 1, ATR 10), a trailing line sits 1 ATR from the close and only moves toward price. When a candle closes up through the line (a buy label), buy at the next open. Stop at the line, target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://www.tradingview.com/script/n8ss8BID-UT-Bot-Alerts/
- https://www.luxalgo.com/library/concept/atr-trailing-regime/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `exit-flip`: No target: hold until the opposite label (stop stays at the entry line)
- `min-stop-5atr`: Skip labels with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip labels with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `key-2`: Key value 2 instead of 1 (line 2 ATR away, fewer labels)
- `key-3`: Key value 3 instead of 1 (line 3 ATR away)
- `atr-14`: ATR length 14 instead of 10
- `heikin-ashi`: Labels from Heikin Ashi candles (the script's own switch)

## Larry Williams volatility breakout

Strategy id: `volatility-breakout`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/volatility-breakout/

Each day (22:00 to 22:00 UTC) take yesterday's range, high minus low. The buy line is today's open plus half that range; the sell line is the open minus half. The first 5-minute candle of the day to close above the buy line is a buy at the next open; the first to close below the sell line is a sell. Stop at the day's open. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://in.tradingview.com/script/ZHInQrDP-Larry-Williams-Volatility-Breakout-Jayadev-Rana/
- https://www.luxalgo.com/library/concept/volatility-breakout/
- https://www.tradingview.com/chart/TSLA/vlvAMwqN-Volatility-Breakout-Trading-Explained/
- https://www.mql5.com/en/articles/20862

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip breakouts with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip breakouts with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `k-0.3`: Lines at 0.3x yesterday's range from the open
- `k-0.7`: Lines at 0.7x yesterday's range from the open
- `stop-candle`: Stop at the far end of the breakout candle
- `every-break`: Trade every fresh close beyond a line, not only the day's first
- `long-only`: Buys only
- `hold-12h`: Time limit 144 candles (12 hours)
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles

## Vortex indicator cross (textbook)

Strategy id: `vortex-indicator`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/vortex-indicator/

On 5-minute candles with the 14-period Vortex indicator: when the +VI line crosses above the -VI line, buy at the next open. Stop at the low of the candle where the lines crossed, target 2x the risk, closed after 4 hours if neither is hit. Sells are the mirror image.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/vortex-indicator
- https://en.wikipedia.org/wiki/Vortex_indicator
- https://www.traders.com/Documentation/FEEDbk_docs/2010/01/TradersTips.html

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip signals with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip signals with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `confirm-break`: Wait for a close beyond the cross candle's high (low), within 3 candles
- `threshold`: Threshold method: +VI climbs through 1.10 with -VI under 0.90
- `vi-above-1`: The crossing line must also be above 1
- `length-21`: Slower Vortex: length 21 instead of 14
- `stop-since-cross`: Stop at the low (high) since the previous opposite cross

## WaveTrend oscillator cross (textbook)

Strategy id: `wavetrend`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/wavetrend/

On 5-minute candles with LazyBear's WaveTrend 10, 21: buy at the next open when WT1 closes above WT2 after WT1 was under -53 (oversold), sell short on the mirror cross after WT1 was over +53 (overbought). The textbook signal has no stop, so the stop is the most common public one: the lowest low (highest high for shorts) of the last 10 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.tradingview.com/script/2KE8wTuF-Indicator-WaveTrend-Oscillator-WT/
- https://indie-script.github.io/indicators/WaveTrend%20with%20Crosses/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `zone-60`: Outer band: only crosses beyond -60 or +60
- `no-zone`: Take every cross, in the zone or not
- `settings-9-12`: Faster settings: channel 9, average 12
- `stop-leg`: Stop at the low (high) since the previous opposite cross
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Rising and falling wedge

Strategy id: `wedge-pattern`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/wedge-pattern/

On 5-minute candles, the last two swing highs and last two swing lows form a wedge at most 4 hours wide: both lines slope the same way and close in. A rising wedge (higher highs, higher lows, bottom line steeper) is sold when a candle closes below its bottom line; a falling wedge (lower highs, lower lows, top line steeper) is bought when a candle closes above its top line. The break must come within 2 hours; the trade opens at the next candle's open, stop at the last swing on the other side, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns/rising-wedge
- https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns/falling-wedge
- https://en.wikipedia.org/wiki/Wedge_pattern

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `target-measured`: Target the wedge's height from the broken line (measured move)
- `min-stop-5atr`: Skip stops under 5% of the typical daily move
- `min-stop-10atr`: Skip stops under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `bias-any`: Trade a break out of either side of the wedge
- `only-rising`: Rising wedges only (sold)
- `only-falling`: Falling wedges only (bought)
- `stop-middle`: Stop halfway between the broken line and the last swing
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Wick fill (50% wick retrace)

Strategy id: `wick-fill`. Gold (XAUUSD), 5m candles. Entry: limit order that fills the first minute price touches it. Full page: https://wicko.ai/strategies/wick-fill/

On 5-minute candles, find a candle whose wick (body end to tip) is at least half its range and at least as long as the average candle range of the previous 14 candles. For a long lower wick, place a buy limit at the wick's midpoint, live 1 hour; for a long upper wick, a sell limit at its midpoint. Stop at the wick's tip, target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.angelone.in/knowledge-center/online-share-trading/wick-fill-trading-strategy
- https://www.motilaloswal.com/learning-centre/2023/8/wick-fill-trading-strategy-how-to-apply

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `entry-body-edge`: Enter where the wick meets the body (first touch)
- `entry-618`: Enter deeper, 61.8% of the way to the wick's tip
- `wick-two-thirds`: Stricter shape: wick at least two thirds of the range
- `no-wick-size`: Any wick length (no ATR size rule)
- `wick-2atr`: Only very long wicks: at least 2x the average candle range
- `fill-4h`: Order live for 4 hours
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles

## Williams Alligator (textbook)

Strategy id: `williams-alligator`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/williams-alligator/

On 5-minute candles with Bill Williams' Alligator (smoothed averages of each candle's midpoint: jaw 13 candles drawn 8 ahead, teeth 8 drawn 5 ahead, lips 5 drawn 3 ahead): when the lines first line up with lips above teeth above jaw, buy at the next open once a candle closes above the lips. Sells are the mirror image. Stop at the jaw, target 2x the risk, closed after 4 hours if neither is hit.

Public sources for the rules:

- https://www.metatrader5.com/en/terminal/help/indicators/bw_indicators/alligator
- https://www.tradingview.com/support/solutions/43000592305-williams-alligator/

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
- `stop-swing`: Stop at the low (high) of the last 10 candles instead of the jaw
- `ao-confirm`: Only when the Awesome Oscillator agrees (above zero for buys)
- `no-shift`: Lines not drawn ahead (no 8, 5, 3 candle shift)
- `no-close-confirm`: Enter as soon as the lines line up, no close beyond the lips

## Williams %R reversal (textbook)

Strategy id: `williams-r`. Gold (XAUUSD), 5m candles. Entry: market order at the open of the next minute after the setup forms. Full page: https://wicko.ai/strategies/williams-r/

On 5-minute candles with the 14-period Williams %R: buy at the next open when %R climbs back above -80 after being under it (oversold), sell short when it drops back below -20 after being over it (overbought). The textbook signal has no firm stop, so the stop is the most common public one: the lowest low (highest high for shorts) of the last 14 candles. Target 2x the risk. Closed after 4 hours if neither is hit.

Public sources for the rules:

- https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/williams-r
- https://www.tradingview.com/support/solutions/43000501985-williams-r-r/
- https://ig.com/uk/trading-strategies/a-trader-s-guide-to-the-williams--r-indicator-200323
- https://help.ctrader.com/indicators/built-in/oscillators/williams-pctr/
- https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/williams-r

Variations tested:

- `target-1r`: Target 1x risk
- `target-3r`: Target 3x risk
- `min-stop-5atr`: Skip setups with a stop under 5% of the typical daily move
- `min-stop-10atr`: Skip setups with a stop under 10% of the typical daily move
- `trend-1h-200ema`: Only trade with the 1-hour 200 EMA trend
- `enter-zone`: Enter as %R goes under -80 (over -20), no waiting for the turn
- `midline-50`: Wait for %R to cross -50 after it was oversold (overbought)
- `zone-10`: Stricter lines: -90 and -10
- `len-10`: Shorter look-back (10 candles, Williams' original)
- `len-28`: Longer look-back (28 candles)
- `stop-last5`: Stop at the low (high) of the last 5 candles
- `tf-1m`: 1-minute candles
- `tf-15m`: 15-minute candles
- `tf-1h`: 1-hour candles
