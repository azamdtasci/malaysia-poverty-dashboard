# Malaysia Poverty & Inequality: Interactive Power BI Storyboard

An interactive Power BI dashboard exploring how poverty in Malaysia has changed over time and who it affects most.

Group project for KD34203 Data Visualization, Universiti Malaysia Sabah (June 2026).

## Key findings

| Finding | Figure |
|---|---|
| Absolute poverty, 1970 to 2024 | 49.3% to 5.1% |
| Rural vs urban poverty, 2024 | 9.9% vs 3.7% |
| State with the highest poverty, 2024 | Sabah, 17.7% |
| Ethnic group with the highest poverty, 2024 | Bumiputera, 6.6% |

## Dashboard pages

| Page | What it covers |
|---|---|
| Trends | Overview of headline figures, with poverty by state, age and household size |
| Quantitative | Wages by state, and nominal vs real wage trends |
| Temporal | National, urban and rural poverty over time, hardcore poverty and the Gini coefficient |
| Demographic | Poverty by ethnicity, state and district |
| Geospatial | Poverty compared across states and districts |

![Trends](screenshots/trends.png)
![Quantitative](screenshots/quantitative.png)
![Temporal](screenshots/temporal.png)
![Demographic](screenshots/demographic.png)
![Geospatial](screenshots/geospatial.png)

## Tools

Power BI Desktop, Power Query, DAX

## Data sources

| File in `data/` | Source |
|---|---|
| `POVERTY IN MALAYSIA 2024.xlsx`, `TABLE_1__POVERTY_LINE_INCOME__PLI_.xlsx` | Department of Statistics Malaysia (DOSM), Household Income & Expenditure Survey 2024 |
| `hies_state (1).csv`, `hies_district (1).csv`, `hh_poverty_district.csv`, `hh_inequality (1).csv`, `hh_access_amenities.csv` | DOSM open data |
| `mean wages by sector and state.xlsx` | DOSM, Salaries & Wages Survey Report 2024 |
| `Ministry of Economy-Income,Poverty and Expenditure Time Series 1970-2022.xlsx` | Ministry of Economy Malaysia / DOSM |
| `worldbank_gini_index and poverty.xlsx`, `world bank east asia poverty platform.csv` | World Bank |

## Notes on the data

- The 1970 figure covers Peninsular Malaysia only. Sabah and Sarawak are included from 1976.
- Poverty figures from 2019 use a revised poverty line, so the rise between 2016 and 2019 is largely due to the change in method.

## How to open

1. Download this repository.
2. Open `malaysia-poverty-dashboard.pbix` in Power BI Desktop.
3. To refresh the data, go to **Transform data > Data source settings** and point each source to the `data` folder.

## Team

- Abdullah Azam bin Ishak
