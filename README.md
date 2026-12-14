# Airline Revenue, Operations & Loyalty Analytics

**An interactive Power BI project for exploring airline revenue, flight operations, and passenger loyalty.**

This project brings together flight, booking, passenger, crew, aircraft, airport, and revenue information in a Power BI reporting model. It presents a three-page dashboard concept covering executive performance, on-time operations, and revenue and loyalty analytics.

> **Portfolio note:** The Power BI screenshots and model screenshot were supplied for this documentation. The `.pbix` file, source datasets, Power Query M scripts, and DAX definitions were not supplied with this package. Therefore, implementation details that cannot be confirmed from the screenshots or project description are explicitly marked as requiring verification.

## Project overview

Airline teams need to understand operational reliability alongside revenue generation and passenger value. This project organizes several airline data domains into a reporting model and defines metrics that can help decision-makers explore performance by route, fare class, month, aircraft, country, and loyalty tier.

The resume-level implementation summary is:

- Consolidated flight, booking, passenger, and revenue data from **7 raw tables** with duplicate keys and mixed date formats into a reporting view.
- Cleaned and transformed data in **Power Query (M)**.
- Modelled **4 fact tables and 3 dimension tables**, supported by a calendar table.
- Developed **10+ DAX measures** for operational, revenue, ancillary, and loyalty analysis.
- Structured a **3-page interactive Power BI dashboard** with executive KPIs, on-time performance, and revenue reporting.

## Business problem

Airline performance is multi-dimensional. Flight status and delays affect service reliability, while ticket and ancillary sales contribute to revenue. Passenger loyalty information adds another view of customer value. When these data domains are stored in separate raw tables, inconsistent date formats and duplicate keys can make reporting and comparison difficult.

The project addresses this reporting challenge by preparing a unified analytical model and presenting the results through an interactive dashboard.

See [Problem Statement](docs/PROBLEM_STATEMENT.md) for the detailed business framing.

## Objectives

1. Combine the relevant airline data domains into a consistent reporting layer.
2. Clean inconsistent dates and address duplicate-key issues during preparation.
3. Build a dimensional Power BI model that supports cross-functional analysis.
4. Define DAX metrics for flight operations, revenue, ancillary revenue, and passenger loyalty.
5. Present decision-support information through three dashboard pages.

## Tools and technologies

| Tool / technology | Use in the project |
|---|---|
| Microsoft Power BI | Data model, measures, interactive reports |
| Power Query (M) | Data cleaning and transformation |
| DAX | KPI and analytical measure development |
| Calendar table | Date-based reporting and monthly analysis |

No SQL, Python, Excel automation, or external database technology is claimed in this documentation because these were not identified in the supplied project description.

## Dataset overview

The project description states that seven raw tables were consolidated. The supplied model screenshot visibly shows these model objects:

| Model object | Visible fields / role |
|---|---|
| `flights_raw` | Flight identifiers, flight number, airline, aircraft, origin, destination, route, scheduled and actual departure/arrival, delay, and status |
| `Fact_bookings` | Booking date and ID, booking status, fare class, flight ID, passenger ID, payment method, ticket price |
| `fact_crew_raw` | Crew ID/name, employee ID, flight ID, role |
| `fact_revenue` | Flight ID and revenue date |
| `dim_aircraft` | Aircraft ID, capacity, manufacturer, model, year manufactured |
| `dim_airports` | Airport code/name, city, country, timezone |
| `dim_passengers` | Passenger ID, date of birth, email, full name, loyalty tier, nationality, phone |
| `Query1` | A `Date` field; appears to serve as a calendar/date table |
| `Revenue Table` | `Components` and `Order`; appears to support revenue-component reporting |

The screenshot shows these objects, but the exact source-to-model mapping and whether every displayed object is one of the seven raw source tables require verification against the PBIX and source files. The exact meaning and contents of `Revenue Table` also require verification.

See [Data Dictionary](docs/DATA_DICTIONARY.md) and [Project Documentation](docs/PROJECT_DOCUMENTATION.md).

## Data model

The resume description specifies **4 fact tables and 3 dimension tables**, plus a calendar table. The model screenshot visibly includes the four fact-like objects `flights_raw`, `Fact_bookings`, `fact_crew_raw`, and `fact_revenue`, and the three dimensions `dim_aircraft`, `dim_airports`, and `dim_passengers`.

![Power BI data model](assets/screenshots/power_bi_data_model.webp)

*The screenshot is a visual reference. Confirm cardinality, filter direction, active/inactive relationships, and key columns in the PBIX before treating this image as a formal relationship specification.*

## Dashboard pages

### 1. Executive Overview

The page provides high-level reporting for revenue, flight volume, on-time rate, and route/fare-class comparisons. The screenshot also shows monthly revenue and flight status visuals.

![Executive overview dashboard](assets/screenshots/executive_overview.webp)

Visible items include total revenue (**30.06M**), total flights (**321**), on-time rate (**22.74%**), load factor (**0.58%** as displayed), revenue by route, flight count by status, monthly revenue, and revenue by fare class.

### 2. On-Time Performance

This page focuses on operational reliability, delay, cancellation, and flight status.

![On-time performance dashboard](assets/screenshots/on_time_performance.webp)

