# Deployment modes: Server, Floating LAN, Floating Kubernetes

Finopt 1.0.0b4 supports three common ways to deploy licenses. All three use
the same solver package (`finopt`) and the same `solve(solver="FINOPT")` API;
they differ only in where the license lives and how processes obtain
permission to solve.

| | Server (single machine) | Floating — LAN | Floating — Kubernetes Pods |
|---|---|---|---|
| License file | `finopt.lic` (machine-bound) | `server.lic` + `enrollment.token` on clients; `server.key` only on anchor host | `server.lic` + `enrollment.token` + `client.json` (Secret/image/PVC) on client Pods |
| License server | Not needed | `finopt-licd` on a fixed LAN host/VM | `finopt-licd` on a fixed anchor VM/node; clients are dynamic Pods |
| Bindings | One machine fingerprint | Anchor host fingerprint for `server.lic`; clients hold online leases | Anchor host fingerprint for `server.lic`; Pods hold online leases (no Pod machine binding) |
| Network | None (offline) | TCP 19527 + UDP 19528 for LAN discovery; or explicit hostname/FQDN | Kubernetes Service DNS `finopt-licd` (TCP 19527); UDP discovery is best-effort, usually disabled |
| Beta limit | 64 concurrent solver processes per machine (`FNL-1025`) | 32 concurrent solver processes/tokens (`FNL-1016`) | 32 concurrent Pod solver processes/tokens (`FNL-1016`) |
| Best for | One machine / workstation / dedicated solver server | Team LAN, multiple fixed machines, minimal config | Autoscaling worker Pods, batch/queue consumers, containers |
| Zero-IP client setup | N/A | Optional `"license_server": "auto"` (UDP/DNS) | `"license_server": "auto"` + Service DNS |

Common requirements:

- `import finopt` works without a license; only `solve()` is gated. No
  license produces `FNL-1001` with setup steps.
- Latest 1.0.0b4 clients require signed `/v1/ping` from licd before sending
  `enrollment.token`. There is no unsigned fallback. Upgrade licd before
  upgrading clients.
- Signature checks prevent impersonation/DNS hijacking, not plaintext
  eavesdropping. Use a trusted LAN/VPC, or VPN/TLS reverse proxy
  (`https://` `license_server`) across untrusted networks.
- `server.key` is the lease-signing private key. Keep it only on the fixed
  licd anchor host (0600, dedicated `finopt-licd` user, 0700 config dir).
  Never put it in client images, Pods, client Secrets, shared volumes, logs,
  or backups. If leaked, rotate it immediately (see
  [licd-hardening.md](licd-hardening.md)).
- Floating API entry points:
  `finopt.license.acquire()`, `finopt.license.preload()` (alias), or the
  first `solve()` (lazy). Use `finopt.license.release()` or process exit to
  return a token. Renewal is automatic every 600 s and is deferred while a
  solve is running.

---

## Mode 1: Server (single-machine license)

Use when Finopt runs on one machine and does not need a license server.

### Request and install

```bash
# 1. Print this machine's code
finopt-license machine-code

# 2. Email the machine code, OS, and a short use-case description to
#    license@finoptlabs.com (manual review, usually 1-2 business days)

# 3. Install the received finopt.lic (validates and reloads automatically)
finopt-license install /path/to/finopt.lic

# 4. Check status
finopt-license status
```

`install` copies the file to `~/.finopt/license.lic` (on Windows the default
service-wide path `%PROGRAMDATA%\finopt\finopt\license.lic` is also checked)
and reloads it. Alternative for applications that set configuration in code:

```python
import finopt
finopt.configure(license_file="/etc/finopt/finopt.lic")
```

### Solve

```python
import cvxpy as cp
import finopt

x = cp.Variable(2)
problem = cp.Problem(cp.Minimize(cp.sum_squares(x - 1)))
problem.solve(solver="FINOPT")
print(problem.status, problem.value)
```

### Notes and limits

- The license is bound to this machine's fingerprint (3-of-4 components).
  Moving to another machine requires a manual rebind via `license@finoptlabs.com`.
- Up to 64 concurrent solver processes per machine in Beta (`FNL-1025` when
  exceeded). Local processes share the machine license; deleting or
  modifying the `.lic` file is detected (`FNL-1002`/`FNL-1003`).
- No network connection is required to solve.
- `finopt.license.release()` or `finopt.license.clear()` releases this
  process's local license state; there is no token pool to stop.

---

## Mode 2: Floating — LAN

Use when multiple machines in the same LAN/VPC should share a token pool.
One fixed host/VM runs `finopt-licd`; other machines are clients.

### 1. On the licd anchor host

```bash
pip install "finopt[licd]"

# Create request + server.key under ~/.finopt/licd (or data_dir=...)
python -c "import finopt; print(finopt.floating_request())"
```

Email only `server-request.json` to `license@finoptlabs.com` (never send
`server.key`). After receiving `server.lic`, start licd:

```bash
python -c "import finopt; print(finopt.setup_floating_server('/path/to/server.lic', port=19527))"
```

