# ESG & Sustainability Performance Analysis

<aside>
💡

**Role**: Sustainability Data Analyst

**Domain**: Enterprise ESG, Decarbonization & Operational Finance

**Business Context**: $200M Revenue Manufacturing Company (500 Employees)

**Core Mandate**: Align daily operations with a 25% corporate carbon reduction goal by 2027

**Tech Stack**: Power BI Desktop, DAX, Power Query (M-Code), SQL, Star Schema Architecture

**Key Artifacts**: Interactive Dashboard, Star Schema Data Model, 13-Page CFO Strategic Report

**Target ROI**: $264,000 projected annual operational savings ($35,000 monthly reinvestment)

**Data Source**: Synthesized operational dataset modeling enterprise ESG metrics across 11 core initiatives

</aside>

## **Executive Narrative**

Engineered an end-to-end Power BI ESG tracking system for a $200M revenue manufacturing enterprise (500 employees) to align daily plant operations with a corporate mandate of a 25% carbon reduction by 2027. The platform replaces static spreadsheet reporting with dynamic cross-filtering, statistical correlation modeling, and C-suite financial forecasting.

## **Business Problem & Scope**

**The Challenge**: Sustainability initiatives operated in functional silos, making it impossible for leadership to determine whether energy spikes stemmed from production surges, equipment failures, or external utility rate increases.

**The Objective**: Build a unified scorecard connecting core environmental metrics (Scope 1 & 2 COe, water, waste and more) directly with operational financial KPIs (unit operating cost, maintenance downtime, on-time delivery and more).

![Demo 1: Interactive Cross-Filtering Walkthrough — Demonstrates real-time slicer selection, dynamic tooltips, and responsive cross-filtering across monthly emissions and cost metrics.](esg-sustainability-dashboard-demo.gif)

Demo 1: Interactive Cross-Filtering Walkthrough — Demonstrates real-time slicer selection, dynamic tooltips, and responsive cross-filtering across monthly emissions and cost metrics.

![**Figure 1: 2025 ESG & Sustainability Executive Dashboard** — Comprehensive layout integrating total CO2e emissions (18.08K tons), carbon intensity correlations, monthly value charts, and dynamic KPI tracking.](esg-sustainability-dashboard-overview.png)

**Figure 1: 2025 ESG & Sustainability Executive Dashboard** — Comprehensive layout integrating total CO2e emissions (18.08K tons), carbon intensity correlations, monthly value charts, and dynamic KPI tracking.

![**Figure 2: Carbon Intensity Driver Correlation Analysis** — Detailed view of key influencers, identifying unit energy usage (kWh) and operating cost as the primary factors driving carbon reductions.](esg-sustainability-key-influencers.png)

**Figure 2: Carbon Intensity Driver Correlation Analysis** — Detailed view of key influencers, identifying unit energy usage (kWh) and operating cost as the primary factors driving carbon reductions.

![**Figure 3: Monthly Variance & Dynamic KPI Matrix** — DAX-powered table evaluating monthly actuals against the 16.00K target threshold, complete with automated conditional color formatting (ON Target / Off Target).](esg-sustainability-kpi-status.png)

**Figure 3: Monthly Variance & Dynamic KPI Matrix** — DAX-powered table evaluating monthly actuals against the 16.00K target threshold, complete with automated conditional color formatting (ON Target / Off Target).

## **Technical Context & Data Architecture**

### **Data Transformation & Modeling (Power Query)**

Constructed a clean **Star Schema** data model connecting central operational fact tables to dynamic date and initiative dimension tables. Used **Power Query** to unpivot multi-month operational spreadsheets, normalize data types across 11 core ESG metrics, and construct a custom date calendar to enable time-intelligence calculations.

