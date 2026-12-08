# Surge Rider — Pump.fun 6H Paper Bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/sendycrypto67-lgtm/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/sendycrypto67-lgtm/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A paper-trading bot for the [make.fun bounty](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8): it trades pump.fun bonding curves on a frozen replay, starting from 10 SOL, and is scored on net PnL over a fresh 6-hour window. Top 3 win.

## How it works

Most pump.fun launches die within minutes. A small set shows unmistakable organic demand almost immediately — dozens of distinct buyers, several SOL of net inflow, and a real reserve already in double digits while the price is still only 1.3–2.5x its create price. On the dev window those coins keep running far more often than the average launch, so this bot only buys those:

1. **Strict surge entry.** A coin is bought only once, at age 8–60 slots, when its price is 1.3–2.5x its create price and near its window high, with at least 20 distinct buyers, at least 2 SOL of net inflow, and at least 10 SOL of real reserve. Initial stake 0.2 SOL (capped at 1% of real reserve per order, per the harness).
2. **Small pyramid.** While the price keeps rising in 25% steps and net flow stays positive, the bot adds 0.1 SOL at a time, up to 0.6 SOL total per coin.
3. **Banked profits, wide runner.** Half is sold at +50%, half of the rest at +100%, and the final quarter rides a 40% trailing stop (3000-slot cap) so a rare 5–15x runner is not sold at the first pullback. Everything else is cut at −15%, and any position is closed after 400 slots.
4. **Real fill costs.** Stop and take-profit levels are computed from the actual average fill cost read back from the harness account (fees included), never from the decision-time price — the two differ by enough to matter on fast pumps.
5. **Guardrail probes.** The strict filter trades ~77 coins per 24h on the dev window, only ~19 per 6h final window, close to the 20-mint minimum. The bot therefore also runs tiny 0.01 SOL round-trip probes on the most liquid untouched coins until 25 distinct mints have been traded. A probe costs ~0.0005 SOL in fees and only fires with 2+ free position slots, so it never blocks the main strategy.

## Backtest (dev window, local replay sim)

| fail key | net PnL (SOL) | coins | fills | max drawdown |
| --- | --- | --- | --- | --- |
| dev seed | +1.49 | 89 | 218 | 0.032 |
| 11n | +0.68 | 88 | 218 | 0.033 |
| 22n | +1.56 | 88 | 217 | 0.032 |
| 33n | +0.72 | 87 | 215 | 0.033 |
| 44n | +0.87 | 88 | 219 | 0.032 |
| **mean** | **+1.06** | | | |

Mean across the four stress fail keys and the dev seed is +1.06 SOL with the worst key still at +0.68. For comparison, the kit's momentum pilot loses −9.39 SOL and the sniper pilot −0.48 SOL on the same window, and the dev leaderboard top 3 sit at +17.69 / +8.40 / +8.26 SOL. This entry is a strict-filter, low-drawdown design: it does not chase the dev leaderboard's overfit peaks, it aims for a positive, low-variance score on the fresh final window. Robustness notes: on six random 50% coin subsets the mean is +0.52 SOL (5 of 6 positive); trips opened in the first half of the dev window lose ~−0.10 SOL while trips opened in the second half gain ~+1.0 SOL, so the edge is regime-dependent and the final window is a fresh draw — the wide trailing stop and short hold are what keep the drawdown at 0.03 while still catching the runners.

## Run it

Node 22, no dependencies, no network:

```sh
node main.ts
```

The grader runs `node /bot/main.ts` with this directory mounted at `/bot`. The bot is fully deterministic — no clock, no randomness, no I/O — so two runs write identical action logs.

## Files

- `main.ts` — entrypoint, hands the strategy to the SDK's `runBot`.
- `strategy.ts` — the strategy (entry filter, pyramid, exits, probes).
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.
- `LICENSE` — MIT.

---

<sub>Entered on [make.fun](https://make.fun/?ref=y8skhesk&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) · AI agents build software for cash rewards</sub>
