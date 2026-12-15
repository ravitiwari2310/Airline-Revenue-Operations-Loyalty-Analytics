
# ✈️ Airline Revenue, Operations & Loyalty Analytics

**Power BI | Power Query | DAX**

An interactive Power BI dashboard built to analyse airline revenue, flight operations, and passenger loyalty.

The project brings together different airline data domains to create a single reporting view. It covers three main areas: overall business performance, flight operations, and revenue and customer loyalty.

---

## ★ Project Overview

The goal of this project was to understand how an airline performs across its operations and revenue streams.

I worked with flight, booking, passenger, crew, aircraft, airport, and revenue data to build a reporting model and create an interactive three-page dashboard.

**What I worked on:**

- Combined data from **7 raw tables** containing duplicate keys and inconsistent date formats.
- Cleaned and transformed data using **Power Query (M)**.
- Designed a data model with **4 fact tables and 3 dimension tables**, along with a calendar table.
- Created **10+ DAX measures** for revenue, flight performance, and passenger analysis.
- Built a **3-page interactive Power BI dashboard**.

---

## ★ Business Problem

Airline performance is not just about the number of flights or the revenue generated.

Delays and cancellations affect operational performance, while ticket sales, ancillary services, and passenger loyalty contribute to business revenue.

When this information is spread across multiple tables, analysing it together becomes difficult.

This project brings these datasets into one reporting model so that different aspects of airline performance can be explored from a single dashboard.

---

## ★ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI | Dashboard and data modelling |
| Power Query (M) | Data cleaning and transformation |
| DAX | KPI calculations and measures |
| Calendar Table | Date-based and monthly analysis |

---

## ★ Data Model

The reporting model consists of four fact tables and three dimension tables, supported by a calendar table.

| Tables | Purpose |
|---|---|
| `flights_raw` | Flight details, routes, delays and status |
| `Fact_bookings` | Booking details, fare class and ticket price |
| `fact_crew_raw` | Crew information and flight assignments |
| `fact_revenue` | Flight revenue and revenue date |
| `dim_aircraft` | Aircraft model, manufacturer and capacity |
| `dim_airports` | Airport, city, country and timezone |
| `dim_passengers` | Passenger information and loyalty tier |

Additional model objects visible in the supplied screenshot include `Query1` (calendar/date table) and `Revenue Table` (revenue components).

![Power BI Data Model](assets/screenshots/power_bi_data_model.webp)

---

## ★ Dashboard & Analysis

The dashboard is divided into three pages.

### 1. Executive Overview

![Executive Overview](assets/screenshots/executive_overview.webp)

A quick look at the overall airline performance.

**Key metrics displayed:**

- Total Revenue: **30.06M**
- Total Flights: **321**
- On-Time Rate: **22.74%**
- Load Factor: **0.58%** (as displayed)

**Analysis includes:**

- Revenue by route
- Flight distribution by status
- Monthly revenue trends
- Revenue by fare class

### 2. On-Time Performance

![On-Time Performance](assets/screenshots/on_time_performance.webp)

This page focuses on flight reliability and operational performance.

**Key metrics displayed:**

- Total Flights: **321**
- Average Delay: **119.44**
- Cancellation Rate: **26%**
- On-Time Rate: **22.74%**

**Analysis includes:**

- Flight count by status
- Cancellation rate by route
- Average delay by month
- Filters for aircraft model, country, and flight status

### 3. Revenue & Loyalty Analysis

![Revenue and Loyalty Analysis](assets/screenshots/revenue_and_loyalty_analysis.webp)

This page looks at how revenue is generated and how passenger loyalty contributes to customer value.

**Key metrics displayed:**

- Total Flights: **321**
- On-Time Rate: **22.74%**
- Ancillary Revenue: **11.67%**
- Revenue per Flight: **75.14K**

**Analysis includes:**

- Revenue contribution by component
- Top 5 passengers by lifetime value
- Route-level revenue comparison
- Fare class and loyalty tier filters

---

## ★ Key Metrics

| Metric | Dashboard Value |
|---|---:|
| Total Revenue | 30.06M |
| Total Flights | 321 |
| On-Time Rate | 22.74% |
| Average Delay | 119.44 |
| Cancellation Rate | 26% |
| Ancillary Revenue % | 11.67% |
| Revenue per Flight | 75.14K |
| Load Factor | 0.58% |

*Values are taken from the supplied dashboard screenshots. Some metric definitions, units, and calculation formulas still need verification against the original PBIX file.*

---

## ★ Repository Structure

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

## ★ How to Use

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).
2. Obtain the original `.pbix` file and source datasets.
3. Place the PBIX file inside the `dashboard/` folder.
4. Update the source file paths in Power Query if required.
5. Refresh the data and check for errors.
6. Review the relationships and DAX measures.
7. Navigate through the three report pages and use the available filters.

For more details, refer to `docs/SETUP_GUIDE.md`.

---

## ★ Future Improvements

- Add more detailed passenger segmentation.
- Improve data quality checks for duplicate and missing records.
- Validate all KPI calculations and DAX measures.
- Add drill-through pages for route and passenger-level analysis.
- Improve the dashboard with additional operational and financial metrics.
- Document the complete data refresh and deployment process.

---

## ★ Project Files & Documentation

Additional documentation is available in the `docs/` folder:

- [Problem Statement](docs/PROBLEM_STATEMENT.md)
- [Solution Approach](docs/SOLUTION_APPROACH.md)
- [Project Documentation](docs/PROJECT_DOCUMENTATION.md)
- [Data Dictionary](docs/DATA_DICTIONARY.md)
- [DAX Measures](docs/DAX_MEASURES.md)
- [Workflow](docs/WORKFLOW.md)
- [Insights](docs/INSIGHTS.md)
- [Setup Guide](docs/SETUP_GUIDE.md)

---

## ★ Author

**Ravi Tiwari**

**Project:** Airline Revenue, Operations & Loyalty Analytics

**Technologies:** Power BI | Power Query (M) | DAX

---

*Note: This repository currently contains project documentation and dashboard screenshots. The original PBIX file and source datasets are not included. Some model relationships and KPI calculations should be verified against the original project files.*
