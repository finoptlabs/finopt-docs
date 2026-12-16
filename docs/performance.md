# Performance

Finopt is benchmarked against CLARABEL and MOSEK on a fixed 12-problem
suite. This page describes the protocol and the metrics; the 1.0.0b1 result
tables are published with the release.

## Protocol

- Problems: 3 LP, 3 SOCP, 4 LUNA, 1 EXDATA, 1 CVXQP1_L (12 total).
- Solvers: Finopt, CLARABEL, MOSEK.
- Five rounds per solver, randomly interleaved in one process (coreseat).
- The first round is discarded as cold start; the remaining rounds are
  averaged.
- Single-threaded execution for every solver.
- All solvers run at the same delivered-accuracy target: `tol_feas=1e-8`
  and relative gap `1e-7`. MOSEK is invoked with nominal `1e-10` and its
  delivered gap is reported as-is.

## Metrics

| Slice | Definition |
|---|---|
| Accuracy | Relative gap error against the CLARABEL reference solution |
| Speed | Per-problem solve-time ratio `time(solver) / time(CLARABEL)` |
| Iterations | Per-problem iteration difference `iters(solver) - iters(CLARABEL)` |

Each table reports the per-problem average over rounds and a final row with
the mean across problems.

## Accuracy

_Published with the 1.0.0b1 release._

## Speed

_Published with the 1.0.0b1 release._

## Iterations

_Published with the 1.0.0b1 release._

## Machine

Results are machine-specific. Each table states the host name and operating
system; comparisons are only valid within the same machine.

## Reproducing

The public wheel exposes the same solver used in the benchmark. Accuracy and
iteration counts can be checked on your own problems with CVXPY:

```python
problem.solve(solver="FINOPT", verbose=True)
print(problem.solver_stats.num_iters, problem.solver_stats.solve_time)
```

Timing comparisons should use `presolve=False` only if you want the raw
interior-point loop; the default presolve is part of the delivered solver.
