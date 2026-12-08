# Writing style guide

This guide is for anyone writing documentation, READMEs, user interface text or pull request descriptions for Zakath Online. Following it keeps pages consistent across repositories, and keeps the project honest about what it does and does not claim.

## Voice

- Write in plain British English: "organisation", "normalise", "licence" (noun).
- Use short sentences and the active voice. Address the reader as "you".
- Say who a page is for and what they can do after reading it.
- Prefer concrete statements to adjectives. "Blocks when a price is older than 24 hours" beats "robust".

## Religious content

The software explains calculations. It does not issue rulings.

- Never state a ruling in documentation, code comments or UI text. Rulings, with their sources, belong in [Zakath-Methodologies](https://github.com/Zakath-Online/Zakath-Methodologies) and must meet its source standards.
- When a question is open, say so and point to the methodology question that tracks it, for example "awaiting scholarly review (Q-A-04)".
- Do not attribute a view to a scholar, school or institution without a citation. Do not imply endorsement.
- Example and test values must be labelled as illustrative or synthetic, so no one mistakes them for guidance.

## Terms

| Write                       | Not                        | Notes                                                           |
| --------------------------- | -------------------------- | --------------------------------------------------------------- |
| Zakat                       | zakat, Zakah, Zakath       | _Zakath_ only in the project's and repositories' names.         |
| nisab, hawl                 | Nisab, Hawl (mid-sentence) | Lower case in running text; see the [glossary](../glossary.md). |
| methodology                 | preset, rule set           | A versioned, reviewed configuration; see the glossary.          |
| development preview         | beta, MVP                  | The status label used across the project.                       |
| `computed`, `blocked`, etc. | "success", "error"         | Use the engine's status names in code formatting.               |

## Numbers, money and dates

- Show currency with its ISO 4217 code: `LKR 150,000.00`, `USD 40`.
- In code and configuration, amounts are decimal strings (`"250.50"`), never floating-point numbers.
- Write dates as `YYYY-MM-DD` and timestamps in ISO 8601 with a timezone.
- Do not present example prices as market data.

## Markdown

- Headings use sentence case, and each page has one top-level heading.
- Code blocks declare a language (`bash`, `ts`, `json`, `text`).
- Use relative links within a repository and full URLs across repositories. Link text describes the destination; never "click here".
- Write email addresses as `mailto:` links, not bare text.
- Give every image meaningful alt text, or empty alt text if it is decorative.
- Use tables for reference data and Mermaid diagrams for flows. Keep diagrams small enough to read on a phone.

## Interface text

- Lead with what the user can do. Put caveats next to the result they qualify.
- Error messages say what went wrong and how to fix it, without blaming the user.
- Never show a result from an unapproved methodology without the preview notice.

## Pull requests and commits

- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/), for example `docs(glossary): define hawl`.
- A pull request description says what changed, why, and how it was checked. State plainly anything that was not checked.

## Checks

Pages must pass markdownlint and the link check described in [CONTRIBUTING.md](../CONTRIBUTING.md).
