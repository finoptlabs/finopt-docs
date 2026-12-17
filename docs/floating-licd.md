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
python -c "import finopt; print(finopt.floating_request())"
```

This creates `~/.finopt/licd` by default (pass `data_dir=...` to override,
`port=...` to store a non-default port, default `19527`) and writes:

- `server.key` - Ed25519 private key, mode 0600. Never send it anywhere.
- `server-request.json` - machine code, public key, server id.
- `server.json` - host/port/server paths used by the daemon.

Email only `server-request.json` to `finoptlabs@outlook.com`. Manual review;
usually 1-2 business days.

## 2. Install server.lic and start the server (one command)

After receiving `server.lic`, run:

```bash
python -c "import finopt; print(finopt.setup_floating_server('<user_path/server.lic>', port=19527))"
```

This copies `server.lic` into the data directory, creates
`enrollment.token` (mode 0600), validates the certificate/private key pair,
and starts the daemon in the background. It returns the daemon pid,
`enrollment_token_file`, log path, and health JSON (`tokens_free`,
`tokens_total`). `port` is optional and defaults to 19527; `host` defaults to
`0.0.0.0`; pass `background=False` to run in the foreground.

## 3. Configure clients (one command each)

Send `server.lic` and `enrollment.token` to clients over a secure channel,
then run on each client:

```bash
python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>', host='<licd-host>', port=19527))"
```

This copies both files into `~/.finopt/`, writes `~/.finopt/client.json`,
acquires a lease to verify the connection, and prints the status. Later
Python processes on that machine load the floating configuration
automatically. `port` is optional and defaults to 19527; you can also pass
`server="http://host:port"` directly.

## Lease lifecycle

- One process consumes one token.
- Lease TTL is 900 seconds; the client renews every 300 seconds.
- A lease is rotated after 24 hours without releasing its token.
- Expired leases and exited processes are reclaimed automatically.
- Beta licenses allow 4 tokens; the 5th process gets `FNL-1016`.

## Reload after renewal

```bash
cp new-server.lic ~/.finopt/licd/server.lic
finopt-licd reload --server http://127.0.0.1:19527 --enrollment-token-file ~/.finopt/licd/enrollment.token
```

The new certificate is verified before it replaces the old one. The
`finopt-licd` CLI remains available for server operations (`status`,
`reload`, `inspect-request`) and the legacy data directory is still
supported with `--data-dir`.
