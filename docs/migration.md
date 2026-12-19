# Migrating to 1.0.0b4

`1.0.0b4` adds Floating zero-IP auto-discovery, signed `/v1/ping`, 600 s
lease renewal with active-solve deferral, and top-level
`finopt.license.acquire()` / `preload()` / `release()`. The CVXPY API is
unchanged. If you still run 0.2.x, `1.0.0b3` introduced mandatory licensing
(`FNL-1001` without a license).

## 1. Upgrade the package

```bash
pip install --pre --upgrade finopt==1.0.0b4
```

`--pre` is required because 1.0.0b4 is a pre-release.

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
- macOS and aarch64 are not supported in 1.0.0b4.

## 5. Behaviour changes

| Area | 0.2.x / 1.0.0b3 | 1.0.0b4 |
|---|---|---|
| Solve without license | 0.2.x works; b3 `FNL-1001` | `FNL-1001` |
| Version string | `0.2.3` / `1.0.0b3` | `1.0.0b4` |
| Python fallback | 0.2.x could fall back; b3 disabled | Disabled |
| Beta Server processes | Unlimited / 8 | 64 per machine |
| Beta Floating tokens | 4 | 32 |
| Floating renewal cycle | 300 s | 600 s; deferred during active solves, then immediate |
| Floating client.json | explicit host/IP | `"auto"` supported; no discovered IP persisted |
| Licd authentication | unsigned `/v1/health` check | mandatory signed `/v1/ping`; no unsigned fallback |
| Floating APIs | `ensure()` only | `acquire()` / `preload()` / `release()` added |
| Runtime integrity | None / b3 signed manifest | Signed manifest, `FNL-1002` / `FNL-1009` |
| Cloud borrow | disabled | not enabled; future roadmap (no scheduled release) |

### Floating upgrade order

Upgrade `finopt-licd` before clients. New 1.0.0b4 clients reject older licd
without signed `/v1/ping` with an explicit upgrade error and never send the
enrollment token unsigned. Old 1.0.0b3 clients with an explicit IP continue
to work against new licd. `server.lic` files do not need to be reissued. For
new client setup, omit `host`/`server` to use `"auto"`, or pass a hostname /
FQDN / `http://...` URL for fixed deployments. See
[floating-licd.md](floating-licd.md) and [licd-hardening.md](licd-hardening.md).

## 6. Rollback

`pip install finopt==0.2.3` still installs the old release, but it is no
longer supported and does not include licensing or integrity checks. For
Floating, keep a matching old/new pair: upgrade licd first, then clients.

## 7. Getting help

If a script breaks after upgrading, run:

```bash
finopt-license diagnose
```

and send the output with the error code to `license@finoptlabs.com`.
