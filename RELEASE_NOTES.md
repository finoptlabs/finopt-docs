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
