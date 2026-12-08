# Contributing to Zakath-Docs

Thank you for improving the documentation. Please also read the [organisation contributing guide](https://github.com/Zakath-Online/.github/blob/main/CONTRIBUTING.md).

## Guidelines

- **Audience first.** Say who a page is for, and what they will be able to do after reading it.
- **Plain British English.** Short sentences, active voice and descriptive link text.
- **Accurate and current.** Check commands and paths against the repository they describe. Link to source files rather than copying large blocks.
- **No religious rulings.** Explain how the software works. Rulings and their sources belong in [Zakath-Methodologies](https://github.com/Zakath-Online/Zakath-Methodologies).
- **Headings** use sentence case. Code blocks declare a language.

The [writing style guide](contributing/style-guide.md) covers these in more detail.

## Adding an Architecture Decision Record

Copy [decisions/template.md](decisions/template.md) to the next number, for example `decisions/0005-short-title.md`, and add it to the index in [decisions/README.md](decisions/README.md).

## Checks

CI runs markdownlint and a link check. Run them locally with:

```bash
pnpm dlx markdownlint-cli2 "**/*.md"
```
