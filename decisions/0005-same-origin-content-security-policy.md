# 0005: Same-origin Content-Security-Policy

- **Status:** Accepted
- **Date:** 2026-12-09

## Context

Users enter personal financial data into Zakath-Web. [ADR 0003](0003-client-side-calculation.md) keeps that data in the browser, but any script that runs on the page can read it. Third-party scripts, injected markup or a framing site could therefore leak it without any server being involved.

## Decision

Zakath-Web sends a Content-Security-Policy that allows resources from its own origin only: no third-party scripts, styles, fonts, images or connections. Plugins, framing by other sites and form submission elsewhere are blocked. Production builds also send HSTS and `upgrade-insecure-requests`.

Inline scripts and styles are allowed for now, because the framework emits them. Development builds additionally allow `'unsafe-eval'` and WebSocket connections for hot reload.

The policy lives in `src/config/security-headers.ts` in Zakath-Web, with unit tests.

## Consequences

- Analytics, embedded widgets and fonts from content delivery networks cannot be added without changing the policy. That change is deliberate and reviewed.
- A live price provider called from the browser needs its origin added to `connect-src`, together with an update to the [threat model](../architecture/threat-model.md).
- Replacing inline allowances with nonces would tighten the policy further, at the cost of dynamic rendering for every page.
