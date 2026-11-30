# Chicago COVID-19 Data Visualization

## Overview

This project analyzes and visualizes the **COVID-19 pandemic in the City of Chicago** using five public datasets covering cases, hospitalizations, deaths, testing and vaccinations from **January 2021 to December 2022**. The data was cleaned and modeled in **Tableau**, and the results were built into interactive dashboards with KPI cards, animated time-series charts and maps.

The analysis looks at how the pandemic progressed over time, who was tested and vaccinated, and where gaps in testing and vaccination uptake appeared across age groups, racial and ethnic groups, and city regions.

> Group project for **MIS 6380.501 – Data Visualization** (Fall 2024).

## Project Workflow

```mermaid
flowchart LR
    A["5 public CSV datasets<br/>data.gov - City of Chicago"] --> B["Data cleaning<br/>duplicates, missing values, formats"]
    B --> C["Tableau Desktop<br/>5 data sources, 20 worksheets"]
    C --> D1["Cases and Outcomes"]
    C --> D2["Testing Patterns"]
    C --> D3["Vaccination Funnel"]
    C --> D4["Boosters by Race"]
    C --> D5["Regional Uptake"]
    D1 --> E["Report and Presentation<br/>insights and recommendations"]
    D2 --> E
    D3 --> E
    D4 --> E
    D5 --> E

    classDef data fill:#10b981,stroke:#065f46,color:#ffffff
    classDef clean fill:#f59e0b,stroke:#92400e,color:#111827
    classDef tableau fill:#38bdf8,stroke:#075985,color:#0b1220
    classDef dash fill:#a78bfa,stroke:#5b21b6,color:#ffffff
    classDef output fill:#f472b6,stroke:#9d174d,color:#ffffff
    class A data
    class B clean
    class C tableau
    class D1,D2,D3,D4,D5 dash
    class E output
```

## Datasets

All five datasets are public City of Chicago data, downloaded from [data.gov](https://catalog.data.gov/dataset/).

| # | Dataset | Rows | Columns | Period | What it covers |
|---|---|---|---|---|---|
| 1 | [Vaccinations by Age and Race-Ethnicity](https://catalog.data.gov/dataset/covid-19-vaccinations-by-age-and-race-ethnicity) | 5,150 | 12 | Jan 2021 – Dec 2022 | 1st dose, completed series, booster and bivalent uptake by age and race/ethnicity |
| 2 | [Daily Testing – By Person](https://catalog.data.gov/dataset/covid-19-daily-testing-by-person) | 127 | 59 | Jan – May 2021 | People tested, positive and not positive by day, age, gender and race/ethnicity |
| 3 | [Vaccinations by ZIP Code](https://catalog.data.gov/dataset/covid-19-vaccinations-by-zip-code) | 43,070 | 36 | Jan 2021 – Dec 2022 | Daily and cumulative doses for each Chicago ZIP code |
| 4 | [Daily Rolling Average Case, Death and Hospitalization Rates](https://catalog.data.gov/dataset/covid-19-daily-rolling-average-case-and-death-rates) | 730 | 97 | Jan 2021 – Dec 2022 | Daily cases, hospitalizations and deaths by age, gender and race/ethnicity |
| 5 | [Vaccinations by Region, Age and Race-Ethnicity](https://catalog.data.gov/dataset/covid-19-vaccinations-by-region-age-and-race-ethnicity) | 5,040 | 12 | Jan 2021 – Dec 2022 | Vaccination uptake by equity zone (region), age and race/ethnicity |

## Data Cleaning

Before visualization, every dataset went through the same cleaning steps:

1. **Removed duplicates** so that no record was counted twice.
2. **Handled missing values.** Fields with less than 2% missing data were filled with averages or medians, and records with too much missing data were excluded.
3. **Corrected errors**, such as inconsistent date formats, typos and invalid values in numeric fields.
4. **Deleted empty rows** that held no useful data.

## Dashboards

### 1. Cases, Hospitalizations & Deaths
KPI cards plus animated monthly line charts. Cases, hospitalizations and deaths move together, and hospitalizations and deaths peak *after* cases, showing the lag between infection and severe outcomes. All three reach their highest point in the winter 2021–22 surge.

### 2. Testing Patterns
Testing peaks at the start of the week. **Monday** has the most tests (17.71%) and **Sunday** the fewest (7.62%). People aged **18–29** were tested more than any other age group, and testing rates varied across racial and ethnic groups.

### 3. Vaccination Funnel & Map
Cumulative vaccination trend, dose funnel and a regional map. The funnel shows a large drop between the primary series and the booster: **2,057,415** first doses, **1,855,044** second doses and **500,318** booster doses.

### 4. Booster Doses by Race/Ethnicity
**White non-Latinx** residents had the highest booster rate relative to their population size. **Latinx** and **Black non-Latinx** residents had noticeably lower booster uptake.

### 5. First-Dose Uptake by Region
The **North/Central** equity zone had the highest average first-dose uptake and the **Far South** had the lowest, showing uneven vaccine reach across the city.

## Key Insights

- **Lagged outcomes:** peaks in hospitalizations and deaths follow peaks in cases, so case counts act as an early warning for strain on the healthcare system.
- **Weekly testing rhythm:** testing is highest early in the week and drops sharply on weekends.
- **Younger adults tested most:** the 18–29 age group had the highest testing counts.
- **Booster drop-off:** only about a quarter of first-dose recipients went on to get a booster.
- **Unequal uptake:** booster rates and first-dose coverage differ by race/ethnicity and by region, which points to gaps in access.

## Recommendations

Based on the findings, the report recommends:

1. Expanding public health education, including school programs and awareness campaigns.
2. Continued investment in vaccine and treatment research.
3. Building hospital capacity for future surges (ICU beds, ventilators, trained staff).
4. Targeted outreach in regions and communities with lower vaccination and booster uptake.
5. Stronger quarantine and isolation protocols.
6. Supporting fair access to vaccines and healthcare, locally and globally.

## Tools & Technologies

- **Tableau Desktop** for data modeling, KPI cards, animated charts, maps and dashboards
- **Mapbox / OpenStreetMap** basemaps, used in the Tableau maps
- **Microsoft Word** for the project report
- **Microsoft PowerPoint** for the final presentation
- **data.gov** as the data source

## Repository Contents

| File | Description |
|---|---|
| `Group_1_Project_Proposal_Animation_updated_05_11 3.twbx` | Tableau packaged workbook with all worksheets and dashboards (data included) |
| `DV_Group1_Project_Report.docx` | Full report: data description, cleaning, insights and recommendations |
| `Group1 MIS 6380.501 - Chicago_Covid-19_Data Visualization - F24v1.0 6 (2).pptx` | Final presentation slides |
| `COVID-19_*.csv` | The five source datasets |
| `Data_files.txt` | List of the datasets used |

## How to Explore the Dashboards

1. Install [Tableau Desktop](https://www.tableau.com/products/desktop) or the free [Tableau Public](https://public.tableau.com/app/discover) desktop app.
2. Download this repository (**Code → Download ZIP**) and unzip it.
3. Open `Group_1_Project_Proposal_Animation_updated_05_11 3.twbx`. The data is packaged inside the workbook, so no extra setup is needed.
4. Use the **Month** and **Quarter** play controls on the charts to animate the trends over time.

## Team Members

- Deepmala Srivastava
- Gowtham Siddegowda
- Mounika Kolle
- Naveena Paleti
- Rishabh Balaiwar
- Suman Anand

---

> *This project was completed as part of the coursework for MIS 6380.501 – Data Visualization.*
