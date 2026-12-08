# Getting started

This guide sets up a local workspace containing every Zakath Online repository.

## Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| Git | 2.40 or newer | |
| Node.js | 26 | Each code repository has an `.nvmrc` file |
| pnpm | 12 | `npm install -g pnpm` |
| GitHub CLI | Optional | Makes forking and pull requests easier |

## 1. Fork and clone

Contributions go through your fork. Replace `<you>` with your GitHub username:

```bash
mkdir Zakath-Online && cd Zakath-Online
for repo in Zakath-Engine Zakath-Web Zakath-Integrations Zakath-Methodologies Zakath-Docs; do
  gh repo fork "Zakath-Online/$repo" --clone --remote
done
```

`gh repo fork --remote` sets `origin` to your fork and `upstream` to the organisation repository. Without the GitHub CLI, fork on github.com and then run `git remote add upstream https://github.com/Zakath-Online/<Repo>.git`.

## 2. Install and check

```bash
cd Zakath-Engine && pnpm install && pnpm check && cd ..
cd Zakath-Integrations && pnpm install && pnpm check && cd ..
cd Zakath-Web && pnpm install && pnpm check && cd ..
```

`pnpm check` runs type checking, linting, formatting checks, tests and a build, exactly as CI does.

## 3. Run the website

```bash
cd Zakath-Web
pnpm dev
```

Open <http://localhost:3000>. No environment variables or secrets are required.

## 4. Try the engine directly

```bash
cd Zakath-Engine
pnpm example
```

## Troubleshooting

- **"Invalid hook call" in Zakath-Web tests on Windows.** If you renamed a folder only by changing its letter case, the pnpm links in `node_modules` may still point to the old path. Run `pnpm install --force`.
- **pnpm refuses a freshly published package.** The workspaces enforce a minimum release age as a supply-chain safeguard. Wait, or pin the previous version.
