# Wicko gold strategy tests: open data

Results from testing 118 well-known trading strategies on gold (XAUUSD), with trading costs
included. Each strategy was tested in its textbook form and in 1504 variations in total, where one
rule at a time was changed. These are the same numbers shown on https://wicko.ai/strategies/.

115 of 118 lost money after costs. 3 are unproven, meaning above zero overall but not in both test periods: Asian range breakout (+0.02R), ICT silver bullet (textbook) (+0.07R), Larry Williams volatility breakout (+0.01R). 0 made money in both test periods.

Timeframes: 117 read 5m candles; 1 read 1h candles (Candle range theory (CRT)). How every test is run (data, fills, costs, checks):
https://wicko.ai/strategies/how-we-test/

Tested period: 1 July 2021 to 14 December 2026. Numbers last updated 14 December 2026.

This package holds results only. It has no trade prices and no candle data.

## The strategies

| strategy_id | Name | Trades | Average result after costs |
|---|---|---|---|
| `200-ema-bounce` | 200 EMA bounce (textbook) | 2,403 | -0.568R |
| `abcd-pattern` | ABCD pattern (textbook) | 2,107 | -0.197R |
| `accelerator-oscillator` | Accelerator Oscillator (textbook) | 66,526 | -0.283R |
| `adx-trend` | ADX trend breakout (textbook) | 5,270 | -0.543R |
| `aroon-crossover` | Aroon crossover (textbook) | 16,645 | -0.164R |
| `asian-range-breakout` | Asian range breakout | 1,100 | +0.025R |
| `awesome-oscillator` | Awesome Oscillator (textbook) | 16,605 | -0.094R |
| `bollinger-band-bounce` | Bollinger band bounce (textbook) | 22,232 | -0.535R |
| `bollinger-band-breakout` | Bollinger band breakout | 23,091 | -0.113R |
| `bollinger-rsi` | Bollinger bands + RSI (textbook) | 7,142 | -2.356R |
| `bollinger-squeeze` | Bollinger band squeeze breakout | 2,685 | -0.177R |
| `break-and-retest` | Break and retest (textbook) | 11,133 | -0.516R |
| `break-of-structure` | Break of structure (textbook) | 8,125 | -0.077R |
| `breaker-block` | Breaker block (textbook) | 13,647 | -0.264R |
| `camarilla-pivots` | Camarilla pivot levels (textbook) | 7,178 | -0.051R |
| `candle-range-theory` | Candle range theory (CRT) | 9,492 | -0.142R |
| `cci-strategy` | CCI strategy (textbook) | 36,429 | -0.058R |
| `chandelier-exit` | Chandelier exit flip (textbook) | 13,567 | -0.144R |
| `change-of-character` | Change of character (CHoCH) reversal | 7,976 | -0.087R |
| `cup-and-handle` | Cup and handle | 1,113 | -0.150R |
| `daily-open-reversion` | Mean reversion to daily open (textbook) | 1,149 | -1.573R |
| `dark-cloud-piercing` | Dark cloud cover / piercing line (textbook) | 10,071 | -0.210R |
| `darvas-box` | Darvas box breakout | 1,984 | -0.038R |
| `demarker` | DeMarker 0.3/0.7 reversal (textbook) | 24,817 | -0.228R |
| `doji-reversal` | Doji reversal | 10,311 | -0.185R |
| `donchian-breakout` | Donchian channel breakout | 28,838 | -0.107R |
| `double-top-bottom` | Double top / double bottom | 3,568 | -0.050R |
| `elder-impulse` | Elder impulse system (textbook) | 86,749 | -0.109R |
| `elder-ray` | Elder ray bull and bear power (textbook) | 60,213 | -0.119R |
| `ema-20-pullback` | 20 EMA pullback (textbook) | 18,673 | -0.238R |
| `ema-crossover-9-21` | 9/21 EMA crossover (textbook) | 17,684 | -0.065R |
| `engulfing-candle` | Engulfing candle (textbook) | 33,670 | -0.213R |
| `fvg-textbook` | Fair value gap (textbook) | 67,644 | -0.214R |
| `fibonacci-retracement` | Fibonacci retracement 61.8% (textbook) | 16,680 | -0.169R |
| `fisher-transform` | Fisher Transform cross (textbook) | 74,119 | -0.150R |
| `flag-pattern` | Bull flag / bear flag breakout | 1,243 | -0.074R |
| `fractal-breakout` | Bill Williams fractal breakout | 35,501 | -0.096R |
| `golden-cross` | Golden cross (textbook) | 2,419 | -0.040R |
| `h2-l2-pullback` | Two-legged pullback, H2/L2 (textbook) | 29,550 | -0.360R |
| `halftrend` | HalfTrend flip (textbook) | 19,647 | -0.067R |
| `hammer-candle` | Hammer and shooting star | 5,503 | -0.173R |
| `harami-candle` | Harami candle (textbook) | 28,052 | -0.331R |
| `head-and-shoulders` | Head and shoulders / inverse head and shoulders | 1,033 | -0.054R |
| `heikin-ashi` | Heikin Ashi trend change (textbook) | 95,266 | -0.183R |
| `hikkake-pattern` | Hikkake (inside bar fakey) | 10,471 | -0.160R |
| `hull-ma` | Hull moving average turn (textbook) | 43,120 | -0.120R |
| `ichimoku-cloud` | Ichimoku cloud breakout (textbook) | 9,736 | -0.247R |
| `ichimoku-tk-cross` | Ichimoku Tenkan/Kijun cross (textbook) | 18,776 | -0.140R |
| `ict-2022-model` | ICT 2022 model (sweep, structure shift, FVG) | 3,151 | -0.160R |
| `ict-ote` | ICT optimal trade entry (textbook) | 9,925 | -0.191R |
| `ict-silver-bullet` | ICT silver bullet (textbook) | 277 | +0.070R |
| `ict-unicorn` | ICT unicorn model (textbook) | 3,935 | -1.074R |
| `inside-bar-breakout` | Inside bar breakout | 37,698 | -0.127R |
| `internal-bar-strength` | Internal bar strength (IBS) mean reversion (textbook) | 95,372 | -0.095R |
| `inverse-fvg` | Inverse fair value gap (textbook) | 55,141 | -2.518R |
| `kama` | Kaufman adaptive moving average (KAMA) turn (textbook) | 56,492 | -0.157R |
| `keltner-channel-breakout` | Keltner channel breakout | 15,804 | -0.088R |
| `linear-regression-channel` | Linear regression channel bounce (textbook) | 31,256 | -0.389R |
| `liquidity-sweep` | Liquidity sweep (textbook) | 558 | -0.443R |
| `london-breakout` | London breakout | 903 | -0.035R |
| `london-close-reversal` | London close reversal | 755 | -0.047R |
| `ma-envelope` | Moving average envelope bounce | 5,848 | -0.153R |
| `ma-ribbon` | Moving average ribbon pullback (textbook) | 21,371 | -0.207R |
| `macd-crossover` | MACD crossover (textbook) | 30,797 | -0.107R |
| `macd-divergence` | MACD divergence (textbook) | 2,916 | -0.092R |
| `marubozu` | Marubozu continuation | 12,204 | -0.142R |
| `mitigation-block` | Mitigation block (textbook) | 4,877 | -0.241R |
| `momentum-candle` | Momentum candle breakout | 8,889 | -0.093R |
| `morning-evening-star` | Morning star and evening star (textbook) | 9,610 | -0.157R |
| `new-york-opening-range-breakout` | New York opening range breakout | 1,393 | -0.033R |
| `nr7-breakout` | NR7 breakout | 46,746 | -0.215R |
| `ny-open-sweep` | New York open sweep of the London high or low (textbook) | 1,135 | -0.214R |
| `one-two-three-reversal` | 1-2-3 reversal | 2,384 | -0.066R |
| `order-block` | Order block (textbook) | 19,053 | -0.272R |
| `outside-bar` | Outside bar reversal | 22,562 | -0.246R |
| `parabolic-sar` | Parabolic SAR flip (textbook) | 34,209 | -0.114R |
| `pin-bar-reversal` | Pin bar reversal | 11,277 | -0.282R |
| `pivot-point-bounce` | Daily pivot point bounce (textbook) | 3,791 | -0.410R |
| `pivot-point-breakout` | Daily pivot point breakout (textbook) | 1,110 | -0.060R |
| `previous-day-breakout` | Previous day high/low breakout | 1,266 | -0.117R |
| `qqe-mod` | QQE MOD cross (textbook) | 33,678 | -0.102R |
| `quasimodo-pattern` | Quasimodo pattern (QML) | 5,926 | -1.233R |
| `range-filter` | Range filter flip (textbook) | 11,617 | -0.044R |
| `rectangle-breakout` | Rectangle (horizontal range) breakout | 1,329 | -0.091R |
| `rejection-block` | ICT rejection block (textbook) | 13,661 | -0.406R |
| `renko-reversal` | Renko brick reversal (textbook) | 13,775 | -0.086R |
| `roc-momentum` | Rate of change (momentum) zero cross (textbook) | 52,709 | -0.143R |
| `ross-hook` | Ross hook | 1,310 | -0.074R |
| `round-number-bounce` | Round number bounce (textbook) | 9,493 | -0.451R |
| `rsi-2-connors` | Connors RSI-2 pullback (textbook) | 16,099 | -0.094R |
| `rsi-50-cross` | RSI 50-line cross (textbook) | 45,756 | -0.109R |
| `rsi-divergence` | RSI divergence (textbook) | 3,593 | -0.092R |
| `rsi-macd` | RSI + MACD combined (textbook) | 5,850 | -0.087R |
| `rsi-overbought-oversold` | RSI 30/70 reversal (textbook) | 10,100 | -0.153R |
| `schaff-trend-cycle` | Schaff trend cycle 25/75 (textbook) | 25,597 | -0.105R |
| `ssl-channel` | SSL channel cross (textbook) | 32,964 | -0.159R |
| `stochastic-crossover` | Stochastic crossover (textbook) | 30,066 | -0.279R |
| `stochastic-momentum-index` | Stochastic momentum index cross (textbook) | 33,685 | -0.163R |
| `stochastic-rsi` | Stochastic RSI cross (textbook) | 38,139 | -0.282R |
| `supertrend` | Supertrend flip (textbook) | 10,027 | -0.065R |
| `three-bar-reversal` | Three-bar reversal (textbook) | 48,986 | -0.157R |
| `three-line-strike` | Three line strike (textbook) | 2,315 | -0.145R |
| `three-soldiers-crows` | Three white soldiers and three black crows (textbook) | 1,615 | -0.111R |
| `trend-magic` | Trend Magic flip (textbook) | 38,795 | -0.115R |
| `trendline-breakout` | Trendline breakout | 18,875 | -0.167R |
| `triangle-breakout` | Triangle breakout (ascending, descending, symmetrical) | 6,120 | -0.114R |
| `trix` | TRIX signal-line cross (textbook) | 18,290 | -0.091R |
| `turtle-soup` | Turtle soup (false breakout) | 12,372 | -0.621R |
| `tweezer-candle` | Tweezer top and bottom | 21,890 | -0.366R |
| `ultimate-oscillator` | Ultimate oscillator (Larry Williams) | 1,129 | -0.273R |
| `ut-bot` | UT Bot alerts (textbook) | 49,353 | -0.194R |
| `volatility-breakout` | Larry Williams volatility breakout | 1,104 | +0.014R |
| `vortex-indicator` | Vortex indicator cross (textbook) | 39,297 | -1.024R |
| `wavetrend` | WaveTrend oscillator cross (textbook) | 10,432 | -0.209R |
| `wedge-pattern` | Rising and falling wedge | 2,969 | -0.221R |
| `wick-fill` | Wick fill (50% wick retrace) | 6,405 | -0.347R |
| `williams-alligator` | Williams Alligator (textbook) | 16,277 | -0.186R |
| `williams-r` | Williams %R reversal (textbook) | 54,145 | -0.173R |

