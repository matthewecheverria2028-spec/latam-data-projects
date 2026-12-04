# Renewable Energy & CO2 Emissions in Latin America

**Does renewable energy adoption predict lower CO2 emissions across Latin American and Caribbean countries, once you control for income and country-specific differences?**

## Key Finding

A simple cross-country comparison shows a strong negative relationship between renewable energy share and CO2 emissions per capita. But once the model controls for each country's fixed characteristics and shared year-to-year shocks (two-way fixed effects), the relationship shrinks by about **76%** and is no longer significant at the 5% level. The simple result was mostly driven by *which* countries have high renewable shares (for example, oil exporters vs. hydro-rich economies), not by emissions falling *as* a country's renewable share rises.

## Data & Method

- **Source:** World Bank World Development Indicators, pulled with the `wbgapi` Python package
- **Sample:** 26 Latin American & Caribbean countries, 2000-2022 (576 country-year observations after dropping missing values; 2022 renewable data covers only 4 countries)
- **Variables:** CO2 emissions per capita excluding land use (`EN.GHG.CO2.PC.CE.AR5`), renewable energy share (% of final energy consumption), log GDP per capita
- **Note:** The World Bank retired its older CO2 series (`EN.ATM.CO2E.PC`), so this uses the current one, `EN.GHG.CO2.PC.CE.AR5`.
- **Method:** Pooled OLS, then a two-way fixed-effects panel regression (country + year effects), using `statsmodels` and `linearmodels`

| Model | Coefficient on renewable share | p-value |
|---|---|---|
| Pooled OLS | -0.078 | < 0.001 |
| Fixed Effects (country + year) | -0.019 | 0.093 (not significant at 5%) |

## Files

- [`latam_energy_co2_analysis.ipynb`](./latam_energy_co2_analysis.ipynb): data pull, cleaning, plots, both regressions
- [`policy_brief.md`](./policy_brief.md): written brief with findings, caveats and policy implications

## Caveats

This is observational, not causal. Countries that expand renewables may differ in ways not measured here (hydropower geography, political stability, industrial structure). Standard errors are unadjusted; clustering by country is the next step. See the brief for more.
