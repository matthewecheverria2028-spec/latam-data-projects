# Latin American Sovereign Debt Risk Dashboard

**A SQL and Power BI screen of external debt risk across 17 Latin American and Caribbean economies (2010-2022).**

## Key Finding

Which country looks riskiest depends on how risk is measured. Suriname has the highest overall debt burden, Argentina the highest refinancing risk, and Colombia the heaviest debt service. A single debt ranking would miss two of the three. There is also no simple region-wide link between debt and GDP growth: the most extreme point, Guyana, reflects its offshore oil boom from 2020 on, not its debt.

## Dashboard

![Dashboard screenshot](./dashboard_screenshot.png)

*(Built in Power BI. The .pbix file isn't included because it was built on a school-managed account.)*

## Data & Method

- **Source:** World Bank International Debt Statistics and World Development Indicators, pulled with the `wbgapi` Python package
- **Sample:** 17 LAC economies, 2010-2022. Chile, Costa Rica, Panama and Uruguay had no debt data, so they stay blank in the table and the queries filter them out.
- **Pipeline:** Python, then a SQLite database, then SQL queries (including a window function for year-over-year change), then an exported table for Power BI
- **Indicators:** External debt (% of GNI), short-term debt (% of total external debt), debt service (% of exports), GDP growth, inflation

## SQL Queries

1. Debt burden ranking in the most recent year
2. Year-over-year change in debt service (window function)
3. Refinancing risk flag based on short-term debt share (Lower / Moderate / Elevated)
4. Average debt burden vs. average GDP growth by country

## Files

- [`lac_debt_sql_powerbi.ipynb`](./lac_debt_sql_powerbi.ipynb): data pull, SQL database, all four queries, Power BI export
- [`debt_risk_brief.md`](./debt_risk_brief.md): written findings brief
- `dashboard_screenshot.png`: screenshot of the Power BI dashboard

## Caveats

This is a risk screen from public data, not a full debt sustainability analysis. It doesn't account for the currency the debt is in, detailed maturity profiles, or market access. See the brief for more.