Visible items include total flights (**321**), average delay (**119.44**; unit not shown), cancellation rate (**26%**), on-time rate (**22.74%**), flight count by status, cancellation rate by route, and average delay by month. The screenshot shows slicers for model, country, and status.

### 3. Revenue and Loyalty Analysis

This page examines revenue composition, revenue per flight, ancillary revenue, and passenger lifetime value.

![Revenue and loyalty analysis dashboard](assets/screenshots/revenue_and_loyalty_analysis.webp)

Visible items include total flights (**321**), on-time rate (**22.74%**), ancillary revenue percentage (**11.67%**), revenue per flight (**75.14K**), a revenue-components visual, a top-five passenger lifetime-value table, and a route-level scatter plot. Slicers for fare class and loyalty tier are visible.

## KPI catalogue

| KPI / metric | What it is intended to communicate | Evidence / status |
|---|---|---|
| Total revenue | Overall revenue represented in the report | Visible in Executive Overview: 30.06M |
| Total flights | Flight volume in the selected reporting context | Visible: 321 |
| On-time rate | Share of flights classified as on time | Visible: 22.74% |
| Average delay | Average recorded delay | Visible: 119.44; unit and exact calculation require verification |
| Cancellation rate | Share of flights cancelled | Visible: 26%; exact denominator requires verification |
| Ancillary revenue % | Ancillary revenue as a share of a revenue base | Visible: 11.67%; denominator requires verification |
| Revenue per flight | Revenue divided by flight count, or the implemented equivalent | Visible: 75.14K; exact formula requires verification |
| Passenger lifetime value | Passenger-level value used for ranking | Top-five table visible; calculation requires verification |
| Load factor | Capacity utilization measure | Visible as 0.58%; unit/format and formula require verification |

The project description states that 10+ DAX measures were developed. The full measure names and formulas were not supplied, so this repository documents metric intent without fabricating DAX.

## Key observations from the supplied dashboard screenshots

These are visual observations, not independently validated business conclusions:

- The Executive Overview displays **321 flights** and an **on-time rate of 22.74%**.
- The On-Time Performance page displays an **average delay of 119.44** and a **cancellation rate of 26%**.
- The Revenue and Loyalty page displays **11.67% ancillary revenue** and **75.14K revenue per flight**.
- The revenue page includes a passenger lifetime-value ranking with loyalty tiers.
- Route-level comparisons are included across revenue and operational pages.

Metric definitions, filters, date coverage, and the underlying data should be checked in Power BI before using these figures in a business decision or interview presentation.

## Repository structure

```text
airline-revenue-operations-loyalty-analytics/
├── README.md
├── dashboard/
│   └── README.md
├── data/
│   └── README.md
├── docs/
│   ├── PROBLEM_STATEMENT.md
│   ├── SOLUTION_APPROACH.md
│   ├── PROJECT_DOCUMENTATION.md
│   ├── DATA_DICTIONARY.md
│   ├── DAX_MEASURES.md
│   ├── WORKFLOW.md
│   ├── INSIGHTS.md
│   └── SETUP_GUIDE.md
└── assets/
    └── screenshots/
        ├── executive_overview.webp
        ├── on_time_performance.webp
        ├── revenue_and_loyalty_analysis.webp
        └── power_bi_data_model.webp
```

## Setup and usage

1. Install or open **Microsoft Power BI Desktop**.
2. Obtain the original `.pbix` file and the source data through an authorized project source.
3. Place the PBIX file in `dashboard/` (see `dashboard/README.md`).
4. If the PBIX uses local file paths, update the source paths in Power Query.
5. Refresh the data and review any query errors.
6. Check model relationships, date-table configuration, and measure definitions.
7. Use the report page tabs and slicers to explore the dashboard.

Detailed instructions are in [Setup Guide](docs/SETUP_GUIDE.md).

## Limitations and items to verify

- The `.pbix` and source data files were not included in the supplied materials.
- Exact DAX formulas and the complete list of 10+ measures were not supplied.
- Power Query M steps, source table names, row counts, date range, and refresh process were not supplied.
- The model screenshot does not provide enough detail to document every relationship confidently.
- Units and denominators for some displayed metrics require verification.
- Some chart labels and displayed values appear repeated or truncated in the screenshots; validate the visuals in the PBIX.
- Dataset source, licensing, and permission to redistribute data are unknown.

## Future improvements

These are recommendations, not completed project features:

- Add a formal data dictionary with data types, definitions, and key constraints.
- Document and test every DAX measure, including denominator and blank-value handling.
- Add data-quality checks for duplicate business keys, missing dates, and unmatched foreign keys.
- Define a certified date table and document its relationship to each fact table.
- Add a refresh and deployment guide for Power BI Service if deployment is intended.
- Add drill-through pages and tooltip definitions where they improve analysis.
- Validate KPI definitions with airline business stakeholders.

## Author

**Rohit Tiwari**

Project portfolio: Airline Revenue, Operations & Loyalty Analytics  
Tools: Power BI · Power Query (M) · DAX

---

*This repository contains documentation and dashboard screenshots. Add the original PBIX and permitted source files before presenting it as a fully reproducible project.*
