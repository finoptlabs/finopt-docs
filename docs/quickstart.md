# Finopt quickstart

## 1. Install

```bash
pip install --pre finopt==1.0.0b2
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
setup.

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

On each client, using the distributed `server.lic` and `enrollment.token`:

```bash
python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>', host='<licd-host>', port=19527))"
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

- Beta Server: 8 concurrent solver processes per machine (`FNL-1025`).
- Beta Floating: 4 tokens per license server (`FNL-1016` when exhausted).
- Cloud borrow is disabled in 1.0.0b2.

## 7. Troubleshooting

```bash
finopt-license diagnose
```

See `docs/errors.md` for all `FNL-` codes.
