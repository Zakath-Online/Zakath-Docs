# 0012: Waitlist on the website

- **Status:** Accepted
- **Date:** 2026-12-11

## Context

Before Hawl launches, the website collects people who want to be told when it does. The website has no server-side storage and must stay free to run.

## Decision

- The website form takes a **name**, **email** and optional **phone number**, plus explicit consent to be contacted about the launch.
- A server action on the website writes the entry to Firestore over its REST API, using only the public web API key, so the security rules apply exactly as they would to a browser. The form works without JavaScript. The document id is the SHA-256 hash of the normalised email, so repeat sign-ups cannot create duplicates.
- Firestore rules allow only `create` on `waitlist/{id}`, only with the exact expected fields, types and lengths, and with `createdAt` set to the request time. No client can read, update or delete entries.
- Entries are kept until launch contact is done, or until the person asks for removal, which Diwan handles.

## Consequences

- No confirmation email is sent, because the website has no server. Diwan sends the launch invitation instead.
- A duplicate sign-up is rejected by the rules; the form treats that as success so it does not reveal who is already on the list.
- Abuse protection relies on the rules' validation. Firebase App Check (reCAPTCHA v3, free) can be enforced later if spam appears.
