# Indian Airlines Performance Analytics

An interactive business intelligence dashboard developed in **Microsoft Power BI** to evaluate airline performance across customer satisfaction, passenger volume, demand patterns, and estimated profitability.

## Project Overview

The project analyses airline operational and performance data to translate raw information into structured, actionable business insights. It combines data transformation, relational data modelling, DAX calculations, and interactive visualisation to provide a consolidated view of airline performance.

The dashboard is designed to help users compare airlines, identify performance patterns, and explore key operational indicators through dynamic filters and visual analytics.

## Business Objectives

The analysis focuses on four primary business questions:

1. **Customer Satisfaction:** Which airlines achieve the highest average customer ratings?
2. **Passenger Volume:** Which airlines carry the highest number of passengers?
3. **Demand Trends:** How does passenger demand fluctuate across months?
4. **Profitability:** How does each airline contribute to the overall estimated profit?

## Dataset

The project uses an Excel workbook containing two tables:

| Table | Description |
|---|---|
| `Flight_Data` | Flight-level records containing operational, passenger, financial, and customer satisfaction metrics. |
| `Aircraft_Images` | Airline reference data containing airline identifiers and corresponding aircraft image information. |

The dataset includes attributes such as flight dates, airline codes, passenger counts, seat capacity, fuel consumption, customer ratings, revenue, operating costs, and estimated profit.

## Data Preparation and Modelling

Data preparation and transformation were performed in **Power Query** before loading the tables into Power BI.

Key steps included:

- Reviewing column names, data types, and data quality.
- Identifying and handling blank rows and duplicate records.
- Promoting the appropriate row to column headers in the aircraft reference table.
- Establishing a relationship between the two tables using `Airline_Code`.
- Configuring a one-to-many relationship between `Aircraft_Images` and `Flight_Data`.

This model supports airline-level filtering and connects flight performance metrics with the corresponding aircraft reference information.

## Key Analytical Components

### DAX Measures and KPIs

DAX was used to create analytical measures for key performance indicators, including:

- Seat Capacity
- Fuel Efficiency
- CO₂ Emissions
- Passenger and operational metrics

The `DIVIDE()` function was used for division-based calculations to handle zero denominators safely.

### Dashboard Visualisations

The report incorporates interactive visual elements to support different dimensions of airline performance:

- Airline customer satisfaction ranking
- Passenger volume comparison by airline
- Monthly passenger demand trends with drill-down functionality
- Estimated profit contribution by airline
- KPI cards for key performance indicators
- Dynamic aircraft images based on airline selection
- Interactive slicers and cross-visual filtering

## Interactivity and User Experience

The dashboard includes dynamic filtering capabilities that allow users to explore the data by selected airline, flight, route, and destination city.

Visual interactions and slicer configurations enable the report to update in response to user selections, providing a more flexible analytical experience.

## Technology Stack

- **Microsoft Power BI Desktop** — Data modelling, DAX calculations, and dashboard development
- **Power Query** — Data transformation and preparation
- **DAX (Data Analysis Expressions)** — Measures and KPI calculations
- **Microsoft Excel** — Source dataset

## Repository Contents

```text
indian-airlines-performance-analysis/
│
├── Airline_analysis.pbix
├── Indian_Airlines_Dataset.xlsx
└── README.md
```

## Project Scope

This project demonstrates the application of business intelligence techniques to airline performance analysis. Financial indicators such as operating cost and estimated profit are treated as dataset-provided estimates rather than audited financial results.

The analysis is based on the supplied dataset and should be interpreted within the scope and assumptions of that data.

---

**Project:** Indian Airlines Performance Analytics  
**Platform:** Microsoft Power BI  
**Focus Areas:** Business Intelligence | Data Analytics | Data Visualisation | Performance Analysis
