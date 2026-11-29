# Security policy

`webtrainer-core` is a small, dependency-free algebra crate (integer histogram monoid and quantisers). It does no
I/O and no parsing. Relevant concerns are arithmetic: integer overflow in sums (the grid type is `i64`) and
callers feeding non-finite floats into the quantisers.

## Reporting a vulnerability

Contact: `security@webfold.ai`, or use GitHub private vulnerability reporting as described below.
Use GitHub's private vulnerability reporting: the **Security** tab of this repository, then **Report a
vulnerability**. Please do not open a public issue for a suspected vulnerability.

## Support

This is a preview build with no support or response-time guarantee. Reports are handled on a best-effort basis.
Only the latest `main` receives fixes.
