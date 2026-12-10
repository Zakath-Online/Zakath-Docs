# 0011: Diwan admin portal and support tickets

- **Status:** Accepted
- **Date:** 2026-12-11

## Context

Complaints and questions from users and visitors need one place to land and be resolved. Operators also need to handle account problems and data requests, without being able to see anyone's finances.

## Decision

- A new repository, **Zakath-Admin**, builds **Diwan** at `admin.zakath.online`: a Next.js app on Cloudflare Workers using the same Firebase project as Hawl ([0010](0010-firebase-auth-and-firestore-on-free-tiers.md)).
- **Access:** Firebase sign-in plus a custom claim `admin: true`. The claim is granted only by a command-line script in Zakath-Firebase, never from the UI. Diwan refuses sessions without the claim or without a verified email.
- **Tickets:** Hawl's help page and the website's contact form create tickets (`tickets/{id}` with a `messages` subcollection). Statuses: new, open, waiting on user, resolved. Admins reply, add internal notes, and change status; users see replies in Hawl and get an email. Website tickets are written the same way as the waitlist (a server action, public key, rules enforced): the ticket and its first message go in one commit, with no `uid`, and replies to them are sent in full by email.
- **Users:** admins can look an account up by email and see sign-up date, sign-in methods and verification state; resend verification; disable or enable sign-in; and delete an account on request. Diwan has no code path that decrypts financial records.
- **Waitlist:** admins can list, search, export to CSV and mark entries contacted ([0012](0012-waitlist.md)).
- **Audit:** every admin action writes an `adminAudit` entry. No UI can edit or delete it.

## Consequences

- Ticket text is not end-to-end encrypted, because admins must read it. It is encrypted at rest by Google. The help form tells users not to include amounts or account numbers.
- A compromised admin account can disable or delete accounts but cannot read financial data, because Diwan has no access to the key-encryption key.
