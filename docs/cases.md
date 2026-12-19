# Typical use cases

Finopt is a general conic solver. The examples below show the problem shapes
it is used for in finance; they are templates, not investment advice.

## 1. Long-only portfolio rebalancing (QP)

Minimize risk plus turnover while matching target weights.

```python
import cvxpy as cp
import finopt

n = 200
Sigma = ...          # n x n covariance (PSD)
w_prev = ...         # current weights
target = ...         # benchmark or target weights

w = cp.Variable(n, nonneg=True)
risk = cp.quad_form(w, Sigma)
turnover = cp.norm1(w - w_prev)
problem = cp.Problem(
    cp.Minimize(risk + 0.5 * turnover),
    [cp.sum(w) == 1, w <= 0.05, w >= target - 0.02],
)
problem.solve(solver="FINOPT")
```

## 2. Backtest rebalancing (LP)

Maximize expected return subject to gross/net exposure and per-name limits.

```python
mu = ...
w = cp.Variable(n)
problem = cp.Problem(
    cp.Maximize(mu @ w),
    [cp.sum(w) == 0,           # dollar neutral
     cp.norm1(w) <= 2.0,        # gross exposure
     w <= 0.03, w >= -0.03],
)
problem.solve(solver="FINOPT")
```

## 3. Risk budgeting with volatility cap (SOCP)

Maximize expected return with a volatility constraint and sector caps.

```python
G = ...                        # factor loading matrix
sigma = 0.12                   # annualized volatility cap
problem = cp.Problem(
    cp.Maximize(mu @ w),
    [cp.sum(w) == 1,
     cp.norm(G @ w) <= sigma,
     w >= 0],
)
problem.solve(solver="FINOPT")
```

## 4. Robust counterpart (SOCP)

Handle uncertain expected returns with an ellipsoidal uncertainty set.

```python
mu_hat = ...
U = ...                        # uncertainty shape
kappa = 0.5
problem = cp.Problem(
    cp.Maximize(mu_hat @ w - kappa * cp.norm(U @ w)),
    [cp.sum(w) == 1, w >= 0],
)
problem.solve(solver="FINOPT")
```

## Sizing notes

- Presolve is enabled by default; leave it on unless you are profiling the
  interior-point loop.
- For repeated solves with the same structure, reuse the CVXPY problem and
  only update parameters.
- Beta Server allows 64 concurrent solver processes per machine; batch jobs
  should queue rather than spawn one process per backtest window.

## Sharing your case

If you want your use case listed here, email a short description and the
problem shape (variables, constraints, cone types) to
`license@finoptlabs.com`. Do not send proprietary data.
