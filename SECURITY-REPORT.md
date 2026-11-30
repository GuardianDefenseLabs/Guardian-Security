# Security validation report

**Report:** GDL-2026-11-30-01  
**Date:** 2026-11-30  
**Scope:** Guardian v0.3.1 dependency-remediation candidate; not a production release.

| Control | Observed result |
| --- | --- |
| Source unit tests | 69/69 passed |
| Security lab tests | 13/13 passed |
| Python compilation | Passed |
| Bot module import | Passed |
| Bandit (`-ll`) | No issues reported at configured severity threshold |
| Dependency audit (`pip-audit --strict`) | No known vulnerabilities found in the resolved environment |
| Independent review | Pending |
| Live Discord validation | Pending |

## Dependency remediation

The preceding automated run reported six findings representing three distinct advisories in one dependency. A dependency constraint update was proposed. The subsequent automated run resolved an updated dependency version and reported no known vulnerabilities. The remediation is pending independent review and release approval.

## Coverage and provenance

The observed passing unit tests include tenant isolation, encrypted storage, tamper detection, signing-key proof checks and controlled recovery behavior. Evidence was reviewed from the private development repository's GitHub Actions job logs. This is a first-party summary of historical results; raw logs, private links and implementation details are intentionally not distributed. Public independent reproducibility has not been established.

A passing audit is limited to the resolved dependency environment and advisory database at scan time. A passing test or static analysis run does not establish the absence of vulnerabilities or prove live Discord protection. No attack prevention rate, penetration-test certification or independent audit is claimed.
