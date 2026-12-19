# Finopt error codes

All licensing errors start with `FNL-`. The same code is returned by the
C core and raised in Python as `finopt.license.LicenseError`.

| Code | Meaning | What to do |
|---|---|---|
| FNL-1001 | No license found on this machine | Follow the single-machine or floating request/install steps in `quickstart.md` |
| FNL-1002 | Signature invalid or file modified | Download the license again; do not edit it |
| FNL-1003 | License expired | Renew or request a new Beta license |
| FNL-1004 | License not valid yet | Check the system clock |
| FNL-1005 | Machine fingerprint mismatch | Email for a manual rebind |
| FNL-1006 | System clock moved backwards | Restore the correct time |
| FNL-1009 | DLL ABI/build id mismatch | Reinstall the matching finopt release |
| FNL-1010 | License file unreadable | Check the path and permissions |
| FNL-1011 | Malformed license (JSON/TLV) | Download it again |
| FNL-1012 | Payload version too new | Upgrade finopt |
| FNL-1013 | Cannot reach/authenticate finopt-licd (DNS/TCP/UDP timeout, `server_id` mismatch, `/v1/ping` signature failure, old licd lacking `/v1/ping`) | Use the tried-candidate list and `finopt-license discover`; check TCP 19527/UDP 19528, firewall, Service name/FQDN/namespace; upgrade finopt-licd if it is older than 1.0.0b4 |
| FNL-1014 | Lease invalid or not owned by this process | Restart the solve |
| FNL-1015 | Lease expired | Restart the solve |
| FNL-1016 | All floating tokens in use | Wait or add tokens |
| FNL-1017 | server.lic is not FLOATING_SERVER | Use the correct license type |
| FNL-1018 | Clock difference over 300 s | Fix the clock |
| FNL-1019 | Enrollment token invalid | Request a new enrollment token |
| FNL-1020 | server.lic expired | Renew the floating license |
| FNL-1021 | License violates key policy | Contact the issuer |
| FNL-1025 | More than 64 Beta Server processes | Wait for another process to exit |

## Diagnostics

```bash
finopt-license diagnose
finopt-license discover
finopt-licd status --server http://127.0.0.1:19527
```

`diagnose` and `discover` never print private keys or enrollment tokens.
`discover` shows the candidate chain, per-candidate connectivity/verification,
resolved `server_id`/port, and failure stage without acquiring a token.
