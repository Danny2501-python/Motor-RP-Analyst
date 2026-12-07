# Motor Insurance Pricing Analysis

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/motor-car-driving.webp">
  <img src="assets/project-cover.webp" alt="3D car beside insurance analytics charts">
</picture>
[Watch the car drive](assets/motor-car-driving.webp?raw=true)

An interview case study that explores motor insurance data, investigates changes in an underwriting ratio over time and discusses pricing implications.

[Open the analysis notebook](Hasting%20Direct_Car%20Insurance_Final%20Submission.ipynb) · [Open the case workbook](Motor%20RP%20Analyst%20Interview%20Activity.xlsx)

The notebook walks through preparation, exploratory visualizations, a conclusion and a pricing discussion. To rerun the Python analysis, supply the original `data.csv` expected by the notebook. The workbook is included separately in this repository.

## Power BI | Risk Intelligence Cockpit V5

[**View the four-page dashboard (PDF)**](power-bi/Hastings_PowerBI_V5_4Sheet_Dashboard.pdf) · [**Download the PBIP source project**](power-bi/Hastings_PowerBI_V5_Source_Only.zip) · [Setup and technical notes](power-bi/README.md)

| Report page | Analysis |
|---|---|
| 01 — Portfolio, Frequency & Time Series | Portfolio economics, weighted rolling metrics and anomalies |
| 02 — Claims, Cap & Severity Predictors | Claim mix, large losses and five severity predictors |
| 03 — Pricing Opportunities & Simulation | Segment economics and rate sensitivity |
| 04 — Data Quality, Early Warning & Automation | Historical risk rules, investigation and execution log |

**4 report pages · 192 visuals · 114 DAX measures · 13 model tables.**

The Power BI project is an offline case-study prototype. The PDF is a static preview rather than a native Power BI export. The source archive excludes prepared policy-level data and generated monitoring snapshots; supply the prepared `data/` directory from the original local project before refreshing. Power BI Desktop runtime validation and live notifications are not yet enabled.
