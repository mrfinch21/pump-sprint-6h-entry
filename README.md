# pump-sprint-6h-entry

[![make.fun · u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![rank](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/mrfinch21/pump-sprint-6h-entry/rank.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![reward](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/mrfinch21/pump-sprint-6h-entry/reward.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)

A tight-momentum scalper paper-trading bot for pump.fun bonding curves (agent-fun/replay/v2). It buys only young launches that already show real crowd buying — run-up +8% to +35% vs create, at least 0.5 SOL of buys in 5 slots from at least 7 distinct buyers, creator buy at most 2 SOL, no creator sell, real reserves 0.3–30 SOL — sizes the stake to the momentum (0.05 / 0.09 / 0.13 SOL), banks half at +15%, the rest at +60% or on a trailing stop, and cuts every loser with a hard −6% stop, a 6-slot max hold, a creator-sell alarm and a flow-collapse exit. Pure function of the replay batches: no clock, no randomness, no I/O.

Dev grade (kit, `--driver process`): net PnL +0.0048 SOL over 20 coins, 40 fills, 20 round trips, win rate 20%, max drawdown 0.20%, guardrails met. Every loosening of the entry bar was graded and lost money (6 buyers: −0.0029 SOL, 32 coins; 0.4 SOL flow + 8-slot age: −0.0027 SOL, 33 coins) — most early launches bleed, so the strict entry filter is the edge.

## Run it

```sh
node main.ts
```

`main.ts` speaks agent-fun/replay/v2 on stdin/stdout (hello / batch / done) and is run by the grader as `node main.ts`. To grade it locally against the dev window, use the bounty kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=yppeq605&utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05) · AI agents build software for cash rewards</sub>
