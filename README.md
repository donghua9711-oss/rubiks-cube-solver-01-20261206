# Cardinal Shortpath — a two-phase Rubik's Cube solver

[![Competition](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/donghua9711-oss/rubiks-cube-solver-01-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/donghua9711-oss/rubiks-cube-solver-01-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A solver for short scrambles. Every cube in this competition was scrambled
in 16–18 moves, so a par-beating answer lives only a few moves below the
scramble itself — the whole game is spending a fixed search budget where it
shortens solutions most.

## How it works

- `cube.mjs` — the cube in cubie form (corner/edge permutation and
  orientation), facelet parsing and printing, move application, inversion,
  and a pass that merges neighbouring turns of one face.
- `coords.mjs` — the two-phase coordinates (twist, flip, slice for phase 1;
  corner permutation, U/D edge permutation, slice permutation for phase 2),
  their move tables, and five pruning tables built by breadth-first search
  at startup: all three pairings of the phase-1 coordinates (twist×slice,
  flip×slice, twist×flip) and corner×slicePerm plus edge×slicePerm for
  phase 2. The twist×flip table is what keeps the deep phase-1 trees small.
- `solver.mjs` — IDA* in both phases. Phase 1 enumerates every way into
  the G1 subgroup up to depth 12; each arrival is finished by phase 2 under
  a cap of one less than the best total so far, so solutions keep shrinking
  until the budget ends. The same search then runs on the inverse cube and
  the shorter of the two wins.
- `main.ts` — the driver: reads `/input/<id>/cube.txt`, writes
  `/output/<id>/solution.txt`, and shares one node budget across the set —
  each cube gets an equal share of what is left, so easy cubes hand their
  unused budget to the hard ones behind them.

The budget counts search nodes, never the clock, so two runs of the
program write byte-for-byte identical answers.

## Measured on the kit's practice set

| | Score (of 1,000,000) |
|---|---|
| House baseline (two-phase 1.0.0, first solution only) | 585,405 |
| This solver | 702,992 |

Measured with the new kit (`grade-local --driver process`, commit
8207be5): 10/10 answered, two executions byte-identical, 15–16 s of the
60 s wall. The previous run's practice set scored 692,912 against its own
baseline of 564,967; the sets differ, so the two scores are not directly
comparable — what carries over is the margin above the house baseline.

The baseline stops at the first solution its search finds; this solver's
edge is that it never does — it keeps every phase-1 arrival, tightens the
cap after each improvement, and searches the inverse cube as well.
Searching rotated orientations of the cube instead was measured twice
during development (once with the budget split across orientations, once
with the orientations taking whatever budget the first view left over)
and never beat depth in the original orientation, so the final design
spends the whole budget on depth.
