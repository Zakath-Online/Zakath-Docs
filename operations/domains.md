# Domains and hosting

The project owns **zakath.online**. DNS is managed in Cloudflare. Addresses marked planned are reserved so that repositories and documentation can link to stable URLs.

| Address | Serves | Source repository | Status |
| --- | --- | --- | --- |
| `zakath.online` | Website and calculator | [Zakath-Web](https://github.com/Zakath-Online/Zakath-Web) | Live on Cloudflare Workers |
| `app.zakath.online` | Hawl, the signed-in app: saved holdings, hawl years, reminders, help | [Zakath-App](https://github.com/Zakath-Online/Zakath-App) | Planned on Cloudflare Workers |
| `admin.zakath.online` | Diwan, the admin portal: tickets, accounts, waitlist | [Zakath-Admin](https://github.com/Zakath-Online/Zakath-Admin) | Planned on Cloudflare Workers |
| `docs.zakath.online` | This handbook | [Zakath-Docs](https://github.com/Zakath-Online/Zakath-Docs) | Live on GitHub Pages (Actions deploy) |
| `docs.zakath.online/engine` | Engine documentation | [Zakath-Engine](https://github.com/Zakath-Online/Zakath-Engine) | Planned |
| `docs.zakath.online/integrations` | Integrations documentation | [Zakath-Integrations](https://github.com/Zakath-Online/Zakath-Integrations) | Planned |
| `methodology.zakath.online` | Published methodologies and review records | [Zakath-Methodologies](https://github.com/Zakath-Online/Zakath-Methodologies) | Planned |
| `api.zakath.online` | Possible hosted calculation API | Not yet created | Under consideration |

## Principles for hosting

- Prefer free or open-source-friendly hosting tiers. Paid services need agreement from the organisation owners.
- Use HTTPS everywhere, with HSTS once stable.
- No third-party analytics or trackers on any zakath.online property without a reviewed privacy design.
- Configuration and secrets live in the hosting provider's secret store, never in a repository.

## How each site is deployed

- **zakath.online**: Cloudflare Workers Builds deploys Zakath-Web on every merge to `main`, through the OpenNext adapter. `www` and the apex are Worker custom domains.
- **docs.zakath.online**: the `Pages` workflow in this repository builds the Jekyll site and deploys it with GitHub Actions. Changing the custom domain does not need a commit.

At the Cloudflare edge, HTTP redirects to HTTPS, and `www.zakath.online` redirects permanently (301) to `zakath.online`. GitHub enforces HTTPS on the docs site.

## Email

Cloudflare Email Routing forwards `hello@`, `security@` and `conduct@zakath.online` to the project inbox. The domain does not send mail. DMARC is in monitoring mode (`p=none`), with aggregate reports collected by Cloudflare DMARC Management.

## DNS records

| Host | Type | Value | Purpose |
| --- | --- | --- | --- |
| `zakath.online`, `www` | Worker custom domain | `zakath-web` Worker | Website, managed by Cloudflare |
| `docs` | CNAME, DNS only | `zakath-online.github.io` | GitHub Pages for this handbook |
| `zakath.online` | MX | `route1`, `route2`, `route3.mx.cloudflare.net` | Email Routing |
| `zakath.online` | TXT | `v=spf1 include:_spf.mx.cloudflare.net ~all` | SPF for Email Routing |
| `cf2024-1._domainkey` | TXT | Issued by Cloudflare | DKIM for Email Routing |
| `_dmarc` | TXT | `v=DMARC1; p=none; rua=…` | DMARC monitoring |
| `zakath.online` | CAA | Let's Encrypt, Google Trust Services, Sectigo and others | Certificate authorities allowed to issue |
| `_github-pages-challenge-Zakath-Online` | TXT | Issued by GitHub | Verifies the domain for GitHub Pages (verified) |
