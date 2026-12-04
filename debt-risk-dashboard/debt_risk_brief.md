# Sovereign External Debt Risk in Latin America and the Caribbean

**Risk screening brief | 17 LAC economies, 2010-2022**

---

## Summary

Using World Bank International Debt Statistics for 17 Latin American and Caribbean (LAC) economies, I built a SQL database and a Power BI dashboard to screen for external debt risk on three measures: overall debt burden, short-term refinancing exposure, and debt service relative to exports. Risk does not sit with one country or one factor. Argentina has the highest refinancing risk, Colombia and El Salvador the heaviest debt service, and Suriname and Nicaragua the largest debt burdens. There is also no simple region-wide link between debt and growth; the most unusual data points come from country-specific events, such as Guyana's oil boom and Suriname's default.

## Background

A country with a lot of short-term debt, or with debt payments rising fast, can run into trouble if global credit tightens or its export earnings fall. A single debt-to-GDP number can hide that, because a country can look fine on one measure and risky on another. That's why this screen uses three measures together.

## Data and Method

The data comes from the World Bank's International Debt Statistics and World Development Indicators, pulled with the `wbgapi` Python package, for 2010-2022. Chile, Costa Rica, Panama and Uruguay returned no debt data. I kept them as blanks instead of filling in zeros, since no data does not mean no debt, and the queries filter blanks out. That leaves 17 countries.

I loaded the panel into a SQLite database and ran four queries:
1. **Debt burden ranking:** which countries have the highest external debt relative to Gross National Income (GNI) in 2022.
2. **Fastest-rising debt service:** a SQL window function (`LAG`) computes each country's year-over-year change in debt service as a share of exports.
3. **Refinancing risk flag:** countries are labeled by short-term debt as a share of total external debt. A high short-term share means more debt has to be refinanced soon, which is risky if credit markets tighten.
4. **Debt vs. growth:** each country's average debt burden compared with its average GDP growth over 2010-2022.

The results were exported to one table and built into a Power BI dashboard.

## Findings

**Debt burden is highest in Suriname and Nicaragua.** In 2022, Suriname's external debt was about 120% of GNI and Nicaragua's about 105%, far above most of the region (roughly 30-70%). Suriname's level reflects its 2020 default and the restructuring that followed.

**Argentina stands alone on refinancing risk.** About 20% of Argentina's external debt is short-term, around 40% higher than the next country (Jamaica, about 14%), and it is the only country flagged Elevated. Its total debt (40% of GNI) is mid-range for the region, so the risk comes from how the debt is structured, not how big it is.

**Debt service is heaviest in Colombia, El Salvador, Argentina and Brazil.** These four spend about 30-34% of their export earnings on external debt payments, compared with under 10% for Mexico and Peru.

**No simple link between debt and growth.** Plotting average debt against average growth shows no clear regional trend. The biggest outlier, Guyana, averaged about 13% growth because of its offshore oil boom, not because of anything about its debt.

## Caveats

This is a first-pass screen from public data, not a full debt sustainability analysis. A complete one would also look at the currency the debt is in, detailed maturity profiles, borrowing costs and market access, and political factors. Four LAC economies have no data here, so the screen doesn't cover the whole region. Debt service and short-term debt can also jump around from year to year in smaller economies, so the 2022 snapshot should be read alongside the trend. Finally, the debt-growth comparison is descriptive: slow-growing countries may borrow more because they're struggling, not the other way around.

## Conclusion

The country with the heaviest debt (Suriname) is not the one with the highest refinancing risk (Argentina) or the heaviest debt service (Colombia). Screening on several measures at once catches what a single ranking would miss, and shows which countries deserve a closer look.

---

*Data source: World Bank International Debt Statistics and World Development Indicators, via the `wbgapi` Python package. Full SQL queries are in the notebook.*
