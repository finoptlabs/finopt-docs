# Finopt quickstart

## 1. Install

```bash
pip install --pre finopt==1.0.0b4
```

Python 3.8+ on Windows x64 or Linux x86_64 (glibc >= 2.27).

## 2. Check that import works

```python
import finopt
print(finopt.__version__)
```

Import works without a license. Solving does not.

## 3. Request a license

### Option A: single-machine license (Server / Trial / Beta)

```bash
finopt-license machine-code
```

Email the printed code, your OS, and a short use-case description to
`license@finoptlabs.com`. Manual review; usually 1-2 business days. Beta
licenses are valid for 90 days and limited to 30 seed users.

### Option B: floating license (LAN `finopt-licd`)

```bash
pip install "finopt[licd]"
python -c "import finopt; print(finopt.floating_request())"
```

Email `server-request.json` (never `server.key`) to
`license@finoptlabs.com`. Manual review; usually 1-2 business days. See
[Floating licenses](floating-licd.md) for the one-command server and client
setup, and [Deployment modes](deployment-modes.md) for Server, LAN Floating,
and Kubernetes Pod usage.

## 4. Install the license

Single-machine (installs and reloads automatically):

```bash
finopt-license install <user_path/finopt.lic>
finopt-license status
```

The default location is `~/.finopt/license.lic`. You can also call
`finopt.configure(license_file="<user_path/finopt.lic>")` before solving.

Floating, after receiving `server.lic` (port is optional, default 19527):

```bash
python -c "import finopt; print(finopt.setup_floating_server('<user_path/server.lic>', port=19527))"
```

On each client, using the local distributed `server.lic` and
`enrollment.token` (no licd IP needed; client resolves `finopt-licd` via
loopback, Kubernetes Service DNS `finopt-licd`, or signed UDP discovery):

```bash
python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>'))"
```

For a fixed hostname/FQDN or legacy explicit address, add
`host='finopt-licd.internal'` or `server='http://finopt-licd:19527'`.
Clients must use 1.0.0b4 licd with signed `/v1/ping`; upgrade licd before
clients (old 1.0.0b3 clients with explicit IP still work against new licd).

For long-running services/Pods, acquire the lease at process startup:

```python
import finopt
finopt.license.acquire()   # alias: finopt.license.preload()
# ... solve as usual; renewal is automatic (600 s, deferred while solving)
finopt.license.release()   # stop renewal and return the token
```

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

- Beta Server: 64 concurrent solver processes per machine (`FNL-1025`).
- Beta Floating: 32 tokens per license server (`FNL-1016` when exhausted).
- Floating lease TTL 900 s; automatic renewal every 600 s (deferred during
  an active solve, then renewed immediately).
- Borrow/cloud leases are not enabled in 1.0.0b4; they remain on the future
  roadmap with no scheduled release.

## 7. Troubleshooting

```bash
finopt-license diagnose
finopt-license discover
```

See `docs/errors.md` for all `FNL-` codes.
