# ⚡ Electricity Consumption & Sales in India — Descriptive Analysis

A data-driven descriptive analysis of electricity consumption and sales
patterns across Indian states and union territories from 2012 to 2020,
developed as an MCA Final Semester Project.

---

## 📌 Objective

To analyze and visualize electricity consumption trends across different
states, regions, and sectors in India — identifying growth patterns,
regional disparities, and sector-wise contributions to total energy sold.

---

## 📂 Raw Datasets

### 1. `electric_energy_sales.xls`
- **Records:** 250 rows × 14 columns
- **Period:** 2012–2020 *(2015 and 2016 unavailable)*
- **Coverage:** 36 States & Union Territories
- **Columns:** ID, Year, State, Region, and sector-wise energy sold (MU):
  - Domestic, Commercial, Industrial (LV & HV), Public Lighting,
    Traction, Agriculture, Public Water Works, Miscellaneous,
    Total Energy Sold

### 2. `per_capita_electricity_consumption.xls`
- **Records:** 840 rows × 4 columns
- **Period:** 2002–2020 (broader range)
- **Coverage:** 36 States & Union Territories
- **Columns:** ID, Year, State, Value (per capita consumption in kWh)
- **Purpose:** Used to calculate and compare fair state-wise
  consumption adjusted for population size

---

## 🔄 Data Processing

- Both datasets were cleaned and merged on `State` and `Year`
- Year column was standardized to short format (e.g. 2012-13 → 2012)
- Missing years (2015, 2016) were identified and handled in visualizations
- Per capita consumption values were integrated for fair state comparison

---

## 🔍 Analysis Performed

- **Exploratory Data Analysis (EDA)** — shape, types, missing values
- **Summary Statistics** — sector-wise averages, state totals
- **National Trend Analysis** — year-wise total energy sold
- **Sector-wise Trends** — growth and share of each sector over time
- **Regional Comparisons** — energy sold across regions
- **State-wise Analysis** — top 10 & bottom 10 consuming states
- **Per Capita Consumption** — fair comparison using actual per capita data
- **Sector Growth Analysis** — states with highest/lowest growth in
  domestic & public lighting consumption
- **Correlation Analysis** — relationships between sectors
- **State × Year Heatmap** — visual matrix of consumption over time

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core programming language |
| Pandas | Data manipulation & analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualizations |
| Google Colab | Development environment |

---

## ⚠️ Limitations

- Data for 2015 and 2016 is unavailable in the sales dataset
- The `miscellaneous` category varies in definition across state
  electricity boards, making direct comparison difficult
- Per capita dataset covers a broader period (2002–2020) but analysis
  is restricted to 2012–2020 to match the sales dataset

---

## 👨‍💻 Author

**[Your Name]**
MCA Final Semester Project
[Your College Name] | [Year]

---

## 📜 License
This project is for academic purposes only.
