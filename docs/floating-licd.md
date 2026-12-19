# Floating licenses with finopt-licd

`finopt-licd` is a customer-hosted license server. It verifies the signed
`server.lic`, keeps a token pool, and issues short-lived leases to solver
processes. The solver itself never contacts the internet.

Starting with **1.0.0b4**, clients support **zero-IP auto-discovery**:
`client.json` can keep `"license_server": "auto"` and the client finds
`finopt-licd` in the same LAN or Kubernetes cluster. Zero-IP is **not**
zero-configuration: the client still needs the local `server.lic` trust
anchor, the local `enrollment.token`, and network reachability to `finopt-licd`.

## Install

```bash
pip install "finopt[licd]"
```

## 1. Create the server request (on the license server host)

Run this in a dedicated, fixed license-server host/VM (not on client Pods):

```bash
python -c "import finopt; print(finopt.floating_request())"
```

This creates `~/.finopt/licd` by default (pass `data_dir=...` to override,
`port=...` to store a non-default HTTP port, default `19527`) and writes:

- `server.key` — Ed25519 private key, mode 0600. Never send it anywhere,
  never copy it to clients or Pod images, and never put it in a shared volume.
- `server-request.json` — machine code, public key, server id.
- `server.json` — host/port/server paths used by the daemon.

Email only `server-request.json` to `license@finoptlabs.com`. Manual review;
usually 1-2 business days.

For hardened Linux deployments see [licd-hardening.md](licd-hardening.md),
which separates the config/key directory (`/etc/finopt/licd`, 0700) from the
state directory (`/var/lib/finopt-licd`, 0700).

## 2. Install server.lic and start the server (one command)

After receiving `server.lic`, run:

```bash
python -c "import finopt; print(finopt.setup_floating_server('<user_path/server.lic>', port=19527))"
```

This copies `server.lic` into the data directory, creates
`enrollment.token` (mode 0600), validates the certificate/private key pair,
and starts the daemon in the background. It returns the daemon pid,
`enrollment_token_file`, log path, health JSON (`tokens_free`,
`tokens_total`, `api_version`, `capabilities`, `discovery_port`), and
discovery settings. `port` is optional and defaults to 19527; `host`
defaults to `0.0.0.0`; `discovery_port` defaults to UDP `19528`;
`discovery_enabled=False` (or `--no-discovery` for the CLI) disables UDP
discovery; `background=False` runs in the foreground. On Linux prefer the
systemd unit template in [finopt-licd.service](finopt-licd.service).

## 3. Configure clients (one command each)

Send `server.lic` and `enrollment.token` to clients over a secure channel
(or mount them from a Kubernetes Secret / private image / read-only volume),
then run on each client:

```bash
python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>'))"
```

`server_lic` and `enrollment_token_file` are **local file paths on the
client**, not URLs or server-side paths. `server.lic` is the local trust
anchor containing `server_pubkey`; `enrollment.token` is a shared bearer
secret. Neither is downloaded from licd.

With no `host`/`server`, the helper writes `"license_server": "auto"` into
`client.json` and verifies connectivity by acquiring a lease. The resolved
IP is kept **only in process memory** and is never written to `client.json`
(no `last_server` field). Later processes resolve again from scratch.

Explicit host/FQDN/URL remains supported for legacy clients and fixed
deployments (hostnames/FQDNs, not just IPs):

```bash
python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>', host='finopt-licd.internal', port=19527))"
python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>', server='http://finopt-licd.ns.svc.cluster.local:19527'))"
```

Older 1.0.0b3 `client.json` files with an explicit URL/IP continue to work.

## Zero-IP paths and address resolution

The client resolves licd in this order:

1. **Explicit** `license_server` in `client.json` or `configure(license_server=...)`
   (URL, hostname, Kubernetes Service name or FQDN). If it fails, the client
   may fall back to automatic discovery.
2. **Loopback** `http://127.0.0.1:19527` (same-host fast path).
3. **Kubernetes Service DNS** (when the Pod serviceaccount namespace file
   exists): `http://finopt-licd:19527` and
   `http://finopt-licd.<namespace>.svc.cluster.local:19527`. In Kubernetes,
   Service DNS is the primary path; UDP broadcast is best-effort only.
4. **Signed UDP discovery** on UDP `19528` (broadcast + per-interface subnet
   broadcast + multicast group `239.255.19.52`). The client verifies the
   signed `finopt-licd-announce/1` reply against `server_pubkey` in
   `server.lic`; the source IP plus the announced `http_port` becomes a
   candidate.

