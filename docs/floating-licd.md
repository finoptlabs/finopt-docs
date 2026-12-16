# Floating licenses with finopt-licd

`finopt-licd` is a customer-hosted license server. It verifies the
signed `server.lic`, keeps a token pool, and issues short leases to solver
processes on the same LAN. The solver itself never contacts the internet.

## Install

```bash
pip install "finopt[licd]"
```

## 1. Create the server request (on the license server host)

```bash
finopt-licd init /var/lib/finopt-licd
```

This writes:

- `server.key` - Ed25519 private key, mode 0600. Never send it anywhere.
- `server-request.json` - machine code, public key, server id.

Email only `server-request.json` to `finoptlabs@outlook.com`.

## 2. Install server.lic and create an enrollment token

```bash
cp server.lic /var/lib/finopt-licd/server.lic
finopt-licd enrollment --data-dir /var/lib/finopt-licd
```

The enrollment token file has mode 0600. Distribute the token to clients
over a secure channel.

## 3. Start the daemon

```bash
finopt-licd serve --data-dir /var/lib/finopt-licd --host 0.0.0.0 --port 19527
```

Only one instance can run per data directory. Check it:

```bash
finopt-licd status --server http://127.0.0.1:19527
```

## 4. Configure clients

```python
import finopt
finopt.configure(
    license_server="http://licd.internal:19527",
    enrollment_token_file="/etc/finopt/enrollment.token",
)
```

Or place `client.json` next to the token:

```json
{
  "format": "finopt-client/1",
  "license_server": "http://licd.internal:19527",
  "server_lic": "/etc/finopt/server.lic",
  "enrollment_token_file": "/etc/finopt/enrollment.token"
}
```

## Lease lifecycle

- One process consumes one token.
- Lease TTL is 900 seconds; the client renews every 300 seconds.
- A lease is rotated after 24 hours without releasing its token.
- Expired leases and exited processes are reclaimed automatically.
- Beta licenses allow 4 tokens; the 5th process gets `FNL-1016`.

## Reload after renewal

```bash
cp new-server.lic /var/lib/finopt-licd/server.lic
finopt-licd reload --enrollment-token-file /var/lib/finopt-licd/enrollment.token
```

The new certificate is verified before it replaces the old one.
