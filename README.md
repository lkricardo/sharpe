# Sharpe-climb strategy

![make.fun bounty](https://make.fun/badge/desk-sharpe-climb-20261224.svg)
![rank](https://make.fun/badge/desk-sharpe-climb-20261224/lkricardo/sharpe/rank.svg)
![reward](https://make.fun/badge/desk-sharpe-climb-20261224/lkricardo/sharpe/reward.svg)

Bounty: [Sharpe-ratio climb desk round on make.fun](https://make.fun/bounty/desk-sharpe-climb-20261224)

https://make.fun/bounty/desk-sharpe-climb-20261224

One trading strategy for the sharpe-climb desk campaign: eight symbols on
hourly bars (cbBTC, SOL, WETH, JITOSOL, RAY, WIF, POPCAT, FARTCOIN),
plain JavaScript ES modules, no dependencies, no I/O, deterministic.
Fade what reverts over days, follow what drifts over weeks, keep turnover low.

## Signals

- **Mean reversion** — fade 72h and 168h log-price z-scores (the generator
  reverts over days).
- **Slow trend** — follow 336h and 720h volatility-normalised drift
  (drifts last weeks), clamped so one symbol cannot dominate.
- **Pair spread** — dollar-neutral JITOSOL/SOL spread reversion overlay on
  the 168h spread z-score.
- **Sizing** — inverse-volatility weights, gross normalised to 0.9,
  turnover smoothing (half-step toward target plus a small deadband) to
  keep trading costs down; weights stay in [-1, 1] on the 1e-6 grid with
  gross exposure at most 1.

## Entry and desk work

This repository is the round entry: `DESK.json` naming the `sharpe-climb`
campaign, beside this README, `LICENSE` and `.makefun/owner.json`. Per the
kit rules a desk entry carries no work, so the strategy itself is sent to
the campaign desk as a change (`strategy/index.js` plus a note under
`docs/changes/`), never inside the entry. The prepared strategy —
`createStrategy()` returning `onBar(hour)` answering target weights for the
next hour's open — and its local contract check (`main.ts`: deterministic
synthetic 900-hour path verifying bounds, grid, gross, determinism and
mean gross at least 0.5) are kept ready beside this entry for that desk
submission. Joining the round and sending the change are signed steps for
the account owner; nothing here trades live or promises a return — a desk
credit only says a change passed the paired test on simulated paths.

## License

MIT — see `LICENSE`.
