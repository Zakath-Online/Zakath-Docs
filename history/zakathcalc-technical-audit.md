<!-- markdownlint-disable -->

# ZakathCalc technical audit (archived)

> **Archived record.** This audit was written on 2026-10-22 against the `saadmaz/zakath` prototype and is preserved here unchanged, apart from this notice and link targets, because that repository has been deleted. It describes the prototype, not current Zakath Online software. File references such as `lib/zakath-engine.ts:244` point into the deleted prototype; the engine and Hijri sources are reproduced in [ZakathCalc prototypes](zakathcalc-prototypes.md#appendix-a-engine-source). The prototype used the spelling "Zakath" throughout, which is kept.

Repository: `github.com/saadmaz/zakath` (package name in `package.json:2` is still `"my-project"`), branch `main`, HEAD `27baea5`.
Audit date: 2026-10-22.

**How this was produced**

- Every app file (`app/`, `components/` outside `ui/`, `lib/`, `hooks/`, configs) was read line by line. The 10 shadcn UI files the app imports were read in full. Of the 47 unused shadcn files, 16 were read in full. The other 31 were checked for imports, exports, side effects (cookies, timers, network), `any` and TODOs, but not documented line by line. Nothing in the app can reach them (§4).
- The engine and Hijri code were **run** against test inputs: `lib/zakath-engine.ts` and `lib/hijri.ts` were copied unchanged into a scratch script and executed with Node 22.14 (`--experimental-strip-types`). Results quoted below as "Probe" are real output.
- `tsc --noEmit` and `next build` were run after `npm install --no-package-lock`. Results are in §12.
- Theme contrast ratios were computed from the oklch tokens by converting them to sRGB.
- **Not verified in a browser:** the pie-chart colour bug (§8 extra item X1) and the layout claims in §10. Those findings come from reading the code and the compiled CSS, not from screenshots.

References are `path:line` and are 1-indexed.

---

## 1. File tree

The tree leaves out `node_modules`, `.next` and `.git`. No lockfile is committed.

### Root

| File | Lines | Purpose | Used by |
|---|---|---|---|
| `.gitignore` | 15 | Ignores v0 sandbox files, `.vercel/`, `.env*.local`, `node_modules`, `.next/`. It does **not** ignore `tsconfig.tsbuildinfo`, which `incremental: true` creates. | git |
| `README.md` | 27 | Default v0/Next readme plus a stray `hello` (`README.md:27`). It says nothing about the app itself. | — |
| `components.json` | 21 | shadcn config: style `new-york`, RSC, `app/globals.css`, base colour neutral, lucide icons. | shadcn CLI only |
| `next-env.d.ts` | 6 | Next type refs. The committed copy imports `./.next/dev/types/routes.d.ts` (`:3`). `next build` rewrites this to `./.next/types/...`, so the file changes in git after every build. | tsc |
| `next.config.mjs` | 11 | `typescript.ignoreBuildErrors: true` (`:3-5`), `images.unoptimized: true` (`:6-8`). | Next |
| `package.json` | 73 | Scripts and dependencies (§12). | npm |
| `postcss.config.mjs` | 8 | Only plugin is `@tailwindcss/postcss`. | Next/PostCSS |
| `tsconfig.json` | 41 | `strict`, target ES6, `moduleResolution: bundler`, alias `@/* → ./*`. | tsc/Next |

### app/

| File | Lines | Purpose | Used by |
|---|---|---|---|
| `app/layout.tsx` | 45 | Root layout: metadata, Geist fonts, `<Analytics/>` (§2). | Next (root) |
| `app/page.tsx` | 5 | Renders `<AppShell/>`. | Next route `/` |
| `app/globals.css` | 125 | Tailwind v4 entry with the app's theme tokens (§2). | `app/layout.tsx:4` |

### components/ (app code)

| File | Lines | Purpose | Imported by |
|---|---|---|---|
| `components/app-shell.tsx` | 188 | Client shell: onboarding gate, page switching with `useState`, header/nav/footer, dark-mode toggle. | `app/page.tsx:1` |
| `components/theme-provider.tsx` | 11 | `next-themes` wrapper. | **Nobody (dead)** |
| `components/onboarding/onboarding.tsx` | 256 | 3-step onboarding wizard. | `app-shell.tsx:10` |
| `components/dashboard/dashboard.tsx` | 179 | Dashboard page. | `app-shell.tsx:5` |
| `components/dashboard/nisab-status-card.tsx` | 92 | Above/below-nisab card. | `dashboard.tsx:11` |
| `components/dashboard/quick-stats.tsx` | 63 | Four stat tiles. | `dashboard.tsx:12` |
| `components/dashboard/recent-calculations.tsx` | 66 | Last 3 "paid" records. | `dashboard.tsx:13` |
| `components/dashboard/zakath-breakdown-chart.tsx` | 100 | Recharts donut of asset totals. | `dashboard.tsx:10` |
| `components/assets/assets-manager.tsx` | 182 | Assets page with Assets/Liabilities tabs. | `app-shell.tsx:6` |
| `components/assets/asset-form.tsx` | 294 | Add/edit asset form, different fields per type. | `assets-manager.tsx:9` |
| `components/assets/asset-list.tsx` | 129 | Grouped asset list with edit buttons. | `assets-manager.tsx:10` |
| `components/assets/liabilities-manager.tsx` | 242 | Liability CRUD. | `assets-manager.tsx:11` |
| `components/calculator/calculation-page.tsx` | 240 | Calculation result page, Mark as Paid, Print. | `app-shell.tsx:7` |
| `components/calculator/calculation-breakdown.tsx` | 177 | Line-by-line breakdown card. | `calculation-page.tsx:11` |
| `components/history/history-page.tsx` | 212 | Paid-calculation history. | `app-shell.tsx:9` |
| `components/settings/settings-page.tsx` | 326 | Settings page. | `app-shell.tsx:8` |

### components/ui/ (57 files)

Usage is listed in §4. Line counts: accordion 66, alert-dialog 157, alert 66, aspect-ratio 11, avatar 53, badge 46, breadcrumb 109, button-group 83, button 60, calendar 213, card 92, carousel 241, chart 353, checkbox 32, collapsible 33, command 184, context-menu 252, dialog 143, drawer 135, dropdown-menu 257, empty 104, field 244, form 167, hover-card 44, input-group 169, input-otp 77, input 21, item 193, kbd 28, label 24, menubar 276, navigation-menu 166, pagination 127, popover 48, progress 31, radio-group 45, resizable 56, scroll-area 58, select 185, separator 28, sheet 139, sidebar 726, skeleton 13, slider 63, sonner 25, spinner 16, switch 31, table 116, tabs 66, textarea 18, toast 129, toaster 35, toggle-group 73, toggle 47, tooltip 61, use-mobile.tsx 19, use-toast.ts 191.

### hooks/

| File | Lines | Purpose | Imported by |
|---|---|---|---|
| `hooks/use-mobile.ts` | 19 | `useIsMobile()` at the 768px breakpoint. | `components/ui/sidebar.tsx:8` (which is itself unused) |
| `hooks/use-toast.ts` | 191 | shadcn toast reducer/store. | `components/ui/toaster.tsx:3` (unused) |

`components/ui/use-mobile.tsx` and `components/ui/use-toast.ts` are **byte-identical duplicates** of these two files (checked with `diff`). Nothing imports the duplicates.

### lib/

| File | Lines | Purpose | Imported by |
|---|---|---|---|
| `lib/zakath-engine.ts` | 333 | Types, constants, the pure `calculateZakath()`, `formatCurrency`, `generateId`. | store, and 10 of the app components listed above |
| `lib/zakath-store.ts` | 201 | Zustand store with `persist`. | app-shell, onboarding, dashboard, assets-manager, asset-form, liabilities-manager, calculation-page, history-page, settings-page |
| `lib/hijri.ts` | 110 | Approximate Hijri conversion, hawl countdown/progress, `formatDate`, `getGreeting`. | dashboard, recent-calculations, calculation-page, history-page, settings-page |
| `lib/utils.ts` | 6 | `cn()` = `twMerge(clsx(...))`. | Every UI file |

### styles/ and public/

| File | Lines | Purpose | Used? |
|---|---|---|---|
| `styles/globals.css` | 125 | The stock shadcn neutral theme. Same structure as `app/globals.css` with different colours. | **No.** Nothing imports it. `components.json:8` points at `app/globals.css`. |
| `public/icon.svg` | 25 | **The v0 logo**, not a ZakathCalc logo. | `layout.tsx:24` |
| `public/icon-light-32x32.png`, `icon-dark-32x32.png` | binary | Favicons (32×32). | `layout.tsx:16,20` |
| `public/apple-icon.png` | binary | 180×180. | `layout.tsx:28` |
| `public/placeholder*.{png,svg,jpg}` (5 files) | binary/1-line | v0 placeholders. | **No references** |

---

## 2. App entry and layout (`app/`)

### `app/layout.tsx`

- Metadata (`:9-30`): title `"ZakathCalc - Islamic Wealth Calculator"`, a description, `generator: 'v0.app'`, light/dark PNG favicons chosen with `prefers-color-scheme`, the SVG icon (the v0 logo) and an apple icon. There is no `viewport`/`themeColor` export, Open Graph or Twitter metadata, `metadataBase`, or manifest.
- Fonts (`:6-7`): `Geist` and `Geist_Mono` from `next/font/google`, assigned to `_geist`/`_geistMono`. **Their `className`/`variable` is never applied** (tsc `noUnusedLocals` flags both). The fonts still work: Next 16/Turbopack emits `@font-face { font-family: Geist }`, and `--font-sans: 'Geist', 'Geist Fallback'` (`globals.css:78`) matches that name. I checked this in the built CSS. The fonts are self-hosted at build time, so the browser makes no request to Google.
- Providers: **none.** There is no ThemeProvider (`components/theme-provider.tsx` exists but is unused), no Toaster (sonner or Radix), and no TooltipProvider. The body contains only `{children}` and `<Analytics />` from `@vercel/analytics/next` (`:41`).
- `<html lang="en">` (`:38`) has no `suppressHydrationWarning`. That is fine, because the `dark` class is added after mount (§10).

### `app/page.tsx`

`export default function Home() { return <AppShell /> }` (`:3-5`). It is a Server Component that renders a Client Component. `next build` marks `/` as static (○). Because `AppShell` returns `null` until mounted (`app-shell.tsx:70-72`), **the prerendered HTML has an empty body**. There is no server-rendered content, and users see a blank page until the JS runs.

**Onboarding vs main app:** `AppShell` reads `hasCompletedOnboarding` from the persisted store (`app-shell.tsx:35`). After the mount gate it returns `<Onboarding/>` if that flag is false (`:74-76`), and otherwise the shell. `completeOnboarding()` sets it to true (`zakath-store.ts:175`). `resetStore()` sets it back to false (`:187`).

### `app/globals.css`

- Tailwind v4 setup: `@import 'tailwindcss'` and `@import 'tw-animate-css'` (`:1-2`). There is no `tailwind.config.*`. The dark variant is class-based: `@custom-variant dark (&:is(.dark *))` (`:4`). Tokens are mapped into Tailwind with `@theme inline` (`:77-116`). The base layer sets `border-border outline-ring/50` on `*` and `bg-background text-foreground` on `body` (`:118-125`).
- **There are no custom utilities.** No `@utility`, no keyframes beyond what `tw-animate-css` provides, and no print styles.

**Colour tokens** (all oklch, as `L C H`):

| Token | Light (`:6-40`) | Dark (`.dark`, `:42-75`) |
|---|---|---|
| background | 0.985 0.002 240 | 0.15 0.015 240 |
| foreground | 0.2 0.02 240 | 0.95 0.005 240 |
| card / popover | 1 0 0 | 0.18 0.015 240 |
| card-/popover-foreground | 0.2 0.02 240 | 0.95 0.005 240 |
| primary (green) | 0.45 0.12 160 | 0.55 0.14 160 |
| primary-foreground | 0.98 0 0 | 0.98 0 0 |
| secondary | 0.96 0.01 240 | 0.25 0.015 240 |
| secondary-foreground | 0.3 0.02 240 | 0.9 0.005 240 |
| muted | 0.95 0.01 240 | 0.25 0.015 240 |
| muted-foreground | 0.5 0.02 240 | 0.65 0.01 240 |
| accent (orange) | 0.55 0.18 45 | 0.6 0.18 45 |
| accent-foreground | 0.98 0 0 | 0.98 0 0 |
| destructive | 0.55 0.2 25 | 0.55 0.2 25 |
| destructive-foreground | 0.98 0 0 | 0.98 0 0 |
| border | 0.9 0.01 240 | 0.28 0.015 240 |
| input | 0.92 0.01 240 | 0.25 0.015 240 |
| ring | 0.45 0.12 160 | 0.55 0.14 160 |
| chart-1 … chart-5 | 0.45 0.12 160 · 0.55 0.18 45 · 0.55 0.1 220 · 0.65 0.15 80 · 0.5 0.15 300 | 0.55 0.14 160 · 0.6 0.18 45 · 0.6 0.12 220 · 0.7 0.15 80 · 0.55 0.15 300 |
| sidebar, -foreground, -primary, -primary-foreground, -accent, -accent-foreground, -border, -ring | 0.98 0.005 240 · 0.2 0.02 240 · 0.45 0.12 160 · 0.98 0 0 · 0.95 0.01 240 · 0.3 0.02 240 · 0.9 0.01 240 · 0.45 0.12 160 | 0.17 0.015 240 · 0.95 0.005 240 · 0.55 0.14 160 · 0.98 0 0 · 0.25 0.015 240 · 0.9 0.005 240 · 0.28 0.015 240 · 0.55 0.14 160 |

Notes:

- **Radius:** `--radius: 0.625rem` (light only, `:31`). It derives `--radius-sm` (−4px), `-md` (−2px), `-lg` (=), and `-xl` (+4px) (`:104-107`).
- **Fonts:** `--font-sans: 'Geist', 'Geist Fallback'` and `--font-mono: 'Geist Mono', 'Geist Mono Fallback'` (`:78-79`).
- `accent` is used both for the orange warning text and for shadcn hover backgrounds (`button.tsx:16,20` `hover:bg-accent`). As a result, **ghost/outline buttons turn bright orange with white text on hover**. That is probably not intended.

---

## 3. Navigation and screens

### 3.1 `components/app-shell.tsx`

- **Routing:** there is no Next routing. Navigation is a local `useState<Page>("dashboard")` (`:36`), so the URL never changes. Browser back/forward, deep links and refresh all return to the Dashboard.
- **Views** (`:24-32`): `dashboard`, `assets`, `calculate`, `history`, `settings`, labelled Dashboard, Assets, Calculate, History, Settings with lucide icons. They are rendered conditionally (`:155-172`), so a view unmounts when you leave it.
- **Desktop (≥ md, 768px):** inline nav buttons (`:108-121`). The active item uses `variant="secondary"`.
- **Mobile (< md):** a hamburger (`:85-96`) toggles a vertical nav panel inside the sticky header (`:134-150`). Choosing an item closes it (`handleNavigate`, `:65-68`).
- **Mount gate:** `mounted` state (`:39,41-42,70-72`) avoids a hydration mismatch with the persisted store.
- **Theme:** this is a hand-rolled toggle, not `next-themes`. On mount it reads `localStorage.theme`, falls back to `prefers-color-scheme`, and adds `.dark` to `<html>` (`:43-50`). The toggle writes `"dark"` or `"light"` to `localStorage.theme` (`:53-63`). It does not follow later OS theme changes, and it has no "system" option once the user has toggled.
- **Footer** (`:176-185`): a disclaimer. Its `mt-auto` has no effect because the parent is not a flex column.
- None of the page components receive store data as props. Each one calls `useZakathStore()` with **no selector**, so it subscribes to the whole store and re-renders on any change.

### 3.2 Onboarding (`components/onboarding/onboarding.tsx`)

All input is local state; there is no react-hook-form or zod. The header has a progress bar (`step/3`) and "Step N of 3" (`:51-52,89-90`).

| Step | What the user sees | Inputs and defaults |
|---|---|---|
| 1 "Select Your Currency" (`:95-139`) | Currency select and "School of Thought" select | Currency: USD, GBP, EUR, LKR, AED, SAR, MYR, PKR, INR, BDT, IDR (`:21-33`), default `USD`. Madhab: Hanafi, Shafi'i, Maliki, Hanbali, default `hanafi`. |
| 2 "Set Your Hawl Date" (`:142-176`) | Native `<input type="date">`, a help note, and a "What is Hawl?" box (354 days) | Default empty, so hawl stays `null`. **No validation**: future dates and any year are accepted. |
| 3 "Nisab Preference" (`:179-231`) | Two clickable `<div>` cards: "Silver Nisab (Recommended) — 612.36 g" and "Gold Nisab — 87.48 g" | Default silver (`useGoldNisab=false`). The cards are **not focusable** (§10). |

- Buttons: Back (step > 1), Continue, and on the last step "Get Started" (`:234-251`).
- `handleComplete` (`:66-74`) calls `updateSettings({currency, madhab, hawlDate: hawlDate ? new Date(hawlDate) : null, useGoldNisab})` and then `completeOnboarding()`.
- `new Date("YYYY-MM-DD")` is **UTC midnight** (§9, timezone).
- `Switch` is imported but unused (`:10`).

### 3.3 Dashboard (`components/dashboard/*`)

**`dashboard.tsx`**

- Reads `assets`, `settings`, `calculateZakath`, `currentCalculation`, `calculations` (`:21-27`).
- **When `calculateZakath()` runs:** in a `useEffect` on mount and whenever `assets.length` changes, and only if there is at least one asset (`:31-37`). Because the page unmounts when you leave it, returning to the Dashboard always recalculates.
- What it shows:
  - A time-based greeting (`getGreeting`) and a subtitle (`:52-59`).
  - "Add Assets" and "Calculate" buttons (`:61-70`).
  - Empty state when there are no assets: "No assets added yet" and "Add Your First Asset" (`:74-90`).
  - QuickStats (`:93-99`).
  - NisabStatusCard and an "Asset Breakdown" donut, in a 2-column grid on `lg` (`:102-129`).
  - A **Hawl Progress** card, only when `settings.hawlDate` is set (`:132-167`). It shows the % through the current hawl, the start date, "Days until next Zakath due", and a "due soon" warning when ≤ 30 days remain.
  - RecentCalculations when at least one record exists (`:170-176`).
- `formatCurrency` is imported but unused (`:5`).

**`quick-stats.tsx`** shows four tiles (`:14-40`):

- "Total Zakatable Wealth"
- "Zakath Due". This tile is highlighted when the amount is > 0. Its subtitle reads "2.5% of net wealth" or "Below nisab threshold".
- "Deductible Debts"
- "Days Until Hawl", or "Not set"

**`nisab-status-card.tsx`**

- An Above/Below Nisab badge (`:29-49`).
- Net wealth, threshold, amount above or below, and "% of nisab". The percentage is `netWealth / nisabThreshold × 100` (`:13`), which is division by zero if a metal price is 0.
- A reference block with the gold and silver nisab values (`:78-88`).

**`zakath-breakdown-chart.tsx`**

- A Recharts `PieChart` donut (inner radius 60, outer radius 100, height 300) of **`assetTotals`**, not the zakath per category (`:33-41,55-97`).
- The legend shows a percentage for each slice. The tooltip shows formatted currency.
- Empty state: "No zakatable assets to display" (`:45-51`).
- Colours are `hsl(var(--chart-N))` (`:22-30`), which is invalid with oklch tokens (§8 extra item X1).

**`recent-calculations.tsx`** shows the last 3 records, newest first (`:17`). Each row shows zakathDue, the date, and net wealth, plus a "View All" link to History (`:31-34`).

### 3.4 Assets (`components/assets/*`)

**`assets-manager.tsx`**

- Reads `assets` and `settings` (`:36`).
- Header: "Manage Assets" and **"Total Assets"**, which is the sum of `asset.value` over all assets (`:41`). That sum includes exempt assets and stored values, which can be stale or zero (§9).
- Tabs: **Assets** and **Liabilities** (`:85-179`).
- Assets tab:
  - Six category cards: Cash & Savings, Gold, Silver, Investments, Real Estate, Business (`:26-33`). Each shows an item count and a total. Clicking a card opens the form.
  - **The engine has an "other" type, but no category card creates it.** `getDefaultLabel` has a fallback for it, but users cannot add one.
  - The form renders inline in a Card, which replaces the grid while it is open (`:93-112`).
  - The "All Assets" list (`:157-173`).
- Calculation is **not** triggered here.

**`asset-form.tsx`** uses `useState` per field. There is no react-hook-form or zod, and the only validation is native HTML validation (`required`, `step`, `min`, `max`).

| Type | Fields shown | Stored |
|---|---|---|
| all | "Name / Description" (placeholder is the default label) and "Include in Zakath Calculation" switch (default on) | `label` (default from `getDefaultLabel`, `:97-107`), `unit = currency` (`:49`), `isZakatable` |
| cash, other, stocks, rental-trade | "Value (CUR)", `required`, `step=0.01` (`:245-260`). For trade property the label is "Market Value". | `value` |
| gold / silver | "Weight (grams)", `step=0.01`. The hint reads "Current gold price: {CUR} 75.50 per gram" (`:136`), but **the number is USD**. **There is no value field** (`:245`). | `weightInGrams`, and `value = weight × USD price` when weight > 0 (`:54-61`). Otherwise `value = 0`. |
| stocks | Switch "Is this an ETF or Index Fund?" ("ETFs use 30% zakatable proxy approach") | `isETF` |
| rental | "Property Purpose" select: Rental Income Property, Property for Sale/Trade, Personal Residence (Not Zakatable). Default rental. | `propertyType` |
| rental → rental | "Monthly Rent (CUR)" and "Annual Expenses (CUR)". **The value field is hidden** (`:245`). | `monthlyRent`, `annualExpenses`, `value = 0` |
| rental → personal | The Value field is shown (the condition at `:245` only hides it for `rental` purpose). | `value`. The engine contributes 0. |
| business | "Current Assets (CUR)", "Business Debts (CUR)", "Your Ownership (%)" (min 0, max 100, default "100"). **The value field is hidden.** | `currentAssets` (falls back to `value`, which is 0), `businessDebts`, `ownershipPercentage = parseFloat(x) \|\| 100`. **0% becomes 100%** (`:76-78`). |

- Buttons: Cancel, Delete (when editing, with no confirmation), and Add/Update Asset (`:279-291`).
- Store actions: `addAsset`, `updateAsset`, `deleteAsset` (`:20,81-95`).
- No error or empty states apart from native browser validation messages.

**`asset-list.tsx`**

- Groups assets by type. Each group header shows the icon, label, a count badge, and the type total of `asset.value` (`:45-74`).
- Each row shows the label, an "Exempt" badge, `{weight}g`, "{propertyType} property", "ETF (30% zakatable)", `formatCurrency(asset.value)`, and a pencil edit button (`:77-122`).
- `asset.weightInGrams && …` (`:93`) **renders a literal "0"** when the weight is 0.
- `MoreHorizontal` is imported but unused (`:12`).

**`liabilities-manager.tsx`**

- Two summary cards: "Total Liabilities" (all) and "Deductible from Zakath" (`dueWithinYear` only) (`:29-32,75-106`).
- Form: "Description" (placeholder "e.g., Credit card balance, Loan payment", default "Debt"), "Amount (CUR)" (`required`, `step=0.01`, **no min**), and a "Due Within This Year" switch (default on) (`:118-161`).
- The list has Deductible/Not Deductible badges, plus edit and delete buttons. Delete has **no confirmation** (`:184-227`).
- There is an explanatory note card (`:233-239`).
- Store actions: `addLiability`, `updateLiability`, `deleteLiability`.

### 3.5 Calculator (`components/calculator/*`)

**`calculation-page.tsx`**

- **When `calculateZakath()` runs:** on every mount (`useEffect(..., [calculateZakath])`, `:39-41`). There is no "Calculate" button. Opening the page *is* the calculation.
- Empty state "No Assets to Calculate" (`:52-75`) appears only while `currentCalculation === null`. After the effect runs, `currentCalculation` is always set, even with zero assets. **In practice the empty state only flashes once on a fresh load**, and with zero assets the user gets a $0 "Below Nisab" result (§9).
- What it shows:
  - Header: "Zakath Calculation", Gregorian and Hijri dates, and a Print button (`:80-99`).
  - A print-only header "Zakath Calculation Report" (`:102-107`).
  - The main card: "Your Zakath Due" in large text, a subtitle, and badges for Above/Below Nisab, "Hawl Complete"/"Hawl Pending", and Silver/Gold Nisab (`:110-136`).
  - **"Mark as Paid"**, shown when `zakathDue > 0 && !isPaid` (`:139-146`), and after clicking, "Zakath marked as paid - May Allah accept it" (`:148-153`).
  - A "Hawl Not Yet Complete" warning with a "Set Hawl Date" link to Settings, when above nisab and the hawl is not met (`:158-177`).
  - `CalculationBreakdown` (`:180-183`).
  - "Nisab Reference" showing both nisab values, with a "Currently Used" badge (`:186-221`).
  - "Important Notes" bullets (`:224-237`).
- Store reads: `settings`, `calculateZakath`, `currentCalculation`, `markAsPaid`. `assets` is destructured but unused (`:30`).
- Unused imports: `Separator`, `Download`, `Share2` (`:10,16-17`). These are remnants of export/share features that were never built.
- "Print" calls `window.print()` (`:48-50`). The app header and footer are **not** `print:hidden`, so they print too.

**`calculation-breakdown.tsx`**

- Lists every category whose `assetTotals > 0`, with its value and "Zakath: {breakdown[k]}" (`:33-35,53-82`).
- Totals: Total Zakatable Assets, "− Deductible Liabilities" (when > 0), Net Zakatable Wealth, and Nisab Threshold.
- The final box reads "Zakath Due (2.5%)" with the subtitle "{net} x 2.5%" (`:125-137`). That subtitle shows the formula even when the due amount is 0 because the user is below nisab.
- "Zakath by Asset Type" grid appears when there are more than 1 active category. Its percentages are `breakdown[k] / zakathDue` (`:141-173`). These don't sum correctly (§8d).

### 3.6 History (`components/history/history-page.tsx`)

- Reads `calculations` and `settings` (`:22`). History holds **only records created by "Mark as Paid".** Calculations themselves are never saved.
- Summary row:
  - **"Total Zakath Paid"**, which is Σ `zakathDue` (`:30`)
  - "Average Zakath"
  - **"Payments Made"**, which is the record count (`:51-99`)
- Empty state: "No History Yet …once you mark payments as completed" (`:102-114`).
- Entries are sorted newest first (`:25-27`). Each entry shows:
  - zakathDue as the headline
  - Gregorian and Hijri dates
  - a Silver/Gold Nisab badge
  - Net Wealth, Total Assets, and Liabilities
  - "Zakath by Asset Type" badges from `breakdown` (`:150-211`)
- **Paid amount:** not recorded. The record is a snapshot of the calculation, and `zakathDue` is presented as the amount paid.
- **Delete/edit:** none. Records can only be removed with "Reset All Data".
- `key={index}` (`:132`).

### 3.7 Settings (`components/settings/settings-page.tsx`)

| Setting | UI | Store action | Survives reload? |
|---|---|---|---|
| Hawl date | `type="date"` input (`:106-111`). When set, a panel shows Hawl Started, Hijri date, a progress bar and days until due (`:117-142`). | `updateSettings({hawlDate})`, which also clears it when emptied (`:58-65`) | Yes (`settings` is persisted) |
| Currency | Select with the same 11 currencies (`:29-41,160-174`) | `updateSettings({currency})` | Yes. **Existing amounts are not converted** (§9). |
| Nisab preference | Switch "Use Gold Nisab". The Label has no `htmlFor` (`:191-204`). | `updateSettings({useGoldNisab})` | Yes |
| Madhab | Select, described as "(affects scholarly notes shown)" (`:220`) | `updateSettings({madhab})` | Yes, but it does nothing (§7) |
| Gold price / gram (USD) | Number input bound to the store (`:261-268`) | `updateMetalPrices({goldPerGram})` on every keystroke | **No.** It resets to 75.50 (§8e). |
| Silver price / gram (USD) | Number input (`:271-278`) | `updateMetalPrices({silverPerGram})` | **No.** It resets to 0.95. |
| FX rates | **Not exposed anywhere.** `updateFxRates` is never called. | — | Not persisted either |
| Reset All Data | Two-step inline confirmation (`:299-321`) | `resetStore()` | It resets the persisted state. `localStorage.theme` is left alone. |

- Typing in a price field writes on every keystroke. Clearing a field writes `0` (`parseFloat("")||0`), so the nisab becomes 0 while the field is empty (§9).

---

## 4. UI components (`components/ui/`)

**Imported by app code (10):** `badge`, `button`, `card`, `input`, `label`, `progress`, `select`, `separator`, `switch`, `tabs`.

None of these import another UI file, so nothing else is pulled in transitively.

**Unused (47).** Nothing reachable from `app/page.tsx` imports these:
accordion, alert-dialog, alert, aspect-ratio, avatar, breadcrumb, button-group, calendar, carousel, chart, checkbox, collapsible, command, context-menu, dialog, drawer, dropdown-menu, empty, field, form, hover-card, input-group, input-otp, item, kbd, menubar, navigation-menu, pagination, popover, radio-group, resizable, scroll-area, sheet, sidebar, skeleton, slider, sonner, spinner, table, textarea, toast, toaster, toggle-group, toggle, tooltip, `use-mobile.tsx`, `use-toast.ts`.

Notes on the unused set:

- `sidebar.tsx:86` would write a `sidebar_state` cookie, and `:33,100` binds the Ctrl/⌘+B shortcut. Neither is active because the file is never mounted.
- `sonner.tsx` depends on `next-themes`' `useTheme`, which would only work under a `ThemeProvider`, and the app has none.
- `progress.tsx`, which *is* used, destructures `value` and does not forward it to the Radix Root (`:10-20`). The bar is drawn with a CSS transform, but assistive technology sees an **indeterminate** progressbar with no `aria-valuenow`.

---

## 5. Hooks (`hooks/`)

| Hook | Purpose | Inputs → outputs | Used |
|---|---|---|---|
| `useIsMobile()` (`hooks/use-mobile.ts:5-19`) | Tracks `window.innerWidth < 768` through `matchMedia` change events | none → `boolean` (`false` before mount) | Only by unused `ui/sidebar.tsx` |
| `useToast()` and `toast()` (`hooks/use-toast.ts`) | Module-level toast store. `TOAST_LIMIT = 1`, `TOAST_REMOVE_DELAY = 1000000` ms (`:8-9`). | `toast({title, description, …})` → `{id, dismiss, update}`. The hook returns `{toasts, toast, dismiss}`. | Only by unused `ui/toaster.tsx` |

The app has **no custom hooks of its own.** The duplicates under `components/ui/` are also unused.

---

## 6. lib

### 6.1 `lib/hijri.ts`

- **Algorithm:** a home-made arithmetic approximation, with no library. The comment at `:22-23` says "For production, use a proper library like hijri-date".
  - Epoch: `new Date(622, 6, 19)`, which is 19 July 622 in the proleptic Gregorian calendar, local time (`:30`).
  - `year = floor(days / 354) + 1` (`:36`)
  - `dayOfYear = floor(days % 354)` (`:39`)
  - `month = floor(dayOfYear / 29.530588853)` and `day = floor(dayOfYear % 29.53) + 1` (`:42-43`), clamped to month ≤ 11 and day ≤ 30 (`:47-48`)
- **Accuracy: very poor.** The mean Hijri year is about 354.367 days, not 354. Over 1,448 years that drift adds up to about 1.5 years. Probe:

| Gregorian | `formatHijriDate` output | Actual (Umm al-Qura) |
|---|---|---|
| 2023-03-23 | 28 Safar 1446 AH | 1 Ramadan 1444 |
| 2024-03-11 | 28 Safar 1447 AH | 1 Ramadan 1445 |
| 2025-06-26 | 28 Jumada al-Thani 1448 AH | 1 Muharram 1447 |
| 2026-10-22 | 9 Dhu al-Qi'dah 1449 AH | ≈ 11 Jumada al-Awwal 1448 |

Every Hijri date the app shows is wrong, typically by **1–2 years and several months**. These dates appear in the Settings panel, the calculation header, the print report and History.

**Exported functions**

| Export | Behaviour |
|---|---|
| `HIJRI_MONTHS` | Array of 12 month names. Only used internally. |
| `gregorianToHijri(date)` | The algorithm above. Only used by `formatHijriDate`. |
| `formatHijriDate(date)` | Returns `"{d} {Month} {y} AH"`. |
| `getNextHawlDate(start)` | Copies `start` and adds 354 days until the result is later than now (`:59-69`). If `start` is in the future, it returns `start` unchanged. |
| `getDaysUntilHawl(start)` | `ceil((next − now)/day)` (`:72-78`). |
| `getHawlProgress(start)` | `prev = next − 354 days`, then `floor((now − prev)/day) / 354 × 100`, clamped to 0–100 (`:81-93`). |
| `formatDate(date)` | `Intl.DateTimeFormat("en-US", {year, month:'long', day})`, in the local timezone (`:96-102`). |
| `getGreeting()` | "Good morning" before 12:00, "Good afternoon" before 17:00, otherwise "Good evening" (`:105-110`). |

**Hawl countdown and progress, probed relative to now:**

| Hawl start | daysUntil | progress | `isHawlMet` |
|---|---|---|---|
| −10 d | 344 | 2.8% | false |
| −353 d | 1 | 99.7% | false |
| −354 d | **354** | **0.0%** | true |
| −355 d | 353 | 0.3% | true |
| −700 d | 8 | 97.7% | true |
| **+30 d (future)** | 30 | **91.5%** | false |

So on the anniversary itself the countdown jumps straight back to 354, with no "due today" state. A future hawl date shows the bar about 91% full.

`hijri.ts` defines its own `LUNAR_YEAR_DAYS = 354` (`:4`). The engine has a separate copy (`zakath-engine.ts:8`) and its own unused `calculateDaysUntilHawl` (`:156-167`) that does the same thing as `getDaysUntilHawl`.

### 6.2 `lib/utils.ts`

`cn(...inputs) = twMerge(clsx(inputs))` (`:4-6`).

### 6.3 `lib/zakath-engine.ts` (complete contents)

- **Constants** (`:5-9`):
  - `GOLD_NISAB_GRAMS = 87.48`
  - `SILVER_NISAB_GRAMS = 612.36`
  - `ZAKATH_RATE = 0.025`
  - `LUNAR_YEAR_DAYS = 354`
  - `STOCK_ETF_PROXY = 0.3`
- **Types** (`:12-94`):
  - `AssetType` (7 values: cash, gold, silver, stocks, rental, business, other)
  - `PropertyType` (rental, trade, personal)
  - `Asset`: `id`, `type`, `label`, `value`, `unit`, `isZakatable`, `lastUpdated: Date`, plus optional `weightInGrams`, `isETF`, `propertyType`, `monthlyRent`, `annualExpenses`, `currentAssets`, `businessDebts`, `ownershipPercentage`
  - `Liability`: `id`, `label`, `amount`, `dueWithinYear`
  - `MetalPrices`: `goldPerGram`, `silverPerGram`, `currency`, `updatedAt: Date`
  - `FXRates` (string → number)
  - `ZakathBreakdown` (one number per asset type)
  - `ZakathCalculation`: `date`, `nisabGold`, `nisabSilver`, `nisabUsed`, `nisabThreshold`, `totalZakatableWealth`, `totalLiabilities`, `netWealth`, `zakathDue`, `breakdown`, `hawlMet`, `isAboveNisab`, `assetTotals`
  - `UserSettings`: `currency`, `madhab`, `hawlDate: Date | null`, `useGoldNisab`
- **Functions:**
  - `calculateNisab` (`:97-108`)
  - `calculateMetalValue` (`:111-116`)
  - `calculateStockValue` (`:119-126`)
  - `calculateRentalPropertyValue` (`:130-137`)
  - `calculateTradePropertyValue` (`:141-143`)
  - `calculateBusinessValue` (`:146-153`)
  - `calculateDaysUntilHawl` (`:156-167`, **unused**)
  - `isHawlMet` (`:170-179`)
  - `calculateZakath` (`:182-315`)
  - `formatCurrency` (`:318-328`)
  - `generateId`: `Math.random().toString(36).substring(2,15)` (`:331-333`). It is not cryptographic, and the ID length varies.
- All functions are pure apart from `new Date()`. None of them are called directly from components; components only use `formatCurrency`, the constants and the types.

### 6.4 `lib/zakath-store.ts` (complete contents)

- `"use client"`, built with `create()(persist(...))` (`:85-201`).
- `DEFAULT_METAL_PRICES`: gold 75.5, silver 0.95, USD, `updatedAt: new Date()` evaluated at module load (`:17-22`).
- `DEFAULT_FX_RATES` (`:25-37`): USD to USD 1, LKR 320, GBP 0.79, EUR 0.92, AED 3.67, SAR 3.75, MYR 4.7, PKR 278, INR 83, BDT 110, IDR 15800.
- `initialSettings`: USD, hanafi, `hawlDate` null, silver nisab (`:78-83`).

Actions:

| Action | Behaviour |
|---|---|
| `updateSettings(partial)` | Shallow merge (`:90-93`). |
| `addAsset` | Appends with `generateId()` and `lastUpdated: new Date()` (`:97-103`). |
| `updateAsset` | Merges and bumps `lastUpdated` (`:104-109`). |
| `deleteAsset` | Filters the asset out (`:110-113`). |
| `addLiability`, `updateLiability`, `deleteLiability` | Same pattern for liabilities (`:117-130`). |
| `updateMetalPrices(partial)` | Merges and sets `updatedAt` (`:134-137`). |
| `updateFxRates(rates)` | **Replaces** the whole object (`:141-144`). Never called. |
| `calculateZakath()` | Runs the engine with the current state, stores the result in `currentCalculation`, and returns it (`:149-160`). |
| `markAsPaid(date = new Date())` | If `currentCalculation` exists, appends `{...currentCalculation, date}` to `calculations` (`:161-171`). |
| `completeOnboarding()` | Sets `hasCompletedOnboarding` (`:175`). |
| `resetStore()` | Restores every default (`:178-188`). |

Persistence:

- localStorage key `"zakath-calculator-storage"`.
- `partialize` keeps `settings`, `assets`, `liabilities`, `calculations` and `hasCompletedOnboarding` (`:190-198`). It does **not** keep `metalPrices`, `fxRates` or `currentCalculation`.
- There is no `version` or `migrate`, so the default version 0 applies. There is no Date reviver.

---

## 7. Calculation flow, end to end

1. **Input:**
   - `AssetForm.handleSubmit` (`asset-form.tsx:42-88`) runs `parseFloat(...) || 0` on every field, builds `assetData`, and calls `useZakathStore.addAsset` or `updateAsset`.
   - Liabilities follow the same pattern through `LiabilitiesManager.handleSubmit` (`liabilities-manager.tsx:50-66`).
   - Settings arrive through `updateSettings` and `updateMetalPrices`.
2. **Persist:** zustand `persist` serialises the partialized state with `JSON.stringify` into `localStorage`.
3. **Trigger:**
   - `CalculationPage` mount: `useEffect` calls `calculateZakath()` from the store (`calculation-page.tsx:39-41`).
   - `Dashboard` mount, or a change in `assets.length`: `calculateZakath()` (`dashboard.tsx:31-37`).
4. **Store:** `calculateZakath` (`zakath-store.ts:149-160`) calls `get()` and then the engine's `calculateZakath(assets, liabilities, metalPrices, settings, fxRates)`.
5. **Engine** (`zakath-engine.ts:182-315`):
   1. `calculateNisab(metalPrices, settings.currency, fxRates)`, where `rate = fxRates["USD_"+currency] || 1`.
   2. Choose the threshold: gold if `useGoldNisab`, otherwise silver (`:192-193`).
   3. For each asset with `isZakatable`, apply the per-type rules in the table below. Each pass also does `breakdown[type] += zakatableValue × 0.025` (`:274`).
   4. `totalZakatableWealth = Σ assetTotals` (`:278-281`).
   5. `totalLiabilities = Σ amount where dueWithinYear` (`:284-286`).
   6. `netWealth = total − liabilities` (`:289`).
   7. `isAboveNisab = netWealth ≥ threshold` (`:292`).
   8. `hawlMet = isHawlMet(settings.hawlDate)` (`:295`).
   9. **`zakathDue = isAboveNisab ? netWealth × 0.025 : 0`** (`:298`).
6. **State:** `set({ currentCalculation })`.
7. **UI:**
   - The store subscription re-renders `CalculationPage`, which renders the result card and `CalculationBreakdown`, all formatted with `formatCurrency(x, settings.currency)`.
   - The Dashboard renders `QuickStats`, `NisabStatusCard` and `ZakathBreakdownChart(assetTotals)`.
   - "Mark as Paid" calls `markAsPaid()`, which appends to `calculations` (persisted). History and RecentCalculations then render it.

### Formulas actually implemented

| Item | Value added to `assetTotals[type]` | Value used for `breakdown[type]` (× 2.5%) |
|---|---|---|
| cash | `value` | `value` |
| gold | `weightInGrams ? weight × goldPerGram(USD) : value` | same |
| silver | `weightInGrams ? weight × silverPerGram(USD) : value` | same |
| stocks | **`value` (100%, even for ETFs)** (`:244`) | `isETF ? value × 0.3 : value` (`:243`) |
| rental: trade | `value` | same |
| rental: rental | `max(0, monthlyRent×12 − annualExpenses)` | same |
| rental: personal | 0 | 0 |
| business | `max(0, ((currentAssets \|\| value) − (businessDebts \|\| 0)) × ((ownership \|\| 100)/100))` | same |
| other | `value` | same |
| exempt (`isZakatable=false`) | skipped | skipped |

- **Nisab:** `gold = 87.48 × goldPerGram × rate`, `silver = 612.36 × silverPerGram × rate`. With the defaults, silver is $581.74 and gold is $6,604.74.
- **Liabilities:** all items with `dueWithinYear` are deducted in full, and nothing else.
- **Zakath due:** `netWealth ≥ threshold ? netWealth × 0.025 : 0`. Hawl is not part of the formula.

### Does madhab change any behaviour?

**No.** `madhab` is written in exactly two places: `onboarding.tsx:69` and `settings-page.tsx:227-229`. It is read only to show the selected value in the Settings select. `calculateZakath` never reads `settings.madhab`, and no component renders content that depends on it. The Settings description "(affects scholarly notes shown)" (`settings-page.tsx:220`) is **false**. Rulings that differ by madhab are not modelled at all: women's jewellery, combining gold and silver for nisab, how debts are deducted, and the treatment of stocks.

---

## 8. Suspected issues: verdicts

### a. Gold/silver by weight are valued in USD without currency conversion, while nisab is converted — **Confirmed**

- Evidence: `zakath-engine.ts:229-238` multiplies by `metalPrices.goldPerGram` and `silverPerGram` (USD) with no `rate`. `calculateNisab` *does* apply `rate` (`:102-106`).
- The form makes the same mistake: `asset-form.tsx:57-60` stores `value = weight × USD price`, and `:136` labels that price with the user's currency.
- Probe: 100 g of gold with currency LKR is counted as **7,550 LKR** (about $23.60) instead of about 2,416,000 LKR. The result is reported "Below Nisab" (threshold 186,157 LKR), with zakath 0.
- Fix: one helper, for example `pricePerGramIn(currency) = price × fx["USD_"+currency]`, used by the engine, `asset-form.tsx:58` and the label at `:136`. Better still, don't store a derived `value` for metals; always derive it from weight.

### b. `zakathDue` ignores `hawlMet` — **Confirmed**

- Evidence: `zakath-engine.ts:295-298`. `hawlMet` is computed but not used in `zakathDue`.
- Probe: hawl start = today with $10,000 cash gives `zakathDue = 250`, `hawlMet = false`.
- The UI shows a "Hawl Not Yet Complete" warning (`calculation-page.tsx:158`), but it still shows "Your Zakath Due $250" and the **Mark as Paid** button (`:139`). QuickStats highlights it as due. A missing hawl date (`null`) also gives `hawlMet = false`, yet the amount is still shown as due.
- Fix: return both `zakathDue` (0 unless `isAboveNisab && hawlMet`) and `zakathEstimate`. Label the estimate "projected" in the UI and hide Mark as Paid until the hawl is met. Decide explicitly what a `null` hawl date means.

### c. `isHawlMet()` stays true forever after 354 days — **Confirmed**

- Evidence: `zakath-engine.ts:170-179` compares *now − original start* ≥ 354, with no cycle logic.
- Probe: start dates 400 days ago and 3 years ago both return `true`.
- Meanwhile `hijri.ts` does roll the cycle forward. So on a date 10 days after the anniversary, the Dashboard shows "344 days until due" while the Calculate page says "Hawl Complete".
- There is also no record of which hawl year a payment covers.
- Fix: derive the current cycle (`prev = getNextHawlDate(start) − 354`). Treat the hawl as met when the anniversary has passed and no payment exists for that cycle, by storing `hawlCycleStart` on each payment record.

### d. Per-category breakdown doesn't sum to `zakathDue` and shows amounts below nisab — **Confirmed**, and it is worse than suspected

- Evidence: `breakdown[type] += zakatableValue × 0.025` (`zakath-engine.ts:274`) ignores liabilities and nisab. `zakathDue` uses `(Σ assetTotals − liabilities)` (`:298`).
- Probes:
  - $10k cash with a $4k liability: Σ breakdown = **$250**, but due = **$150**.
  - $300 cash, below nisab: due $0, but the breakdown shows **"Zakath: $7.50"**.
  - $10k ETF: breakdown $75, but due $250.
- `calculation-breakdown.tsx:73,161` displays these values, and its percentages (`:149-151`) divide by `zakathDue`, so they sum to more than 100%, or show amounts with 0.0%. History repeats the same badges (`history-page.tsx:201-207`).
- Fix: compute the breakdown after `zakathDue`, as `breakdown[k] = zakathDue × zakatable[k] / Σ zakatable`, or label the column "2.5% of category (before debts and nisab)". Hide it when the due amount is 0.

### e. `metalPrices` and `fxRates` excluded from persistence, so Settings edits reset — **Confirmed**

- Evidence: `zakath-store.ts:192-198`.
- Settings writes through `updateMetalPrices` (`settings-page.tsx:267,277`). After a reload the store re-initialises to `DEFAULT_METAL_PRICES` (`:133`). FX rates cannot be edited at all.
- Fix: add `metalPrices` (and `fxRates`, if they become editable) to `partialize`, revive `updatedAt`, bump `version`, and add a `migrate`.

### f. Default prices and FX rates are hardcoded and never fetched — **Confirmed**

- Evidence: `zakath-store.ts:16-37`. The comment reads "In production, fetch from API". A grep for `fetch(`, `XMLHttpRequest` and `http` finds no network calls in the source.
- $75.50/g is about $2,348/oz, and $0.95/g is about $29.5/oz. Those match early-2024 prices. As of my training data, gold was far higher by late 2025, so these defaults probably undervalue the nisab and any gold or silver holdings by a wide margin. Check current prices before relying on any output.
- The FX table is equally static (for example LKR 320, PKR 278).
- `updatedAt` is never displayed, so the user has no idea how old the prices are.
- Fix: add a Route Handler or server action that fetches prices with caching (metals API and FX API), show "prices as of …", and keep a manual override.

### g. Missing FX keys silently fall back to a rate of 1 — **Partly**

- The code is as suspected: `fxRates[...] || 1` (`zakath-engine.ts:102`). Because it uses `||`, a rate of `0` is also replaced by 1.
- **It cannot be reached through the UI today.** All 11 selectable currencies (`onboarding.tsx:21-33`, `settings-page.tsx:29-41`) have keys in `DEFAULT_FX_RATES`, and `fxRates` can't be edited or persisted.
- It becomes a real bug as soon as a currency is added to the list but not to the table, or `updateFxRates` is called with a partial object (it replaces the whole map, `:141-144`).
- Probe with an empty `fxRates` and GBP: the nisab is shown as **"£581.74"**, which is actually the USD figure.
- Fix: use `??`, throw or flag a missing rate, and build the currency list from the rate table.

### h. `currentCalculation` isn't persisted, so `markAsPaid` does nothing after reload — **Not an issue in practice**

- It is true that `currentCalculation` is not persisted (`zakath-store.ts:192-198`), and that `markAsPaid` silently does nothing when it is `null` (`:163`).
- However, the only caller is `CalculationPage.handleMarkAsPaid` (`calculation-page.tsx:43-46`). That page calls `calculateZakath()` on mount (`:39-41`), and the button only renders once `currentCalculation` is non-null (`:52`, `:139`). So a stale or null calculation can't reach `markAsPaid` through the UI.
- Fix (hardening): have `markAsPaid` recompute, or accept the calculation as an argument, and return a success flag.

### i. `markAsPaid` has no duplicate or zero guard and doesn't store the amount paid — **Confirmed** (zero amounts only partly)

- **Duplicates:** `isPaid` is component state (`calculation-page.tsx:37`). If you leave the page and come back, the button reappears and the same calculation can be recorded any number of times. The store has no de-duplication (`zakath-store.ts:161-171`).
- **Zero amounts:** the UI hides the button when `zakathDue ≤ 0` (`:139`), but the store accepts anything.
- **Amount paid:** there is no field for it. History's "Total Zakath Paid" is Σ `zakathDue` (`history-page.tsx:30`), "Payments Made" is the record count, and there is no way to delete or edit a mistaken record.
- Payments can also be recorded before the hawl is met (see b).
- Fix: use a `Payment {id, calcSnapshot, amountPaid, paidAt, hawlCycleStart, recipient?}` type, de-duplicate per hawl cycle, confirm before saving, and allow delete and edit.

### j. Date fields come back from localStorage as strings but are typed as `Date` — **Not an issue at runtime today** (the types are wrong)

Fields affected after rehydration: `settings.hawlDate`, `calculations[].date`, `assets[].lastUpdated`. Every read is wrapped in `new Date(...)`:

- `dashboard.tsx:44,45,151`
- `settings-page.tsx:55,72,73,121,125`
- `history-page.tsx:26,151`
- `recent-calculations.tsx:52`
- `zakath-engine.ts:174`

`hijri.ts` functions copy their input with `new Date()` (`:61`), and `getHawlProgress` only uses `getTime` on dates it created itself. `lastUpdated` and `updatedAt` are never read.

The only *unwrapped* uses are `formatDate(currentCalculation.date)` and `formatHijriDate(...)` at `calculation-page.tsx:90,105`. Those are safe only because `currentCalculation` is never rehydrated. **If you fix (h) by persisting `currentCalculation`, those lines will throw** `RangeError: Invalid time value`, because `Intl.DateTimeFormat#format` converts the string to `NaN`.

Fix: add a `createJSONStorage` reviver for ISO strings, or type persisted dates as `string`.

### k. Rental income uses rent × 12 − expenses instead of income actually held — **Confirmed**

- Evidence: `zakath-engine.ts:130-137,250-254`.
- Probe: rent $1,000/month and expenses $2,000 gives $10,000 zakatable, regardless of how much of that money is still held.
- If the rent has already been deposited, it is **counted twice**: once here and again under Cash.
- The form hides the value field for rental-income property (`asset-form.tsx:245`), so `value = 0`, and the asset list shows **$0.00** for it.
- Fix: replace this with "rental income currently held (not already in cash)", or drop it and tell users that rent is captured through cash.

### l. Individual stocks are always 100%; only ETFs get the 30% proxy — **Confirmed**, and the ETF proxy has no effect on the due amount

- Evidence: `calculateStockValue` (`:119-126`), with no option for individual stocks. More seriously, `assetTotals.stocks += asset.value` (`:244`) adds the *full* value.
- `totalZakatableWealth`, `netWealth` and `zakathDue` are built from `assetTotals`, so **ETFs are charged at 100%**. The 30% only appears in the (inconsistent) breakdown.
- Probe: a $10k ETF gives due **$250** with breakdown $75. A $10k individual stock also gives due $250.
- The asset list label "ETF (30% zakatable)" (`asset-list.tsx:103-107`) is therefore misleading.
- Fix: `assetTotals.stocks += zakatableValue`. Add a per-holding choice (trading = 100%, long-term = net current assets per share or a proxy %, custom %).

### m. `formatCurrency` is hardcoded to the en-US locale — **Confirmed**

- Evidence: `zakath-engine.ts:322`. It also forces 2 decimals (`:325-326`).
- Probe: `₹1,234,567.50` (Indian grouping would be ₹12,34,567.50), `IDR 1,234,567.50`, `$∞`, `$NaN`.
- `formatDate` is also hardcoded to en-US (`hijri.ts:97`).
- Fix: use `Intl.NumberFormat(undefined, {style:'currency', currency})` or a locale setting, drop the forced fraction digits, and guard against non-finite values.

### n. Unused dependencies — **Confirmed**

The evidence is a grep of all source, with reachability from `app/page.tsx`.

| Package | Status |
|---|---|
| `@hookform/resolvers`, `zod`, `date-fns` | Imported **nowhere** |
| `autoprefixer` | Not in `postcss.config.mjs`. Tailwind v4 already handles vendor prefixes. |
| `react-hook-form` | Only `ui/form.tsx` (unused) |
| `next-themes` | Only `components/theme-provider.tsx` and `ui/sonner.tsx` (both unused) |
| `sonner` | Only `ui/sonner.tsx` |
| `cmdk` | `ui/command.tsx` |
| `vaul` | `ui/drawer.tsx` |
| `embla-carousel-react` | `ui/carousel.tsx` |
| `input-otp` | `ui/input-otp.tsx` |
| `react-day-picker` | `ui/calendar.tsx` |
| `react-resizable-panels` | `ui/resizable.tsx` |
| `@radix-ui/react-` accordion, alert-dialog, aspect-ratio, avatar, checkbox, collapsible, context-menu, dialog, dropdown-menu, hover-card, menubar, navigation-menu, popover, radio-group, scroll-area, slider, toast, toggle, toggle-group, tooltip | Only in unused `ui/*` files |

Used dependencies:

- **Runtime:** `next`, `react`, `react-dom`, `zustand`, `recharts`, `lucide-react`, `@vercel/analytics`, `clsx`, `tailwind-merge`, `class-variance-authority`.
- **Radix:** `@radix-ui/react-slot`, `-label`, `-progress`, `-select`, `-separator`, `-switch`, `-tabs`.
- **Dev:** `tailwindcss`, `@tailwindcss/postcss`, `postcss`, `tw-animate-css`, `typescript`, `@types/*`.

npm also warns that `recharts@2.15.0` is deprecated: "1.x and 2.x branches are no longer active".

### Further confirmed issues

- **X1. Pie chart colours are invalid CSS.**
  - `zakath-breakdown-chart.tsx:22-30` uses `hsl(var(--chart-1))`, but the tokens are full `oklch(...)` colours (`globals.css:26-30`). That makes the value `hsl(oklch(...))`, which is invalid.
  - The tooltip `backgroundColor: "hsl(var(--card))"` (`:73-77`) has the same problem.
  - Expected result: slice fills fall back to the SVG default (black), and the tooltip background is transparent.
  - Fix: `var(--chart-1)`, or `var(--color-chart-1)`.
  - This is based on code reading; I did not check it visually.
- **X2. The Hijri dates are wrong by about 1.5–2 years** (§6.1).
- **X3. Hawl dates display one day early west of UTC.**
  - `new Date("2025-01-15")` is UTC midnight (`onboarding.tsx:70`, `settings-page.tsx:61`), but `formatDate` formats it in local time.
  - Probe: in America/New_York it displays **"January 14, 2025"**. Countdown and progress are shifted by the UTC offset as well.
  - Fix: parse as local time (`new Date(y, m-1, d)`) or store `YYYY-MM-DD` strings.

---

## 9. Edge cases and bugs

Each row was verified with a probe or by reading the code.

| Scenario | Result | Evidence |
|---|---|---|
| **Switching currency after adding assets** | Stored numbers are relabelled, not converted. `Asset.unit` is saved (`asset-form.tsx:49`) but never read. $10,000 cash becomes "Rs 10,000.00" and is compared against an LKR-converted nisab, which can flip the whole result. | `zakath-engine.ts:217-275` ignores `unit` |
| Negative numbers | No `min` on any amount field (only ownership has min/max). A liability of −5,000 with zero assets gives **zakath due $125**. A gold weight of −10 g gives a negative gold total. Negative cash reduces wealth. | Probe; `asset-form.tsx:127-260`, `liabilities-manager.tsx:130-137` |
| Ownership 0% | `parseFloat("0") \|\| 100` makes it **100%**. Probe: due $250 instead of 0. | `asset-form.tsx:78`, `zakath-engine.ts:263` |
| Empty inputs | Every number goes through `parseFloat(x) \|\| 0`, so empty means 0. Gold/silver without a weight becomes a zero-value asset, because there is no value field. Empty label falls back to the default. | `asset-form.tsx:48,55,245` |
| Metal price cleared or 0 in Settings | Nisab becomes 0, so **any positive wealth is zakatable** (probe: $1 gives due $0.03). NisabStatusCard shows `Infinity%`. A negative net with a 0 threshold gives `-Infinity%`. | `settings-page.tsx:267`, `nisab-status-card.tsx:13` |
| More than 2 decimals | `step="0.01"` makes native validation block submits such as 11.664 g (1 tola). | `asset-form.tsx:130,182,...` |
| Weight 0 in asset list | Renders a stray **"0"** (`0 && …`). | `asset-list.tsx:93` |
| Business and rental-income assets in lists and totals | Stored `value = 0`, so the list shows **$0.00** and the "Total Assets" header and category totals leave them out, while the engine does count them. | `asset-form.tsx:48,245`; `assets-manager.tsx:41,119`; `asset-list.tsx:57,111` |
| Header "Total Assets" | Sums exempt assets and stale metal values (frozen at the price when saved). | `assets-manager.tsx:41` |
| Deleting assets | Delete is synchronous; there is no concurrency. After all assets are deleted the Dashboard hides the stale `currentCalculation` (`hasAssets` guard). The Calculate page recomputes to a **$0 "Below Nisab" result instead of its empty state**. | `dashboard.tsx:93,102`; `calculation-page.tsx:39-52` |
| Liabilities only | `netWealth` goes negative, for example "Net Zakatable Wealth −$100.00" and "Amount Below Nisab". | Probe |
| Very large numbers | `parseFloat("1e400")` is `Infinity` and displays as "$∞". JSON persistence turns `Infinity` into `null`, so after a reload the amount is silently 0 (`null` coerces to 0 in arithmetic). Normal large values are fine within float precision. | `formatCurrency`, `JSON.stringify` |
| Missing hawl date | Badge "Hawl Pending" and the warning card, but **the amount is still shown as due** and can be marked paid. The Dashboard hides the hawl card; QuickStats shows "Not set". | `zakath-engine.ts:171`, `calculation-page.tsx:130,158`, `quick-stats.tsx:36` |
| Future hawl date | Accepted. The progress bar shows about 91%, and "days until due" counts to the *start* date. | Probe, §6.1 |
| On the hawl anniversary | The countdown resets to 354 days and the "due soon" banner disappears. There is no "due now" state. | `hijri.ts:64-66`, `dashboard.tsx:159` |
| Navigation and refresh | Every refresh lands on the Dashboard, and the back button leaves the app. | `app-shell.tsx:36` |
| Reset | `metalPrices.updatedAt` is restored to the module-load timestamp, and `localStorage.theme` is not cleared. | `zakath-store.ts:17-22,178-188` |
| Corrupted localStorage | There is no `migrate` or validation. zustand catches `JSON.parse` errors, but a structurally wrong object (for example `assets: null`) would crash `.reduce` and `.map`. | `zakath-store.ts:190-199` |
| No "Other" asset type | The engine supports it, but there is no UI to add one. | `assets-manager.tsx:26-33` |

---

## 10. Accessibility, responsiveness and theming

**Keyboard**

- Radix Select, Switch and Tabs are keyboard-accessible.
- **The onboarding nisab choice uses clickable `<div>`s** (`onboarding.tsx:192-224`) with no `tabindex`, `role` or key handler. Keyboard and screen-reader users can't choose the gold nisab during onboarding; they have to use the Settings switch later.
- The asset category cards are clickable `div`s (`assets-manager.tsx:122-126`). They are reachable only through the inner icon `Button`, whose click bubbles up to the card.
- There is no skip link. Switching pages doesn't move focus or update `document.title`.

**Accessible names**

- Icon-only buttons have no `aria-label`. Lucide icons are `aria-hidden`, so these buttons have no name at all:
  - mobile menu: `app-shell.tsx:85`
  - theme toggle: `:124`
  - every back arrow: `assets-manager.tsx:65`, `calculation-page.tsx:56,82`, `history-page.tsx:37`, `settings-page.tsx:79`
  - print: `calculation-page.tsx:95`
  - asset edit: `asset-list.tsx:113`
  - liability edit and delete: `liabilities-manager.tsx:210,217`
  - category "+": `assets-manager.tsx:140`
- **Labels:** "Use Gold Nisab" `<Label>` has no `htmlFor` and the Switch has no `id` (`settings-page.tsx:193,200`). "Property Purpose" has no association (`asset-form.tsx:162-164`). The other inputs are labelled correctly with `htmlFor`/`id`.

**ARIA and semantics**

- Nav buttons lack `aria-current`. The mobile toggle lacks `aria-expanded` and `aria-controls`.
- Progress bars expose no value (§4).
- The donut chart has no text alternative or table.
- The confirmation flows are inline, not dialogs, which is fine.
- Status messages ("marked as paid") are not announced (no `role="status"`).
- Headings: each page has one `h1` and cards use `div` titles. This is acceptable.

**Colour contrast** (WCAG ratios computed from the tokens):

| Pair | Light | Dark |
|---|---|---|
| foreground / background | 17.3 | 17.0 |
| muted-foreground / card | 5.97 | 5.82 |
| muted-foreground / muted | 5.17 | 4.95 |
| primary text / card | 6.85 | **4.22** |
| primary text / primary-10% tint | 5.88 | **3.86** |
| primary-foreground / primary (buttons) | 6.47 | **4.20** |
| accent text / accent-10% tint (hawl warnings) | **4.33** | **4.33** |
| destructive text / card | 5.38 | **3.49** |
| secondary-fg / secondary (active nav) | 12.1 | 11.9 |

The **bold** values fall below the WCAG AA threshold of 4.5:1 for normal text. Dark mode's primary green, the orange warnings, and dark destructive text need darker or lighter variants.

**Responsiveness**

- The nav collapses below `md`. Grids collapse to one column below `sm`/`lg`.
- **`container` is not centred.** In Tailwind v4 `.container` only sets `width:100%` and `max-width` (checked in the built CSS), with no `mx-auto`. On wide screens the header, main content and footer hug the left edge (`app-shell.tsx:82,154,177`).
- The Assets page header (`assets-manager.tsx:63-83`) is a non-wrapping row of the title and a `text-2xl` total. At 320–375px it gets squeezed or overflows. The `text-5xl` due amount (`calculation-page.tsx:115`) overflows for long IDR, PKR or LKR figures.
- The pie chart legend is placed vertically on the right next to a 100px-radius donut (`zakath-breakdown-chart.tsx:79-82`), and it overlaps the donut on narrow screens.

**Theming**

- A custom class toggle with `localStorage.theme` (§3.1). `next-themes` is not used.
- The app renders nothing until mount, so there is no hydration flash of the wrong theme. The very first paint is the blank light body, so dark-mode users may see a brief light flash.
- Ghost/outline buttons hover to orange `accent` (§2).
- `styles/globals.css` holds a second, unused theme.

---

## 11. Privacy and security

**localStorage**

1. `"zakath-calculator-storage"` (zustand persist):

```jsonc
{
  "state": {
    "settings": { "currency": "USD", "madhab": "hanafi", "hawlDate": "2025-01-15T00:00:00.000Z" /* or null */, "useGoldNisab": false },
    "assets": [{
      "type": "cash|gold|silver|stocks|rental|business|other", "label": "…", "value": 0, "unit": "USD", "isZakatable": true,
      "weightInGrams"?: 0, "isETF"?: false, "propertyType"?: "rental|trade|personal",
      "monthlyRent"?: 0, "annualExpenses"?: 0, "currentAssets"?: 0, "businessDebts"?: 0, "ownershipPercentage"?: 100,
      "id": "k3j9…", "lastUpdated": "ISO-8601"
    }],
    "liabilities": [{ "label": "…", "amount": 0, "dueWithinYear": true, "id": "…" }],
    "calculations": [{                       // one per "Mark as Paid"
      "date": "ISO-8601", "nisabGold": 0, "nisabSilver": 0, "nisabUsed": "silver", "nisabThreshold": 0,
      "totalZakatableWealth": 0, "totalLiabilities": 0, "netWealth": 0, "zakathDue": 0,
      "breakdown": { "cash": 0, "gold": 0, "silver": 0, "stocks": 0, "rental": 0, "business": 0, "other": 0 },
      "hawlMet": false, "isAboveNisab": true,
      "assetTotals": { /* same 7 keys */ }
    }],
    "hasCompletedOnboarding": true
  },
  "version": 0
}
```

2. `"theme"`: `"dark"` or `"light"` (`app-shell.tsx:45,58,61`).

Data handling:

- No cookies are set. `ui/sidebar.tsx` would set one, but it is unused.
- Financial data is stored **unencrypted** in plain localStorage on the device. Any script on the same origin can read it, and it is shared by everyone using that browser profile.
- There are no accounts, no server and no sync.

**Analytics:** `@vercel/analytics` `<Analytics/>` (`layout.tsx:41`), with default settings:

- In production on Vercel it loads `/_vercel/insights/script.js`.
- In development it loads `https://va.vercel-scripts.com/v1/script.debug.js` (confirmed in `node_modules/@vercel/analytics/dist/next/index.mjs`).
- It collects page views: URL path, referrer, and device/browser/OS/country, which Vercel derives. No custom events are sent, and no financial data reaches analytics. Because navigation is client state on a single URL, only the `/` page view is ever recorded.
- There is no consent banner or privacy notice.

**Network requests:** besides the Next.js bundles and the analytics script above, **there are none**. There are no price or FX APIs. Fonts are self-hosted at build time.

**Security:**

- There is no `dangerouslySetInnerHTML` in app code (only in the unused `ui/chart.tsx`), and no `eval`. React escapes user labels.
- No security headers or CSP are configured (`next.config.mjs`).
- `generateId` uses `Math.random`, which is fine for local IDs.

---

## 12. Build, config and deployment

| Item | Detail |
|---|---|
| Scripts | `dev: next dev`, `build: next build`, `start: next start`, `lint: eslint .` (`package.json:5-10`) |
| Resolved versions (fresh install) | next 16.2.0, react/react-dom 19.2.4, zustand 5.0.16, recharts 2.15.0, tailwindcss 4.3.3, typescript 5.7.3, @vercel/analytics 1.6.1, lucide-react 0.564.0 |
| Node | No `engines` field or `.nvmrc`. Next 16.2 requires **Node ≥ 20.9.0** (from its `package.json`). Tested on Node 22.14 / npm 11.5. |
| Lockfile | **None committed.** Caret ranges (`^`) give non-reproducible installs, and the README offers npm, yarn and pnpm. |
| `next.config.mjs` | `typescript.ignoreBuildErrors: true`, so the build log says "Skipping validation of types". `images.unoptimized: true` (no `next/image` is used anyway). |
| `tsconfig.json` | strict, `target: ES6`, `allowJs`, `incremental` (creates an untracked `tsconfig.tsbuildinfo` that is not in `.gitignore`), `paths @/*`. |
| `next-env.d.ts` | Committed with the dev route-types path. Running `next build` rewrites it, which dirties git. (I reverted it after the build.) |
| PostCSS/Tailwind | `@tailwindcss/postcss` only. Tailwind v4 CSS-first config, with no JS config. |
| Environment variables | **None.** There are no `process.env` or `NEXT_PUBLIC_*` references, and no `.env*` files. |
| Vercel | No `vercel.json`. The README says "Every merge to `main` will automatically deploy" (`README.md:7`), through the v0/Vercel Git integration. `.vercel/` is gitignored. Analytics needs to be enabled in the Vercel dashboard. |

**`npx tsc --noEmit`: passes**, exit code 0, with no errors.

- With `--noUnusedLocals --noUnusedParameters`, app code reports 11 unused items: `_geist`, `_geistMono`, `MoreHorizontal`, `Separator`, `Download`, `Share2`, `assets` (calc page), `formatCurrency` (dashboard), `entry` (chart legend), `Switch` (onboarding), `React` (theme-provider).

**`next build`: passes**, exit code 0. Output: "Compiled successfully", 3 static pages, routes `/` and `/_not-found`, both static (○). There was one warning, and it is specific to this machine: Next inferred the workspace root from `C:\Users\saadm\package-lock.json` because other lockfiles exist in parent folders. Setting `turbopack.root` or committing a lockfile in the repo removes it.

**`npm run lint`: fails.** The `eslint` binary is not installed (not in `devDependencies`), and there is no ESLint config.

---

## 13. Tests and quality

- **Tests:** none. There are no test files, no test runner, and no test script.
- **Lint and formatting:** the lint script is broken (§12). There is no Prettier config, and quote styles are mixed: app code uses `"`, `ui/*` and `layout.tsx` use `'`.
- **CI:** none (no `.github/`). Deployment happens only through v0/Vercel.
- **TypeScript `any`:** none in the repo (grep for `: any`, `as any`, `<any>`). There are loose `as` casts, for example `v as PropertyType` (`asset-form.tsx:163`) and `key as keyof ZakathBreakdown`.
- **TODOs and FIXMEs:** none. There are two "production" caveats in comments: `hijri.ts:23` and `zakath-store.ts:16`.
- **Dead code:**
  - 47 unused UI files
  - 2 duplicate hooks
  - `components/theme-provider.tsx`
  - `styles/globals.css`
  - 5 placeholder images
  - engine helpers `calculateDaysUntilHawl` and `LUNAR_YEAR_DAYS` (duplicated in hijri)
  - store action `updateFxRates`
  - the `Asset.unit`, `lastUpdated` and `MetalPrices.updatedAt` fields, which are written but never read
  - the 11 unused imports and locals above
- **Duplicated logic:**
  - `CURRENCIES` and `MADHABS` are defined twice (`onboarding.tsx:21-40`, `settings-page.tsx:29-48`)
  - the asset label maps appear three times (`asset-list.tsx:33-41`, `calculation-breakdown.tsx:22-30`, `zakath-breakdown-chart.tsx:12-20`, plus the categories in `assets-manager.tsx:26-33`)
  - the hawl-anniversary loop is in both `hijri.ts:59-69` and `zakath-engine.ts:156-167`
  - metal valuation happens in both `asset-form.tsx:57-60` and the engine
  - the deductible-liabilities sum is in both `liabilities-manager.tsx:30-32` and the engine
- **Store usage:** every component calls `useZakathStore()` with no selector, so each one re-renders on any store change.

---

## 14. Summary table

| Feature | Status | Notes |
|---|---|---|
| Accounts / auth / sync | **Not implemented** | Local-only zustand and localStorage |
| Live metal prices | **Not implemented** | Hardcoded USD defaults. Manual edits are not persisted (§8e,f). |
| Multi-currency | **Partly** | 11 display currencies, nisab converted with static rates. Metal assets are not converted (§8a), and amounts are relabelled rather than converted when the currency changes. |
| Madhab rules | **Not implemented** | Setting is stored, but nothing reads it (§7) |
| Hawl tracking | **Partly** | Date, countdown and progress exist, but Hijri dates are wrong by about 1.5–2 years, `isHawlMet` never resets, the due amount ignores the hawl, and there is a timezone off-by-one (§6.1, §8b,c, X3). |
| Crypto | **Not implemented** | No asset type. Only "other", which the UI can't create. |
| Receivables | **Not implemented** | Only as free text inside business "current assets" |
| Jewellery | **Partly** | Gold/silver by weight, no karat or purity, and no madhab exemption for personal jewellery. Only the global "Include in calculation" switch. |
| Pensions / retirement | **Not implemented** | |
| PDF export | **Partly** | `window.print()` only. The unused `Download` and `Share2` icons suggest export was planned. |
| Reminders / notifications | **Not implemented** | Only the in-app "due soon" banner (≤ 30 days) on the Dashboard |
| Data export / import | **Not implemented** | |
| i18n | **Not implemented** | English strings, en-US number and date formatting |
| AI features | **Not implemented** | |
| Tests | **Not implemented** | No tests, broken lint, no CI |

### Highest-impact fixes, in order

1. **§8l and §8d:** use `assetTotals.stocks += zakatableValue`, and derive the breakdown from `zakathDue`.
2. **§8a:** convert metal prices into the user's currency.
3. **§8b and §8c:** gate `zakathDue` on a cycle-aware hawl.
4. **§6.1 X2:** replace the Hijri conversion with `Intl.DateTimeFormat('en-u-ca-islamic-umalqura')`, which is built into modern browsers and needs no dependency.
5. **§8e and §8f:** persist and fetch prices.
6. **§9:** convert stored amounts when the currency changes, or store the currency per amount and convert in the engine.
7. **§8i:** model payments properly (amount, de-duplication, delete).
8. **X1** (chart colours), **X3** (timezone), and the accessibility fixes in §10.