## Key words

- **R**: the result of a trade as a multiple of the amount risked. If you risk $100 and the trade
  hits its stop, that is -1R (you lose $100). If it hits a target set at 2 times the risk, that
  is +2R (you make $200). An average of -0.05R means you lose, on average, 5% of what you risk on
  each trade.
- **Before costs**: the result if trading were free. No real account trades like this, so treat it
  as the raw edge of the setup, not what you would keep.
- **After costs**: the result after commission, slippage and the spread. See "How costs were
  charged" below.
- **Hit rate**: the share of trades that reached their target (0.31 means 31%).
- **Session**: the part of the trading day when the entry order filled, by UTC clock time.

## Files and columns

All files are plain CSV (comma separated, first line is the header). Shares and rates are
fractions between 0 and 1. An empty cell means "no value" (for example, no trades in that
session). `strategy_id` links every file together.

### strategies.csv (118 rows, one per strategy, textbook rules)

| Column | Meaning |
|---|---|
| strategy_id | Short id for the strategy |
| slug | The last part of the strategy's web address |
| name | Strategy name |
| instrument | Always XAUUSD (spot gold priced in US dollars) |
| timeframe | Candle size the rules read, for example 5m = 5-minute candles |
| order | How the entry was placed: market, stop or limit (see "How trades were filled") |
| date_from, date_to | First and last moment of data tested (UTC) |
| numbers_updated | When these numbers were produced (UTC) |
| cost_profile | Which cost settings were used (see "How costs were charged") |
| trades | Number of trades |
| hit_rate | Share of trades that reached the target |
| avg_r_before_costs | Average result per trade in R, before costs |
| avg_r_after_costs | Average result per trade in R, after costs |
| median_stop_usd | The middle value of the distance from entry to stop, in US dollars per ounce. Tight stops make costs weigh more in R |
| timeout_share | Share of trades closed by the time limit, not by the stop or target |
| longs, shorts | Number of buy trades and sell trades |
| min_trades | Smallest number of trades a result needs before it is shown on the website |
| publishable | true if the result met that minimum |
| variations_tested | How many variations are in variations.csv for this strategy |
| sources | Public web pages the textbook rules came from, separated by " \| " |
| page_url | The strategy's page on wicko.ai |

