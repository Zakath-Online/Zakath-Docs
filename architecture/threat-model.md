# Threat model and privacy

This page records what Zakath Online protects, the threats we design against and the controls in place today. Review it whenever a change sends data off the device, adds a third-party origin or introduces a server.

## Scope

The current preview of Zakath-Web at `zakath.online`, Zakath-App at `app.zakath.online` (see [Zakath-App](#zakath-app)), Zakath-Engine running in the browser, and the build and release pipeline of all repositories. A future API is out of scope until it has its own review (see [ADR 0003](../decisions/0003-client-side-calculation.md)).

## Assets

| Asset                          | Why it matters                                                         |
| ------------------------------ | ---------------------------------------------------------------------- |
| Users' financial entries       | Personal and sensitive; reveals wealth, debts and religious practice.  |
| Calculation correctness        | A wrong result can lead someone to under- or overpay an obligation.    |
| Methodology configs and status | Presenting an unreviewed method as reviewed would mislead users.       |
| Source code and releases       | A compromised dependency or workflow could ship malicious code.        |
| Project identity               | Domains and the GitHub organisation must not be usable to impersonate. |

## Data flow

```mermaid
flowchart LR
  U[User] -- entries --> B[Browser tab]
  B -- calculateZakat --> E[Zakath-Engine in the same tab]
  E -- result --> B
  S[Static host] -- HTML, JS, CSS --> B
```

Entries never leave the browser tab. The preview sets no cookies, uses no analytics and does not write entries to browser storage, so closing the tab discards them.

## Threats and controls

| Threat                                        | Control today                                                                                                                                     |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Entries leaked to a server or third party     | Client-side calculation; same-origin Content-Security-Policy blocks third-party scripts and connections.                                          |
| Script injection (XSS)                        | React escaping, no `dangerouslySetInnerHTML` for user input, CSP with `object-src 'none'` and `base-uri 'self'`.                                  |
| Clickjacking                                  | `frame-ancestors 'none'` and `X-Frame-Options: DENY`.                                                                                             |
| Downgrade or interception                     | HTTPS with HSTS in production; `upgrade-insecure-requests`.                                                                                       |
| Wrong amount from bad input                   | Engine validates every input and fails closed with a `blocked` status instead of guessing.                                                        |
| Wrong amount from stale prices                | Valuations carry timestamps; stale or missing prices block the calculation.                                                                       |
| Unreviewed methodology shown as authoritative | The engine calculates only with a registered methodology. None has completed review, so the preview produces no amount and says so on every page. |
| Malicious dependency or action                | Lockfiles, pnpm release-age policy, SHA-pinned actions, an allowlist of actions, Dependabot and dependency review.                                |
| Compromised workflow token                    | Read-only default `GITHUB_TOKEN`; workflows cannot approve pull requests.                                                                         |
| Unreviewed change reaching `main`             | Rulesets require pull requests and passing checks; CODEOWNERS routes reviews to maintainers.                                                      |
| Leaked secrets                                | Secret scanning with push protection on every repository; no secrets are needed to build.                                                         |
| Vulnerabilities in our code                   | CodeQL on every pull request; OpenSSF Scorecard; private vulnerability reporting.                                                                 |

## Residual risks

- Inline scripts are allowed by the CSP because the framework emits them. Moving to nonces would tighten this.
- A compromised device or browser extension can read entries; this is outside our control.
- Live price providers are not yet integrated. Calling one from the browser will add a third-party origin and must update the CSP and this page.

## Zakath-App

Zakath-App stores account data and encrypted financial data on the server ([ADR 0006](../decisions/0006-accounts-and-server-side-storage.md)). Everything above about Zakath-Web still applies to `zakath.online`.

### Additional assets

| Asset | Why it matters |
| --- | --- |
| Accounts and sessions | A takeover exposes a person's full financial picture. |
| Admin accounts (Diwan) | Can disable or delete accounts and read support tickets. |
| Firebase service-account key | Full Firestore and Authentication access for the project. |
| Stored financial payloads | Holdings, debts, results and payments over many years. |
| Key-encryption key | Decrypts every user's data key. |
| Waitlist entries and ticket text | Names, emails, phone numbers and complaints. |
| OAuth client secrets and email API key | Allow impersonating the app to Google or sending mail as us. |

### Data flow

```mermaid
flowchart LR
  U[User] --> B[Browser]
  B -- calculateZakat --> E[Zakath-Engine in the tab]
  B -- sign-in --> FA[Firebase Authentication]
  B -- HTTPS, session cookie --> W[Hawl Worker]
  W -- encrypted payloads, REST --> D[(Firestore asia-southeast1)]
  W -- KEK and service-account key --> K[Worker secrets]
  W -- reminder and ticket mail --> M[Email provider]
  A[Admin] --> AW[Diwan Worker]
  AW -- tickets, waitlist, account state --> D
  V[Visitor] -- waitlist create only --> D
```

### Threats and controls

| Threat | Control |
| --- | --- |
| Credential stuffing or brute force | Firebase Authentication's abuse protection and password hashing; verified email required before data is saved. |
| Session theft | `HttpOnly`, `Secure`, `SameSite=Lax` cookies scoped to `app.zakath.online`; sessions expire; sign-out revokes the user's refresh tokens, which invalidates session cookies on the next check. |
| Cross-site request forgery | Session cookies are created only by a same-origin POST carrying a fresh ID token; app mutations only through same-origin POST server actions. |
| Client writes to Firestore | Security rules deny everything except a validated waitlist `create`; rules are tested in the emulator. |
| Admin misuse or takeover | Admin claim granted only by a CLI script; every admin action audited; Diwan has no access to the key-encryption key, so it cannot read financial records. |
| Waitlist spam | Field validation in rules; App Check with reCAPTCHA v3 can be enforced if needed. |
| Account confusion through social sign-in | Accounts link only on a verified email. |
| Database or backup leak | Financial values encrypted with per-user data keys ([ADR 0008](../decisions/0008-encryption-of-stored-financial-data.md)); the key-encryption key lives only in Worker secrets. |
| Payload swapped between rows or users | Record ID and user ID bound as AES-GCM additional data. |
| One user reading another's data | Every query filters by the session's user ID; tests cover this. |
| Financial values in logs | Logs record event types only, never payloads. |
| Lost control after leaving | Export and immediate deletion ([ADR 0009](../decisions/0009-data-retention-export-and-deletion.md)). |

### Residual risks

- The operator can decrypt data with the Worker secret. An opt-in end-to-end vault would remove this.
- Email-based password reset is only as safe as the user's mailbox.
- Cloudflare, Google (Firebase) and the email provider are processors of personal data.
- The free Firebase plan has no managed backups, so an operator mistake cannot be rolled back.

## Reporting

Report suspected vulnerabilities privately, as described in the organisation's [security policy](https://github.com/Zakath-Online/.github/blob/main/SECURITY.md).
