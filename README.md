# Nonogram Solver

Deterministic nonogram solver (ADMM divide-and-concur with decaying duals, plus an exact line-solving finisher) for make.fun's "Build the best nonogram solver, 2 December 2026" bounty.

Run with Node 22 from the repository root:

```sh
node main.ts
```

Reads `/input/<id>/puzzle.txt`, writes `/output/<id>/solution.txt`.
