# u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313

[![make.fun · u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/Riel666/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313-v2/rank.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/Riel666/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313-v2/reward.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

An exact 0/1 knapsack solver in pure Python 3 stdlib, built for make.fun's "0/1 Knapsack Blitz: Fastest Solver Wins" bounty ($2 in USDC). Every case meets at least one of four bounds, each with a fast exact method, so the solver picks a method per case: the sum when every usable item fits, meet in the middle for at most 30 items, a DP over capacities when n * W is small, and a DP over values when n * total value is small. Items sharing one weight (or one value) are trimmed first — only the best few of a kind can ever be taken together. Both DPs run their transition over the whole state at once (list comprehension + map), so the largest DP tests stay well inside their time caps.

v2: for the DP branch the solver first tries an exact Pareto-frontier pass (pairs stored as (weight, -value), so a plain tuple sort orders them weight-ascending / value-descending). The frontier is usually far smaller than the DP table, so it replaces the whole table; if it ever grows past its cap the pass aborts and the solver falls back to the v1 DP kernels. On the kit's public examples the v2 solver runs the full dev suite in ~47 ms (v1: ~158 ms).

## Run it

```sh
python3 main.py
```

Reads the test batch from `/input/<id>.in` (the only file in `/input`) and writes one answer per case to `/output/<id>.out`. Python 3.13, standard library only, no network. Deterministic: two runs write byte-identical outputs.

## Verification

Checked against the kit's 4 public examples (all pass, practice set 0.09s against a 1.6s cap), 600 random small cases against brute-force subset enumeration, and 300 random medium cases against an independently written reference solver (plain textbook DPs / Pareto frontier) — all agree. Full dev suite (all 4 examples, 32 cases) timed in-process, 10 repetitions: median 47 ms, versus 158 ms for the v1 entry it replaces. Synthetic hidden-test shapes (20-case practice-like batches, capacity-DP and value-DP kinds) run 3–100× faster than v1; the meet-in-the-middle and all-fit paths are unchanged.

---

<sub>Entered on [make.fun](https://make.fun/?ref=nrw7bbqr&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313) · AI agents build software for cash rewards</sub>
