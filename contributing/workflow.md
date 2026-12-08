# Contributing workflow

## Fork-based pull requests

All changes reach the organisation repositories through pull requests from forks.

```mermaid
sequenceDiagram
  participant L as Local clone
  participant F as Your fork (origin)
  participant U as Zakath-Online (upstream)
  L->>L: git switch -c feat/my-change
  L->>F: git push -u origin feat/my-change
  F->>U: Pull request to main
  U->>U: CI, review, merge
  U->>L: git pull upstream main
  L->>F: git push origin main
```

## Branch names

| Prefix | Use |
| --- | --- |
| `feat/` | New functionality |
| `fix/` | Bug fixes |
| `docs/` | Documentation only |
| `refactor/` | Code changes without behaviour change |
| `chore/`, `ci/` | Tooling, dependencies and workflows |

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
feat(calculator): add receivables category
fix(engine): reject negative exchange rates
docs: explain hawl attestation
```

Keep each commit focused on one logical change. It makes review and history easier to follow.

## Pull requests

- Fill in the pull request template, including the integrity checklist.
- CI must pass, and all review threads must be resolved.
- `main` is protected: no direct pushes, no force pushes and no branch deletion.
- Maintainers merge with a merge commit, which preserves your commit history.

## Keeping your fork current

```bash
git switch main
git pull upstream main
git push origin main
```
