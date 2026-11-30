# Privacy notice — pre-production design

**Updated:** 30 November 2026

This notice describes the current v0.3.1 candidate design, not a production service commitment. Hosting arrangements, a verified privacy contact, deletion procedures and final production terms must be established before public onboarding.

## Data and purpose

Guardian processes enrolled server identifiers, structural configuration (roles, channels, selected settings and readable permission overwrites), administrative audit metadata (including actor, target and audit identifiers), security events, recovery mappings and operational diagnostics. These support authorized security monitoring, recovery and troubleshooting. Optional member-join monitoring processes join events. Structural backups do not include message contents, member-role assignments, integrations or server assets. Raw gateway payloads are not intentionally stored. Message-content intent is not enabled by the current candidate.

## Storage and access

Each enrolled server has separate local storage and an encryption key. Snapshot, incident and diagnostic payloads are encrypted; some database metadata, configuration and mappings are not. Keys are stored locally, and the host operator can access data. Server owners can access their own authorized diagnostic exports. The shared host, process and bot credential remain a shared trust boundary. Discord processes data under its own policies; deployment-specific hosting access and processing arrangements are not yet finalized.

## Retention

| Data | Candidate behavior |
| --- | --- |
| Periodic snapshots | Latest 24 per server; scheduled approximately hourly |
| Original and approved recovery points | No automatic age-based expiry implemented |
| Security incident records | Latest 500 per server |
| Structured diagnostics | Latest 2,000 and a seven-day window; pruning occurs on new writes |
| Settings and recovery mappings | No automatic expiry implemented |
| Container console logs | Rotation configured for three 10 MB files; other deployments may differ |

These limits do not guarantee immediate physical deletion from databases, backups or exported copies. Unenrolling a server does not by itself erase its stored data. A verified deletion workflow and contact mechanism are required before public onboarding.

## Privacy requests and reporting

A verified private privacy-request channel will be published before production availability. Do not submit server identifiers, personal data, tokens, logs or encryption keys in public issues. No public onboarding is currently offered.

[Discord privacy policy](https://discord.com/privacy)
