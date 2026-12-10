# 0003: Calculate on the client by default

- **Status:** Accepted; amended by [0006](0006-accounts-and-server-side-storage.md) for Zakath-App
- **Date:** 2026-12-09

## Context

Zakat inputs are sensitive personal financial data. Sending them to a server creates privacy, security and compliance obligations.

## Decision

Zakath-Web runs Zakath-Engine in the browser. The UI depends only on a `CalculationService` interface, so a hosted implementation could be added later after its own privacy review.

## Consequences

- No financial data leaves the user's device in the current architecture.
- The engine must stay small, dependency-light and deterministic enough to run in browsers.
- Any future API (for example at `api.zakath.online`) needs a separate privacy and threat-model review.
