# Indian Airlines Performance Analytics
### Business Intelligence | Power BI | Operational & Performance Analysis

## 1. Executive Summary

The Indian Airlines Performance Analytics dashboard is an interactive business intelligence solution developed to evaluate airline performance across customer satisfaction, passenger demand, operational capacity, fuel efficiency and estimated profitability.

The project brings together flight-level operational data and airline reference information to provide a consolidated view of performance. Through data modelling, DAX measures and interactive visualisations, the dashboard enables comparative analysis across airlines and time periods.

The objective is to translate operational data into meaningful business insights that can support performance monitoring, resource planning and data-informed decision-making.

## Dashboard Preview

![Indian Airlines Performance Dashboard]https://github.com/pranjalwarale/indian-airlines-performance-analysis/blob/main/Airline/airline-performance-dashboard.png


## 2. Business Context

Airline operators need to monitor several performance dimensions simultaneously. Passenger volume alone does not provide a complete picture of performance: customer satisfaction, seat capacity, fuel efficiency and estimated profit contribution also provide important perspectives.

This analysis approaches airline performance through four central business questions:

1. **Customer Experience:** Which airlines have the highest average customer ratings?
2. **Passenger Demand:** Which airlines carry the highest passenger volumes, and how does demand change over time?
3. **Demand Patterns:** Which months, quarters and years demonstrate stronger passenger activity?
4. **Profitability:** How is estimated profit distributed across airlines?

These questions establish the analytical direction of the dashboard and guide the selection of KPIs and visualisations.

## 3. Dataset Overview

The analysis uses an Excel workbook containing two tables.

| Dataset | Description |
|---|---|
| `Flight_Data` | Flight-level records containing passenger, operational, financial and customer satisfaction information |
| `Aircraft_Images` | Airline reference information and corresponding aircraft image URLs |

Key data attributes include:

- Flight dates and airline identifiers
- Passenger counts and seat capacity
- Distance and fuel consumption
- Customer ratings
- Revenue and estimated operating costs
- Estimated profit and CO₂ emissions

Each record in `Flight_Data` represents a flight-level observation, while `Aircraft_Images` provides airline-level reference information.

## 4. Data Preparation and Modelling

### Data Transformation

Power Query was used to prepare the source data before loading it into the Power BI data model.

The preparation process included:

- Reviewing column names and data types
- Inspecting data quality and checking for blank or duplicate records
- Removing an irrelevant blank row from the aircraft reference table
- Promoting the appropriate first row to column headers
- Applying the required data type corrections
- Loading the prepared tables into Power BI

### Data Model

The model consists of two related tables:

- **Flight_Data:** The flight-level fact table.
- **Aircraft_Images:** The airline reference and lookup table.

A one-to-many relationship was established using `Airline_Code`, with `Aircraft_Images` on the one side and `Flight_Data` on the many side.

Using the airline code provides a consistent identifier for connecting flight records with their corresponding airline reference information.

This relationship also supports airline-based filtering and dynamic aircraft image selection.

## 5. Key Performance Indicators

The dashboard incorporates the following KPI measures:

| KPI | Analytical Purpose |
|---|---|
| Total Passengers | Measures passenger volume across the selected data |
| Seat Capacity | Indicates available passenger capacity |
| Fuel Efficiency | Evaluates fuel usage relative to distance |
| CO₂ per Passenger | Examines emissions in relation to passenger volume |
| Average Flight Duration | Provides an operational time-based measure |
| Selected Airline | Identifies the airline currently being analysed |

DAX measures are used to calculate and present these indicators dynamically in response to report filters.

The `DIVIDE()` function is used for division-based calculations to handle zero denominators safely.

## 6. Dashboard Visualisations

The report combines comparative, time-series and contribution-based visualisations.

### 6.1 Customer Satisfaction Ranking

![Customer Satisfaction Ranking](images/customer-satisfaction-ranking.png) 

A ranking visual compares average customer ratings across airlines.

**Finding:** Air India records the highest average customer rating in the analysis, followed by IndiGo. SpiceJet records the lowest average rating.

**Business implication:** Customer satisfaction provides a useful comparative indicator for evaluating airline service performance and identifying areas that may require further investigation.

### 6.2 Passenger Volume by Airline

![Passenger Volume by Airline](images/passenger-volume-by-airline.png)

A clustered column chart compares the total number of passengers carried by each airline.

**Finding:** IndiGo records the highest passenger volume, followed by Air India. Star Air records the lowest passenger volume in the comparison.