### variations.csv (1504 rows, one per variation)

| Column | Meaning |
|---|---|
| strategy_id | Which strategy this varies |
| variation_id | Short id for the variation |
| label | What changed, in plain words |
| changed | The setting that changed and its new value, as JSON text. Settings ending in `_atr` are fractions of the typical daily move; `timeframe_minutes` is the candle size; `target_r` is the target as a multiple of the risk |
| trades, hit_rate, avg_r_before_costs, avg_r_after_costs | Same meaning as in strategies.csv, for this variation over the full period |
| publishable | true if the variation met the minimum number of trades |

### months.csv (708 rows, the most recent months for each strategy)

| Column | Meaning |
|---|---|
| strategy_id | Which strategy |
| month | Calendar month, YYYY-MM (UTC) |
| partial_to | If the month was not over when the numbers were made, the last day included. Empty for a full month |
| trades, hit_rate, avg_r_before_costs, avg_r_after_costs | Results for trades in that month, textbook rules |

### sessions.csv (472 rows, four sessions per strategy)

| Column | Meaning |
|---|---|
| strategy_id | Which strategy |
| session | asia, london, new_york or off_hours |
| session_hours | The UTC hours that session covers |
| trades, hit_rate, avg_r_before_costs, avg_r_after_costs | Results for trades whose entry filled in that session. Empty when there were no trades (some strategies only trade in one session by design) |

