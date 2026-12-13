<!-- markdownlint-disable -->

# ZakathCalc screens guide (archived)

> **Archived record.** This walkthrough of the `saadmaz/zakath` prototype is preserved here unchanged, apart from this notice and link targets, because that repository has been deleted. It describes the prototype, not current Zakath Online software.

This is a walkthrough of every screen in the app as it exists in the code today. For each screen it covers what the user sees, what they can do, and the different states the screen can be in. Where a screen has a known problem, it gets a short ⚠️ note pointing to [TECHNICAL_AUDIT.md](zakathcalc-technical-audit.md).

The app is a single page: everything lives at `/`, and the URL never changes when you move between screens. Refreshing the browser always takes you back to the Dashboard, or to Onboarding if setup isn't finished. All data is stored in the browser's localStorage.

---

## Screen map

```
First visit ──► Onboarding (3 steps) ──► Dashboard
                                            │
            ┌───────────────┬───────────────┼───────────────┬──────────────┐
            ▼               ▼               ▼               ▼              ▼
        Dashboard        Assets         Calculate        History       Settings
                    (Assets | Liabilities
                          tabs)
```

| # | Screen | Component | Reached from |
|---|---|---|---|
| 0 | App shell (header, nav, footer) | `components/app-shell.tsx` | Wraps every screen except Onboarding |
| 1 | Onboarding | `components/onboarding/onboarding.tsx` | First visit, or after "Reset All Data" |
| 2 | Dashboard | `components/dashboard/dashboard.tsx` | Nav, the back arrow on every other screen, and where the app opens |
| 3 | Assets: Assets tab | `components/assets/assets-manager.tsx` | Nav, "Add Assets" / "Add Your First Asset" on the Dashboard, "Add Assets" on the empty Calculate screen |
| 3a | Assets: Add/Edit Asset form | `components/assets/asset-form.tsx` | Clicking a category card, or the pencil icon on an asset |
| 3b | Assets: Liabilities tab | `components/assets/liabilities-manager.tsx` | The "Liabilities" tab on the Assets screen |
| 4 | Calculate | `components/calculator/calculation-page.tsx` | Nav, "Calculate" on the Dashboard |
| 5 | History | `components/history/history-page.tsx` | Nav, "View All" in Recent Calculations |
| 6 | Settings | `components/settings/settings-page.tsx` | Nav, "Set Hawl Date" link on Calculate |

There are no modals, dialogs, toasts or separate routes. Forms and confirmations appear inline on the page.

---

## 0. App shell

The shell is the frame around every screen once onboarding is done.

```
┌──────────────────────────────────────────────────────────────────────┐
│ [☰]  [🧮] ZakathCalc     Dashboard  Assets  Calculate  History  Settings   [🌙] │  ← sticky header
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│                       (current screen here)                          │
│                                                                      │
├──────────────────────────────────────────────────────────────────────┤
│        ZakathCalc - Calculate your Zakath with confidence            │
│  Based on Islamic jurisprudence. Always consult with a qualified     │
│              scholar for complex situations.                         │
└──────────────────────────────────────────────────────────────────────┘
```

| Element | Behaviour |
|---|---|
| Logo | Calculator icon plus "ZakathCalc". It is not clickable. |
| Nav (desktop, ≥ 768px) | Five buttons with icons: Dashboard, Assets, Calculate, History, Settings. The active one is shaded. |
| Hamburger (mobile, < 768px) | Toggles a vertical list of the same five items under the header. Choosing one closes the list. The icon switches between ☰ and ✕. |
| Theme toggle | Moon icon in light mode, sun icon in dark mode. The choice is remembered in localStorage. On the first visit it follows the system setting. |
| Footer | Fixed disclaimer text. |

- While the app loads, the screen is blank. Nothing renders until the browser has read the saved data.
- ⚠️ Content is left-aligned on wide screens rather than centred (audit §10).
- ⚠️ Icon buttons have no accessible names (audit §10).