Every candidate must pass signed **`POST /v1/ping`** server authentication
before the client sends `enrollment.token` to `/v1/acquire`. `/v1/health`
(carrying `api_version`, `capabilities`, `discovery_port`) is used only for
capability negotiation and is **never** trusted as identity.

Resolution budgets: individual candidate probes target 200–300 ms (capped
at ~0.5 s); DNS and UDP may probe in parallel after explicit/loopback fail;
one complete resolution budget is ≤1.5 s (hard cap 2 s). Resolution happens
only during `setup_floating_client(..., verify=True)`, explicit
`finopt.license.acquire()` / `preload()`, the first lazy `solve()`, and
background renewal failure recovery — never on the already-licensed solve
hot path. `finopt.discover_license_server(timeout=2.0)` and
`finopt-license discover` run the same verification chain without acquiring
a token.

### Support matrix

| Environment | Recommended path | UDP discovery |
|---|---|---|
| Same host | loopback or `auto` | optional |
| LAN fixed servers | signed UDP discovery or DNS hostname, `auto` | works when broadcast/multicast is allowed |
| Docker bridge | container DNS / explicit hostname | usually not |
| Kubernetes | `client.json` `auto` + Service DNS `finopt-licd` / FQDN | typically disabled (`--no-discovery`); do not rely on broadcast |
| Multi-VLAN / cross-VPC | VPN/Tailscale/IPsec + DNS hostname/FQDN or TLS reverse proxy | no (use DNS/FQDN) |

### Kubernetes example (optional delivery)

Local files in a Secret, private image, or PVC are all valid ways to deliver
`server.lic` and `enrollment.token` to clients; no per-Pod Kubernetes
intervention is required. `license_server: "auto"` resolves the `finopt-licd`
Service. Keep the licd anchor on a fixed VM/node with a single replica,
`strategy: Recreate`, a ReadWriteOnce PVC for state, and the licd
single-instance lock; dynamic Pods are clients only.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: finopt-client
type: Opaque
stringData:
  server.lic: |
    {"format":"finopt-license/1","kid":"...","payload":"...","sig":"..."}
  enrollment.token: "<enrollment-token>"
  client.json: |
    {"format":"finopt-client/1","license_server":"auto",
     "server_lic":"/etc/finopt/server.lic",
     "enrollment_token_file":"/etc/finopt/enrollment.token"}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: solver-worker
spec:
  replicas: 4
  template:
    spec:
      volumes:
        - name: finopt
          secret:
            secretName: finopt-client
      containers:
        - name: worker
          image: your-worker:latest
          volumeMounts:
            - name: finopt
              mountPath: /etc/finopt
              readOnly: true
          lifecycle:
            preStop:
              exec:
                command: ["python", "-c", "import finopt; finopt.license.release()"]
```

Start the licd stateful anchor separately with `--no-discovery` if the CNI
blocks broadcast; clients then use Service DNS `finopt-licd` automatically.
Set `terminationGracePeriodSeconds` long enough for the `preStop` release to
complete (5–10 s is typically enough).

## Lease lifecycle and public APIs

- One running solver process consumes one token.
- Lease TTL is 900 seconds (from `lease_ttl_seconds` in `server.lic`; can be
  raised at issuance up to 3600 seconds for known long solves).
- The client renews automatically every **600 seconds**. If the renewal is
  due while one or more solves are running in the process, renewal is
  **deferred** and then performed immediately after the last active solve
  finishes. Renewal never interrupts or slows down a running solve.
- C-core lease expiry is checked only at solve admission (`mc_create()`,
  `FNL-1015` when expired). `mc_step()` / `mc_finish()` do not abort an
  already-admitted solve because of lease expiry. If a solve outlives the
  TTL, the client automatically re-acquires a lease in the background after
  the solve ends; if the pool is full, only the next solve reports
  `FNL-1016`.
- Normal process exit releases the lease automatically. Hard kill
  (SIGKILL/OOM) cannot release; licd reclaims the token after at most one
  TTL (900 s). In Kubernetes use the `preStop` hook above.
- Beta licenses allow 32 tokens; the 33rd process gets `FNL-1016`.
- Borrow/cloud leases are not enabled in 1.0.0b4 and remain on the future
  roadmap with no scheduled release.

Three entry points start a lease; they all converge on the same
`license.ensure()` → `license_client.acquire()` path, are idempotent and
thread-safe, and consume only one token and one renewer thread per process:

```python
import finopt

