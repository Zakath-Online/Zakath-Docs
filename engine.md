---
permalink: /engine
---

# Zakath-Engine

This page is for developers who want to use or change the calculation engine. It says what the engine does and where its documentation lives.

[Zakath-Engine](https://github.com/Zakath-Online/Zakath-Engine) turns a user's declared wealth, liabilities and valuation data into a reproducible Zakat calculation. It has no religious rules of its own. Every ruling-dependent parameter, including the rate, the nisab basis and the treatment of each asset, comes from a methodology that is specified and reviewed in [Zakath-Methodologies](https://github.com/Zakath-Online/Zakath-Methodologies).

> **Development preview.** No methodology has completed scholarly review yet, so every result has `authoritative: false`. Do not use the engine to make religious decisions.

## What it guarantees

- **No assumed methodology.** Calling `calculateZakat(input, null)` returns `blocked`. There is no default.
- **No silent gaps.** A missing or stale valuation, an unresolved treatment or an undeclared hawl blocks the result and lists the issues.
- **Decimal-safe money.** Amounts go in and come out as decimal strings.
- **Reproducible results.** Each result records the engine version, the methodology version and every rate and price used.

## Documentation

| Page | What you will find |
| --- | --- |
| [Architecture](https://github.com/Zakath-Online/Zakath-Engine/blob/main/docs/architecture.md) | How the engine is structured |
| [Calculation flow](https://github.com/Zakath-Online/Zakath-Engine/blob/main/docs/calculation-flow.md) | The steps from input to result |
| [Methodology model](https://github.com/Zakath-Online/Zakath-Engine/blob/main/docs/methodology-model.md) | What a methodology configures |
| [Issue codes](https://github.com/Zakath-Online/Zakath-Engine/blob/main/docs/issue-codes.md) | The reasons a calculation can be blocked |

See the [architecture overview](architecture/overview.md) for how the engine fits with the other repositories.