---

## 1. Onboarding

Onboarding is a full-screen card centred on the page. It is shown until setup is finished, and the header and nav are hidden while it is up.

```
┌──────────────────────────────────────┐
│               ( ✨ )                 │
│        Welcome to ZakathCalc         │
│ Let's set up your Zakath calculator  │
│        in just a few steps           │
│  ▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░   │  ← progress bar
│            Step 1 of 3               │
│                                      │
│   (step content)                     │
│                                      │
│   [ Back ]          [ Continue → ]   │
└──────────────────────────────────────┘
```

### Step 1: Currency and School of Thought

- Info strip: 💲 "Select Your Currency" with the subtitle "All calculations will be displayed in this currency".
- **Currency** dropdown, default USD. Options:
  - $ US Dollar (USD)
  - £ British Pound (GBP)
  - € Euro (EUR)
  - Rs Sri Lankan Rupee (LKR)
  - AED UAE Dirham (AED)
  - SAR Saudi Riyal (SAR)
  - RM Malaysian Ringgit (MYR)
  - Rs Pakistani Rupee (PKR)
  - ₹ Indian Rupee (INR)
  - ৳ Bangladeshi Taka (BDT)
  - Rp Indonesian Rupiah (IDR)
- **School of Thought** dropdown, default Hanafi. Options: Hanafi, Shafi'i, Maliki, Hanbali.
  - ⚠️ The choice is saved but has no effect anywhere in the app.
- Buttons: **Continue →**

### Step 2: Hawl date

- Info strip: 📅 "Set Your Hawl Date" with the subtitle "When did your wealth first reach the nisab threshold?"
- **Hawl Anniversary Date**: the browser's date picker. It is optional. The hint reads "If you're unsure, you can set or update this later in settings".
- Explainer box "What is Hawl?": a lunar year of 354 days during which wealth must stay at or above nisab.
- Buttons: **Back**, **Continue →**
- There is no validation, so any date is accepted, including future ones.

### Step 3: Nisab preference

- Info strip: ⚖️ "Nisab Preference" with the subtitle "Choose which nisab standard to use".
- Two selectable cards. The selected card gets a green border and a ✓.
  - **Silver Nisab (Recommended)**: "612.36 grams of silver - Lower threshold, more inclusive". This is the default.
  - **Gold Nisab**: "87.48 grams of gold - Higher threshold".
- Note: "Most scholars recommend using the silver nisab…"
- Buttons: **Back**, **Get Started ✓**

**On "Get Started":** the app saves currency, madhab, hawl date (or none) and the nisab choice, marks onboarding as done, and goes to the Dashboard.

⚠️ The nisab cards can only be chosen with a mouse or touch, not with the keyboard (audit §10).

---

## 2. Dashboard

The Dashboard is the home screen. Its content depends on whether you have added any assets.

```
Good morning                                   [+ Add Assets] [🧮 Calculate]
Your Zakath overview for this year

┌ Total Zakatable ┐┌ Zakath Due ★    ┐┌ Deductible Debts┐┌ Days Until Hawl ┐
│ $12,000.00      ││ $300.00         ││ $0.00           ││ 214             │
└─────────────────┘└─────────────────┘└─────────────────┘└─────────────────┘

┌ ⚖ Nisab Status ─────────────────┐┌ 📈 Asset Breakdown ───────────────┐
│ ✓ Above Nisab                   ││        ◯ donut chart     Cash 80% │
│ Zakath is obligatory…           ││                          Gold 20% │
│ Your Net Wealth     $12,000.00  │└────────────────────────────────────┘
│ Nisab Threshold        $581.74  │
│ Amount Above Nisab  $11,418.26  │
│ Percentage of Nisab    2062.8%  │
│ Nisab Reference Values          │
│  Gold Nisab (87.48g)  $6,604.74 │
│  Silver Nisab (612.36g) $581.74 │
└─────────────────────────────────┘

┌ 📅 Hawl Progress ──────────────────────────────────────────────────┐
│ Progress through current Hawl                                  40% │
│ ▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░                                    │
│ Started                                         January 15, 2025   │
│ Days until next Zakath due                              214 days   │
└────────────────────────────────────────────────────────────────────┘

┌ 🕘 Recent Calculations ─────────────────────────── View All > ─┐
│ ✓ $300.00   March 2, 2026                     Net Wealth $12,000 │
└──────────────────────────────────────────────────────────────────┘
```

