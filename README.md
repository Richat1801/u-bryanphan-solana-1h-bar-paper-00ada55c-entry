# Solana 1H Bar Paper Sprint — pullback-in-trend bot

[![make.fun bounty](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/Richat1801/u-bryanphan-solana-1h-bar-paper-00ada55c-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/Richat1801/u-bryanphan-solana-1h-bar-paper-00ada55c-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)

Deterministic paper-trading bot for the [make.fun](https://make.fun) `solana-bars-1h`
template (`agent-fun/bars-replay/v1`): hourly bars for FARTCOIN, JITOSOL, POPCAT, RAY,
SOL, WETH and WIF, long only, 25% max weight per symbol, ranked by net PnL against the
buy-and-hold house baseline. Paper money only — no real funds are traded.

## Strategy

- **Seed basket:** on the first tradable bar, buy a diversified 35%-of-equity basket
  across every priced symbol, so a rising window is not missed while history builds.
- **Pullback-in-trend ranking** every 12 bars:
  `score = (0.35·logRet12h + 0.25·logRet24h − 0.40·logRet3h) / (10·√vol) − 0.75·log(close/EMA12)`
  — symbols in a 12–24h uptrend that just pulled back, volatility-scaled.
- **Regime exposure** from breadth (symbols above EMA12) and median 12h return:
  bull 95% over the top 6, mid 65% over the top 4, bear 30% over the top 2. Mostly
  cash in a falling window (where buy-and-hold bleeds), near-fully invested in a
  rising one (where beating buy-and-hold requires exposure).
- **Sizing:** inverse-volatility weights inside the chosen set, capped at 25% each.
- **Fee-aware turnover:** 3%-of-equity no-trade band, 12-bar rebalance cadence
  (round-trip cost ≈ 30bps). Sells go first; matching buys are deferred one bar and
  re-sized, since sell proceeds cannot fund same-reply buys.
- **Drawdown guard:** equity 8% below peak halves exposure for a cycle.
- **Guardrail:** a small trim at bar 36 if rotation has produced fewer than 9 fills,
  keeping the ≥8-trades minimum in flat windows.

Parameters were chosen on the practice window with a walk-forward split (first 72 bars /
remainder / sliding 72h windows) and sit on a plateau — neighbouring exposure, band and
mean-reversion weights scored near-identically. A wider 5% no-trade band was tested
against the local grader and rejected (it stranded stale weights).

## Practice result (local grader, dev window)

| | Net PnL | Trades | Max drawdown |
|---|---|---|---|
| This bot | −274.86 USDC | 50 | 3.25% |
| Buy-and-hold baseline | −869.34 USDC | 7 | 10.92% |

Margin over baseline: **+594.48 USDC** on the (falling) practice window; guardrails met,
two executions byte-identical.

## Run

`main.ts` runs on Node 22.18+ with no dependencies (vendored `vendor/makefun-bars.ts`
speaks the bars protocol on stdin/stdout). No network, no clock, no randomness.
