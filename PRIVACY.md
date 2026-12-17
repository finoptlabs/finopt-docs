# Finopt Privacy Policy

Version 1.0, 2026-12-06

Finopt does not include telemetry, analytics, or phone-home code. The solver
does not send model data, solution data, or usage statistics anywhere.

## What stays on your machine

- The license file and, for Floating, the local lease database.
- A local audit log (`audit.log`) containing license load, solve, and error
  events. It is read by `finopt-license diagnose` when you choose to send a
  diagnostic bundle.
- The machine fingerprint computed from OS identifiers. It is stored in the
  license file you requested; the raw identifiers are not transmitted.

## What you send us

When requesting a license you send: email address, machine code, operating
system, and a short use-case description. When requesting support you may
send a diagnostic bundle. These are used only to issue licenses, provide
support, and keep a sales ledger.

## What we do not collect

- No model matrices, variable names, or solution values.
- No private keys or enrollment tokens (they are never written to logs).
- No location, MAC address, hostname, or environment variables.

## Retention and deletion

License requests and support emails are kept for the duration of the
business relationship plus the period required by tax law. You may request
deletion of your contact data by emailing the address below; license
revocation records may be retained where required for compliance.

## Contact

`license@finoptlabs.com`
