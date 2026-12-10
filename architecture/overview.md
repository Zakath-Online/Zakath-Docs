# Architecture overview

## Repositories and responsibilities

```mermaid
flowchart TB
  subgraph Knowledge
    M[Zakath-Methodologies<br/>specifications and review records]
  end
  subgraph Libraries
    E[Zakath-Engine<br/>calculateZakat]
    I[Zakath-Integrations<br/>price and FX providers]
  end
  subgraph Applications
    W[Zakath-Web<br/>zakath.online]
    P[Zakath-App<br/>app.zakath.online]
    A[Future API<br/>api.zakath.online]
  end
  M -- config as data --> E
  I -- quotes --> E
  E --> W
  E --> P
  E -.-> A
```

| Concern | Owner | Never owned by |
| --- | --- | --- |
| Religious rulings (rate, treatments, nisab, hawl) | Zakath-Methodologies | Any code repository |
| Arithmetic, validation and the breakdown | Zakath-Engine | Zakath-Web |
| Market data retrieval and validation | Zakath-Integrations | Zakath-Engine |
| Presentation, accessibility and content | Zakath-Web | Zakath-Engine |
| Accounts, stored data, hawl years and reminders | Zakath-App | Zakath-Web, Zakath-Engine |

## Life of a calculation

1. The user enters assets and liabilities in Zakath-Web. Values stay in the browser.
2. Zakath-Web maps the form to a `CalculationInput` with decimal strings.
3. Prices and exchange rates come from Zakath-Integrations providers. Each quote is timestamped and attributed.
4. Zakath-Engine applies the selected `MethodologyConfig`:
   - it converts currencies and checks how fresh each quote is;
   - it applies asset treatments and liability deductibility;
   - it compares net wealth with the nisab threshold;
   - it evaluates hawl.
5. The engine returns a status (`computed`, `below_nisab`, `hawl_not_complete` or `blocked`), the amount due where applicable, a full breakdown and the methodology's review status.
6. Zakath-Web renders the result and explains every line.

## Design guarantees

- **Fail closed.** Missing data or an unresolved ruling produces `blocked` with structured issues, never a guess.
- **Deterministic.** The same inputs always produce the same output, and every result records what it depended on.
- **Decimal-safe.** Money is handled as decimal strings, never as binary floating point.
- **Private.** Zakath-Web sends no financial data to a server. Zakath-App stores it encrypted, for signed-in users only ([ADR 0006](../decisions/0006-accounts-and-server-side-storage.md)).

See [ADR 0002](../decisions/0002-methodology-as-data.md), [ADR 0003](../decisions/0003-client-side-calculation.md) and the [threat model](threat-model.md).
