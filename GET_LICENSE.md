# Getting a Finopt License

Installation and `import finopt` work without a license; solving requires one.
When you call `solve` without a license, Finopt raises the following
`FNL-1001` message:

```text
Finopt is not licensed on this machine. Installation and import work without a license; solving requires one.
FinoptLabs is committed to stable, high-speed solving of financial problems.
Choose ONE license mode and register (manual review, usually 1-2 business days):
Documentation and license info: https://github.com/finoptlabs/finopt-docs
1) Server (single machine / offline; Beta up to 64 solver processes): run `finopt-license machine-code`, email the machine code, your OS, and a short use-case description to license@finoptlabs.com, receive finopt.lic, then run `finopt-license install <user_path/finopt.lic>` (installs and reloads automatically; default ~/.finopt/license.lic).
2) Floating LAN (multiple fixed machines sharing one token pool; Beta up to 32 tokens; install `pip install "finopt[licd]"` on the anchor host and clients): on the fixed license server host run `python -c "import finopt; print(finopt.floating_request())"`, email server-request.json to license@finoptlabs.com (never send server.key), receive server.lic, then run `python -c "import finopt; print(finopt.setup_floating_server('<user_path/server.lic>', port=19527))"`; send server.lic and enrollment.token to clients and on each client run `python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>'))"` (license_server=auto discovers finopt-licd via loopback/Kubernetes DNS/signed UDP 19528; optional host/server overrides; port default 19527).
3) Floating Cloud Pods / Kubernetes (dynamic solver Pods; uses the same Floating license/server as mode 2): keep finopt-licd on a fixed anchor VM/node (single replica, Service `finopt-licd` on port 19527) and keep server.key only on the anchor (never in client Pods); deliver local server.lic, enrollment.token, and client.json with "license_server":"auto" to client Pods via Secret/private image/PVC; clients resolve the finopt-licd Service DNS automatically (UDP discovery is best-effort and can be disabled on the anchor with --no-discovery); call finopt.license.acquire() at Pod startup and finopt.license.release() on preStop/exit. See the deployment modes guide in the documentation.
For Floating modes 2 and 3, call finopt.license.acquire() at service startup; the first solve also acquires automatically.
Trial policy: 90-day Beta, limited to 30 seed users, free for evaluation only. (FNL-1001)
```

## Option 1: Single-machine license (Server / Trial / Beta)

1. Get the machine code on the target machine:

   ```bash
   finopt-license machine-code
   ```

2. Email the printed machine code, your OS, and a short use-case description
   to `license@finoptlabs.com`. Manual review usually takes 1-2 business days.

3. Save the received `finopt.lic` to a local path and install it:

   ```bash
   finopt-license install <user_path/finopt.lic>
   ```

   The install command copies the license to `~/.finopt/license.lic` and
   reloads it automatically.

4. Check the loaded license status if needed:

   ```bash
   finopt-license status
   ```

## Option 2: Floating license (LAN `finopt-licd`)

1. Install the optional floating tools on the license server and clients:

   ```bash
   pip install "finopt[licd]"
   ```

2. On the license server host, create the request. By default this writes
   `server.key` and `server-request.json` under `~/.finopt/licd`:

   ```bash
   python -c "import finopt; print(finopt.floating_request())"
   ```

3. Email **only** `server-request.json` to `license@finoptlabs.com` (never
   send `server.key`). Manual review usually takes 1-2 business days.

4. After receiving `server.lic`, start the license server (port is optional,
   default `19527`):

   ```bash
   python -c "import finopt; print(finopt.setup_floating_server('<user_path/server.lic>', port=19527))"
   ```

5. Send `server.lic` and `enrollment.token` (the token path is printed by the
   helper) to clients over a secure channel (or mount them from a Kubernetes
   Secret / private image). Set up each client with no licd IP:

   ```bash
   python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>'))"
   ```

   With no `host`/`server`, `client.json` keeps `"license_server": "auto"`
   and the client resolves `finopt-licd` via loopback, Kubernetes Service DNS
   (`finopt-licd` / FQDN), or signed UDP discovery (UDP 19528). Discovered
   IPs are never persisted. Explicit `host='<hostname/FQDN>'` or
   `server='http://...'` is still supported (old 1.0.0b3 clients with explicit
   IP continue to work). New clients require signed `/v1/ping`; upgrade
   `finopt-licd` before upgrading clients.

For long-running services/Pods call `finopt.license.acquire()` (alias
`preload()`) at process startup and `finopt.license.release()` to return the
token; renewal is automatic every 600 s and is deferred until active solves
finish. Both setup helpers accept `port` (default `19527` /
`finopt.LICD_DEFAULT_PORT`) and optional `data_dir` / `config_dir`.

## Trial policy

Beta licenses are valid for 90 days and limited to 30 seed users, free for
evaluation only.

## Links

- [Documentation home](README.md)
- [Quickstart](docs/quickstart.md)
- [Floating licenses](docs/floating-licd.md)
- [Linux hardening](docs/licd-hardening.md)
- [Error codes](docs/errors.md)
- Contact: `license@finoptlabs.com`
