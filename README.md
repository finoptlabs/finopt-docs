# Finopt

Finopt is a high-precision convex optimization solver for finance. It plugs
into CVXPY as the `FINOPT` solver and ships its own interior-point core for
LP, QP, and SOCP problems.

This repository contains **documentation only**. The solver source code is
proprietary and is not published here. Install the package from PyPI:

```bash
pip install --pre finopt==1.0.0b1
```

## First solve

```python
import cvxpy as cp
import finopt

x = cp.Variable(2)
problem = cp.Problem(cp.Minimize(cp.sum_squares(x - 1)))
problem.solve(solver="FINOPT")
print(problem.value, x.value)
```

## License

Installation and `import finopt` work without a license. Solving requires
one. Without a license, `solve` raises an English `FNL-1001` error with the
contact address and trial policy.

```bash
finopt-license machine-code
```

Email the printed machine code, your operating system, and a short
description of your use case to `finoptlabs@outlook.com`. Beta licenses are
valid for 90 days and limited to 30 seed users.

```bash
finopt-license install /path/to/finopt.lic
finopt-license status
finopt-license diagnose
```

## Documentation

| Document | Content |
|---|---|
| [Pricing](PRICING.md) | Plans, payment, renewal, refunds |
| [Quickstart](docs/quickstart.md) | Install, request a license, first solve |
| [FAQ](docs/faq.md) | Licensing, Server vs Floating, platform, billing |
| [Error codes](docs/errors.md) | All `FNL-` codes and remedies |
| [Floating licenses](docs/floating-licd.md) | `finopt-licd` deployment |
| [Performance](docs/performance.md) | Benchmark methodology and results |
| [Use cases](docs/cases.md) | Portfolio, backtest, and risk examples |
| [Migration](docs/migration.md) | Upgrade from 0.2.x to 1.0.0b1 |
| [Release notes](RELEASE_NOTES.md) | Version history |

## Beta limits

- Server: 8 concurrent solver processes per machine.
- Floating: 4 tokens per license server.
- Cloud borrow is disabled in 1.0.0b1.

## Legal

- [End User License Agreement](EULA.md)
- [Privacy policy](PRIVACY.md)
- [Refund policy](REFUND.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

## Contact

`finoptlabs@outlook.com`
