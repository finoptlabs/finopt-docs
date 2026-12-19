# FAQ

## Licensing

**Do I need a license to install Finopt?**
No. Installation and `import finopt` work without a license. Only `solve`
is gated; without a license it raises `FNL-1001` with the contact address.

**How do I get a license?**
Run `finopt-license machine-code`, then email the code, your OS, and a short
use-case description to `license@finoptlabs.com`. Beta licenses are valid for
90 days and limited to 30 seed users.

**Does Finopt phone home?**
No. License and lease verification are local. See the
[privacy policy](../PRIVACY.md).

**Can I move a license to another machine?**
Server and Trial licenses are machine-bound. Email the old and new machine
codes for a manual rebind; each license allows a limited number of rebinds.

**What happens when a license expires?**
Solving stops with `FNL-1003`. Your data and results are not deleted.
Renewal keeps the same `license_id` and machine binding.

## Server vs Floating

**What is the difference?**
A Server license is bound to one machine. A Floating license runs a small
license server (`finopt-licd`) inside your network and hands out short
leases to concurrent processes on any machine that can reach it. A Server
license is not counted per local process (up to 64 Beta processes per
machine); a Floating license counts each concurrent solver process as one
token (32 tokens in Beta).

**How are Floating tokens counted?**
One running solver process holds one token for the duration of its lease.
Queued jobs do not consume tokens. Re-running sequentially reuses the same
slot.

**Does Floating need the licd IP address?**
No. Since 1.0.0b4 the client keeps `"license_server": "auto"` and resolves
`finopt-licd` via loopback, Kubernetes Service DNS (`finopt-licd` or
`finopt-licd.<namespace>.svc.cluster.local`), or signed UDP discovery on
UDP 19528 (broadcast/multicast on a LAN/VPC). Explicit hostname/FQDN/URL is
still supported. Zero-IP is not zero-configuration: the client still needs
local `server.lic` and `enrollment.token`. Discovered IPs are never written
back to `client.json`. New clients require signed `/v1/ping`; old licd must
be upgraded first (old explicit-IP 1.0.0b3 clients still work with new licd).

**How do I start/stop a lease in a long-running service?**
Call `finopt.license.acquire()` (or `preload()`) at process startup and
`finopt.license.release()` to stop and return the token. First `solve()`
also triggers acquire lazily. Renewal is automatic every 600 s; if a solve
is running, renewal waits until it finishes. A separate CLI/initContainer
cannot hold a lease for the main process.

**Does Floating work over the internet?**
It is designed for a LAN/VPC. The daemon can listen on a private address;
do not expose it to the public internet. Cross untrusted networks require a
VPN or TLS reverse proxy (`https://` `license_server`); signed discovery
and ping prevent impersonation, not plaintext eavesdropping.

**Can a laptop work offline with Floating?**
It needs to reach `finopt-licd` to acquire and renew leases. Once a lease
is held, a short network interruption is tolerated, and an active solve is
not interrupted by lease expiry, but long offline use is not supported for
Floating. Offline lease borrow is not enabled in 1.0.0b4 (future roadmap).

## Platform

**Which Python versions are supported?**
Python 3.8 and newer. The wheel declares `Requires-Python >=3.8`.

**Which operating systems are supported?**
Windows x64 and Linux x86_64 with glibc 2.27 or newer. macOS and aarch64 are
not supported in 1.0.0b4.

**Does Finopt require a compiler or CUDA?**
No. The wheel ships prebuilt binaries and runs on the CPU.

## Errors and support

**Where are the error codes?**
See [error codes](errors.md). Every licensing error starts with `FNL-`.

**What should I send for support?**
`finopt-license diagnose` output. It contains machine code, build id, and
license status, but no private keys, enrollment tokens, or model data.

**Why is the source not on GitHub?**
Finopt is proprietary. The public repository contains documentation only;
the wheel is distributed through PyPI.

## Billing

**Is there a perpetual license?**
No. The 1.0 series is annual.

**Can I get an invoice?**
Paddle receipts and commercial invoices are available for card/PayPal
payments; bank-transfer invoices on request. See [pricing](../PRICING.md).

**What is the refund policy?**
Full refund within 7 days if the license has not been activated. See
[refunds](../REFUND.md).
