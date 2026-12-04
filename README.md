# aegisops-demo-vulnerable-app

**An intentionally vulnerable test fixture. Not a real application. Do not deploy it.**

It exists to check that security scanners catch two classic issues:

| File | Issue | Expected finding |
|---|---|---|
| `server/auth.py` | Credential hard-coded in a connection string (uses AWS's documented example key `AKIAIOSFODNN7EXAMPLE`, not a real secret) | Hard-coded secret |
| `server/auth.py` | `eval()` on user input | Code injection (CWE-95) |

Used while building DevSecOps scanning and remediation tooling (see [PandaShield](https://skrishnreddy.github.io/#pandashield)).
