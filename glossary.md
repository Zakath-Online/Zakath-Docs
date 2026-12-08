# Glossary

This glossary explains how Zakath Online **software and documentation** use each term. It does not state rulings. Wherever a term depends on scholarly choices, the answer comes from a methodology in [Zakath-Methodologies](https://github.com/Zakath-Online/Zakath-Methodologies).

## Zakat terms

| Term | How the project uses it |
| --- | --- |
| **Zakat** | The obligatory annual alms that are one of the pillars of Islam. Spelled *Zakath* in the project's name. |
| **Nisab** | The minimum amount of wealth at which Zakat becomes due. The metal it is measured against, and the weight of that metal, are set by each methodology (`nisab` in the config). |
| **Hawl** | The period, commonly described as one lunar year, for which wealth must be held before Zakat is due. How the software decides whether hawl is complete is set by each methodology (`hawl` in the config). Today only user attestation is supported. |
| **Zakatable** | Counted towards Zakat under the selected methodology. Whether an asset category is zakatable, and in what proportion, is set by `assetTreatment`. |
| **Deductible liability** | A debt or obligation that the selected methodology allows to be subtracted before comparing wealth with nisab. Set by `liabilityTreatment`. |
| **Fiqh** | Islamic jurisprudence. Methodologies document positions from the fiqh of Zakat, with sources. |

## Project terms

| Term | Meaning |
| --- | --- |
| **Methodology** | A documented, versioned set of answers to the [question catalogue](https://github.com/Zakath-Online/Zakath-Methodologies/blob/main/questions/README.md). It is identified as `ZO-M-NNNN`. |
| **Specification** | The human-readable document describing a methodology, with reasoning, sources and worked examples. |
| **Methodology config** | The machine-readable form of a specification (`MethodologyConfig`) that Zakath-Engine applies. |
| **Review record** | The published record of a scholarly review of one version of a specification. |
| **Unresolved** | A treatment that a methodology has not yet settled. Any calculation that depends on it is blocked. |
| **Authoritative** | A result flag that is `true` only when the methodology used has the status `approved`. |
| **Synthetic fixture** | Test-only methodology values, chosen to exercise the engine. They are not statements about Zakat law. |

## Calculation statuses

| Status | Meaning |
| --- | --- |
| `computed` | Net zakatable wealth meets nisab and hawl is complete. An amount due is returned. |
| `below_nisab` | Net zakatable wealth is below the nisab threshold. |
| `hawl_not_complete` | The hawl requirement has not been met. |
| `blocked` | The engine cannot calculate safely, for example because of an unresolved treatment or a missing or stale price. Structured `issues` explain why. |

## Data terms

| Term | Meaning |
| --- | --- |
| **Quote** | A timestamped, attributed price or exchange rate from a provider. |
| **Stale** | Older than the maximum age allowed for that kind of quote. Stale quotes are rejected, never used silently. |
| **Decimal string** | A number written as a string, such as `"1234.56"`, used for all money values to avoid floating-point errors. |
| **Troy ounce** | 31.1034768 grams. The unit many markets quote precious metals in. |
