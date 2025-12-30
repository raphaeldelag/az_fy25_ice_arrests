# Arizona ICE Arrest Analysis FY25

**[As ICE arrests triple in Arizona, pro-immigration groups step up efforts to defend their community](https://www.calonews.com/arizona/as-ice-arrests-triple-in-arizona-pro-immigrant-groups-step-up-efforts-to-defend-their/article_1187fd7a-6f0f-4ff6-bd0a-e8608f1bef3f.html)**

This repository contains the data and analysis for the CALÓ News story, "As ICE arrests triple in Arizona, pro-immigration groups step up efforts to defend their community." The investigation explores how Immigration and Customs Enforcement ramped up operations in Arizona during Fiscal Year 2025, with a dramatic shift toward street-level enforcement following President Trump's inauguration.

## Key Findings

Our analysis of ICE data from Fiscal Years 2024 and 2025 found that:

- **Monthly arrests more than tripled** — rising from an average of 149 arrests per month in FY24 to 513 arrests per month in FY25.
- **Non-custodial arrests surged 26-fold** — increasing from 75 arrests in all of FY24 to 1,947 arrests in FY25.
- **Street-level enforcement exploded after inauguration** — non-custodial arrests jumped from 18 in October 2024 to a peak of 421 in August 2025.
- **Most people arrested on the street had no criminal convictions** — 68.9% of non-custodial arrests involved individuals with no prior criminal convictions.
- **September 2025 set a record** — with 997 total arrests, the highest monthly count in the dataset.

## How to Use This Repository

This repository is intended to provide our data and methodology for the public to review and reproduce our findings.

The repository includes:

A `/data` folder housing:
- **`arrests-latest.feather`**: Latest feather file from the Deportation Data Project on ICE arrests
A `/script` folder housing:
- **`az_fy25_arrests.Rmd`**: An R Markdown script containing all code used for the analysis.
- **`README.md`**: This file, which explains the project, data, and methodology.

To execute the analysis in this repository, first download the data files from the link below. The original datasets should be stored in a `data/` folder at the root of this repository.

## Data

The key dataset used in this analysis:
- `arrests-latest.feather`

## Methodology

To investigate ICE enforcement patterns in Arizona, CALÓ News analyzed administrative arrest records from U.S. Immigration and Customs Enforcement (ICE). The data was collected by the **Deportation Data Project** through Freedom of Information Act (FOIA) requests.

Our analysis covered Fiscal Year 2024 (October 1, 2023 – October 15, 2024) and Fiscal Year 2025 (October 1, 2024 – September 30, 2025). We filtered records to include only arrests that occurred within Arizona state boundaries and fell within ICE's Phoenix Area of Responsibility (AOR).

A key part of our work involved categorizing arrests into two types: **custodial arrests**, where ICE takes custody of individuals already detained in local, state, or federal facilities through programs like the Criminal Alien Program (CAP) and 287(g) agreements; and **non-custodial arrests**, where ICE apprehends individuals in the community during operations such as check-ins, home visits, or field enforcement.

We cleaned the data by removing duplicate records — when multiple arrest entries existed for the same individual, we kept only the most recent arrest. This removed 40 duplicate records from FY24 data and 575 from FY25 data.

For the criminality analysis, we classified individuals as having "no criminal conviction" if ICE categorized them as "Other Immigration Violators" (no criminal history) or having "Pending Criminal Charges" (charges without conviction). Those labeled "Convicted Criminals" were classified as having criminal convictions.

## Data Dictionary

The following definitions are adapted from the [**Deportation Data Project's Codebook**](https://deportationdata.org/docs/ice/codebook.html).

- **`unique_identifier`**: A unique, anonymized identifier assigned to each individual by ICE. This is consistent across datasets.
- **`apprehension_date`**: The date on which the individual was apprehended by ICE.
- **`apprehension_state`**: The U.S. state where the apprehension occurred.
- **`apprehension_aor`**: The ICE Area of Responsibility (AOR) where the apprehension occurred. An AOR is a geographical area overseen by a specific ICE field office.
- **`apprehension_method`**: The method through which ICE took custody of the individual (e.g., `Non-Custodial Arrest`, `Criminal Alien Program`, `287(g) Program`).
- **`apprehension_criminality`**: The individual's criminality status at the time of apprehension, categorized by ICE as:
  - `1 Convicted Criminal`: Individual has a prior criminal conviction
  - `2 Pending Criminal Charges`: Individual has criminal charges that have not been adjudicated
  - `3 Other Immigration Violator`: Individual has no criminal history

## Understanding Arrest Types

### Custodial Arrests
Arrests where ICE takes custody of individuals already detained in local, state, or federal facilities. These include:
- **Criminal Alien Program (CAP)**: ICE officers stationed at local, state, or federal prisons and jails who screen and take custody of individuals
- **287(g) Program**: Local law enforcement officers trained to perform immigration enforcement functions within their facilities

### Non-Custodial Arrests
Arrests where ICE apprehends individuals in the community, including:
- **Non-Custodial Arrest**: Arrests during field operations, home visits, or workplace enforcement
- **Located**: Arrests following fugitive operations or targeted enforcement actions

## Output Files

The analysis generates the following CSV files:

- `fy24_fy25_arrest_comparison.csv` — Total arrests by category (FY24 vs FY25)
- `fy24_fy25_monthly_trends.csv` — Monthly arrest counts for both fiscal years
- `noncustodial_monthly.csv` — Non-custodial arrests by month (FY25)
- `arrest_type_breakdown.csv` — Criminality breakdown by arrest type
- `noncustodial_criminality_monthly.csv` — Monthly criminality trends for non-custodial arrests
- `criminality_pre_vs_post_trump.csv` — Comparison before and after Trump inauguration (Jan 20, 2025)

## Requirements
```r
library(tidyverse)
library(lubridate)
library(janitor)
library(arrow)
```

## Running the Analysis

1. Download ICE arrest data from [Deportation Data Project](https://deportationdataproject.org/)
2. Place `arrests-latest.feather` in a `data/` directory
3. Run `az_fy25_arrests.Rmd`
4. Output CSVs will be generated in the working directory

## Acknowledgements

This analysis was made possible by data collected by the **Deportation Data Project**. The findings are based on government records generated by ICE and provided by the project.

## Credits

Writing and reporting by Analisa Valdez and Raphael Romero Ruiz. Data analysis and visualization by Raphael Romero Ruiz. Editing by Joanna Jacobo Rivera.