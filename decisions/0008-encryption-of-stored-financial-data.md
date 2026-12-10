# 0008: Encryption of stored financial data

- **Status:** Accepted
- **Date:** 2026-12-10
- **Amended by:** [0010](0010-firebase-auth-and-firestore-on-free-tiers.md) (key-encryption key stays a Worker secret)

## Context

Cloudflare encrypts D1 at rest, but anyone with database access, or a leaked backup or export, would still see plaintext. Financial values are the most sensitive data the app holds.

## Decision

- Every financial value (amounts, quantities, balances, notes, calculation results) is stored as an **encrypted payload**. Category, currency and dates stay in clear so the app can list and sort without decrypting.
- **Envelope encryption:** each user has a random 256-bit data key. It is wrapped with AES-256-GCM under a key-encryption key held only as a Worker secret, and stored wrapped in the database.
- Payloads use AES-256-GCM through the Web Crypto API with a random 96-bit IV. The record's ID and user ID are bound as additional authenticated data, so a payload cannot be moved to another row or user.
- Each wrapped key records the version of the key-encryption key, so the master key can be rotated by re-wrapping data keys without re-encrypting payloads.

## Consequences

- A database leak without the Worker secret reveals no financial values.
- The operator, holding the Worker secret, can still decrypt. This is a deliberate trade-off for account recovery, reminders and social sign-in. An opt-in end-to-end vault mode can be added later.
- Deleting a user's data key makes their payloads unreadable even in backups.
- Searching or aggregating by amount must happen after decryption, in the Worker or the browser.
