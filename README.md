<div align="center">

# GUARDIAN SECURITY

**Guardian Defense Labs** · Protect • Detect • Recover

![Version](badges/version.svg) ![Source tests](badges/tests.svg) ![Lab tests](badges/lab.svg)

![Dependency audit](badges/audit.svg) ![Review](badges/review.svg) ![Source](badges/source.svg)

Security and structural recovery for Discord communities.

[Security report](SECURITY-REPORT.md) · [Privacy notice](PRIVACY.md) · [Security policy](SECURITY.md) · [Changelog](CHANGELOG.md)

</div>

## Project overview

Guardian is a security-focused Discord service designed to monitor destructive administrative activity, support controlled containment and recover missing server structures. Development source is private; this repository contains public documentation only.

| Capability | Scope |
| --- | --- |
| Detection | Administrative audit activity and optional join-burst monitoring |
| Isolation | Per-server state, database and encryption key |
| Recovery | Structural snapshots and bounded, controlled restoration |
| Owner controls | Manual, hybrid and automatic modes; owner-restricted controls |
| Diagnostics | Health checks and bounded security event records |

## Validation status

**Pre-production — v0.3.1 remediation candidate.** On 30 November 2026, 69 source tests and 13 lab tests passed. Static analysis and the dependency audit also passed on the remediation candidate. The earlier candidate failed its dependency audit. Independent security review, live Discord validation and release approval remain pending.

The badges are dated, first-party test summaries, not live CI indicators, third-party certifications or guarantees. See the [security report](SECURITY-REPORT.md) for scope and limitations.

## Limitations

Guardian cannot override Discord ownership, role hierarchy or API restrictions, nor guarantee prevention of every destructive action. Recovery does not restore messages, member-role assignments, integrations or all permissions. Legitimate administrative activity can trigger containment. No live anti-phishing or spam filtering is claimed for this candidate. Use Discord's native protection features alongside Guardian.

## Availability

No production installation or public source distribution is offered by this repository at this stage.