finopt.license.acquire()    # explicit, recommended at service startup
finopt.license.preload()    # equivalent alias
# first problem.solve(solver="FINOPT") lazily triggers acquire() too
finopt.license.release()    # stop renewal, release token, clear C lease
```

`acquire()` takes no address argument; it uses `client.json` or
`configure(license_server=..., enrollment_token_file=...)`. In Server/Trial
mode it loads the local license without network access. A separate CLI
process or initContainer cannot hold a lease for the main service process:
call `finopt.license.acquire()` inside the long-running service process
itself. Use `release()` (or process exit) to return a token;
`license.clear()` / `license.reload()` do not stop renewal or release the
token. Calling `release()` during active solves defers token cleanup until
those solves finish.

## Security model and upgrade order

- New clients **require** signed `/v1/ping` in every mode (auto and explicit).
  There is **no unsigned `/v1/health` fallback and no `legacy_allow_unsigned`
  switch**. A 1.0.0b3 (or older) licd that lacks `/v1/ping` is rejected with
  an explicit "licd is too old, upgrade finopt-licd" error before any token
  is sent.
- Upgrade order: **upgrade licd first**, then upgrade clients. Old 1.0.0b3
  clients with an explicit IP continue to work against the new licd because
  `/v1/acquire`, `/v1/renew`, `/v1/release` and `/v1/reload` are unchanged.
- Discovery replies and `/v1/ping` are signed with `server.key` using
  domain-separated Ed25519 (`finopt-discover-v1\0`, `finopt-ping-v1\0`);
  clients verify with `server_pubkey` from the local `server.lic`. Forged
  replies, wrong `server_id`, wrong nonce, or bad signatures are discarded
  and never receive the enrollment token.
- Signatures prevent impersonation/DNS hijacking, **not eavesdropping**.
  Plain HTTP on a trusted LAN/VPC exposes `enrollment.token` and lease
  requests to an on-path sniffer. For untrusted networks use a VPN or a TLS
  reverse proxy and set an `https://` `license_server` URL. UDP discovery
  never carries tokens or keys.
- `server.key` is the signing key that mints leases; leaking it lets anyone
  forge leases offline and bypass the token pool. It must live only on the
  fixed licd anchor host (0600, dedicated `finopt-licd` user, 0700 config
  dir). Never ship it to clients, Pod images, Secrets, shared volumes, logs,
  or backups. If leaked, replace the server key, have Finopt reissue
  `server.lic`, rotate `enrollment.token`, and redistribute.
- `enrollment.token` is a shared bearer secret. Protect it with Secret/RBAC/
  NetworkPolicy or file permissions, rotate it if exposed (below), and note
  that a client Pod compromise can spend tokens up to `max_concurrent`.
  Audit logs record source IP, pid, lease id and result, never token/key
  plaintext.

## Rotation and audit

`enrollment.token` rotation (restart required; existing leases renew until
expiry):

1. Stop the licd service (or run on a fresh state directory).
2. Rotate the token and restart:

```bash
python -c "import finopt; print(finopt.setup_floating_server('<user_path/server.lic>', rotate_token=True))"
# or: finopt-licd enrollment --data-dir ~/.finopt/licd
```

3. Distribute the new `enrollment.token` to clients and restart client
   processes that have not acquired yet (already-running clients with valid
   leases keep renewing; new acquires require the new token).

Licd writes JSON-line audit records to stderr (or journald), prefixed with
`[licd-audit]`, covering `startup`, `ping`, `acquire`, `renew`, `release`,
`reload` and HTTP errors, including timestamp, source IP, lease id, pid and
result. Configure log retention/access on the anchor host.

## Reload after renewal

```bash
cp new-server.lic ~/.finopt/licd/server.lic
finopt-licd reload --server http://127.0.0.1:19527 --enrollment-token-file ~/.finopt/licd/enrollment.token
```

The new certificate is verified before it replaces the old one.
`finopt-licd` also provides `status`, `inspect-request`, `enrollment`,
`key detect`, and `borrow` (currently reports future roadmap).

## Diagnostics

```bash
finopt-license diagnose   # status + candidate chain + ping result + runtime
finopt-license discover   # verify candidate chain without acquiring a token
finopt-licd status --server http://127.0.0.1:19527
```

`diagnose` and `discover` never print `enrollment.token` or private keys.
`FNL-1013` messages list the tried candidates and distinguish DNS, TCP, UDP
timeout, `server_id` mismatch, `/v1/ping` signature failure, and old licd
upgrade errors. Check ports TCP 19527 and UDP 19528, firewall/security
groups, Kubernetes Service name/FQDN/namespace, and that `server.lic`
matches the licd `server_id`.
