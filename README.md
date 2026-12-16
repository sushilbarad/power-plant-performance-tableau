# Power Plant Performance Analysis | Tableau Dashboard

An interactive Tableau dashboard exploring how environmental operating conditions relate to net electrical power output in a combined-cycle power plant.

**Author:** Sushil Barad  
**Tools:** Tableau Public, Microsoft Excel  
**Project type:** Exploratory data analysis and data visualisation

> **Interactive dashboard:** [View on Tableau Public](PASTE_YOUR_TABLEAU_PUBLIC_URL_HERE)

## Project overview

This project uses the UCI Combined Cycle Power Plant dataset. The dataset contains 9,568 observations collected between 2006 and 2011 while the plant was operating at full load. It records four hourly-average ambient/operating variables and the corresponding net electrical power output.

The objective is to explore the relationships between the operating variables and net power output, then communicate the findings through an interactive Tableau dashboard.

## Dashboard contents

### Summary KPIs

- Average net power output: **454.4 MW**
- Maximum net power output: **495.8 MW**
- Minimum net power output: **420.3 MW**
- Average ambient temperature: **19.65 °C**

### Exploratory charts

1. Ambient temperature vs. net power output
2. Exhaust vacuum vs. net power output
3. Ambient pressure vs. net power output
4. Relative humidity vs. net power output

Each chart uses individual observations and a linear trend line to help inspect the direction of association.

## Variables

| Field | Description | Unit |
|---|---|---|
| AT | Ambient temperature | °C |
| V | Exhaust vacuum | cm Hg |
| AP | Ambient pressure | mbar |
| RH | Relative humidity | % |
| PE | Net electrical power output (target) | MW |

## Exploratory observations

- Ambient temperature shows a clear negative association with net power output.
- Exhaust vacuum also shows a negative association with net power output.
- Ambient pressure shows a positive trend, with considerable spread in the observations.
- Relative humidity shows a comparatively weak positive trend and substantial spread.

These are descriptive observations from the displayed scatter plots. Correlation does not establish causation, and the visual trends do not isolate the effect of each variable from the others.

## Methodology

1. Connected the UCI Excel dataset to Tableau Public Desktop.
2. Inspected the five numerical fields and the 9,568 observations.
3. Built scatter plots for each operating variable against net power output.
4. Added linear trend lines for exploratory comparison.
5. Created summary KPI worksheets and assembled them into a single dashboard.

## Limitations and interpretation

- The dataset represents one combined-cycle power plant operating at full load; results should not be generalised automatically to other plants or operating regimes.
- The observations were collected during 2006–2011; they are historical rather than live operating data.
- The supplied dataset does not include a timestamp field for building a chronological performance or degradation trend.
- The project explores associations; it does not establish causation or calculate thermal efficiency, fuel consumption, heat rate, operating cost, or emissions.
- The ambient-pressure chart uses a fixed horizontal-axis display range of 990–1035 mbar to make the plotted variation easier to inspect. This is a zoomed axis, not a filter on the underlying observations.

## Repository contents

- `Power_Plant_Performance.twbx` — packaged Tableau workbook, including its packaged data extract.
- `README.md` — project overview, methodology, observations, limitations, and source attribution.

## Dataset source and attribution

Tfekci, P. & Kaya, H. (2014). *Combined Cycle Power Plant* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5002N.

The UCI dataset page identifies the dataset license as **Creative Commons Attribution 4.0 International (CC BY 4.0)**. The dataset is attributed to its original creators; this attribution does not imply endorsement by the creators or UCI.

- Dataset page: https://archive.ics.uci.edu/dataset/294/combined%2Bcycle%2Bpower%2Bplant
- License: https://creativecommons.org/licenses/by/4.0/

## Reproduce / view

- To view the interactive version, use the Tableau Public link at the top of this README.
- To inspect the packaged workbook, download `Power_Plant_Performance.twbx` and open it with Tableau Desktop or Tableau Public Desktop.

---

This is an academic portfolio project. It is not an operational monitoring tool and should not be used for plant-control or engineering-safety decisions.