```sql
let
    Source = Excel.Workbook(File.Contents("C:\To Learn\ESG Analyst\Final exercise\Real Practice\_bbf954198cfe4ac88217fcf59b245936_Sample_ESG_Manufacturing_Data.xlsx"), null, true),
    #"Monthly ESG Data_Sheet" = Source{[Item="Monthly ESG Data",Kind="Sheet"]}[Data],
    #"Promoted Headers" = Table.PromoteHeaders(#"Monthly ESG Data_Sheet", [PromoteAllScalars=true]),
    #"Changed Type1" = Table.TransformColumnTypes(#"Promoted Headers",{{"Operating Cost USD/Production Unit", Currency.Type}}),
    #"Unpivoted Other Columns" = Table.UnpivotOtherColumns(#"Changed Type1", {"Month", "Month Name"}, "Attribute", "Value"),
    #"Renamed Columns" = Table.RenameColumns(#"Unpivoted Other Columns",{{"Attribute", "Metric Name"}}),
    #"Changed Type" = Table.TransformColumnTypes(#"Renamed Columns",{{"Value", type number}, {"Month", type date}, {"Month Name", type text}})
in
    #"Changed Type"
```

**Fact Table**: Fact_ESG_Operations (contains daily metrics, baseline vs. actual values, and cost figures).

**Dimension Tables**: Dim_Date, Dim_Initiatives (Energy, Water, Waste, Maintenance), and Dim_Department.

**Relationship Integrity**: Established 1-to-Many (1:*) single-direction relationships to optimize DAX filter context performance and eliminate ambiguous data paths.

### **DAX Architecture:** Constructed custom measures to calculate variances, dynamic color-coding, and monthly KPI targets:

```sql
DEFINE
    MEASURE 'Monthly ESG Data'[Target Value] = AVERAGE('Baseline & Target'[Target])
    MEASURE 'Monthly ESG Data'[Baseline Value] = AVERAGE('Baseline & Target'[Baseline])
    MEASURE 'Monthly ESG Data'[Variance vs Target%] = VAR Actual = [Actual Value]
VAR Target = [Target Value]
RETURN
DIVIDE(Actual - Target, Target,0)
    MEASURE 'Monthly ESG Data'[Actual Value] = (AVERAGE('Monthly ESG Data'[Value]))
    MEASURE 'Monthly ESG Data'[KPI Status] = VAR CurrentMetric = SELECTEDVALUE('Baseline & Target'[Metric Name])
VAR Actual = [Actual Value]
VAR Target = [Target Value]
VAR IsLowerBetter = 
    CurrentMetric IN {
        "Energy Use (kWh)",
        "Energy Cost (USD)",
        "Scope 1 and 2 CO2e (t)",
        "Water Use (m3)",
        "Maintenance Downtime (hrs)",
        "Carbon Intensity kgCO2e/ Production Unit",
        "Operating Cost USD/Production Unit"
    }
RETURN
IF(
    IsLowerBetter,
    IF(Actual <= Target, "ON Target","Off Target"), -- If Actual <= Target, Red;
    IF(Actual >= Target, "ON Target","Off Target") -- If Actual >= Target, Green
)
    MEASURE 'Monthly ESG Data'[KPI Status Color] = IF(
    [KPI Status]= "ON Target",
    "#2AE88A",
    "#FF5252"
)

EVALUATE
    SUMMARIZECOLUMNS(
        "Target Value", [Target Value],
        "Baseline Value", [Baseline Value],
        "Variance vs Target%", [Variance vs Target%],
        "Actual Value", [Actual Value],
        "KPI Status", [KPI Status],
        "KPI Status Color", [KPI Status Color]
    )
```

### Star Schema Data and Model View

![Figure 4: Star Schema Data Model Showing 1-to-Many Relationship between Fact_ESG_Operations and Dimension Tables](Screenshot_2026-09-07_035857.png)

Figure 4: Star Schema Data Model Showing 1-to-Many Relationship between Fact_ESG_Operations and Dimension Tables

## **Key Business Impact & Findings**

**Proven Correlation**: Established near-perfect statistical alignment between carbon intensity and utility spend (r = +0.999), as well as downtime and unit operating cost (r = +0.978).

**Operational Progress**: Tracked a 10.4% energy reduction, raised recycling rates from 60% to 78%, and cut monthly maintenance downtime from 420 to under 300 hours.

**Financial ROI**: Formulated a C-suite capital allocation plan ($35,000 monthly Green-Ops budget) projected to yield $264,000 in annual energy and maintenance savings with a swift 6-month payback period.

## Complete Documentation & PDF Report

[Sustainability Performance Report.pdf](Sustainability_Performance_Report.pdf)

<aside>
💡

</aside>