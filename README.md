# Finopt

Finopt is a high-precision convex optimization solver for finance. It plugs
into CVXPY as the `FINOPT` solver and ships its own interior-point core for
LP, QP, and SOCP problems.

This repository contains **documentation only**. The solver source code is
proprietary and is not published here. Install the package from PyPI:

```bash
pip install --pre finopt==1.0.0b4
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
one. Without a license, `solve` raises `FNL-1001` with the steps below.
See [GET_LICENSE.md](GET_LICENSE.md) for the full unlicensed error message
and license setup steps.

### Option 1: Single-machine license (Server / Trial / Beta)

```bash
finopt-license machine-code
```

Email the printed machine code, your OS, and a short use-case description to
`license@finoptlabs.com`. Manual review; we usually respond within 1-2
business days. Install the returned `finopt.lic` with:

```bash
finopt-license install <user_path/finopt.lic>
```

The install command copies the file to `~/.finopt/license.lic` and reloads
it automatically. `finopt-license status` shows the loaded status.

### Option 2: Floating license (LAN `finopt-licd`)

```bash
pip install "finopt[licd]"
```

1. On the license server host, create the request (writes `server.key` and
   `server-request.json` under `~/.finopt/licd` by default):

```bash
python -c "import finopt; print(finopt.floating_request())"
```

2. Email only `server-request.json` to `license@finoptlabs.com` (never send
   `server.key`). Manual review; usually 1-2 business days.
3. After receiving `server.lic`, start the server with one command (port
   optional, default 19527):

```bash
python -c "import finopt; print(finopt.setup_floating_server('<user_path/server.lic>', port=19527))"
```

4. Send `server.lic` and `enrollment.token` (from the returned
   `enrollment_token_file`) to clients over a secure channel (or mount them
   from a Kubernetes Secret / private image), then set up each client with
   one command:

```bash
python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>'))"
```

With no `host`/`server`, `client.json` keeps `"license_server": "auto"` and
the client finds `finopt-licd` via loopback, Kubernetes Service DNS
(`finopt-licd`), or signed UDP discovery (UDP 19528). Discovered IPs are
never written to `client.json`. Explicit `host`/`server` and old 1.0.0b3
`client.json` files remain supported. New clients require signed `/v1/ping`
and reject old licd without `/v1/ping`; upgrade licd first.

For long-running services/Pods call `finopt.license.acquire()` (alias
`preload()`) at startup and `finopt.license.release()` to stop; renewal is
automatic every 600 s and is deferred while a solve is running.

## Documentation

| Document | Content |
|---|---|
| [Pricing](PRICING.md) | Plans, payment, renewal, refunds |
| [Get a license](GET_LICENSE.md) | Unlicensed `FNL-1001` error and setup steps |
| [Quickstart](docs/quickstart.md) | Install, request a license, first solve |
| [FAQ](docs/faq.md) | Licensing, Server vs Floating, platform, billing |
| [Error codes](docs/errors.md) | All `FNL-` codes and remedies |
| [Floating licenses](docs/floating-licd.md) | `finopt-licd` deployment, zero-IP discovery, K8s, security |
| [Linux hardening](docs/licd-hardening.md) | Dedicated user, 0700/0600 dirs, systemd, key protection |
| [Deployment modes](docs/deployment-modes.md) | Server, Floating LAN, and Floating Kubernetes Pods step by step |
| [Performance](docs/performance.md) | Benchmark methodology and results |
| [Use cases](docs/cases.md) | Portfolio, backtest, and risk examples |
| [Migration](docs/migration.md) | Upgrade from 0.2.x / 1.0.0b3 to 1.0.0b4 |
| [Release notes](RELEASE_NOTES.md) | Version history |

## Beta limits

- Server: 64 concurrent solver processes per machine.
- Floating: 32 tokens per license server.
- Borrow/cloud leases are not enabled in 1.0.0b4 (future roadmap, no
  scheduled release).

## Legal

- [End User License Agreement](EULA.md)
- [Privacy policy](PRIVACY.md)
- [Refund policy](REFUND.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

## Contact

`license@finoptlabs.com`