### Header

- **Greeting** based on the time of day: "Good morning" (before 12:00), "Good afternoon" (before 17:00), otherwise "Good evening".
- **Subtitle:** "Your Zakath overview for this year" when you have assets, otherwise "Start by adding your zakatable assets".
- Buttons: **+ Add Assets** (goes to Assets) and **🧮 Calculate** (goes to Calculate).

### States

| State | What shows |
|---|---|
| No assets | A dashed "empty" card: 🪙 "No assets added yet", explanation text, and an **+ Add Your First Asset** button. The Hawl card and Recent Calculations can still appear if they have data. |
| Has assets | Quick stats, Nisab Status, Asset Breakdown chart, plus the sections below |
| Hawl date set | The Hawl Progress card |
| Hawl ≤ 30 days away | An orange banner inside the Hawl card: "Your Zakath is due soon. Make sure to calculate and pay on time." |
| At least one paid record | Recent Calculations, showing the latest 3 |

### Sections

**Quick stats (4 tiles):**

| Tile | Shows | Sub-text |
|---|---|---|
| Total Zakatable Wealth | Sum of all zakatable assets | "Your total zakatable assets" |
| Zakath Due | 2.5% of net wealth, or $0. The tile is highlighted green when the amount is above 0. | "2.5% of net wealth" or "Below nisab threshold" |
| Deductible Debts | Debts marked "due within the year" | "Debts due within the year" |
| Days Until Hawl | Number of days, or "Not set" | "Until your Zakath is due" or "Set your hawl date" |

The sub-text lines are defined in the code but never displayed. Only the label and the value render.

**Nisab Status card:**

- A badge showing ✓ "Above Nisab" ("Zakath is obligatory on your wealth") or ✗ "Below Nisab" ("Zakath is not obligatory at this time").
- Net wealth, nisab threshold, the amount above or below nisab, and the percentage of nisab.
- Reference values for both the gold and silver nisab.

**Asset Breakdown chart:**

- A donut chart of zakatable value by category, with a legend showing the percentage for each category. Hovering shows the amount.
- Empty state: "No zakatable assets to display".
- ⚠️ The slice colours are likely broken (audit §8 X1).

**Hawl Progress card:** a progress bar, the start date and the days until due.

- ⚠️ The countdown resets to 354 on the due date itself (audit §6.1).

**Recent Calculations:** the latest 3 "Mark as Paid" records, each showing the amount, date and net wealth. **View All >** goes to History.

**When it calculates:** the Dashboard recalculates automatically each time it opens, and whenever the number of assets changes.

---

## 3. Assets

This screen is used to manage what you own and what you owe.

```
[←]  Manage Assets                                         Total Assets
     Add and manage your zakatable assets and liabilities    $12,000.00

[ Assets | Liabilities ]

┌ 💳 Cash & Savings  [+]┐┌ 💎 Gold           [+]┐┌ 💎 Silver         [+]┐
│ 2 items               ││ 1 item               ││ 0 items              │
│ $10,000.00            ││ $2,000.00            ││                      │
└───────────────────────┘└──────────────────────┘└──────────────────────┘
┌ 📈 Investments    [+]┐┌ 🏢 Real Estate    [+]┐┌ 💼 Business       [+]┐
│ 0 items               ││ 0 items              ││ 0 items              │
└───────────────────────┘└──────────────────────┘└──────────────────────┘

┌ All Assets ───────────────────────────────────────────────────────┐
│ 💳 Cash (2)                                           $10,000.00   │
│   Savings account                                 $8,000.00  [✎]   │
│   Wallet                    [Exempt]              $2,000.00  [✎]   │
│ 💎 Gold (1)                                            $2,000.00   │
│   Wedding set   26.5g                             $2,000.00  [✎]   │
└────────────────────────────────────────────────────────────────────┘
```

