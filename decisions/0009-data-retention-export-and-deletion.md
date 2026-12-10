# 0009: Data retention, export and deletion

- **Status:** Accepted
- **Date:** 2026-12-10
- **Amended by:** [0010](0010-firebase-auth-and-firestore-on-free-tiers.md) (no managed backups on the free plan)

## Context

Users must stay in control of the financial data Zakath-App stores, and data protection law requires access and erasure.

## Decision

- **Export:** users can download all their data as JSON at any time, and each Zakat year as CSV.
- **Deletion:** deleting an account removes the user's rows and their wrapped data key immediately. D1 point-in-time backups expire after 30 days; payloads in them cannot be decrypted once the data key is gone.
- **Retention:** data is kept while the account exists. Sessions expire, and unverified accounts are removed after 30 days.
- **No secondary use:** no advertising, no selling of data and no analytics on financial values. Logs never contain financial values.

## Consequences

- Deletion is immediate and cannot be undone; the UI asks for confirmation.
- Export formats are part of the app's public contract and need versioning.
