# solana-hourly-1225b

Hourly Solana trading bot for the make.fun bars-replay/v1 template
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF; $10,000 USDC; 1h bars;
1-bar latency; 25% max weight per symbol; no shorts or leverage).

[![make.fun](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/jehan771/solana-hourly-1225b/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/jehan771/solana-hourly-1225b/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e)

## Strategy

The prize bar is beating buy-and-hold on an unseen 72h window, so the bot is
built around gross-exposure control rather than return prediction:

- **Exposure follows the index trend.** The equal-weight index's 12h/24h log
  return maps to a gross target between 8% and 97% of equity (70% at zero
  trend), de-risking fast when the index falls (k=16) and re-risking slower
  when it rises (k=9). Gross moves at most 20 points per rebalance, and an
  equity-drawdown overlay cuts exposure further past an 8% drawdown.
- **Cold start.** With no guaranteed warm-up, the first epoch invests 58%
  diversified and blends toward the trend target as history accumulates.
- **Cross-sectional tilt.** Within the gross budget, weights tilt toward
  12h/24h relative strength minus a 0.4x 3h reversal term (buy the short dip
  only inside the longer trend), capped at 24% per symbol.
- **Cost control.** Rebalances happen every 12 bars only, with a 4.5%
  no-trade band and $120 minimum trade, because fee + slippage + pool impact
  cost roughly 25bps per round trip at these sizes. Sells are sized against
  target, buys against cash on hand (sell proceeds cannot fund same-reply
  buys), and an 18% per-position trailing stop acts as disaster insurance.
- **Guardrails.** A trade floor tops up small $90 rotating orders from bar 24
  if fills are scarce, so the >= 8 trades minimum holds even in a flat or
  warm-up-then-crash window; drawdown control keeps max drawdown far under
  the 25% limit in every test below.

Causal only (closes up to the current bar), no clock, no randomness, no
network: two runs on the same bars are byte-identical.

Parameters were picked as the middle of a plateau, not the dev peak: chosen
by split-half dev, rolling cold-start 72h windows, a sign-mirrored up-trend
copy, and a 200-path block bootstrap; +-20% moves in any single parameter
kept the median margin over buy-and-hold within a few dollars.

## DEV results (dev window only, not final)

Simulated on the published 136-bar dev dataset with 1-bar latency, 10bps fee
+ 5bps slippage per side, and pool-depth price impact. The dev window was a
broad downtrend (equal-weight index -8.6%), so absolute PnL is negative; the
relevant number is the margin over equal-weight buy-and-hold (B&H).

| DEV slice | Bot PnL | B&H PnL | Margin | Trades | Max DD |
|---|---|---|---|---|---|
| Full 136h | -$669 | -$869 | +$200 | 19 | -7.8% |
| Half 1 (cold start, 68h) | -$533 | -$660 | +$127 | 16 | - |
| Half 2 (cold start, 68h) | -$177 | -$247 | +$70 | 15 | - |
| Rolling 72h windows (9) | median -$259 | median -$321 | median +$124, won 7/9 | median 16 | - |
| Mirrored up-trend 72h (9) | median +$164 | median +$248 | median -$93, won 3/9 | - | - |
| Block bootstrap 72h (200) | p50 -$290 | - | median +$135, won 73% | median 16, min 9 | worst -11.2% |

Known trade-off: in a strong up-trend the bot lags buy-and-hold (58% cold
start, slower re-risking); that is the premium for cutting losses roughly in
half versus B&H in downtrends. A first version that rebalanced hourly lost
-$1,048 on DEV with 198 trades; the 12h epoch and wide band are what fixed it.

## Run

`node main.ts` speaks agent-fun/bars-replay/v1 on stdin/stdout via the
vendored SDK in `vendor/makefun-bars.ts`.

## License

MIT, see LICENSE.
