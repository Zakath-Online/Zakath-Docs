# 0007: Self-hosted authentication with Better Auth

- **Status:** Superseded by [0010](0010-firebase-auth-and-firestore-on-free-tiers.md)
- **Date:** 2026-12-10

## Context

Zakath-App needs sign-in with email and password and with Google. Apple may follow. Identity data is sensitive, and a hosted identity provider would add another processor of every user's personal data and a per-user cost.

## Decision

- Use [Better Auth](https://www.better-auth.com/) (MIT licence) inside the Zakath-App Worker, with its tables in the app's own D1 database through the Drizzle adapter.
- Methods at launch: **email and password** (verified email required) and **Google**. Apple is deferred.
- Accounts with the same verified email are linked rather than duplicated.
- Session cookies are `HttpOnly`, `Secure`, `SameSite=Lax` and scoped to `app.zakath.online`, so `zakath.online` stays cookie-free.
- Auth endpoints are rate limited, with the counters stored in the database so they hold across Worker instances.

## Consequences

- No third party holds account data apart from Google for people who choose Google, and the email delivery provider.
- We maintain the auth configuration and keep the library up to date.
- Password hashing needs more CPU than the free Workers tier allows, so the app runs on Workers Paid.
- Passkeys and two-factor authentication can be added later as Better Auth plugins.
