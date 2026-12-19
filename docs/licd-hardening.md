# Hardening `finopt-licd` on Linux

This guide covers the Linux deployment hardening added in **1.0.0b4** for
the `finopt-licd` anchor host. The goal is to reduce the chance that
`server.key` is copied into client images, read by ordinary users, or
leaked through backups. This cannot stop a root/administrator on the anchor
host from misusing the key: that is a contract/audit trust boundary (see
the EULA and `floating-licd.md`).

## 1. Topology and dedicated account

- Run licd on a **fixed, dedicated VM/physical host** (or a fixed anchor
  node), not mixed into client Pods or business worker hosts.
- Create a non-login service account:

```bash
useradd --system --no-create-home --shell /usr/sbin/nologin finopt-licd
```

- Client solver processes must not run as `finopt-licd`. If the anchor host
  also solves locally, run clients as a separate business OS user with
  read-only access to `server.lic` + `enrollment.token` (using
  `localhost`/`auto`), so they cannot read `server.key` and still consume a
  token.
- `server.key` must never be shipped to clients, Pod images, Secrets,
  shared volumes, logs, or ordinary backups.

## 2. Directory and permission separation

```text
/etc/finopt/licd/            0700 finopt-licd:finopt-licd   # config and key
  server.key                 0600                           # or encrypted/systemd credential
  server.lic                 0600                           # public certificate
  server.json                0600                           # daemon config
  enrollment.token           0600                           # shared bearer secret
/var/lib/finopt-licd/        0700 finopt-licd:finopt-licd   # runtime state
  licd.db / licd.db-wal / ...                               # state only, never keys
```

Create them with:

```bash
install -d -o finopt-licd -g finopt-licd -m 0700 /etc/finopt/licd
install -d -o finopt-licd -g finopt-licd -m 0700 /var/lib/finopt-licd
chown finopt-licd:finopt-licd /etc/finopt/licd/server.key \
      /etc/finopt/licd/server.lic /etc/finopt/licd/server.json \
      /etc/finopt/licd/enrollment.token
chmod 0600 /etc/finopt/licd/server.key \
      /etc/finopt/licd/server.lic /etc/finopt/licd/server.json \
      /etc/finopt/licd/enrollment.token
```

Runtime state (`licd.db`) is kept in `/var/lib/finopt-licd`, so backing up
`/var/lib` does not include `server.key`; back up `/etc/finopt/licd`
separately with encryption.

Startup is **fail-closed**: on Linux, licd checks that the config directory
and state directory are 0700, owned by the running service user, and that
`server.key` (file backend) is a regular file with no group/other bits and
the correct owner. Any violation refuses startup with a clear error.

## 3. systemd unit

A template is provided at [finopt-licd.service](finopt-licd.service).
Install it as `/etc/systemd/system/finopt-licd.service`, adjust the
`ExecStart` venv path and host/port, then:

```bash
systemctl daemon-reload
systemctl enable --now finopt-licd
journalctl -u finopt-licd -f
```

Key settings: `User=finopt-licd`, `Group=finopt-licd`, `UMask=0077`,
`ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`,
`NoNewPrivileges=yes`, `ReadOnlyPaths=/etc/finopt/licd`,
`ReadWritePaths=/var/lib/finopt-licd`, empty `CapabilityBoundingSet`, and
`RestrictAddressFamilies=AF_INET AF_INET6`. Use `--no-discovery` in the
unit when UDP broadcast/multicast is not wanted (for example Kubernetes
with Service DNS).

Traffic should be restricted so TCP `19527` (and UDP `19528` if discovery is
enabled) is reachable only from trusted client networks/VPCs. Never expose
licd directly to the public internet; use VPN or a TLS reverse proxy.

## 4. Protecting `server.key` at rest

`server.key` is the Ed25519 signing key that mints leases. Anyone who has
it plus the public `server.lic` can forge leases offline, bypass the token
pool, and impersonate licd for discovery/ping. Backends are selected with
`--key-backend file|systemd-cred|tpm2|pkcs11` or `key_backend` in
`server.json`:

| Backend | When to use | Notes |
|---|---|---|
| `file` (baseline) | No TPM and no systemd-creds | 0600 file in 0700 dir, run as `finopt-licd`; use LUKS/encrypted backups |
| `systemd-cred` | systemd ≥250 with host credential key or TPM2 | `systemd-creds encrypt` produces an encrypted credential; plaintext stays in memory |
| `tpm2` (optional, later release) | TPM2 detected and explicitly enabled | Current b4 detects hardware with `finopt-licd key detect` and reports that TPM2-backed signing is a planned optional backend; it does not require TPM |
| `pkcs11` (optional, later release) | Customer HSM/PKCS#11 | Reserved stub; reports optional backend planned |

