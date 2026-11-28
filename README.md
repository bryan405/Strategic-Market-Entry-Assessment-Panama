# Panama Market Entry Assessment

A Power BI analysis of Panama's economy to inform where and how Dajcom could enter the market with home appliances, food and beverage products.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811)
![DAX](https://img.shields.io/badge/DAX-0B5394)
![Power Query](https://img.shields.io/badge/Power%20Query%20(M)-217346)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**[Open the interactive Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiZWM5MjIxOGQtNGQ0Yi00MzEyLWI1YjEtNzU3ZjgxZTJjYzk4IiwidCI6IjVmNTY2NGU1LWYzNjktNDliYi1hZjRjLWU0YTVkMmRmNTRhNyIsImMiOjJ9)**

![Line chart of Panama annual GDP from 2018 to 2023](images/annual-gdp.png)

## Executive summary

> This is a practice project. Dajcom is a fictional company used for the business scenario.

**Recommendation: enter in phases, starting with import and distribution.** Validate product demand and costs before investing in a hub or local manufacturing.

| GDP growth per year, 2018–2023 | FDI shown, 2017–2023 | FDI growth per year, 2017–2023 | Top sector by value, 2018–2022 |
|:---:|:---:|:---:|:---:|
| about 3.2% | $403M | about 5.2% | Commerce ($62K) |

- GDP fell from $59K in 2019 to $48K in 2020, then recovered to $68K in 2023.
- Annual FDI in the dashboard rose every year, from $48M to $65M.
- Commerce, construction and transport are the three largest sectors shown.

Growth rates are compound annual rates calculated from the rounded chart labels. Values use the dashboard's `K` and `M` units.

## Contents

- [Business questions](#business-questions)
- [Data and method](#data-and-method)
- [Economic growth](#economic-growth)
- [Sector performance](#sector-performance)
- [Foreign direct investment](#foreign-direct-investment)
- [Regional view](#regional-view)
- [Recommendations](#recommendations)
- [Limitations](#limitations)
- [Repository structure](#repository-structure)
- [Author](#author)

## Business questions

1. Is Panama's economy growing, and how volatile is it?
2. Which sectors contribute most and grow fastest?
3. Where is foreign investment coming from?
4. Which provinces suit sales, distribution and future production?

## Data and method

**Source:** INEC Panama (National Institute of Statistics and Census).

| Dataset | Period | Rows |
|---|---|---:|
| GDP by economic activity | 1996–2022 | 433 |
| Annual GDP | 2018–2023 | 139 |
| Quarterly GDP | 2018 onward | 486 |
| Gross value added by sector | 2018–2022 | 95 |
| Provincial GDP | 2018–2023 | 60 |
| FDI by economic activity | 2017–2023 | 119 |
| FDI by country of origin (top 10) | 2017–2023 | 70 |

```mermaid
flowchart LR
    A[INEC files] --> B[Clean and unpivot]
    B --> C[Year, quarter and sector tables]
    C --> D[DAX measures]
    D --> E[Power BI dashboard]
```

[Methodology and data cleaning](docs/methodology-and-data-cleaning.pdf) · [Power Query and DAX code](docs/power-query-and-dax.pdf)

<details>
<summary>Data model and data dictionary</summary>

![Power BI data model relationships](images/data-model.png)

![Tables and column descriptions](images/data-dictionary.png)

</details>

## Economic growth

| Year | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 |
|---|---:|---:|---:|---:|---:|---:|
| GDP | $58K | $59K | $48K | $56K | $63K | $68K |

Quarter-on-quarter growth ranged from **-42%** (2020 Q2) to **+25%** (2020 Q4). The series runs to 2024 Q3.

![Line chart of quarterly GDP growth](images/quarterly-gdp-growth.png)

**Implication:** plan inventory flexibly around quarterly swings.

## Sector performance

![Sector values for 2018 to 2022](images/sector-gva.png)

Commerce ($62K), construction ($56K) and transport ($38K) are the largest sectors shown.

<p align="center">
  <img src="images/sector-cagr.png" alt="Sector compound annual growth rates for 2018 to 2022" width="360">
</p>

For 2018–2022, the leading sector (label beginning "Explota") grew about 34% a year. Transport grew about 7% and commerce about 5%. The sector beginning "Industr" shows about 0%.

**Implication:** commerce and transport support a distribution-led entry. Check manufacturing demand before planning local production.

## Foreign direct investment

<p align="center">
  <img src="images/fdi-by-year.png" alt="Bar chart of FDI by year from 2017 to 2023" width="500">
</p>

<p align="center">
  <img src="images/fdi-by-country.png" alt="Bar chart of FDI by top ten partner countries" width="530">
</p>

The leading partner countries are the United States ($78M), Colombia ($68M), Barbados ($33M), Switzerland ($28M) and Canada ($23M). The chart title says GDP, while the underlying table is FDI by country.

## Regional view

<p align="center">
  <img src="images/gdp-by-province.png" alt="Map of GDP by province with larger bubbles for larger economies" width="500">
</p>

| Province | GDP | Proposed role |
|---|---:|---|
| Panamá | $238K | Sales and operations |
| Colón | $65K | Import, export and re-export |
| Panamá Oeste | $42K | Warehousing and distribution |
| Chiriquí | $25K | Possible future manufacturing |

## Recommendations

| Phase | Timing | Actions | Check before moving on |
|---|---|---|---|
| 1. Import and distribute | 0–12 months | Use local distributors in Panamá and Panamá Oeste | Product demand and margins |
| 2. Distribution hub | 12–24 months | Compare Colón and Panamá Oeste | Logistics cost and volume |
| 3. Local production | 24–48 months | Assess beverage co-packing and appliance assembly | Labor, utility and site costs |

**Risks to manage:** quarterly volatility, reliance on service sectors and regulatory change.

## Limitations

- The analysis uses macroeconomic data. It does not measure consumer demand, competitors, prices or operating costs.
- Several sector labels are cut off in the charts.
- The data ends in different periods across datasets.
- The cleaned data files and the Power BI file are not included here.

## Repository structure

```text
├── docs/     Methodology, code and background
├── images/   Charts, map and data model
├── LICENSE
└── README.md
```

## Author

**Emeka Victor Agbo** · [GitHub](https://github.com/bryan405)
