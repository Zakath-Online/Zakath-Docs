---
permalink: /integrations
---

# Zakath-Integrations

This page is for developers who want to supply prices and exchange rates to the engine. It says what the package does and where its documentation lives.

[Zakath-Integrations](https://github.com/Zakath-Online/Zakath-Integrations) defines the provider interfaces for metal prices, exchange rates and security prices. Each external response is validated and normalised before it reaches [Zakath-Engine](https://github.com/Zakath-Online/Zakath-Engine), so the engine never depends on one vendor.

> **Development preview.** No external data provider has been selected. Only synthetic mock providers exist, and nothing in the repository fetches real market data.

## What it covers

- **Provider contracts** for gold, silver, currency and securities.
- **Validation and normalisation** of decimal strings, ISO currency codes and UTC timestamps.
- **Staleness checks**, so an old quote is never passed off as a current one.
- **Ordered fallback** across providers, with a timeout for each one.
- **Freshness-aware caching** of quotes.

## Documentation

| Page | What you will find |
| --- | --- |
| [Integration guide](https://github.com/Zakath-Online/Zakath-Integrations/blob/main/docs/integration-guide.md) | How to use the package |
| [Data contracts](https://github.com/Zakath-Online/Zakath-Integrations/blob/main/docs/data-contracts.md) | The shape of each quote |
| [Providers](https://github.com/Zakath-Online/Zakath-Integrations/blob/main/docs/providers.md) | The provider research and evaluation checklist |

See the [architecture overview](architecture/overview.md) for how the package fits with the other repositories.
