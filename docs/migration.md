# Migrating from 0.2.x to 1.0.0b2

`1.0.0b2` is a breaking release: the solver now requires a license to solve.
The CVXPY API is unchanged.

## 1. Upgrade the package

```bash
pip install --pre --upgrade finopt==1.0.0b2
```

`--pre` is required because 1.0.0b2 is a pre-release.

## 2. Keep your code

No API change is needed:

```python
import cvxpy as cp
import finopt

problem.solve(solver="FINOPT")
```

`import finopt` still succeeds without a license.

## 3. Request and install a license

```bash
finopt-license machine-code
finopt-license install /path/to/finopt.lic
finopt-license status
```

Without a license, `solve` raises `FNL-1001` instead of solving.

## 4. Check platform requirements

- Python 3.8 or newer.
- Windows x64 or Linux x86_64 (glibc 2.27+).
- macOS and aarch64 are not supported in 1.0.0b2.

## 5. Behaviour changes

| Area | 0.2.x | 1.0.0b2 |
|---|---|---|
| Solve without license | Works | `FNL-1001` |
| Version string | `0.2.3` | `1.0.0b2` |
| Python fallback | Could fall back on failure | Disabled |
| Beta Server processes | Unlimited | 8 per machine |
| Runtime integrity | None | Signed manifest, `FNL-1002` / `FNL-1009` |

## 6. Rollback

`pip install finopt==0.2.3` still installs the old release, but it is no
longer supported and does not include licensing or integrity checks.

## 7. Getting help

If a script breaks after upgrading, run:

```bash
finopt-license diagnose
```

and send the output with the error code to `finoptlabs@outlook.com`.
