
# ESG & Sustainability Performance Analysis

### Power BI | ESG Analytics | Sustainability Performance | Operational Efficiency

An end-to-end ESG performance analytics project integrating sustainability indicators with operational and financial KPIs through interactive Power BI dashboards, statistical analysis and strategic performance reporting.

---

## 1. Project Overview

This project focuses on developing an integrated ESG and Sustainability Performance Monitoring System for a simulated mid-sized manufacturing enterprise with $200 million in annual revenue and 500 employees.

The organisation has established a corporate objective of achieving a 25% reduction in carbon emissions by 2027. The project uses 2025 operational data to evaluate sustainability initiatives, monitor performance against targets, identify operational inefficiencies and support management decision-making.

Using Microsoft Power BI, Excel, Power Query and DAX, the project transforms operational datasets into interactive dashboards and analytical reports connecting environmental performance with operational and financial indicators.

The analysis covers 11 core ESG initiatives, including energy consumption, carbon emissions, water usage, recycling, waste generation, maintenance downtime and operational costs.

**Project Type:** ESG & Sustainability Performance Analytics

**Reporting Period:** January–December 2025

**Business Context:** Manufacturing | 500 Employees | $200M Annual Revenue

**Strategic Objective:** 25% Carbon Reduction by 2027

---

## 2. Project Objectives

The main objectives of this project are to:

- Develop an integrated ESG performance monitoring framework.
- Track environmental and operational KPIs against baseline values and targets.
- Evaluate progress across key sustainability initiatives.
- Identify factors associated with carbon intensity and operational costs.
- Analyse relationships between maintenance performance and operating expenses.
- Develop interactive Power BI dashboards for management reporting.
- Translate analytical findings into operational improvement and financial recommendations.

---

## 3. ESG Performance Indicators

The analysis incorporates 11 key performance indicators across environmental and operational dimensions.

| Category | Key Performance Indicators |
|---|---|
| Climate | Scope 1 & 2 CO2e Emissions |
| Climate | Carbon Intensity |
| Energy | Energy Consumption |
| Energy | Energy Cost |
| Water | Water Consumption |
| Waste | Recycling Rate |
| Waste | Waste Generation |
| Workforce | Employee Engagement |
| Operations | Maintenance Downtime |
| Operations | Operating Cost per Production Unit |
| Supply Chain | On-Time Delivery |

The dashboard monitors monthly performance, baseline values, target values, actual results and KPI variances.

---

## 4. ESG Initiatives and Performance Analysis

Four major Green Operations initiatives were evaluated during the 2025 reporting period.

### 4.1 Energy-Efficiency Retrofit

**Objective:** Reduce energy consumption and associated carbon emissions.

| Indicator | Performance |
|---|---:|
| Baseline | 2.40 million kWh/month |
| Actual (December 2025) | 2.15 million kWh/month |
| Target | 2.04 million kWh/month |
| Reduction achieved | 10.4% |
| Target reduction | 15% |

**Key Insight:** Energy consumption decreased by 10.4%, although the year-end reduction target was not achieved. Reducing machine idle time was identified as an important improvement opportunity.

### 4.2 Waste Segregation and Recycling

**Objective:** Improve waste segregation and increase recycling performance.

| Indicator | Performance |
|---|---:|
| Baseline recycling rate | 60% |
| Actual recycling rate | 78% |
| Target recycling rate | 80% |
| Improvement | 18 percentage points |

**Key Insight:** Recycling performance improved significantly but remained two percentage points below the target. Simplifying waste-sorting procedures was identified as an improvement opportunity.

### 4.3 Preventive Maintenance Optimization

**Objective:** Reduce equipment downtime and improve operational efficiency.

| Indicator | Performance |
|---|---:|
| Baseline downtime | 420 hours/month |
| Actual downtime | Below 300 hours/month |
| Target downtime | 285 hours/month |

**Key Insight:** Maintenance downtime decreased substantially, exceeding the baseline-to-actual improvement target. Continued preventive maintenance was identified as an important operational priority.

### 4.4 Water-Use Optimization

**Objective:** Improve resource efficiency and reduce water consumption.

| Indicator | Performance |
|---|---:|
| Baseline water consumption | 18,500 m³/month |
| Actual consumption | 16,200 m³/month |
| Target consumption | 16,000 m³/month |
| Reduction achieved | 12.4% |

**Key Insight:** Water consumption decreased by 12.4%, approaching the year-end target of 16,000 m³/month.

---

## 5. Power BI Dashboard Development

Two interactive Power BI dashboards were developed to monitor ESG performance and support operational decision-making.

