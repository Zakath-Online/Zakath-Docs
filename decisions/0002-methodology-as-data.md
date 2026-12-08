# 0002: Methodologies are data, not code

- **Status:** Accepted
- **Date:** 2026-12-09

## Context

Zakat calculations depend on scholarly choices: the rate, which assets count, which liabilities are deductible, the nisab basis and how hawl is handled. Encoding those choices directly in code hides them from users and reviewers, and it invites developers to make religious decisions.

## Decision

Zakath-Engine contains no ruling-dependent values. Every such value comes from a `MethodologyConfig` that mirrors a specification in Zakath-Methodologies. Any area a methodology leaves unresolved blocks dependent calculations. Results are marked authoritative only when the methodology's status is `approved`.

## Consequences

- Scholars can review a methodology without reading code.
- Several methodologies can coexist and be compared.
- Until a methodology is approved, the software can demonstrate its mechanics but cannot produce authoritative results.
