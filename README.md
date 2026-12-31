# FX Variance Cockpit

**A Power BI report that restates a global pharma company's sales into any currency, using the right exchange rate for every scenario, and shows how actuals really compare with budget.**

<p align="center">
  <img src="images/dashboard.PNG" alt="FX Variance Cockpit: single-page Power BI report" width="900">
</p>

<p align="center">
  <img src="images/dashboard-settings-open.PNG" alt="The same page with the settings panel open" width="900"><br>
  <em>Settings panel open: currency, display unit, decimals and the filters sit behind one button.</em>
</p>

<img src="images/model.PNG" alt="Model view: star schema" width="700">

> Built from a Power BI assessment brief and extended well beyond it: a rate lookup that works for every currency pair, a like-for-like variance and one shared number format. The traps I designed around are [below](#pitfalls-the-model-handles).

---

## Why this is harder than it looks

Net sales arrive in EUR, CHF, TRY, RUB and USD across five scenarios: Actuals, Budget and three forecasts. Finance wants **one number, in one currency, that they can trust.**

| The catch | How the report handles it |
|---|---|
| Every scenario needs a **different type of FX rate**: Actuals use the monthly rate, Budget the fixed budget rate, forecasts the hyper-inflation rate | A scenario-to-rate-type mapping table, then a rate lookup for every sales row in DAX |
| The fiscal year runs **July to June** | Fiscal calendar generated in Power Query. The key `FY × 1000 + fiscal month` (e.g. `2026001` = Jul 2025) matches the FX table exactly |
| Some currency pairs have **no direct rate** (e.g. EUR → GBP) | Falls back to converting through USD, which is how the rate table itself is built |
| **Actuals stop in December**, but the budget runs to June | Variance compares Budget only over the months that have Actuals, never 6 months against 12. Against the full-year budget, the same actuals would read about -49% (EUR) instead of the true +3.8% |
| Executives read it at a glance | Currency symbol, K / M / absolute units and decimals all follow slicers. Empty states say *why* they are empty |

## What's in the report

- **Title banner and header card:** what is being shown (market, currency, period).
- **Settings panel:** a Show / Hide toggle in the banner opens a side panel with reporting currency (USD, EUR, GBP, CHF), display unit (Absolute, Thousands, Millions), decimals, and the fiscal month and market filters. Every visual follows them.
- **Four KPI cards:** Actual, Budget (same months), Variance and Variance %, coloured green or red by sign.
- **Sales Variance by Product: Actuals vs Budget:** value labels on the bars, no axis, so the gap per medicine reads directly.
- **Monthly Actuals vs Budget with Variance:** a table with Actuals, Budget, Variance and Var % per month.
- **Monthly Variance % vs Budget:** which months beat or missed the budget.

## Under the hood

### Model

```mermaid
erDiagram
    Dim_Date     ||--o{ Fact_Sales : "Date = Calendar Date"
    Dim_Market   ||--o{ Fact_Sales : "Market"
    Dim_Product  ||--o{ Fact_Sales : "Product"
    Dim_Scenario ||--o{ Fact_Sales : "Scenario"
    Fact_Sales   }o..o{ Global_FX_Rates : "LOOKUPVALUE (4 keys, no relationship)"
```

`Dim_Scenario` carries the rate type for each scenario. `Dim_Currency`, `Format Slicer` and `Decimals` are disconnected tables that only feed slicers. The FX table is looked up with `LOOKUPVALUE` because the match needs four keys at once: from-currency, to-currency, fiscal period and rate type.

### The conversion, in one measure

```dax
Rate = COALESCE(DirectRate, LegToUSD * LegFromUSD)
RETURN 'Fact_Sales'[Net Sales Local] * Rate
```

For each sales row: use the direct rate if one exists, otherwise multiply the two legs through USD. A missing rate returns `BLANK()`, never a made-up zero. Full measure: [`model/measures.dax`](model/measures.dax).

### Like-for-like variance

```dax
Budget Sales Card =
VAR ActualDates =
    CALCULATETABLE(VALUES('Fact_Sales'[Calendar Date]),
        'Fact_Sales'[Scenario] = "Actuals", ALL('Dim_Scenario'[Scenario]))
RETURN
    CALCULATE([Value Adjusted],
        'Dim_Scenario'[Scenario] = "Budget", ALL('Dim_Scenario'[Scenario]),
        TREATAS(ActualDates, 'Dim_Date'[Date]))
```

Find the dates that have Actuals, then total Budget for those dates only.

### One format string for everything

A single `Currency Format String` measure builds the symbol, decimals and K/M suffix, and is used as the dynamic format string of every money measure. Change the Unit or Decimals slicer and the cards, the table and the chart labels stay in agreement.

## Pitfalls the model handles

1. **A currency with no direct rate.** The slicer offers GBP, but the rate table only holds GBP rates *from USD*, so a direct lookup returns nothing for EUR and CHF rows. The measure triangulates through USD. I checked that the table's own EUR to CHF rates equal EUR to USD x USD to CHF in all 36 cases, so this follows the data's own method.
2. **Comparing unequal periods.** Actuals cover July to December and Budget the full fiscal year. Set side by side, EUR 279.5M of actuals against EUR 549.1M of budget reads as **-49%**. Restricting Budget to the months that have Actuals (EUR 269.3M) gives the real variance: **+3.79%**.
3. **Number formats that disagree.** Cards, table and chart labels share one `Currency Format String`, so symbol, decimals and K / M units always agree.
4. **A dimension with the wrong grain.** `Dim_Market` carries no currency, because a market can trade in several. The currency lives on each sales row.

## Repository guide

```
model/
  measures.dax            every DAX measure, commented
  tables.dax              the Decimals selector table
  power-query/            one .m file per query (fact, FX rates, dimensions, fiscal calendar)
theme/
  FX_Variance_Cockpit_Theme.json   custom Power BI theme
docs/
  design-decisions.md     why each choice was made, plus interview-style Q&A
images/                   screenshots (report page, settings panel open, model view)
```

## Rebuild it

1. In Power BI Desktop, create each query from `model/power-query/` (Home → Transform data → New Source → Blank Query → Advanced Editor). Set `DataFolder` in the two CSV queries.
2. Create the relationships shown in the model diagram. Mark `Dim_Date` as a date table and sort `Month Display` by `FiscalPeriodKey`.
3. Add `Decimals` from `model/tables.dax`, then the measures from `model/measures.dax`. Set the dynamic format string of the money measures to `[Currency Format String]`.
4. Import the theme (Design → Themes → Browse for themes).

## Data note

The sales and FX data come from an assessment dataset and are not included in this repository. The expected columns are:

- **Sales:** Scenario, Market, FromCurrency, Net Sales Local, Calendar Date, Product
- **FX rates:** Overall FX Rate, From Currency, To Currency, Fiscal Year/Period, Rate Type

## How it was built

Power BI Desktop, DAX and Power Query (M). I rebuilt and extended the original with AI assistance (Claude) as a pair-programming partner, and every design choice is written up in [`docs/design-decisions.md`](docs/design-decisions.md) so that I can explain and defend it.
