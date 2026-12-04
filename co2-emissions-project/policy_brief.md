# Renewable Energy and Carbon Emissions in Latin America and the Caribbean

**Policy brief | 26 LAC economies, 2000-2022**

---

## Summary

Using World Bank panel data for 26 Latin American and Caribbean (LAC) economies from 2000 to 2022, I tested whether higher renewable energy adoption goes with lower CO2 emissions per capita. A simple cross-country comparison suggests a strong negative relationship. But once I control for each country's fixed characteristics and shared year-to-year shocks, the relationship weakens a lot and is no longer statistically significant. The finding is not that renewables don't matter. It's that **comparing countries to each other can be misleading**, and raising one country's renewable share may not, on its own and in the near term, produce a measurable drop in that country's per-capita emissions.

## Background

On average, LAC's electricity is among the cleanest in the world, mostly because of hydropower. But emissions vary a lot across the region, from oil-exporting economies with very high per-capita emissions to small, hydro-rich economies with very low ones. Whether expanding renewable energy actually goes with falling emissions, separate from a country's income, matters for how governments and development banks plan energy investment.

## Data and Method

The analysis uses three World Bank World Development Indicators for 26 LAC countries, 2000-2022:

- **CO2 emissions per capita, excluding land use** (outcome)
- **Renewable energy as a share of final energy consumption** (variable of interest)
- **GDP per capita, log-transformed** (control for income)

Rows missing any of these were dropped, leaving 576 country-year observations. Renewable data for 2022 exists for only 4 countries, so almost all observations run 2000-2021.

I estimated two models:

1. **Pooled OLS:** treats every country-year as a separate observation and ignores the panel structure.
2. **Two-way fixed effects** (country and year): compares each country to itself over time, after removing each country's baseline level and any shock that hit the whole region in a given year (like the 2020 COVID dip).

## Results

| Model | Coefficient on renewable share | p-value | Interpretation |
|---|---|---|---|
| Pooled OLS | -0.078 | < 0.001 | Strong, significant negative relationship |
| Fixed Effects (country + year) | -0.019 | 0.093 | Weak, not significant at 5% |

The coefficient shrank by about 76% and lost significance once country and year fixed effects were added. GDP per capita stayed strongly significant in both models.

## Interpretation

The pooled result mostly reflects **which countries** have high renewable shares, not emissions falling **as a given country's** renewable share rises. A few fossil-fuel-heavy economies, like Trinidad and Tobago, have near-zero renewable shares and very high per-capita emissions, and they do much of the work in the cross-country comparison. Once fixed effects remove those stable differences, the within-country relationship is much weaker and can't be told apart from noise.

This happens a lot in cross-country data: a convincing scatter plot across countries often reflects structural differences between them, not an effect you'd see if one country changed its own energy mix.

## Caveats

This is observational, not causal. Countries that expand renewables may differ in ways not measured here, like political stability, natural resources (such as hydropower geography), or industrial structure. Both models also use unadjusted standard errors. The very low Durbin-Watson statistic in the pooled model (0.054) means the residuals are autocorrelated, so the next step would be to cluster standard errors by country, which would likely make the fixed-effects result even less significant. A stronger causal design would use an instrumental variable or a natural experiment, for example comparing emissions before and after a specific national renewable energy subsidy or mandate.

## Policy Implications

Policymakers shouldn't assume that raising a country's renewable energy share will automatically and quickly lower its emissions. That doesn't mean renewable investment lacks value; there are strong separate reasons for it, like energy security, cost and long-run decarbonization. But comparing countries alone isn't enough evidence for that specific claim, and in this sample emissions are more closely tied to a country's income level than to its renewable share. Future evaluations of renewable energy policy should use within-country, before-and-after designs instead of cross-country comparisons.

---

*Data source: World Bank World Development Indicators, via the `wbgapi` Python package. Full code and regression output are in the notebook.*