### 5.1 ESG & Sustainability Performance Dashboard

The executive dashboard integrates environmental indicators, carbon intensity analysis, monthly performance trends and operational cost metrics.

**Key features:**

- Monthly ESG performance monitoring.
- CO2e emissions and carbon intensity tracking.
- Energy consumption and cost analysis.
- Interactive KPI filtering.
- Monthly performance comparisons.
- Actual-versus-target monitoring.
- Key Influencers visualisation.

**Dashboard Preview:**

![ESG Sustainability Dashboard](Figures/esg-sustainability-dashboard-overview.webp)

**Interactive Dashboard Demonstration:**

![ESG Dashboard Demo](Dashboards/Previews/esg-sustainability-dashboard-demo.gif)

### 5.2 Integrated ESG KPI Scorecard

The second dashboard provides a consolidated scorecard connecting environmental sustainability indicators with operational and financial KPIs.

**Key features:**

- 11 KPI performance cards.
- Baseline, actual and target comparisons.
- Monthly KPI trends.
- Performance variance analysis.
- Conditional formatting for target achievement.
- Cross-functional performance monitoring.

![ESG KPI Scorecard](Figures/KPI%20Scorecard.webp)

**Dashboard Demonstration:**

![KPI Scorecard Demo](Dashboards/Previews/KPI%20Scorecard%20Dashboard.gif)

---

## 6. Data Analysis and Statistical Correlation

Statistical correlation analysis was conducted to investigate relationships between selected environmental and operational indicators.

### 6.1 Carbon Intensity vs. Energy Cost

**Correlation coefficient (r): +0.999**

The analysis identified a near-perfect positive correlation between carbon intensity and energy costs within the modelled monthly dataset.

This relationship suggests that energy-related operational factors are closely associated with carbon intensity and utility expenditure.

![Carbon Intensity Key Influencers](Figures/esg-sustainability-key-influencers.webp)

**Analytical implication:** Monitoring energy consumption, carbon intensity and utility expenditure together can help identify opportunities for operational efficiency and emissions reduction.

### 6.2 Maintenance Downtime vs. Operating Cost

**Correlation coefficient (r): +0.978**

A very strong positive correlation was identified between maintenance downtime and operating cost per production unit.

Higher downtime was associated with increased operating costs, potentially reflecting emergency maintenance, overtime labour and production inefficiencies.

**Analytical implication:** Preventive maintenance and equipment reliability improvements can support both operational efficiency and cost management.

**Important:** Correlation indicates statistical association, not causation. External factors such as utility tariffs, production volume and raw material prices may also influence these relationships.

---

## 7. KPI Performance Monitoring

The Power BI scorecard evaluates monthly performance against baseline and target values.

Performance status is determined using KPI-specific logic:

- Lower-is-better indicators: actual performance at or below the target.
- Higher-is-better indicators: actual performance at or above the target.

Conditional formatting highlights performance deviations and helps identify indicators requiring management attention.

![Monthly ESG KPI Status](Figures/esg-sustainability-kpi-status.webp)

![Power BI KPI Scorecard](Figures/KPI%20Scorecard.webp)

---

## 8. Data Transformation and Modelling

The project involved preparing and transforming operational datasets into an analytical structure suitable for Power BI reporting.

### Power Query

Power Query was used to:

- Import monthly ESG datasets.
- Promote and standardise column headers.
- Transform data types.
- Unpivot monthly operational data.
- Standardise metric names.
- Prepare datasets for analytical modelling.

### Data Modelling

A Star Schema architecture was developed to organise operational data and support efficient filtering and analysis.

**Fact Table:**
- Fact_ESG_Operations

**Dimension Tables:**
- Dim_Date
- Dim_Initiatives
- Dim_Department

One-to-many relationships were established between the central fact table and relevant dimension tables.

![Power BI Data Model](Figures/Screenshot_2026-09-07_035857.webp)

### DAX Measures

DAX calculations were developed for:

- Actual KPI values.
- Baseline values.
- Target values.
- Percentage variance against targets.
- KPI achievement status.
- Dynamic conditional formatting.

---

## 9. Key Business Findings

The analysis identified several important performance improvements during 2025:

| Performance Indicator | Key Finding |
|---|---|
| Energy Consumption | 10.4% reduction |
| Recycling Rate | Increased from 60% to 78% |
| Maintenance Downtime | Reduced from 420 to below 300 hours/month |
| Water Consumption | 12.4% reduction |
| Carbon Intensity vs Energy Cost | Correlation of +0.999 |
| Maintenance Downtime vs Operating Cost | Correlation of +0.978 |

