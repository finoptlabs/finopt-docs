# Finopt quickstart

## 1. Install

```bash
pip install --pre finopt==1.0.0b1
```

Python 3.8+ on Windows x64 or Linux x86_64 (glibc >= 2.27).

## 2. Check that import works

```python
import finopt
print(finopt.__version__)
```

Import works without a license. Solving does not.

## 3. Request a license

```bash
finopt-license machine-code
```

Email the printed code, your OS, and a short use-case description to
`finoptlabs@outlook.com`. Beta licenses are valid for 90 days and are limited
to 30 seed users.

## 4. Install the license

```bash
finopt-license install /path/to/finopt.lic
finopt-license status
```

The default location is `~/.finopt/license.lic`. You can also call
`finopt.configure(license_file="/path/to/finopt.lic")` before solving.

## 5. Solve

```python
import cvxpy as cp
import finopt

x = cp.Variable(2)
problem = cp.Problem(cp.Minimize(cp.sum_squares(x - 1)))
problem.solve(solver="FINOPT")
print(problem.value, x.value)
```

## 6. Limits

- Beta Server: 8 concurrent solver processes per machine (`FNL-1025`).
- Beta Floating: 4 tokens per license server (`FNL-1016` when exhausted).
- Cloud borrow is disabled in 1.0.0b1.

## 7. Troubleshooting

```bash
finopt-license diagnose
```

See `docs/errors.md` for all `FNL-` codes.
