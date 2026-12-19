# Finopt End User License Agreement

Version 1.1, 2026-12-19

This agreement is between you (the licensee) and the Finopt Development
Team (the licensor). By installing or using Finopt you accept these terms.

## 1. Grant

The licensor grants you a non-exclusive, non-transferable, revocable right
to install and use Finopt for internal evaluation or production use, for
the term, machine binding, process limit, and token count stated in your
license file.

A Beta license is limited to 90 days, 30 seed users, Server 64 concurrent
processes per machine, Floating 32 tokens per license server, and zero cloud
borrows. A Trial license is limited to 15 days and one machine.

## 2. Restrictions

You may not copy, distribute, sublicense, rent, lease, or sell the software
or any license file. You may not modify, patch, reverse engineer, or
replace the solver binaries, or bypass, disable, or circumvent the license
check. You may not use Finopt to build or operate a competing solver or a
hosted solving service.

## 3. License files and keys

License files are signed offline. You may not edit them; any modification
makes them invalid. You are responsible for keeping your own `server.key`
(for Floating licenses) confidential and for the tokens you issue. You may
not copy `server.key` to client machines, Pod images, shared volumes, or
third parties; you may not modify, replace, or configure `finopt-licd` to
bypass or disable `max_concurrent` enforcement; and you may not share
`enrollment.token` outside your licensed organization. Any lease, discovery
reply, or server certificate produced outside the issued token/max_concurrent
boundary is unauthorized. The licensor may immediately suspend or terminate
the license for a breach of this section.

## 4. Audit

For Floating and Server licenses, the licensor may request a diagnostic
bundle (`finopt-license diagnose`) and local audit logs to verify
compliance. The diagnostic bundle does not contain private keys,
enrollment tokens, or model data.

## 5. Support and updates

Beta and Trial licenses are provided free of charge for evaluation, without
SLA. Paid licenses include the support level stated in the order. The
licensor may publish updates; you are not required to install them.

## 6. Termination

The license terminates automatically when it expires or when you breach
this agreement. On termination you must stop using Finopt and delete the
license file. Sections 2, 4, 7, and 8 survive termination.

## 7. Warranty disclaimer

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT. You are
responsible for validating any numerical result before using it in
production or financial decisions.

## 8. Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW, THE LICENSOR'S TOTAL LIABILITY
UNDER THIS AGREEMENT IS LIMITED TO THE AMOUNT YOU PAID FOR THE LICENSE IN
THE TWELVE MONTHS BEFORE THE CLAIM. THE LICENSOR IS NOT LIABLE FOR
INDIRECT, INCIDENTAL, SPECIAL, OR CONSEQUENTIAL DAMAGES, OR FOR LOST
PROFITS, LOST DATA, OR TRADING LOSSES.

## 9. Contact

`license@finoptlabs.com`
