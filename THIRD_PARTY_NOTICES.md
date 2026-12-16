# Third-Party Notices

Finopt's solver binaries include or are derived from the open-source
components listed below. Their licenses apply to those components; the
Finopt proprietary license applies to the rest of the software.

## Included in or derived into the solver binaries

| Component | Use | License | Copyright |
|---|---|---|---|
| QDLDL | Sparse quasi-definite LDL factorization (C adaptation, modified) | Apache-2.0 | Copyright 2018 Paul Goulart, Bartolomeo Stellato, Goran Banjac, Ian McInerney, The OSQP developers |
| SuiteSparse AMD | Fill-reducing ordering | BSD-3-Clause | Copyright 1996-2015 Timothy A. Davis, Patrick R. Amestoy, Iain S. Duff |
| TweetNaCl | Ed25519 signature verification | Public domain | Daniel J. Bernstein and contributors |

### License texts

- Apache License 2.0: [Apache-2.0.txt](Apache-2.0.txt)
- AMD BSD 3-Clause (with copyright notice): [AMD-BSD-3-Clause.txt](AMD-BSD-3-Clause.txt)
- TweetNaCl public domain statement: <https://tweetnacl.cr.yp.to/>

QDLDL is part of the OSQP project and carries the same Apache-2.0 terms.

## External dependencies (not bundled)

These packages are installed separately by pip and are not included in the
Finopt wheel. Their own distributions carry their licenses.

| Component | Use | License |
|---|---|---|
| CVXPY | Python modeling interface | Apache-2.0 |
| NumPy | Array runtime | BSD-3-Clause |
| SciPy | Sparse matrices | BSD-3-Clause |

## Proprietary components

| Component | License |
|---|---|
| Leebai sparse LDL backend | Proprietary, distributed with Finopt |
| Finopt solver core and Python package | Proprietary |
