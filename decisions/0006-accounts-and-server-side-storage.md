# 0006: Accounts and server-side storage in Zakath-App

- **Status:** Accepted
- **Date:** 2026-12-10
- **Amends:** [0003](0003-client-side-calculation.md) for `app.zakath.online` only
- **Amended by:** [0010](0010-firebase-auth-and-firestore-on-free-tiers.md) (Firestore instead of D1)

## Context

People pay Zakat every year, and most of what they own carries over from one year to the next. A calculator that forgets everything when the tab closes makes them re-enter it all each year. We want a signed-in app, at `app.zakath.online`, that remembers a person's holdings, debts and hawl date, and walks them through an annual review.

That means storing personal financial data on a server, which [ADR 0003](0003-client-side-calculation.md) avoided.

## Decision

- A new repository, **Zakath-App**, serves `app.zakath.online`. It has accounts and stores each user's holdings, liabilities, hawl years, calculations and payments in Cloudflare D1.
- **Calculation still runs in the browser.** The app sends Zakath-Engine's result to the server only to store it. The server never applies a ruling.
- Zakath-Web at `zakath.online` stays account-free and keeps every guarantee in ADR 0003. People who want no stored data can keep using it.
- Stored financial values are encrypted at the application layer ([ADR 0008](0008-encryption-of-stored-financial-data.md)).
- Users can export and delete everything ([ADR 0009](0009-data-retention-export-and-deletion.md)).

## Consequences

- The project now holds sensitive personal data and the duties that come with it: a privacy policy for the app, breach handling, and data protection law.
- The threat model covers the app as a separate surface.
- Reminders and year-over-year history become possible.
- An end-to-end encrypted "vault" mode, where only the user holds the key, remains possible later because financial values are stored as opaque encrypted payloads.