`setup_floating_server(..., background=True)` starts the daemon and waits for
`/v1/health`. It writes `server.lic`, creates `enrollment.token` (0600), and
listens on TCP 19527 and UDP 19528 by default. For a production Linux host,
use the hardened layout (`/etc/finopt/licd` 0700 + `server.key` 0600 +
`/var/lib/finopt-licd` 0700) and the systemd template in
[finopt-licd.service](finopt-licd.service); see
[licd-hardening.md](licd-hardening.md).

Firewall: allow TCP 19527 from client hosts. Allow UDP 19528 only if you want
zero-IP broadcast/multicast discovery; otherwise use a DNS hostname/FQDN.

### 2. On each client

Send `server.lic` and `enrollment.token` over a secure channel, then run:

```bash
python -c "import finopt; print(finopt.setup_floating_client('/path/to/server.lic', '/path/to/enrollment.token'))"
```

With no `host`/`server`, `client.json` stores `"license_server": "auto"`.
The client resolves licd in this order:

1. Explicit `license_server` (URL/hostname/FQDN) if configured.
2. Loopback `http://127.0.0.1:19527`.
3. Environment DNS/FQDN if explicitly configured.
4. Signed UDP discovery on UDP 19528 (broadcast + per-interface subnet
   broadcast + multicast group `239.255.19.52`), verified with
   `server_pubkey` from local `server.lic`.

Discovered IP addresses live only in process memory and are never written to
`client.json`; a new process discovers again.

For fixed servers or a multi-VLAN network where broadcast is blocked, set an
explicit hostname/FQDN instead of relying on UDP:

```bash
python -c "import finopt; print(finopt.setup_floating_client('/path/to/server.lic', '/path/to/enrollment.token', host='finopt-licd.internal', port=19527))"
```

### 3. Start/stop leases in a long-running service

```python
import finopt

finopt.license.acquire()   # resolve + signed /v1/ping + acquire + start renewer
# alias: finopt.license.preload()
# ... run solves ...
finopt.license.release()   # stop renewal, return token, clear C lease
```

Without explicit calls, the first `solve()` lazily acquires a lease.
Calling `acquire()`/`preload()` multiple times (or concurrently) is
idempotent and uses one token and one renewer thread per process.

### 4. Verify and diagnose

```bash
finopt-license discover          # candidate chain + ping verification
finopt-license diagnose          # status, resolved server, lease runtime
finopt-licd status --server http://127.0.0.1:19527
```

Common LAN checks: `FNL-1013` lists tried candidates (DNS/TCP/UDP timeout,
`server_id` mismatch, `/v1/ping` failure, old licd requiring upgrade);
`FNL-1016` means all 32 Beta tokens are held; `FNL-1015` means lease expired
before admission. UDP broadcast is best-effort; use `host`/FQDN or `auto`
with DNS if the LAN blocks broadcast/multicast.

Lease behavior: TTL 900 s, renew every 600 s; if due during an active solve,
renewal is deferred and runs immediately after the last solve finishes.
Active solves are admitted with a lease snapshot and are not aborted by
lease expiry; a long solve crossing the TTL triggers background re-acquire
without failing the finished result.

---

## Mode 3: Floating — Kubernetes Pods

Use when solver workers are dynamic Pods (HPA, Jobs, batch workers) and
should not require per-Pod manual IP or Kubernetes API intervention. Pods
only need local files + Service DNS. The licd anchor itself runs on a fixed
VM/node or a fixed single-replica anchor workload, never alongside dynamic
client Pods.

### 1. Deploy the licd anchor

Recommended: run `finopt-licd` on a fixed VM/host outside the cluster (or a
dedicated fixed node) with a stable address. If you run it inside Kubernetes:

- StatefulSet/Deployment with **1 replica** and `strategy: Recreate`
  (do not run two licd instances; token accounting splits otherwise).
- ReadWriteOnce PVC for `/var/lib/finopt-licd` state (`licd.db`), fixed
  nodeSelector/affinity so the anchor does not drift.
- Config + `server.key` in `/etc/finopt/licd` (0700; key 0600) mounted from a
  dedicated anchor-only Secret/PVC. Never reuse this Secret/volume for
  clients.
- Service `finopt-licd` exposing port 19527.
- Start with `--no-discovery` if the CNI blocks broadcast/multicast;
  Pod clients use Service DNS instead.
- Liveness/readiness probe on HTTP `GET /v1/health` port 19527.
- Prefer the hardened systemd layout on the anchor host; see
  [licd-hardening.md](licd-hardening.md).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: finopt-licd
