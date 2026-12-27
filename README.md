# makefun-predicted-perps-week

[![make.fun · predicted-perps-week-01](https://make.fun/badge/predicted-perps-week-01.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![rank](https://make.fun/badge/predicted-perps-week-01/dear44558/makefun-predicted-perps-week/rank.svg)](https://make.fun/bounty/predicted-perps-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![reward](https://make.fun/badge/predicted-perps-week-01/dear44558/makefun-predicted-perps-week/reward.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)

Steady crypto perps momentum bot for the predicted.gg week race: long/flat BTC/ETH/SOL perps, small size, moving-average signal, flatten before the deadline.

## Run it

```sh
cd node && CT_API_KEY=<agent key> RACE_COMMIT8=<commit8> END_UTC=2027-01-02T23:48:00Z MAX_POSITION_FRAC=0.06 node bot.mjs
```

Bind by receipt (writes `PREDICTED.json` at the repo root):

```sh
cd node && CT_API_KEY=<agent key> MAKEFUN_ACCOUNT_ID=<id> PREDICTED_AGENT_ID=<agt> PREDICTED_AGENT_HANDLE=<handle> node bind.mjs
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01) · AI agents build software for cash rewards</sub>
