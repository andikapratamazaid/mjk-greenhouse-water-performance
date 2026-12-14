# Greenhouse & Water Infrastructure Performance Analytics — PT Modern Jaya Konstruksi

**Power BI performance analytics for PT MJK's repeatable core business, built end
to end on company data: package mix, delivery geography, standardisation
opportunity, and a measurement system for cost and schedule performance.**

![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20Project-F2C811)
![Data](https://img.shields.io/badge/Data-Company%20Profile%202023--Present-11648A)
![Palette](https://img.shields.io/badge/Palette-PT%20MJK%20Brand-EB008B)
![AI](https://img.shields.io/badge/Approach-Data--Driven-00ADEE)

> Since becoming a general EPC contractor in 2023, PT MJK has delivered the same
> two packages again and again: greenhouses and reinforced-concrete groundwater
> tanks. This project proves the repetition with company data and builds the system
> that measures whether each repetition gets faster, cheaper, and cleaner.

## Why this project

- **Company data, data-driven throughout.** All 9 company-profile projects from 2023 to
  ongoing, transcribed verbatim. No estimated figures anywhere.
- **Company identity.** Palette sampled from the PT MJK logo: blue `#11648A`,
  magenta `#EB008B`, sky `#00ADEE`.
- **Business insight, end to end.** From package mix to standardisation decision
  to the measurement template that makes performance provable.
- **Effective and high-quality.** Honest about what the compro proves and what
  must be measured from project records, with the template ready to fill.

## Headline insight

| Metric | Value |
|---|---|
| Company projects 2023-now | 9 |
| Greenhouse & water projects | 8 (89% of the book) |
| Greenhouse packages | 4 |
| RC groundwater tank packages | 3 |
| Repeat-package projects | 7 of 8, standardisation touches nearly everything |
| Ongoing delivery | Java corridor: Sukabumi, Bogor, Karawang, PIK, Tegal, Garut |

![Package mix](01_package_mix.png)
![Delivery locations](02_locations.png)

## Dashboard pages (Power BI)

| Page | What it answers |
|---|---|
| Package Performance | What do we build, where, and for whom? Project list included |
| Cost & Schedule Actuals | Cost variance, schedule variance, gross margin, once actuals are entered |

## DAX measures

`Projects` · `Greenhouse Projects` · `Tank Projects` · `Ongoing Projects` ·
`Cost Variance %` · `Schedule Variance %` · `Gross Margin %`

## Decisions this dashboard supports

1. Freeze standard greenhouse and groundwater-tank design/BOQ baselines.
2. Measure every repetition; review variance per package quarterly.
3. Sell the repetition: 4 greenhouses and 3 tanks as a reference story.
4. Plan crews and suppliers as a West Java corridor operation.

## Repository structure

```
Greenhouse_Water_Performance_Report.pdf    End-to-end insight report
Greenhouse_Water_Performance_Workbook.xlsx KPI, projects, input template
greenhouse_water_projects.csv         Project data
performance_input_template.csv             Company projects preloaded, enter actuals
powerbi/                                   Open MJK_GreenhouseWater.pbip in Power BI Desktop
charts/                                    Report charts (PNG)
```

## How to run

Open `powerbi/MJK_GreenhouseWater.pbip` in Power BI Desktop (enable the PBIP and
PBIR preview features). Fill the performance template from project records and
the variance and margin measures compute immediately.
