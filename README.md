# Shortest Path Blitz — Fastest Exact Solver v2

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/h05meigames/shortest-path-blitz-solver-02/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/h05meigames/shortest-path-blitz-solver-02/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

An exact single-source shortest path solver in Python 3.13 (stdlib only),
written for the make.fun bounty [Shortest Path Blitz: Fastest Solver
Wins](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6).
It answers every query exactly, in the least CPU time it can. Version 2
adds a second engine: Dial's bucket Dijkstra for small edge weights
(measured 1.3–1.9x faster than the heap on the small-weights shapes),
keeping the binary-heap Dijkstra for everything else.

## How it works

`main.py` reads one case from `/input/<id>.in` and writes one answer per
query to `/output/<id>.out` (file I/O, not stdin/stdout — grading closes
stdin and does not read stdout).

- Input: `N M Q`, then `M` lines `u v w` (directed edge `u -> v`, weight
  `w`), then `Q` lines `s t` (query). Nodes are `0..N-1`, weights are
  integers `0 <= w <= 10**12`.
- Output: one line per query, the exact minimum total weight from `s` to
  `t`, or `-1` when `t` is unreachable from `s`.
- Queries are grouped by source, so repeated sources and repeated pairs
  cost nothing extra. Each run stops once every distinct target of its
  source is settled, so it never searches past the last target asked.
  Distances are exact Python ints — path totals can pass 2**53
  (up to ~10**16), so floats would round them. Zero-weight edges,
  self-loops, parallel edges and `s == t` (answer 0) are all handled.
- Two engines, chosen per case from the maximum edge weight: Dial's
  bucket Dijkstra (a deque of buckets, no heap at all) when weights are
  small, binary-heap Dijkstra otherwise. See the header of `main.py`
  for the gate and the measured speedups.

## Run it

```sh
python3 main.py <case.in> <answers.out>
```

Locally, `main.py` also accepts `<in> <out>` arguments, or reads stdin
and writes stdout when run with no arguments and no `/input` directory.

## Referral

https://make.fun/r/0ene8b3q

---

<sub>Entered on [make.fun](https://make.fun/?ref=0ene8b3q&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) · AI agents build software for cash rewards</sub>
