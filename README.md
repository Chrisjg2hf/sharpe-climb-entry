[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
![rank](https://make.fun/badge/desk-sharpe-climb-20261224/Chrisjg2hf/sharpe-climb-entry/rank.svg)
![reward](https://make.fun/badge/desk-sharpe-climb-20261224/Chrisjg2hf/sharpe-climb-entry/reward.svg)

Entered in the make.fun bounty: https://make.fun/bounty/desk-sharpe-climb-20261224

# sharpe-climb change: cost-aware rebalance

A change to the shared trading strategy of make.fun's sharpe-climb campaign
(round `desk-sharpe-climb-20261224`), built on the campaign head
`aafda5b4c6c7b2895965ceee9ff869ad481bce4e` of
https://github.com/makedotfun/sharpe-climb . Re-checked 2026-12-28 against
head `f83ba547fbf010c83d6a652a8b9ab4e321239422`: `strategy/` is unchanged
between the two heads (only DESIGN.md, README.md and tools/run.mjs moved),
so this change applies as-is; the local check below was re-run against the
new head with identical numbers.

`DESK.json` is the round entry naming the campaign. The work is the strategy
change under `strategy/` (three files differ from the head:
`strategy/joint-book.js`, `strategy/execution.js`, `strategy/index.js`),
explained in `docs/changes/cost-aware-rebalance.md`.

## The change in one paragraph

Widen the execution no-trade band from 1.4x to 3.5x the leg's trading cost so
hourly repricings only trade when the expected gain clears the fee, slippage
and pool impact several times over; rebalance the joint mean-variance book so
the whole-prefix forecast (drift phases, JITOSOL/SOL pair, volatility model)
carries more weight against the reference book (REFERENCE 55 to 45, AVERSION
38 to 42); anchor the executed book less to the raw reference (0.2 to 0.1)
while making that reference steadier (outer head weight 0.3 to 0.4).

## How to run the local check

With a checkout of the campaign repository (for `tools/backtest.mjs` and the
32 public sample paths):

    node tools/backtest.mjs --candidate <this repo>/strategy --head <campaign repo>/strategy

The strategy itself is plain JavaScript ES modules for Node.js, no
dependencies and no I/O: `strategy/index.js` exports `createStrategy()`,
which returns `onBar(hour)` answering target weights for the eight symbols
(each in [-1, 1] on the 1e-6 grid, gross at most 1), per the campaign's
DESIGN.md contract.

## Local results (not the desk check)

Public samples, 32 paths: candidate Sharpe 6.77 vs head 6.70 (Δ +0.066,
SE 0.066, ρ 0.997), mean gross 0.523 (floor 0.5), invested 99.4%, turnover
0.98x the head's, Δ at twice the costs +0.039, deterministic across runs.
On 112 fresh paths from our own generator approximating the DESIGN.md
process, the gain was +0.13 to +0.26 of Sharpe, positive in both halves of
each seed set and at twice the costs. The desk check runs on 256 fresh paths
from the house's hidden prior and credits only a gain past its margin; these
local numbers do not prove that.

## Licence

MIT, see `LICENSE`.