### Header

- **←** goes back to the Dashboard.
- **Total Assets** is the sum of every asset's stored value. It includes exempt assets.
  - ⚠️ Business and rental-income properties show as $0 here (audit §9).

### Tabs: Assets | Liabilities

### 3.0 Assets tab: category grid

There are six clickable cards. Each shows an icon, a name, an item count, and the category total when it is above 0.

| Card | Description shown when adding |
|---|---|
| Cash & Savings | Bank accounts, savings, and physical cash |
| Gold | Gold jewelry, coins, and bars |
| Silver | Silver jewelry, coins, and bars |
| Investments | Stocks, ETFs, and mutual funds |
| Real Estate | Rental and trade properties |
| Business | Business assets and inventory |

Clicking a card opens the **Add** form in place of the grid.

**All Assets list:** shown when at least one asset exists. It groups assets by type, and each group shows a count badge and a total. Each row shows:

- the name, plus an **Exempt** badge if the asset is excluded
- extra detail lines for the weight (e.g. "26.5g"), the property type (e.g. "rental property"), or "ETF (30% zakatable)"
- the value
- a **✎** button that opens the Edit form

⚠️ A gold or silver item with no weight shows a stray "0" (audit §9).

### 3a. Add/Edit Asset form

The form appears as a card titled "Add {Category}" or "Edit Asset", with the category description underneath.

**Fields every type has:**

- **Name / Description**: optional. If left empty, the asset gets a default name: Cash Account, Gold, Silver, Investment, Property or Business.
- **Include in Zakath Calculation**: a toggle, on by default, with the hint "Toggle off for exempt assets".

**Fields by type:**

| Type | Extra fields |
|---|---|
| Cash & Savings | **Value ({currency})**, required |
| Gold / Silver | **Weight (grams)**. A hint shows "Current gold price: {currency} 75.50 per gram". The value is worked out from the weight, and there is no value field. ⚠️ The price shown is USD even though it is labelled with your currency (audit §8a). |
| Investments | **Value**, plus a toggle **Is this an ETF or Index Fund?** ("ETFs use 30% zakatable proxy approach"). ⚠️ The 30% doesn't actually reduce the amount due (audit §8l). |
| Real Estate | **Property Purpose** dropdown, explained below this table |
| Business | **Current Assets** ("Cash + inventory + receivables"), **Business Debts**, **Your Ownership (%)** (0–100, default 100). ⚠️ 0% is treated as 100%. |

Real Estate fields depend on the **Property Purpose** you pick:

- **Rental Income Property:** **Monthly Rent** and **Annual Expenses** ("Maintenance, taxes, insurance"). The app counts rent × 12 − expenses.
- **Property for Sale/Trade:** **Market Value**, required.
- **Personal Residence (Not Zakatable):** **Value**. It counts as 0 toward zakath.

**Buttons:**

- **Cancel**: closes the form.
- **Delete**: only when editing. It deletes immediately, with no confirmation.
- **Add Asset** or **Update Asset**: saves and closes the form.

There are no error messages beyond the browser's built-in "please fill in this field" and number-format prompts. Number fields accept at most 2 decimal places.

### 3b. Liabilities tab