**Business implication:** Passenger volume helps identify airlines with stronger passenger activity. It can be examined alongside capacity, customer satisfaction and estimated profitability for a more complete performance assessment.

### 6.3 Monthly Passenger Demand Trend

![Monthly Passenger Demand](images/monthly-passenger-demand.png)

A time-series visual tracks passenger volume across different time periods.

The report incorporates date hierarchy functionality, enabling analysis at yearly, quarterly and monthly levels through drill-down and drill-up interactions.

**Findings from the analysis:**

- May records the highest monthly passenger activity.
- December records the lowest monthly passenger activity.
- The second quarter records the strongest quarterly passenger activity.
- 2025 records the highest passenger activity among the full years shown. The 2026 period is incomplete and should not be treated as a full-year comparison.

**Business implication:** Understanding seasonal and quarterly demand patterns can support capacity planning, scheduling and resource allocation.

### 6.4 Estimated Profit Contribution by Airline

![Estimated Profit Contribution](images/estimated-profit-contribution.png)

A donut chart presents the distribution of estimated profit across airlines.

The visual enables users to compare airline-level contributions and examine how estimated profitability is distributed within the dataset.

**Business implication:** Profit contribution should be assessed alongside passenger volume and operational indicators rather than treating passenger volume as a direct measure of financial performance.

## 7. Interactive Dashboard Features

The dashboard incorporates interactive functionality to support deeper exploration:

- Airline selection and dynamic filtering
- Passenger and capacity KPI cards
- Dynamic aircraft images based on airline selection
- Date hierarchy with drill-down and drill-up functionality
- Interactive slicers
- Cross-visual interactions
- Route and destination-level filtering

These features allow users to move between an overall performance view and more focused airline-level analysis.

## 8. Business Insights and Recommendations

The findings provide several areas for further business investigation.

### 8.1 Customer Experience

Air India records the highest average customer rating, while SpiceJet records the lowest in the comparison.

**Recommendation:** Examine the factors influencing customer satisfaction across airlines. Further analysis could investigate service quality, operational consistency and customer feedback patterns.

### 8.2 Passenger Demand and Capacity Planning

IndiGo leads the passenger-volume comparison, while May and the second quarter show stronger passenger activity.

**Recommendation:** Use historical demand patterns to support capacity and scheduling decisions. Evaluate whether available seat capacity is aligned with passenger demand across airlines and periods.

### 8.3 Seasonal Demand Monitoring

The variation in passenger activity across months and quarters indicates the importance of analysing demand over time rather than relying solely on aggregate passenger totals.

**Recommendation:** Monitor seasonal patterns and investigate the factors contributing to peak and low-demand periods before making operational planning decisions.

### 8.4 Profitability Assessment

Estimated profit contribution provides a financial perspective that complements passenger-volume analysis.

**Recommendation:** Compare airline-level estimated profit with passenger volume, seat capacity and fuel efficiency to develop a more comprehensive view of performance.

### 8.5 Operational Efficiency

Fuel efficiency, CO₂ emissions per passenger and average flight duration provide additional operational indicators.

**Recommendation:** Monitor these measures alongside passenger demand and estimated profitability to identify areas for further operational analysis.

## 9. Technology Stack

| Technology | Application |
|---|---|
| Microsoft Power BI Desktop | Data modelling, report development and visualisation |
| Power Query | Data preparation and transformation |
| DAX | KPI calculations and analytical measures |
| Microsoft Excel | Source data storage |

## 10. Repository Structure

```text
indian-airlines-performance-analysis/
│
├── Airline_analysis.pbix
├── Indian_Airlines_Dataset.xlsx
└── README.md
```

## 11. Skills and Competencies Demonstrated

- Business Intelligence and Performance Analysis
- Data Cleaning and Transformation
- Relational Data Modelling
- DAX Measure Development
- KPI Design
- Interactive Dashboard Development
- Time-Series Analysis
- Comparative and Contribution Analysis
- Business Insight Generation
- Data-Driven Recommendations

## 12. Conclusion

The Indian Airlines Performance Analytics dashboard demonstrates how operational and financial data can be structured into an interactive analytical report.

By combining customer satisfaction, passenger demand, operational indicators and estimated profitability, the dashboard provides multiple perspectives on airline performance.

The analysis highlights the importance of evaluating performance through a combination of indicators rather than relying on a single measure. It also establishes a foundation for further investigation into demand patterns, capacity utilisation, customer experience and operational efficiency.

---

**Project:** Indian Airlines Performance Analytics  
**Domain:** Aviation | Business Intelligence | Data Analytics  
**Platform:** Microsoft Power BI  
**Data Source:** Excel Workbook