The project documentation reports that eight of the eleven initiatives were on target, while three remained close to their targets.

### Management Recommendations

Based on the analysis, the following improvement priorities were identified:

1. Reduce machine idle time to improve energy efficiency.
2. Simplify waste segregation and recycling processes.
3. Continue preventive maintenance to reduce equipment downtime.
4. Improve water-use efficiency.
5. Monitor carbon intensity alongside energy consumption and utility costs.
6. Integrate environmental and operational KPIs into regular management reviews.

---

## 10. Financial Analysis and Strategic Recommendations

The project developed a proposed Green Operations investment strategy to support continued sustainability improvements.

| Financial Indicator | Value |
|---|---:|
| Proposed monthly Green-Ops budget | $35,000 |
| Proposed annual budget | $420,000 |
| Incremental investment above December run-rate | $132,000 |
| Projected annual energy and maintenance savings | $264,000 |
| Estimated payback on incremental investment | 6 months |

The analysis recommends maintaining a predictable Green Operations investment budget to support further energy-efficiency improvements, preventive maintenance and operational optimisation.

These figures represent modelled financial projections, not independently verified realised savings.

---

## 11. Technical Tools and Technologies

| Tool / Technology | Application |
|---|---|
| Microsoft Power BI | Interactive dashboards and KPI monitoring |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations and performance measures |
| Microsoft Excel | Dataset preparation and analysis |
| Statistical Correlation | Relationship analysis between operational indicators |
| Star Schema | Analytical data modelling |
| Data Visualisation | ESG reporting and performance communication |

---

## 12. Repository Structure

```text
ESG-Sustainability-Performance-Analysis/
│
├── Dashboard/
│   ├── PowerBI/
│   │   ├── ESG&SustainableDashboard.pbix
│   │   └── KPI Scorecard.pbix
│   │
│   └── Previews/
│       ├── esg-sustainability-dashboard-demo.gif
│       └── KPI Scorecard Dashboard.gif
│
├── Data/
│   ├── Raw_Data/
│   ├── Processed_Data/
│   └── Analytical_Data/
│
├── Figures/
│   ├── esg-sustainability-dashboard-overview.webp
│   ├── esg-sustainability-key-influencers.webp
│   ├── esg-sustainability-kpi-status.webp
│   ├── KPI Scorecard.webp
│   └── Screenshot_2026-09-07_035857.webp
│
├── Report/
│   ├── ESG_Project_Overview.md
│   ├── Sustainability_Performance_Report.docx
│   └── Sustainability_Performance_Report.pdf
│
└── README.md
```

---

## 13. Project Deliverables

This repository contains:

- Two interactive Power BI dashboard files.
- ESG and sustainability datasets.
- Raw and processed Excel workbooks.
- Statistical correlation analysis.
- Dashboard screenshots and visualisations.
- Power BI data model documentation.
- Final sustainability performance report in PDF and DOCX formats.
- Project methodology and supporting documentation.

---

## 14. Limitations and Data Transparency

**Important: This project uses synthesised instructional data representing a hypothetical manufacturing enterprise.**

The $200 million revenue, 500 employees and operational performance figures describe the simulated business scenario and should not be interpreted as verified information from an actual company.

The reported correlations and financial projections are based on the supplied scenario dataset and modelling assumptions.

The analysis is intended to demonstrate ESG analytics, sustainability KPI monitoring, Power BI development and operational performance analysis.

The findings should not be treated as independently audited ESG disclosures or verified corporate sustainability performance.

---

## 15. References and Data Sources

The project documentation draws on the following sources and materials:

- Supplied ESG manufacturing scenario datasets.
- Baseline and target KPI workbooks.
- Electricity consumption and carbon emissions data.
- ESG operational performance datasets.
- Power BI analytical outputs and correlation analysis.
- Project Green Operations Playbook.
- Supporting sustainability and operational performance documentation.

The underlying datasets and detailed project report are available in the respective repository folders.

---

## 16. Project Summary

This project demonstrates the application of business intelligence and data analytics to sustainability performance management.

By integrating environmental indicators with operational and financial KPIs, the project illustrates how interactive dashboards, statistical analysis and structured performance monitoring can support more informed management decisions.

**Core Competencies Demonstrated:**

ESG Analytics | Sustainability Performance Monitoring | Power BI | DAX | Power Query | Data Modelling | KPI Analysis | Statistical Correlation | Operational Analytics | Financial Performance Analysis

---

**Project Category:** ESG & Sustainability Analytics  
**Reporting Period:** 2025  
**Tools:** Microsoft Power BI, Excel, Power Query and DAX