```
┌ 📉 Total Liabilities   ┐┌ 📉 Deductible from Zakath ┐
│ $5,000.00              ││ $1,200.00                 │
└────────────────────────┘└───────────────────────────┘

[ + Add Liability ]

┌ Your Liabilities ──────────────────────────────────────────────┐
│ Credit card   [Deductible]                    $1,200.00 [✎][🗑] │
│ Car loan      [Not Deductible]                $3,800.00 [✎][🗑] │
└─────────────────────────────────────────────────────────────────┘

Note: Only debts that are due within the current Zakath year are deductible…
```

- **Summary cards:** Total Liabilities (all debts) and Deductible from Zakath (only those due within the year).
- **+ Add Liability** opens an inline form:
  - **Description**: optional, placeholder "e.g., Credit card balance, Loan payment", default "Debt".
  - **Amount ({currency})**: required. There is no minimum, so negative numbers are accepted. ⚠️
  - **Due Within This Year**: a toggle, on by default, with the hint "Only debts due within the year are deductible".
  - Buttons: **Cancel**, **Add/Update Liability**.
- **List:** each row shows the name, a **Deductible** or **Not Deductible** badge, the amount, **✎** to edit, and **🗑** to delete immediately with no confirmation.
- **Info note** card about which debts can be deducted (e.g. only the portion of a mortgage due this year).
- With no liabilities, only the summary cards ($0), the add button and the note are shown.

---

## 4. Calculate

This screen shows the zakath result. **There is no "calculate" button: the calculation runs every time this screen opens.**

```
[←]  Zakath Calculation                                         [🖨]
     October 22, 2026 (9 Dhu al-Qi'dah 1449 AH)

┌──────────────────────────────────────────────────────────────────┐
│                       Your Zakath Due                            │
│                         $300.00                                  │
│               2.5% of your net zakatable wealth                  │
│     [Above Nisab]  [Hawl Pending]  [Silver Nisab]                │
│                    [ ✓ Mark as Paid ]                            │
└──────────────────────────────────────────────────────────────────┘

┌ ⚠ Hawl Not Yet Complete ─────────────────────────────────────────┐
│ Your wealth is above the nisab threshold, but you need to wait…  │
│ Set Hawl Date                                                    │
└──────────────────────────────────────────────────────────────────┘

┌ 🧮 Calculation Breakdown ────────────────────────────────────────┐
│ Zakatable Assets                                                 │
│  💳 Cash & Savings                 $10,000.00   Zakath: $250.00  │
│  💎 Gold                            $2,000.00   Zakath: $50.00   │
│ ──────────────────────────────────────────────────────────────── │
│ Total Zakatable Assets                          $12,000.00       │
│ 📉 Deductible Liabilities                      - $0.00           │
│ Net Zakatable Wealth                            $12,000.00       │
│ Nisab Threshold (silver)                           $581.74       │
│ ┌ Zakath Due (2.5%)   $12,000.00 x 2.5%          $300.00 ┐       │
│ Zakath by Asset Type                                             │
│  [Cash & Savings  $250.00  83.3%] [Gold  $50.00  16.7%]          │
└──────────────────────────────────────────────────────────────────┘

┌ ℹ Nisab Reference ───────────────────────────────────────────────┐
│ [Gold Nisab (87.48g)  $6,604.74] [Silver Nisab (612.36g) $581.74 │
│                                   Currently Used]                │
└──────────────────────────────────────────────────────────────────┘

┌ Important Notes ─────────────────────────────────────────────────┐
│ • Zakath is calculated at 2.5% of your net zakatable wealth      │
│ • Only wealth held for a full lunar year (Hawl) is zakatable     │
│ • Personal necessities like your home, vehicle… are exempt       │
│ • Debts due within the year are deductible                       │
│ • Consult with a qualified Islamic scholar for complex situations│
└──────────────────────────────────────────────────────────────────┘
```

### Sections