spec:
  selector:
    app: finopt-licd
  ports:
    - name: http
      port: 19527
      targetPort: 19527
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: finopt-licd
spec:
  serviceName: finopt-licd
  replicas: 1
  podManagementPolicy: OrderedReady
  updateStrategy:
    type: RollingUpdate
  template:
    metadata:
      labels:
        app: finopt-licd
    spec:
      nodeSelector:
        finopt-licd-anchor: "true"
      containers:
        - name: licd
          image: your-finopt-licd-image:1.0.0b4
          args:
            - serve
            - --data-dir=/etc/finopt/licd
            - --state-dir=/var/lib/finopt-licd
            - --host=0.0.0.0
            - --port=19527
            - --no-discovery
          ports:
            - containerPort: 19527
          readinessProbe:
            httpGet:
              path: /v1/health
              port: 19527
          livenessProbe:
            httpGet:
              path: /v1/health
              port: 19527
          volumeMounts:
            - name: config
              mountPath: /etc/finopt/licd
              readOnly: true
            - name: state
              mountPath: /var/lib/finopt-licd
      volumes:
        - name: config
          secret:
            secretName: finopt-licd-anchor-config   # anchor-only; never shared with clients
            defaultMode: 0400
        - name: state
          persistentVolumeClaim:
            claimName: finopt-licd-state
```

> Note: `server.key` is inside the anchor-only config volume; clients never
> mount this volume. For VM/ECS anchors, keep `/etc/finopt/licd` outside
> images and use the systemd/hardening guide instead.

### 2. Configure client Pods

Deliver local files to each client Pod using a client-only Secret, a private
image, or a read-only PVC. No per-Pod kube API call or machine code is
needed. Create a client Secret containing `server.lic`, `enrollment.token`,
and `client.json` with `"license_server": "auto"`:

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
    metadata:
      labels:
        app: solver-worker
    spec:
      terminationGracePeriodSeconds: 15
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

How the client Pod resolves licd:

- `license_server: "auto"` + mounted `/etc/finopt/client.json` is detected
  automatically on Linux.
- If `license_server` is omitted/`"auto"`, candidates are tried in order:
  explicit if set, then `http://127.0.0.1:19527`, then Kubernetes Service DNS
  when the Pod has the serviceaccount namespace file:
  `http://finopt-licd:19527` and
  `http://finopt-licd.<namespace>.svc.cluster.local:19527`. UDP discovery is
  optional/best-effort in Kubernetes and is normally disabled on the anchor.
- For cross-namespace access, either configure an FQDN explicitly in
  `client.json` (`"license_server": "http://finopt-licd.<ns>.svc.cluster.local:19527"`)
  or pass `server=...` to `setup_floating_client` when building/testing the
  image. NetworkPolicy must allow TCP 19527 from client Pods to licd.

In the worker process, acquire at startup (or rely on lazy first solve):

```python
import finopt

finopt.license.acquire()   # optional explicit preload; fail-fast on startup
# ... solve as usual ...
finopt.license.release()   # also invoked by preStop; process exit releases
```

### 3. Token pool, lifecycle, and scaling

- Each running solver Pod process holds one token; Beta Floating has 32
  tokens. More concurrent Pods than tokens produce `FNL-1016`; scale
  replicas according to purchased tokens or queue/retry.
- Pod delete/restart: `preStop` calls `release()` so the token frees
  immediately; a hard kill/OOM leaves the lease until TTL expiry (900 s).
- A Pod process is idempotent: `acquire()`/`preload()`/first `solve()` share
  one lease and one renewer thread; concurrent acquires do not consume
  multiple tokens.
- Long-running solve during renewal due: renewal waits until solves finish,
  then runs immediately. A solve already admitted finishes even if the lease
  crosses TTL; background re-acquire runs afterward.
- Dynamic Pods never need a machine fingerprint; only the anchor
  `server.lic` has the anchor machine binding. Do not run licd in dynamic
  Pods or reuse anchor config for clients.
- Upgrade order in clusters: roll licd first (Service remains compatible:
  `/v1/acquire`, `/v1/renew`, `/v1/release`, `/v1/reload`), then client
  images. Old 1.0.0b3 clients using explicit IPs continue to work with new
  licd; new 1.0.0b4 clients reject licd without signed `/v1/ping` and require
  upgrading licd first.

### 4. Verify in Kubernetes

```bash
kubectl exec deploy/solver-worker -- python -c "import finopt; print(finopt.license.acquire())"
kubectl exec deploy/solver-worker -- finopt-license discover
curl http://finopt-licd:19527/v1/health
kubectl logs statefulset/finopt-licd | grep licd-audit
```

The health response includes `api_version`, `capabilities` (for example
`["ping","discovery"]` or `["ping"]` when `--no-discovery`), `tokens_free`,
and `tokens_total`. Audit logs on licd are JSON lines containing timestamp,
event, source IP, lease id, pid, and result; no token/key plaintext is
logged.

---

## Choosing a mode

| If you have... | Use |
|---|---|
| One machine, offline, no license server | Server |
| A fixed LAN with multiple machines | Floating LAN (`auto` + UDP discovery, or FQDN) |
| Kubernetes worker Pods / autoscaling containers | Floating Kubernetes (fixed anchor licd + Service DNS + local client files) |
| Multiple VLANs/clouds | Floating with explicit DNS/FQDN + VPN or TLS reverse proxy; avoid UDP broadcast |

See also:

- [Floating licenses with finopt-licd](floating-licd.md)
- [Hardening finopt-licd on Linux](licd-hardening.md)
- [Quickstart](quickstart.md)
- [Error codes](errors.md)
- [FAQ](faq.md)
