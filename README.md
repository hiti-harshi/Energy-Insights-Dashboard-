# ⚡ Industrial Energy Insights — Power BI Dashboard

> An interactive Power BI report for monitoring, analyzing, and forecasting energy consumption across industrial load types.

---

## 📌 Overview

The **Industrial Energy Insights** dashboard processes **417K+ kWh** of energy records from the steel industry, delivering real-time KPIs, trend analysis, and load distribution insights. Designed to support data-driven operational decision-making, the dashboard enables engineers and analysts to track consumption patterns, electrical efficiency metrics, and predictive usage trends — all in one place.

---

## 🎯 Objectives

- Track **total energy consumption**, peak usage, and CO₂ emissions over time
- Compare energy usage across load types: **Light**, **Medium**, and **Maximum**
- Monitor **reactive power** and **power factor** for electrical efficiency
- Enable **time-based drill-down** by date range, weekday/weekend, and hour of day
- **Forecast** future energy usage trends using historical patterns

---

## 📊 Dashboard Pages

### Page 1 — Main Overview

| Visual | Description |
|---|---|
| KPI Cards | Total Energy, Avg Usage, CO₂, Peak Usage, Power Factor |
| Reactive Power Monitoring | Avg Lagging vs Leading Power Factor over time |
| Average Usage by Day of Week | Bar chart comparing daily consumption patterns |
| Usage Trend by Load Type | Line chart for Light, Medium, and Maximum load trends |
| Load Type Distribution | Donut chart — Maximum (44.46%), Medium (37.31%), Light (18.23%) |
| Energy by Day of Week Heatmap | Color-coded usage intensity by weekday |

### Page 2 — Forecast & Load Analysis

| Visual | Description |
|---|---|
| Forecast Chart | Time-series prediction of Average Usage (kWh) |
| Avg Usage by Load Type | Horizontal bar — Maximum: 65 \| Medium: 41 \| Light: 11 |
| WeekStatus Breakdown | Weekday (37.79) vs Weekend (12.30) average usage comparison |

---

## 📐 DAX Measures

```dax
-- Total sum of all energy consumption records
Total Energy (kWh) = SUM('Data'[Usage_kWh])

-- Mean usage across the filtered period
Average Usage (kWh) = AVERAGE('Data'[Usage_kWh])

-- Calculated CO₂ emissions derived from energy usage
Total CO2 (tCO2) = SUM('Data'[CO2])

-- Highest recorded usage value in the filtered period
Peak Usage (kWh) = MAX('Data'[Usage_kWh])

-- Average lagging and leading power factor metrics
Avg Lagging Power Factor  = AVERAGE('Data'[Lagging_Current_Power_Factor])
Avg Leading Power Factor  = AVERAGE('Data'[Leading_Current_Power_Factor])

-- Average usage filtered to weekdays and weekends respectively
Weekday Avg Usage = CALCULATE(AVERAGE('Data'[Usage_kWh]), 'Data'[WeekStatus] = "Weekday")
Weekend Avg Usage = CALCULATE(AVERAGE('Data'[Usage_kWh]), 'Data'[WeekStatus] = "Weekend")

-- Percentage contribution per load category
Load Type % Share = DIVIDE([Load Type Energy], [Total Energy (kWh)])

-- Predictive trend using time-series logic
Usage Forecast = <time-series forecasting expression>
```

---

## 🔍 Filters & Slicers

| Filter | Options |
|---|---|
| Date Range | 16-01-2018 to 06-06-2018 |
| Load Type | Light Load, Medium Load, Maximum Load |
| Week Status | Weekday, Weekend |
| Hour of Day | All / Specific hours (0–23) |

---

## 📈 Key Metrics

| Metric | Value |
|---|---|
| Total Energy | 417.31K kWh |
| Average Usage | 30.61 kWh |
| Total CO₂ | 0 tCO₂ |
| Peak Usage | 151.31 kWh |
| Avg Lagging Power Factor | 82.85 |

---

## 🗂️ Dataset

| Attribute | Details |
|---|---|
| Source | Steel Industry Energy Dataset |
| Records | 417,000+ kWh readings |
| Date Range | January 2018 – June 2018 |
| Key Columns | DateOnly, Load_Type, WeekStatus, Usage_kWh, CO₂, Power_Factor |
| Load Categories | Light Load, Medium Load, Maximum Load |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard design and development |
| DAX | Custom measure calculations |
| Power Query | Data cleaning and transformation |
| Steel Industry Dataset (CSV) | Source data |

---

## 🚀 Getting Started

**Prerequisites:** Power BI Desktop installed on your machine.

1. **Clone or download** this repository to your local machine
2. **Open** `Industrial_Energy_Insights.pbix` in Power BI Desktop
3. Navigate to **Transform Data → Data Source Settings**
4. Update the file path to point to your local `Steel_industry_data.csv`
5. Click **Refresh** to load the data
6. Explore the dashboard using the slicers and filters

---

## 📁 Project Structure

```
industrial-energy-insights/
│
├── Industrial_Energy_Insights.pbix   # Main Power BI dashboard file
├── Steel_industry_data.csv           # Source dataset (CSV)
└── README.md                         # Project documentation
```

---

## 📬 Contact

For questions, feedback, or collaboration opportunities, feel free to open an issue or reach out via GitHub.

---

<p align="center">
  Built with ❤️ using <strong>Power BI</strong> · <strong>DAX</strong> · <strong>Power Query</strong>
</p>