| Section | Details |
|---|---|
| Header | **←** back, the title, today's date in Gregorian and Hijri, and a **🖨 Print** button (opens the browser print dialog). ⚠️ The Hijri date is wrong by about 1.5–2 years (audit §6.1). |
| Result card | The large amount due. The subtitle reads "2.5% of your net zakatable wealth" or "No Zakath due - below nisab threshold". Badges show Above/Below Nisab, Hawl Complete/Hawl Pending, and Silver/Gold Nisab. The card has a green border when above nisab. |
| Mark as Paid | Only shown when the amount due is above 0. After clicking, it is replaced with "✓ Zakath marked as paid - May Allah accept it", and a record is saved to History. ⚠️ If you leave and come back, the button reappears and the same payment can be recorded again (audit §8i). |
| Hawl warning | Shown when wealth is above nisab but the hawl is not complete or no hawl date is set. It contains a **Set Hawl Date** link to Settings. ⚠️ The amount is still shown as due (audit §8b). |
| Calculation Breakdown | One line per category: its value and "Zakath: …". Then total, deductible liabilities (when above 0), net wealth, nisab threshold, and the final "Zakath Due (2.5%)" box. When there are 2 or more categories, a "Zakath by Asset Type" grid shows the amount and % per category. ⚠️ These per-category figures don't add up to the total due when you have debts or ETFs, and they still show amounts when you're below nisab (audit §8d). |
| Nisab Reference | Two tiles for gold and silver nisab in your currency. The one in use is highlighted and has a "Currently Used" badge. |
| Important Notes | Five fixed bullet points. |

### States

| State | What shows |
|---|---|
| First moment on a fresh load | "No Assets to Calculate" with an **Add Assets** button. This disappears almost instantly. |
| No assets | A $0.00 result marked "Below Nisab". The empty state above effectively never stays on screen. |
| Below nisab | $0.00, "No Zakath due…", and no Mark as Paid button |
| Above nisab, hawl pending | The amount, the "Hawl Pending" badge, the warning card, and Mark as Paid |
| Above nisab, hawl complete | The amount, "Hawl Complete", and Mark as Paid |

**Print view:** the screen header is hidden and replaced with a centred title, "Zakath Calculation Report", plus the date. The app's top bar and footer still print.

---

## 5. History

History is a log of every "Mark as Paid".

```
[←]  Zakath History
     Your past Zakath calculations and payments

┌ ✓ Total Zakath Paid ┐┌ 📈 Average Zakath ┐┌ 📅 Payments Made ┐
│ $550.00             ││ $275.00           ││ 2                │
└─────────────────────┘└───────────────────┘└──────────────────┘

┌ 🕘 All Calculations ─────────────────────────────────────────────┐
│ ┌──────────────────────────────────────────────────────────────┐ │
│ │ ✓ $300.00                                   [Silver Nisab]   │ │
│ │ March 2, 2026 (… AH)                                         │ │
│ │ [Net Wealth $12,000] [Total Assets $12,000] [Liabilities $0] │ │
│ │ Zakath by Asset Type:  [cash: $250.00] [gold: $50.00]        │ │
│ └──────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

| Element | Details |
|---|---|
| Summary tiles | **Total Zakath Paid** (sum of the amounts due when each payment was marked), **Average Zakath**, and **Payments Made** (the number of records) |
| Entry | The amount, the Gregorian and Hijri dates, a nisab badge, net wealth, total assets, liabilities, and a badge per category |
| Order | Newest first |
| Empty state | 🕘 "No History Yet": "Your Zakath calculation history will appear here once you mark payments as completed." |

Missing features: you can't edit or delete an entry, and you can't record how much you actually paid. The amount shown is the calculated amount due. The only way to clear history is Settings → Reset All Data.

---

## 6. Settings

```
[←]  Settings
     Configure your Zakath calculator preferences

