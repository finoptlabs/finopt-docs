# Getting a Finopt License

Installation and `import finopt` work without a license; solving requires one.
When you call `solve` without a license, Finopt raises the following
`FNL-1001` message:

```text
Finopt is not licensed on this machine. Installation and import work without a license; solving requires one.
FinoptLabs is committed to stable, high-speed solving of financial problems.
Get a license (manual review, usually 1-2 business days):
Documentation and license info: https://github.com/finoptlabs/finopt-docs
1) Single-machine (Server/Trial/Beta): run `finopt-license machine-code`, email the machine code, your OS, and a short use-case description to license@finoptlabs.com, receive finopt.lic, then run `finopt-license install <user_path/finopt.lic>` (installs and reloads automatically; default ~/.finopt/license.lic).
2) Floating (LAN finopt-licd, install `pip install "finopt[licd]"` first): on the license server host run `python -c "import finopt; print(finopt.floating_request())"`, email server-request.json to license@finoptlabs.com, receive server.lic, then run `python -c "import finopt; print(finopt.setup_floating_server('<user_path/server.lic>', port=19527))"`; on each client run `python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>', host='<server-ip>', port=19527))"` (port is optional, default 19527).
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
   helper) to clients over a secure channel. Set up each client:

   ```bash
   python -c "import finopt; print(finopt.setup_floating_client('<user_path/server.lic>', '<user_path/enrollment.token>', host='<licd-host>', port=19527))"
   ```

Both helpers accept `port` (default `19527` / `finopt.LICD_DEFAULT_PORT`) and
optional `data_dir` / `config_dir`. After client setup, later Python processes
load the floating configuration automatically.

## Trial policy

Beta licenses are valid for 90 days and limited to 30 seed users, free for
evaluation only.

## Links

- [Documentation home](README.md)
- [Quickstart](docs/quickstart.md)
- [Floating licenses](docs/floating-licd.md)
- [Error codes](docs/errors.md)
- Contact: `license@finoptlabs.com`
