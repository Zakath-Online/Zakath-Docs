# 0010: Firebase Authentication and Firestore on free tiers

- **Status:** Accepted
- **Date:** 2026-12-11
- **Supersedes:** [0007](0007-authentication.md)
- **Amends:** [0006](0006-accounts-and-server-side-storage.md) (storage location), [0008](0008-encryption-of-stored-financial-data.md) (where the key-encryption key lives), [0009](0009-data-retention-export-and-deletion.md) (backups)

## Context

The project wants Firebase for sign-in and data, a separate admin portal, and a website waitlist, all at no running cost. Firebase's free Spark plan includes Authentication and Firestore but not Cloud Functions, App Hosting, Cloud KMS or server-rendered hosting. Cloudflare Workers' free tier already serves the website.

## Decision

- **Identity:** Firebase Authentication with email and password (verified email required) and Google. Apple stays deferred. Firebase sends the verification and password-reset emails. Passkeys are dropped because Firebase Authentication does not offer them.
- **Sessions:** the browser signs in with the Firebase JS SDK, then exchanges the ID token for a Firebase session cookie (`HttpOnly`, `Secure`, `SameSite=Lax`, 14 days) scoped to its own subdomain. Servers verify the cookie against Google's public keys.
- **Data:** one Firestore database per Firebase project, location `asia-southeast1` (Singapore), because most users are in Asia.
- **Compute:** Hawl (`app.zakath.online`) and Diwan (`admin.zakath.online`) run as Next.js apps on the Cloudflare Workers free tier. They reach Firestore and the Identity Toolkit through Google's REST APIs with a service account whose key is a Worker secret. Reminders stay on a Cloudflare cron trigger.
- **Rules:** Firestore security rules deny all client access except creating a waitlist entry ([0012](0012-waitlist.md)). Every other read and write goes through the server, which bypasses the rules with its service account and enforces ownership itself. Rules, indexes and emulator tests live in the new **Zakath-Firebase** repository.
- **Projects:** `zakath-online-development` and `zakath-online-production`, each with three registered web apps: website, Hawl, Diwan.
- **Encryption ([0008](0008-encryption-of-stored-financial-data.md)) is unchanged** except that the key-encryption key stays a Worker secret instead of moving to Cloud KMS, which needs a paid plan.

## Consequences

- The running cost is zero within the free quotas: Firestore 50,000 reads, 20,000 writes and 1 GiB per day/total; Authentication up to 50,000 monthly active users; Workers 100,000 requests a day.
- Password hashing moves to Firebase, so the Workers paid plan noted in 0007 is no longer needed.
- Google becomes a processor of account and stored data. The privacy policy names it.
- Spark has no point-in-time recovery or managed backups. Deletion is therefore immediate and final; a scheduled export can be added later on a paid plan.
- The REST approach avoids the Firebase Admin SDK, which does not run on Workers. The small Firestore client is our code to maintain.
- If quotas are outgrown, moving to Blaze changes billing, not architecture.