┌ 📅 Hawl Date ────────────────────────────────────────────────────┐
│ Hawl Anniversary Date  [ 2025-01-15  📅 ]                        │
│ This is when your wealth first reached the nisab…                │
│ ┌──────────────────────────────────────────────────────────────┐ │
│ │ Hawl Started                              January 15, 2025   │ │
│ │ Hijri Date                                 … AH              │ │
│ │ Progress                                              40%    │ │
│ │ ▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░                                │ │
│ │ Days until next Zakath due                         214 days  │ │
│ └──────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
┌ 💲 Currency ─────────────────────────────────────────────────────┐
│ Currency  [ $ - US Dollar (USD)  ▾ ]                             │
└──────────────────────────────────────────────────────────────────┘
┌ ⚖ Nisab Preference ──────────────────────────────────────────────┐
│ Use Gold Nisab                                            [ ○ ]  │
│ Using silver nisab (612.36g of silver) - recommended             │
│ ℹ Most scholars recommend using the silver nisab…                │
└──────────────────────────────────────────────────────────────────┘
┌ ⚙ School of Thought ─────────────────────────────────────────────┐
│ Madhab  [ Hanafi ▾ ]                                             │
└──────────────────────────────────────────────────────────────────┘
┌ 💲 Metal Prices ─────────────────────────────────────────────────┐
│ Gold Price (per gram, USD) [75.5 ]  Silver Price (per gram, USD) [0.95] │
│ These prices are used to calculate the nisab thresholds…         │
└──────────────────────────────────────────────────────────────────┘
┌ ⚠ Danger Zone ───────────────────────────────────────────────────┐
│ [ 🗑 Reset All Data ]                                            │
└──────────────────────────────────────────────────────────────────┘
```

Every change saves immediately; there is no Save button.

| Section | Control | Saved after reload? | Notes |
|---|---|---|---|
| Hawl Date | Date picker. Clearing it removes the hawl date. When a date is set, a panel shows the start date, the Hijri date, a progress bar and the days until due. | ✅ | ⚠️ The date can show a day early west of UTC, and the Hijri date is wrong (audit §8 X2, X3). |
| Currency | Dropdown with the same 11 currencies as onboarding | ✅ | ⚠️ Existing amounts are relabelled, not converted (audit §9). |
| Nisab Preference | **Use Gold Nisab** toggle. The text underneath shows which nisab is in use. | ✅ | |
| School of Thought | **Madhab** dropdown: Hanafi, Shafi'i, Maliki, Hanbali | ✅ | ⚠️ The description says it "affects scholarly notes shown", but it changes nothing. |
| Metal Prices | Gold and silver price per gram in USD (defaults 75.5 and 0.95) | ❌ | ⚠️ Edits are lost on reload. Clearing a field sets the price to 0, which makes the nisab 0 while it's empty (audit §8e, §9). |
| Danger Zone | **Reset All Data**. Clicking it shows inline confirmation text: "Are you sure? This will delete all your assets, liabilities, calculations, and settings. This action cannot be undone." with **Cancel** and **Yes, Reset Everything** buttons. | n/a | Confirming wipes everything and sends you back to Onboarding. Your light/dark choice is kept. |

FX (exchange) rates are not shown or editable anywhere.

---

## Shared conventions

- **Back arrow (←)** on the Assets, Calculate, History and Settings screens always returns to the Dashboard.
- **Money** is always formatted US-style with 2 decimals, e.g. `₹1,234,567.50` or `IDR 1,234,567.50` (audit §8m).
- **Dates** are formatted US-style, e.g. "January 15, 2025".
- **Colours:** green (primary) means positive or obligatory states; orange (accent) is used for warnings such as hawl pending and due soon; red (destructive) is for debts and delete/reset actions.
- **Dark mode** is available on every screen through the header toggle. Onboarding follows the saved choice, but it has no toggle of its own.

## Not present (often expected)

These are not in the app today: login or accounts, live gold or FX prices, crypto or receivables or pension asset types, an "Other" asset type in the UI (the engine supports it), PDF or CSV export, data import, reminders or notifications, other languages, editing or deleting history entries, and a record of the actual amount paid.
