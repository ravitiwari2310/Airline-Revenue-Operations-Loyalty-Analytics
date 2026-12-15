
# ✈️ Airline Revenue, Operations & Loyalty Analytics

**Power BI | Power Query | DAX**

An interactive Power BI project to explore airline revenue, flight performance, and passenger loyalty.

The dashboard brings together flight, booking, passenger, crew, aircraft, airport, and revenue data. It is divided into three pages, each focusing on a different aspect of airline performance.

---

## ★ About the Project

I built this project to get a better understanding of how different parts of an airline business perform.

Instead of looking at flights, bookings, and revenue separately, I brought the data together into a reporting model and used Power BI to explore the connections between them.

**Work covered in this project:**

- Combined data from 7 raw tables.
- Handled duplicate keys and inconsistent date formats.
- Cleaned and transformed data using Power Query.
- Created a model with 4 fact tables and 3 dimension tables, along with a calendar table.
- Developed 10+ DAX measures.
- Built a three-page interactive dashboard.

---

## ★ Business Problem

Airline performance depends on several things. Delays and cancellations affect operations, ticket sales contribute to revenue, and passenger loyalty gives another perspective on customer value.

When all this information is stored in separate tables, getting a complete picture becomes difficult.

The idea behind this project was to bring these different data sources together and make the information easier to analyse through one Power BI report.

---

## ★ Tools Used

| Tool | How it was used |
|---|---|
| Power BI | Dashboard creation and data modelling |
| Power Query (M) | Data cleaning and transformation |
| DAX | KPI calculations and measures |
| Calendar Table | Monthly and date-based analysis |

---

## ★ Data Model

The model contains four fact tables and three dimension tables, supported by a calendar table.

| Table | Description |
|---|---|
| `flights_raw` | Flight details, routes, delays and status |
| `Fact_bookings` | Booking details, fare class and ticket price |
| `fact_crew_raw` | Crew information and flight assignments |
| `fact_revenue` | Flight revenue and revenue date |
| `dim_aircraft` | Aircraft model, manufacturer and capacity |
| `dim_airports` | Airport, city, country and timezone |
| `dim_passengers` | Passenger details and loyalty tier |

The model screenshot also shows `Query1`, which appears to be the calendar table, and `Revenue Table`, which appears to support revenue-component analysis.

![Power BI Data Model](assets/screenshots/power_bi_data_model.webp)

---

## ★ Dashboard Pages

The report has three pages, each designed to answer a different set of business questions.

### 1. Executive Overview

![Executive Overview](assets/screenshots/executive_overview.webp)

This page gives a quick overview of the airline's overall performance.

**Main KPIs:**
- Total Revenue: **30.06M**
- Total Flights: **321**
- On-Time Rate: **22.74%**
- Load Factor: **0.58%** (as displayed)

**Charts and analysis:**
- Revenue by route
- Flight count by status
- Monthly revenue trends
- Revenue by fare class

### 2. On-Time Performance

![On-Time Performance](assets/screenshots/on_time_performance.webp)

This page focuses on delays, cancellations, and flight reliability.

**Main KPIs:**
- Total Flights: **321**
- Average Delay: **119.44**
- Cancellation Rate: **26%**
- On-Time Rate: **22.74%**

**Charts and analysis:**
- Flights by status
- Cancellation rate by route
- Average delay by month
- Filters for aircraft model, country, and flight status

### 3. Revenue & Loyalty Analysis

![Revenue and Loyalty Analysis](assets/screenshots/revenue_and_loyalty_analysis.webp)

This page looks at revenue sources and passenger value.

**Main KPIs:**
- Total Flights: **321**
- On-Time Rate: **22.74%**
- Ancillary Revenue: **11.67%**
- Revenue per Flight: **75.14K**

**Charts and analysis:**
- Revenue by component
- Top 5 passengers by lifetime value
- Route-level revenue comparison
- Fare class and loyalty tier filters

---

## ★ KPI Summary

| Metric | Value |
|---|---:|
| Total Revenue | 30.06M |
| Total Flights | 321 |
| On-Time Rate | 22.74% |
| Average Delay | 119.44 |
| Cancellation Rate | 26% |
| Ancillary Revenue % | 11.67% |
| Revenue per Flight | 75.14K |
| Load Factor | 0.58% |

*These values are taken from the dashboard screenshots. The exact formulas, units, and calculation logic should be checked in the original Power BI file.*

---

## ★ Project Structure

```text
airline-revenue-operations-loyalty-analytics/
│
├── README.md
│
├── dashboard/
│   └── README.md
│
├── data/
│   └── README.md
│
├── docs/
│   ├── PROBLEM_STATEMENT.md
│   ├── SOLUTION_APPROACH.md
│   ├── PROJECT_DOCUMENTATION.md
│   ├── DATA_DICTIONARY.md
│   ├── DAX_MEASURES.md
│   ├── WORKFLOW.md
│   ├── INSIGHTS.md
│   └── SETUP_GUIDE.md
│
└── assets/
    └── screenshots/
        ├── executive_overview.webp
        ├── on_time_performance.webp
        ├── revenue_and_loyalty_analysis.webp
        └── power_bi_data_model.webp
```

---

## ★ How to Run

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).
2. Get the original `.pbix` file and source datasets.
3. Place the PBIX file inside the `dashboard/` folder.
4. Update the file paths in Power Query if needed.
5. Refresh the data and check for any errors.
6. Review the data model and relationships.
7. Open the report pages and explore the dashboard using the available filters.

For additional details, check `docs/SETUP_GUIDE.md`.

---

## ★ Possible Improvements

Some things that could be added to make the report more useful:

- More detailed passenger segmentation.
- Better checks for duplicate and missing records.
- Validation of all KPI calculations and DAX measures.
- Drill-through analysis for individual routes and passengers.
- Additional operational and financial KPIs.
- A documented data refresh and deployment process.

---

*Note: The repository currently contains documentation and dashboard screenshots. The original PBIX file and source datasets are not included. Some relationships and KPI calculations still need to be verified against the original project files.*
