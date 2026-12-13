# ZakathCalc prototypes

This page records the three personal repositories that came before Zakath Online: what they contained, how their calculation worked, what was wrong with it, and what the current projects took from them. It is for contributors who want to know where the project came from, or why the current design makes the choices it does.

The repositories have been deleted. Everything worth keeping from them is on this page or on the two archived records it links to.

> **Not guidance.** Every rule below describes what the prototype code did. None of it is a ruling. Current rulings, with sources, live in [Zakath-Methodologies](https://github.com/Zakath-Online/Zakath-Methodologies), and the current calculation lives in [Zakath-Engine](https://github.com/Zakath-Online/Zakath-Engine). All amounts on this page are synthetic.

## The three repositories

| Repository | Created | Visibility | Hosting | What it was |
| --- | --- | --- | --- | --- |
| `saadmaz/zakath-calculator` | 2026-04-01 | Private | None | Empty. Created as a placeholder and never used. |
| `saadmaz/zakath` | 2026-04-01 | Private | `v0-zakath-calculator.vercel.app` | The first prototype, generated with v0 and kept in sync with the v0 project. Package name was still `my-project`. Holds the [technical audit](zakathcalc-technical-audit.md) and [screens guide](zakathcalc-screens.md) added on 2026-10-23. |
| `saadmaz/zakath-calc` | 2026-10-21 | Public | `zakath-calc.vercel.app` | A cleaned-up copy of `zakath`, published as **ZakathCalc**. Same app, renamed package, one engine fix, a full README. |

### Timeline

| Date | Event |
| --- | --- |
| 2026-04-01 | `zakath` created from v0 ("Initial commit from v0"); `zakath-calculator` created empty |
| 2026-04-09 to 2026-04-27 | README edits in `zakath` |
| 2026-10-21 | `zakath-calc` published as ZakathCalc, with the stock-total fix |
| 2026-10-22 | Technical audit run against `zakath` |
| 2026-10-23 | Audit and screens guide committed to `zakath` |
| 2026-12-08 | Zakath Online organisation repositories created, replacing the prototypes |

### Differences between `zakath` and `zakath-calc`

The two apps share every component. The differences are:

| Area | `zakath` | `zakath-calc` |
| --- | --- | --- |
| Stock totals (`lib/zakath-engine.ts`, line 244) | `assetTotals.stocks += asset.value` (full ETF value counted) | `assetTotals.stocks += zakatableValue` (30% ETF proxy counted) |
| `next.config.mjs` | `typescript.ignoreBuildErrors: true` | Type errors fail the build; Turbopack root set |
| `package.json` | Name `my-project`, Next.js 16.2.0, `lint` script | Name `zakath-calc`, Next.js 16.4.2, `typecheck` script |
| `app/layout.tsx` | `generator: 'v0.app'` metadata | Generator tag removed |
| Docs | Technical audit and screens guide | Full README |
| Extras | v0 placeholder images, duplicate `styles/globals.css` | Removed |

## What the app did

ZakathCalc was a single-page, browser-only Zakat calculator. It had no account, no backend and no database: all data was saved to the browser's `localStorage` under the key `zakath-calculator-storage`.

| Screen | What the user could do |
| --- | --- |
| Onboarding | Pick a currency and school of thought, set a hawl start date, and choose the gold or silver nisab |
| Dashboard | See the nisab status, quick totals, a breakdown chart, a "due soon" banner (30 days or less) and recent payments |
| Assets | Add, edit and delete assets in seven categories, and liabilities due within the year |
| Calculate | See the full calculation, a per-category breakdown, print it, and mark Zakat as paid |
| History | List past payments marked as paid |
| Settings | Change currency, school of thought, nisab basis, hawl date, and the gold and silver prices |

The full walkthrough is in the [screens guide](zakathcalc-screens.md).

### Technology

- Next.js 16 (App Router) with React 19 and TypeScript
- Tailwind CSS v4 and shadcn/ui (Radix UI): 57 UI components installed, about 10 used
- Zustand with the `persist` middleware for state
- Recharts for the dashboard chart
- `@vercel/analytics`
- No tests, no CI, and in `zakath` a broken lint script

### Source layout

```text
app/                 layout, page and global styles
components/
  app-shell.tsx      header, navigation and screen switching (no routes)
  onboarding/        three-step first-run setup
  dashboard/         nisab card, quick stats, recent calculations, chart
  assets/            asset form, asset list, assets and liabilities managers
  calculator/        calculation page and breakdown
  history/           payments marked as paid
  settings/          currency, school, nisab, hawl date, prices
  ui/                shadcn/ui
hooks/               use-mobile, use-toast
lib/
  zakath-engine.ts   calculation (pure functions)
  zakath-store.ts    Zustand store and persistence
  hijri.ts           Hijri date and hawl helpers
```

## How the calculation worked

### Constants

| Constant | Value | Meaning in the prototype |
| --- | --- | --- |
| `GOLD_NISAB_GRAMS` | 87.48 | Grams of gold for the gold nisab |
| `SILVER_NISAB_GRAMS` | 612.36 | Grams of silver for the silver nisab |
| `ZAKATH_RATE` | 0.025 | 2.5% |
| `LUNAR_YEAR_DAYS` | 354 | Length of a hawl, in days |
| `STOCK_ETF_PROXY` | 0.3 | Share of an ETF's value treated as zakatable |

### Default market data

Prices and exchange rates were hardcoded in `lib/zakath-store.ts` and never fetched. The user could edit prices in Settings, but the edits were not persisted, so they reset on reload.

| Item | Default |
| --- | --- |
| Gold | USD 75.50 per gram |
| Silver | USD 0.95 per gram |
| FX from USD | LKR 320, GBP 0.79, EUR 0.92, AED 3.67, SAR 3.75, MYR 4.7, PKR 278, INR 83, BDT 110, IDR 15,800 |

### Flow

```mermaid
flowchart TD
  A[Assets, liabilities, settings in localStorage] --> B[calculateZakath in the store]
  P[Hardcoded prices and FX] --> B
  B --> N[Nisab: grams x price x FX rate]
  B --> T[Per-asset zakatable value]
  T --> W[Total zakatable wealth]
  W --> L[Minus liabilities due within the year]
  L --> C{Net wealth at or above nisab?}
  N --> C
  C -- yes --> D[Due = net wealth x 2.5%]
  C -- no --> Z[Due = 0]
```

The calculation ran when the Calculate screen opened, and when the Dashboard opened or the number of assets changed.

### Steps

1. **Nisab.** `gold = 87.48 × goldPerGram × rate` and `silver = 612.36 × silverPerGram × rate`, where `rate = fxRates["USD_" + currency]`, or 1 if the key was missing. With the defaults, the silver nisab was USD 581.74 and the gold nisab USD 6,604.74.
2. **Threshold.** Silver by default; gold if the user chose it.
3. **Per-asset value.** Each asset marked "Include in calculation" was valued using the table below. Excluded assets were skipped.
4. **Total.** The sum of every category total.
5. **Liabilities.** Every liability marked "due within the year" was deducted in full. Others were ignored.
6. **Net wealth** = total − liabilities.
7. **Above nisab** if net wealth ≥ threshold.
8. **Hawl met** if 354 or more days had passed since the hawl date.
9. **Due** = net wealth × 2.5% if above nisab, otherwise 0. The hawl result was shown but **not used**.

### Per-asset rules

| Category | Zakatable value in the prototype |
| --- | --- |
| Cash | Full balance |
| Gold, silver | Weight × price per gram in USD, or the value entered if no weight was given |
| Stocks | Full market value |
| ETFs and funds | 30% of market value (in `zakath`, the total still counted 100%; see the differences table) |
| Property held to rent | `max(0, monthly rent × 12 − annual expenses)`; the property's value was not counted |
| Property held for trade | Full market value |
| Personal property | 0 |
| Business | `max(0, (current assets − business debts) × ownership% / 100)`; ownership defaulted to 100% |
| Other | Full value (the form had no way to create one) |

The breakdown shown per category was each category's zakatable value × 2.5%, calculated before liabilities and before the nisab check.

### Worked example

Synthetic values. Currency USD, silver nisab (USD 581.74), default prices.

| Item | Input | Zakatable value (`zakath-calc`) | Zakatable value (`zakath`) |
| --- | --- | --- | --- |
| Cash | USD 5,000 | 5,000.00 | 5,000.00 |
| Gold | 20 g | 1,510.00 | 1,510.00 |
| ETF | USD 10,000 | 3,000.00 | 10,000.00 |
| Rental property | USD 1,000 a month, USD 4,000 annual expenses | 8,000.00 | 8,000.00 |
| Business | USD 20,000 current assets, USD 5,000 debts, 50% owned | 7,500.00 | 7,500.00 |
| **Total** | | **25,010.00** | **32,010.00** |
| Liabilities due within the year | | −2,000.00 | −2,000.00 |
| **Net wealth** | | **23,010.00** | **30,010.00** |
| **Zakat due** (× 2.5%) | | **USD 575.25** | **USD 750.25** |
| Sum of the per-category breakdown | | USD 625.25 | USD 625.25 |

The last row shows two of the confirmed bugs. The breakdown never matched the amount due, because it ignored liabilities. And in `zakath` the ETF proxy changed the breakdown but not the amount due.

### Hawl and Hijri dates

- `isHawlMet` returned true once 354 days had passed since the hawl date, and stayed true forever.
- The next hawl anniversary was found by adding 354 days until the date was in the future.
- `gregorianToHijri` divided the days since 622-07-19 by 354 with no leap-year handling. The audit measured it as 1.5 to 2 years wrong for current dates.
- The modern replacement is the built-in `Intl.DateTimeFormat('en-u-ca-islamic-umalqura')`.

### School of thought

The app asked for a school of thought (Hanafi, Shafi'i, Maliki or Hanbali) and stored it, but no code read it. The Settings text claiming it "affects scholarly notes shown" was wrong. Questions that differ between schools were not modelled: personal jewellery, combining gold and silver for nisab, how debts are deducted, and stocks.

## Known problems

The [technical audit](zakathcalc-technical-audit.md) confirmed each of these by running the engine against test inputs.

| # | Problem | Effect |
| --- | --- | --- |
| 1 | Gold and silver by weight were valued in USD, but nisab was converted to the user's currency | In LKR, a 20 g gold asset counted as 1,510 "LKR" instead of about LKR 483,200 |
| 2 | Amount due ignored the hawl | Zakat shown as due before a lunar year had passed |
| 3 | `isHawlMet` never reset after the first 354 days | Every later year counted as complete |
| 4 | Breakdown did not sum to the amount due, and showed amounts below nisab | Confusing, contradictory figures |
| 5 | Price edits were not persisted | Settings reset on every reload |
| 6 | Prices and FX were hardcoded and never fetched | Every result used stale data |
| 7 | A missing FX key silently used a rate of 1 | Wrong nisab with no warning |
| 8 | Marking as paid stored no amount and had no duplicate guard | Unreliable history |
| 9 | Dates came back from storage as strings, typed as `Date` | Latent type errors |
| 10 | Rental used rent × 12 − expenses, not income actually held | Counted money that may have been spent |
| 11 | Stocks always 100%; ETF proxy did not reach the amount due in `zakath` | Fixed in `zakath-calc` for the total only |
| 12 | `formatCurrency` hardcoded to `en-US` | Wrong separators for many users |
| 13 | Changing currency relabelled amounts instead of converting them | USD 1,000 became "LKR 1,000" |
| 14 | Timezone off-by-one in date handling | Countdown a day out in some zones |
| 15 | No tests, no CI, broken lint, type errors ignored in `zakath` builds | No safety net |

## What Zakath Online took from the prototypes

| Prototype problem | Current answer |
| --- | --- |
| Rulings hardcoded in TypeScript (rate, nisab grams, ETF proxy) | Methodology as versioned, reviewed data ([ADR 0002](../decisions/0002-methodology-as-data.md)) |
| Floating-point money | Decimal strings in the engine, per the [style guide](../contributing/style-guide.md) |
| Hardcoded prices and FX, silent fallback to 1 | [Zakath-Integrations](https://github.com/Zakath-Online/Zakath-Integrations) with validated provider quotes; the engine blocks on stale or missing data |
| Hawl displayed but not applied | Hawl years modelled in [Zakath-App](https://github.com/Zakath-Online/Zakath-App) |
| School of thought stored but unused | Differences tracked as methodology questions awaiting review |
| Browser-only storage | Kept for the anonymous calculator ([ADR 0003](../decisions/0003-client-side-calculation.md)); optional accounts added ([ADR 0006](../decisions/0006-accounts-and-server-side-storage.md)) |
| No tests or CI | CI, CodeQL and tests in every code repository |

## Appendix A: engine source

`lib/zakath-engine.ts` from `zakath-calc`, preserved for reference. In `zakath`, line 244 read `assetTotals.stocks += asset.value`.

<details>
<summary>Show lib/zakath-engine.ts (333 lines)</summary>

```ts
// Zakath Calculation Engine
// Based on Islamic jurisprudence standards

// Constants
export const GOLD_NISAB_GRAMS = 87.48 // grams of gold
export const SILVER_NISAB_GRAMS = 612.36 // grams of silver
export const ZAKATH_RATE = 0.025 // 2.5%
export const LUNAR_YEAR_DAYS = 354 // Hawl duration
export const STOCK_ETF_PROXY = 0.3 // 30% of ETF value is zakatable

// Asset Types
export type AssetType =
  | "cash"
  | "gold"
  | "silver"
  | "stocks"
  | "rental"
  | "business"
  | "other"

export type PropertyType = "rental" | "trade" | "personal"

export interface Asset {
  id: string
  type: AssetType
  label: string
  value: number
  unit: string
  isZakatable: boolean
  lastUpdated: Date
  // For gold/silver
  weightInGrams?: number
  // For stocks
  isETF?: boolean
  // For property
  propertyType?: PropertyType
  monthlyRent?: number
  annualExpenses?: number
  // For business
  currentAssets?: number
  businessDebts?: number
  ownershipPercentage?: number
}

export interface Liability {
  id: string
  label: string
  amount: number
  dueWithinYear: boolean
}

export interface MetalPrices {
  goldPerGram: number
  silverPerGram: number
  currency: string
  updatedAt: Date
}

export interface FXRates {
  [key: string]: number
}

export interface ZakathBreakdown {
  cash: number
  gold: number
  silver: number
  stocks: number
  rental: number
  business: number
  other: number
}

export interface ZakathCalculation {
  date: Date
  nisabGold: number
  nisabSilver: number
  nisabUsed: "gold" | "silver"
  nisabThreshold: number
  totalZakatableWealth: number
  totalLiabilities: number
  netWealth: number
  zakathDue: number
  breakdown: ZakathBreakdown
  hawlMet: boolean
  isAboveNisab: boolean
  assetTotals: ZakathBreakdown
}

export interface UserSettings {
  currency: string
  madhab: "hanafi" | "shafii" | "maliki" | "hanbali"
  hawlDate: Date | null
  useGoldNisab: boolean
}

// Calculate nisab thresholds in user's currency
export function calculateNisab(
  metalPrices: MetalPrices,
  currency: string,
  fxRates: FXRates
): { gold: number; silver: number } {
  const rate = fxRates[`${metalPrices.currency}_${currency}`] || 1

  return {
    gold: GOLD_NISAB_GRAMS * metalPrices.goldPerGram * rate,
    silver: SILVER_NISAB_GRAMS * metalPrices.silverPerGram * rate,
  }
}

// Calculate zakatable value for gold/silver assets
export function calculateMetalValue(
  weightInGrams: number,
  pricePerGram: number
): number {
  return weightInGrams * pricePerGram
}

// Calculate zakatable value for stocks
export function calculateStockValue(
  marketValue: number,
  isETF: boolean
): number {
  // ETFs use 30% proxy approach
  // Individual stocks are fully zakatable
  return isETF ? marketValue * STOCK_ETF_PROXY : marketValue
}

// Calculate zakatable value for rental property
// Zakath is on net rental income only (not property value)
export function calculateRentalPropertyValue(
  monthlyRent: number,
  annualExpenses: number
): number {
  const annualRent = monthlyRent * 12
  const netIncome = annualRent - annualExpenses
  return Math.max(0, netIncome)
}

// Calculate zakatable value for trade property
// Zakath is on full market value
export function calculateTradePropertyValue(marketValue: number): number {
  return marketValue
}

// Calculate zakatable value for business assets
export function calculateBusinessValue(
  currentAssets: number,
  businessDebts: number,
  ownershipPercentage: number = 100
): number {
  const netAssets = currentAssets - businessDebts
  return Math.max(0, netAssets * (ownershipPercentage / 100))
}

// Calculate days until hawl anniversary
export function calculateDaysUntilHawl(hawlDate: Date): number {
  const now = new Date()
  const nextHawl = new Date(hawlDate)

  // Adjust to next occurrence
  while (nextHawl <= now) {
    nextHawl.setDate(nextHawl.getDate() + LUNAR_YEAR_DAYS)
  }

  const diffTime = nextHawl.getTime() - now.getTime()
  return Math.ceil(diffTime / (1000 * 60 * 60 * 24))
}

// Check if hawl has been met (wealth above nisab for full lunar year)
export function isHawlMet(hawlDate: Date | null): boolean {
  if (!hawlDate) return false

  const now = new Date()
  const hawlStart = new Date(hawlDate)
  const diffTime = now.getTime() - hawlStart.getTime()
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24))

  return diffDays >= LUNAR_YEAR_DAYS
}

// Main calculation function
export function calculateZakath(
  assets: Asset[],
  liabilities: Liability[],
  metalPrices: MetalPrices,
  settings: UserSettings,
  fxRates: FXRates
): ZakathCalculation {
  const nisab = calculateNisab(metalPrices, settings.currency, fxRates)

  // Use silver nisab by default (more inclusive) unless user prefers gold
  const nisabUsed = settings.useGoldNisab ? "gold" : "silver"
  const nisabThreshold = settings.useGoldNisab ? nisab.gold : nisab.silver

  // Calculate totals by asset type
  const assetTotals: ZakathBreakdown = {
    cash: 0,
    gold: 0,
    silver: 0,
    stocks: 0,
    rental: 0,
    business: 0,
    other: 0,
  }

  const breakdown: ZakathBreakdown = {
    cash: 0,
    gold: 0,
    silver: 0,
    stocks: 0,
    rental: 0,
    business: 0,
    other: 0,
  }

  // Process each asset
  assets.forEach((asset) => {
    if (!asset.isZakatable) return

    let zakatableValue = 0

    switch (asset.type) {
      case "cash":
        zakatableValue = asset.value
        assetTotals.cash += asset.value
        break

      case "gold":
        zakatableValue = asset.weightInGrams
          ? calculateMetalValue(asset.weightInGrams, metalPrices.goldPerGram)
          : asset.value
        assetTotals.gold += zakatableValue
        break

      case "silver":
        zakatableValue = asset.weightInGrams
          ? calculateMetalValue(asset.weightInGrams, metalPrices.silverPerGram)
          : asset.value
        assetTotals.silver += zakatableValue
        break

      case "stocks":
        zakatableValue = calculateStockValue(asset.value, asset.isETF || false)
        assetTotals.stocks += zakatableValue
        break

      case "rental":
        if (asset.propertyType === "trade") {
          zakatableValue = calculateTradePropertyValue(asset.value)
        } else if (asset.propertyType === "rental") {
          zakatableValue = calculateRentalPropertyValue(
            asset.monthlyRent || 0,
            asset.annualExpenses || 0
          )
        }
        assetTotals.rental += zakatableValue
        break

      case "business":
        zakatableValue = calculateBusinessValue(
          asset.currentAssets || asset.value,
          asset.businessDebts || 0,
          asset.ownershipPercentage || 100
        )
        assetTotals.business += zakatableValue
        break

      case "other":
        zakatableValue = asset.value
        assetTotals.other += asset.value
        break
    }

    breakdown[asset.type] += zakatableValue * ZAKATH_RATE
  })

  // Calculate total zakatable wealth
  const totalZakatableWealth = Object.values(assetTotals).reduce(
    (sum, val) => sum + val,
    0
  )

  // Calculate deductible liabilities (only those due within the year)
  const totalLiabilities = liabilities
    .filter((l) => l.dueWithinYear)
    .reduce((sum, l) => sum + l.amount, 0)

  // Net wealth for zakath calculation
  const netWealth = totalZakatableWealth - totalLiabilities

  // Check if above nisab
  const isAboveNisab = netWealth >= nisabThreshold

  // Check hawl
  const hawlMet = isHawlMet(settings.hawlDate)

  // Calculate zakath due (only if above nisab)
  const zakathDue = isAboveNisab ? netWealth * ZAKATH_RATE : 0

  return {
    date: new Date(),
    nisabGold: nisab.gold,
    nisabSilver: nisab.silver,
    nisabUsed,
    nisabThreshold,
    totalZakatableWealth,
    totalLiabilities,
    netWealth,
    zakathDue,
    breakdown,
    hawlMet,
    isAboveNisab,
    assetTotals,
  }
}

// Format currency
export function formatCurrency(
  amount: number,
  currency: string = "USD"
): string {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency,
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  }).format(amount)
}

// Generate unique ID
export function generateId(): string {
  return Math.random().toString(36).substring(2, 15)
}
```

</details>

## Appendix B: Hijri helper source

<details>
<summary>Show lib/hijri.ts (110 lines)</summary>

```ts
// Hijri Calendar Utilities for Hawl Tracking

const LUNAR_MONTH_DAYS = 29.530588853 // Average lunar month
const LUNAR_YEAR_DAYS = 354 // Approximately 12 lunar months

// Hijri month names
export const HIJRI_MONTHS = [
  "Muharram",
  "Safar",
  "Rabi' al-Awwal",
  "Rabi' al-Thani",
  "Jumada al-Awwal",
  "Jumada al-Thani",
  "Rajab",
  "Sha'ban",
  "Ramadan",
  "Shawwal",
  "Dhu al-Qi'dah",
  "Dhu al-Hijjah",
]

// Simple Hijri date conversion (approximation)
// For production, use a proper library like hijri-date
export function gregorianToHijri(date: Date): {
  year: number
  month: number
  day: number
} {
  // Reference point: 1 Muharram 1 AH = July 16, 622 CE (Julian)
  const HIJRI_EPOCH = new Date(622, 6, 19).getTime() // July 19, 622 CE (Gregorian)

  const diffMs = date.getTime() - HIJRI_EPOCH
  const diffDays = diffMs / (1000 * 60 * 60 * 24)

  // Calculate Hijri year (approximate)
  const hijriYear = Math.floor(diffDays / LUNAR_YEAR_DAYS) + 1

  // Calculate day of Hijri year
  const dayOfYear = Math.floor(diffDays % LUNAR_YEAR_DAYS)

  // Calculate month and day
  const month = Math.floor(dayOfYear / LUNAR_MONTH_DAYS)
  const day = Math.floor(dayOfYear % LUNAR_MONTH_DAYS) + 1

  return {
    year: hijriYear,
    month: Math.min(month, 11), // 0-indexed, max 11
    day: Math.min(day, 30), // max 30 days
  }
}

// Format Hijri date
export function formatHijriDate(date: Date): string {
  const hijri = gregorianToHijri(date)
  return `${hijri.day} ${HIJRI_MONTHS[hijri.month]} ${hijri.year} AH`
}

// Get next hawl anniversary from a start date
export function getNextHawlDate(hawlStartDate: Date): Date {
  const now = new Date()
  const nextHawl = new Date(hawlStartDate)

  // Keep adding lunar years until we're in the future
  while (nextHawl <= now) {
    nextHawl.setDate(nextHawl.getDate() + LUNAR_YEAR_DAYS)
  }

  return nextHawl
}

// Calculate days remaining until hawl
export function getDaysUntilHawl(hawlStartDate: Date): number {
  const nextHawl = getNextHawlDate(hawlStartDate)
  const now = new Date()

  const diffMs = nextHawl.getTime() - now.getTime()
  return Math.ceil(diffMs / (1000 * 60 * 60 * 24))
}

// Calculate progress percentage through current hawl period
export function getHawlProgress(hawlStartDate: Date): number {
  const now = new Date()
  const nextHawl = getNextHawlDate(hawlStartDate)
  const prevHawl = new Date(nextHawl)
  prevHawl.setDate(prevHawl.getDate() - LUNAR_YEAR_DAYS)

  const totalDays = LUNAR_YEAR_DAYS
  const daysPassed = Math.floor(
    (now.getTime() - prevHawl.getTime()) / (1000 * 60 * 60 * 24)
  )

  return Math.min(100, Math.max(0, (daysPassed / totalDays) * 100))
}

// Format date nicely
export function formatDate(date: Date): string {
  return new Intl.DateTimeFormat("en-US", {
    year: "numeric",
    month: "long",
    day: "numeric",
  }).format(date)
}

// Get greeting based on time of day
export function getGreeting(): string {
  const hour = new Date().getHours()
  if (hour < 12) return "Good morning"
  if (hour < 17) return "Good afternoon"
  return "Good evening"
}
```

</details>

## Appendix C: store defaults

The persisted state was `settings`, `assets`, `liabilities`, `calculations` and `hasCompletedOnboarding`. Prices, FX rates and the current calculation were not persisted. The full store is reproduced in section 6.4 of the [technical audit](zakathcalc-technical-audit.md).

```ts
const initialSettings: UserSettings = {
  currency: "USD",
  madhab: "hanafi",
  hawlDate: null,
  useGoldNisab: false, // Silver nisab by default
}
```
