# Threat model and privacy

This page records what Zakath Online protects, the threats we design against and the controls in place today. Review it whenever a change sends data off the device, adds a third-party origin or introduces a server.

## Scope

The current preview of Zakath-Web at `zakath.online`, Zakath-Engine running in the browser, and the build and release pipeline of all repositories. A future API is out of scope until it has its own review (see [ADR 0003](../decisions/0003-client-side-calculation.md)).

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

## Reporting

Report suspected vulnerabilities privately, as described in the organisation's [security policy](https://github.com/Zakath-Online/.github/blob/main/SECURITY.md).