### periods.csv (3244 rows, the two-period check)

| Column | Meaning |
|---|---|
| strategy_id | Which strategy |
| variation_id | `base` for the textbook rules, otherwise the id from variations.csv |
| variation_label | "Textbook rules" or the variation's label |
| period | `tuned_2021_2024` or `check_2025_2026` |
| period_years | The same in plain words |
| trades, hit_rate, avg_r_before_costs, avg_r_after_costs | Results for that period only |

### rules.md

Each strategy's rules and the list of variations, in plain words, with the public sources.

## How trades were tested

- **Price data**: 1-minute gold candles from an institutional price feed. Weekends and gaps in the data never
  count as part of a setup.
- **Rules**: each strategy is a textbook version written from public definitions (listed in
  `sources` and in rules.md). No private or paid rules were used.
- **How trades were filled**:
  - `market`: the entry is a market order at the open of the next minute after the setup forms.
  - `stop`: the entry is a stop order that waits beyond a price level and counts as filled the
    first minute price touches it.
  - `limit`: the entry is a limit order that counts as filled the first minute price touches it.
- **Exits**: checked minute by minute. If one minute touches both the stop and the target, the
  trade counts as a loss at the stop, because 1-minute candles cannot show which came first. This
  makes results slightly worse, not better. Trades still open at the strategy's time limit are
  closed at market.
