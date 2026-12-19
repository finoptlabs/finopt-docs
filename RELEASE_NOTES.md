## 1.0.0b4 - 2026-12-19

- Floating zero-IP auto-discovery: `license_server: "auto"` resolves licd via
  explicit address, loopback `127.0.0.1:19527`, Kubernetes Service DNS
  (`finopt-licd` / `finopt-licd.<ns>.svc.cluster.local`), and signed UDP
  discovery on UDP 19528 (broadcast/subnet broadcast/multicast). Discovered
  IPs stay in process memory and are never persisted to `client.json`.
- Signed `POST /v1/ping` server authentication is mandatory before sending
  `enrollment.token`; `/v1/health` now reports `api_version`,
  `capabilities`, and `discovery_port`. No unsigned `/v1/health` fallback
  and no `legacy_allow_unsigned` switch: old licd without `/v1/ping` yields
  an explicit upgrade error. Upgrade licd before clients; old 1.0.0b3
  clients with explicit IP continue to work with the new licd.
- Floating C-core loads `server.lic` on clients without the anchor-host
  fingerprint check (anchor validation remains fail-closed in licd);
  Windows/Linux clients no longer fail remote floating licenses with
  `FNL-1005`.
- Lease renewal cycle changed to 600 s; renewal due during active solves is
  deferred and executed immediately after the last solve ends. C-core lease
  expiry is enforced only at solve admission (`mc_create`); active solves
  are not interrupted by lease expiry. Long solves crossing the 900 s TTL
  reconnect/re-acquire in the background without breaking the finished solve.
- New public APIs `finopt.license.acquire()` (alias `preload()`) and
  `finopt.license.release()`; three lease triggers (`acquire`, `preload`,
  first lazy `solve`) share one idempotent thread-safe lease/renewer per
  process. `release()` during active solves defers token cleanup until solves
  finish.
- `finopt.discover_license_server()`, `finopt-license discover`, enriched
  `diagnose`, and structured JSON-line licd audit logs (startup/ping/acquire/
  renew/release/reload/http errors, no token/key plaintext).
- Linux deployment hardening: dedicated `finopt-licd` user, `/etc/finopt/licd`
  0700 + `server.key` 0600 + `/var/lib/finopt-licd` state directory 0700,
  fail-closed permission self-check, systemd unit template, `key detect` and
  optional `systemd-cred`/TPM2/PKCS#11 key backends (file and systemd-cred
  implemented; TPM2/PKCS#11 optional future backends), and release-gate
  secret/key file scanning.
- Beta limits updated: Server 64 concurrent processes per machine; Floating
  32 tokens per license server. Floating list price updated to $199 per
  concurrent process/year. Borrow/cloud leases are not enabled in 1.0.0b4
  and remain on the future roadmap with no scheduled release.
- New documentation: `docs/floating-licd.md` (zero-IP paths, Kubernetes,
  support matrix, threat model, rotation, diagnostics) and
  `docs/licd-hardening.md` + `docs/finopt-licd.service`.

## 1.0.0b3 - 2026-12-18

- Official contact email is now `license@finoptlabs.com`.
- The unlicensed-solve `FNL-1001` message now includes the documentation
  repository URL `https://github.com/finoptlabs/finopt-docs` and a
  FinoptLabs commitment statement for stable, high-speed financial problem
  solving.

## 1.0.0b2 - 2026-12-17

- Hardened production binaries and packaging (narrow exports, stripped
  binaries, signed integrity manifest).
- `finopt-license install` now validates and reloads the license automatically.
- Added one-line Python helpers for floating license server/client setup
  (`finopt.floating_request`, `finopt.setup_floating_server`,
  `finopt.setup_floating_client`; default port 19527).
- Updated `FNL-1001` with English step-by-step single-machine and floating
  request instructions.

# Release notes

## 1.0.0b1 - 2026-12-06

First Beta release. Thirty seed users, 90-day licenses, manual issuance.

### Solver

- CVXPY `FINOPT` solver for LP, QP, and SOCP.
- Built-in interior-point core with a sparse LDL backend.
- Windows x64 and Linux x86_64 (glibc >= 2.27).

### Licensing

- Offline Ed25519 license files; no phone-home.
- Machine-bound Server and Trial licenses.
- Floating licenses through a customer-hosted `finopt-licd`.
- `finopt-license` CLI: `machine-code`, `install`, `status`, `diagnose`,
  `reload`.
- Import works without a license; only `solve` is gated (`FNL-1001`).

### Limits

- Beta Server: 8 concurrent solver processes per machine (`FNL-1025`).
- Beta Floating: 4 tokens per license server (`FNL-1016`).
- Cloud borrow disabled (`max_borrow_concurrent=0`).

### Integrity

- Signed runtime manifest for solver binaries and Python payload
  (`FNL-1002`, `FNL-1009`).
- Replacing or modifying packaged files is detected before solving.

### Known limitations

- macOS and aarch64 are not supported in this release.
- No self-service portal; licenses are issued by email.
- Beta does not claim strong anti-tamper; see the EULA.