Detection only (never installs hardware or changes BIOS):

```bash
finopt-licd key detect
```

`key detect` reports TPM2 devices/tool availability, `systemd-creds`
availability, PKCS#11 availability (false in b4), and a recommendation. If
no hardware/systemd backend is usable, keep the `file` backend with 0700/0600
permissions and full-disk encryption.

Using `systemd-creds` (example):

```bash
systemd-creds encrypt --name=server-key \
  /etc/finopt/licd/server.key /etc/finopt/licd/server.key.cred
chmod 0600 /etc/finopt/licd/server.key.cred
# In the unit:
#   LoadCredentialEncrypted=server-key:/etc/finopt/licd/server.key.cred
#   ExecStart=... --key-backend systemd-cred \
#     --credential-dir /run/credentials/finopt-licd.service
```

Then remove the plaintext `server.key` from the config directory after
confirming the encrypted credential works. The credential is exposed to the
service only at
`$CREDENTIALS_DIRECTORY/server-key` (`/run/credentials/<unit>` on standard
systemd) and read into memory; it is never written back to disk.

`server-request.json` always exports only the public key, regardless of
backend; private material never leaves the chosen backend. Public keys are
submitted to Finopt to issue `server.lic` as usual.

## 5. Audit, monitoring, and rotation

- Licd emits structured JSON-line audit records to stderr/journald with the
  `[licd-audit]` prefix: timestamp, event (`startup`, `ping`, `acquire`,
  `renew`, `release`, `reload`, `http_error`), source IP, lease id, pid, and
  result. It never logs `server.key` or `enrollment.token` plaintext.
- `finopt-license diagnose` and `finopt-license discover` never print
  tokens or private keys; share `diagnose` output with support when needed.
- Recommended auditd rules to detect unexpected reads/copies/modifications
  of key/config files:

```text
-w /etc/finopt/licd/server.key -p rwa -k finopt_key
-w /etc/finopt/licd/server.lic -p rwa -k finopt_lic
-w /etc/finopt/licd/server.json -p rwa -k finopt_cfg
-w /etc/finopt/licd/enrollment.token -p rwa -k finopt_token
```

- Each customer must use an independent `server.key`. Keep `server.lic`
  terms short enough to permit rotation, and keep an off-host encrypted
  backup of the config/key material if required by your recovery policy.
- **`server.key` leak/compromise runbook**: stop licd; generate a fresh
  key/request (`floating_request(data_dir=<newdir>)` or
  `finopt-licd init <newdir>`); send only the new `server-request.json` to
  `license@finoptlabs.com`; receive a new `server.lic`; install the new
  key/lic under the 0700/0600 layout; rotate `enrollment.token` with
  `setup_floating_server(..., rotate_token=True)`; restart licd; distribute
  the new `server.lic` + `enrollment.token` to every client. Old leases are
  no longer trusted once clients receive the new `server.lic`.
- **`enrollment.token` rotation**: stop licd, run
  `setup_floating_server('<server.lic>', rotate_token=True)` (or
  `finopt-licd enrollment --data-dir ...`), restart, and distribute the new
  token to clients; existing leases keep renewing until expiry, new
  acquires require the new token.

## 6. Build gate and secret scanning

`ops/release_gate.py` blocks a wheel/release if the package or wheel payload
contains `server.key`, `server-request.json`, `server.json`,
`enrollment.token`, `client.json`, `*.key.json`, `*.pem`, `*.key`, `*.p12`,
`*.pfx`, PEM private-key markers, or secret markers in data files. It also
scans Git-tracked files for those names. Keep `.gitignore` entries for
`server.key`, `server-request.json`, `server.json`, `enrollment.token`,
`*.key.json`, and private key files. If you build container images, exclude
the licd config/state directories and key files in `.dockerignore` as well.

## 7. EULA and contract boundary

The EULA prohibits copying `server.key` to clients, modifying or replacing
licd to bypass `max_concurrent`, sharing `enrollment.token` outside the
licensed organization, and forging leases. It also preserves the licensor's
right to request diagnostic/audit information to verify compliance. TPM/HSM
protects against copying the key file off the anchor host; it does not stop
the anchor host administrator from invoking signing through licd or custom
software. Strong enforcement of concurrency limits therefore relies on the
contract and audit boundary, or on moving signing/revocation to a vendor-run
online service (out of scope for 1.0.0b4).

## 8. Backups and images

- Never bake `/etc/finopt/licd` or `server.key` into a container image or
  VM template.
- Store `/etc/finopt/licd` backups encrypted and access-controlled; state
  backups of `/var/lib/finopt-licd` do not need key material.
- On Kubernetes, put only `server.lic` and `enrollment.token` in the
  client Secret/local files; `server.key` belongs on the fixed anchor
  host/VM outside the dynamic Pod image.