- **Checks**: 20 random trades were re-counted with separately written code and matched. Every
  number comes from one checked results file per strategy.

## How costs were charged

The cost profile `raw_gold_broker` models a raw-spread gold account, where the broker charges a
commission and the spread is close to zero:

- Commission of 0.004% of the trade's value on each side (entry and exit).
- Slippage of 0.002% of the trade's value on each side, which stands for crossing the spread and
  getting a slightly worse price than expected.
- The entry and exits by stop or time limit pay both. An exit at the target is a resting limit
  order, so it pays the commission only.

Costs are a percentage of the gold price, so they turn into a bigger share of R when the stop is
tight. That is why `median_stop_usd` is included: it shows how much the costs bite.

## The two-period check

To see whether a result could be luck, the data is split in two: 2021 to 2024
(`tuned_2021_2024`) and 2025 to 2026 (`check_2025_2026`). If both periods point the same way
(both positive or both negative after costs), the overall result is not driven by one unusual
stretch. If they disagree, treat the overall number with care. On the website, a strategy whose
overall result after costs is positive but where one period is negative is labelled "unproven".

Every variation tested is listed, not only the best one. When many variations are tested, the
best one is partly lucky. Look at whether
it holds in both periods before trusting it.

## Known limits

- Past results on historical data. They do not promise future results and are not advice.
- One instrument (gold) and one cost profile. Other brokers, other spreads, or a different market
  will give different numbers.
- Taxes and overnight funding (swap) costs are not included.
- The spread is not modelled minute by minute. It is covered by the fixed slippage figure, which
  can be too low in fast markets and around news.
- Fills assume a touch is enough: a limit or stop order counts as filled the first minute price
  reaches its level, regardless of how much size was available there.
- 1-minute candles hide the order of moves inside a minute. Ties go to the stop, which is
  cautious but still an assumption.
- Textbook versions are one reading of each strategy. A trader who applies the same idea with
  judgement may get different results.
- `months.csv` covers only the most recent months, and the latest month may be partial
  (`partial_to`).
- Numbers change slightly when the data is refreshed. Cite the `numbers_updated` date.

## How to cite

> Wicko strategy lab. "Wicko gold strategy tests: open data." Numbers updated 14 December 2026.
> https://wicko.ai/strategies/

When you quote one strategy, link its page (the `page_url` column) and give the date above.

## Licence

The data in this repository is licensed under Creative Commons Attribution 4.0 International
(CC BY 4.0), full text in [LICENSE](LICENSE). You may copy, share and adapt it, including for
commercial use, as long as you credit "Wicko strategy lab" and link https://wicko.ai/strategies/.

## Rebuilding

The files are generated from Wicko's strategy results by a build script that also re-reads every
CSV and checks each value against the source. Do not edit the CSVs by hand.
