# Domains and hosting

The project owns **zakath.online**. Hosting has not been set up yet. The addresses below are reserved so that repositories and documentation can link to stable URLs.

| Address | Serves | Source repository | Status |
| --- | --- | --- | --- |
| `zakath.online` | Website and calculator | [Zakath-Web](https://github.com/Zakath-Online/Zakath-Web) | Planned |
| `docs.zakath.online` | This handbook | [Zakath-Docs](https://github.com/Zakath-Online/Zakath-Docs) | GitHub Pages, awaiting DNS |
| `docs.zakath.online/engine` | Engine documentation | [Zakath-Engine](https://github.com/Zakath-Online/Zakath-Engine) | Planned |
| `docs.zakath.online/integrations` | Integrations documentation | [Zakath-Integrations](https://github.com/Zakath-Online/Zakath-Integrations) | Planned |
| `methodology.zakath.online` | Published methodologies and review records | [Zakath-Methodologies](https://github.com/Zakath-Online/Zakath-Methodologies) | Planned |
| `api.zakath.online` | Possible hosted calculation API | Not yet created | Under consideration |

## Principles for hosting

- Prefer free or open-source-friendly hosting tiers. Paid services need agreement from the organisation owners.
- Use HTTPS everywhere, with HSTS once stable.
- No third-party analytics or trackers on any zakath.online property without a reviewed privacy design.
- Configuration and secrets live in the hosting provider's secret store, never in a repository.

## DNS records

| Host | Type | Value | Purpose |
| --- | --- | --- | --- |
| `docs` | CNAME | `zakath-online.github.io` | GitHub Pages for this handbook |
| `_github-pages-challenge-zakath-online` | TXT | Issued by GitHub | Verifies the domain for GitHub Pages |
| `_gh-zakath-online-o` | TXT | Issued by GitHub | Verifies the domain for the organisation |
