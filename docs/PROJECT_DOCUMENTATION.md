# Project Documentation

## 1. Introduction

**Airline Revenue, Operations & Loyalty Analytics** is a Power BI reporting project designed to bring operational, booking, passenger, and revenue information into one analytical view. The project uses Power Query (M) for data cleaning, a dimensional model for reporting, and 10+ DAX measures for operational and commercial analysis.

## 2. Dataset and model objects

The project description states that seven raw tables were consolidated. The model screenshot shows the following visible objects and fields.

| Object | Visible fields | Reporting role (interpretation) |
|---|---|---|
| `flights_raw` | `actual_arrival`, `actual_departure`, `aircraft_id`, `airline`, `delay_minutes`, `destination`, `flight_id`, `flight_number`, `origin`, `Route`, `scheduled_arrival`, `scheduled_departure`, `status` | Flight operations |
| `Fact_bookings` | `booking_date`, `booking_id`, `booking_status`, `fare_class`, `flight_id`, `passenger_id`, `payment_method`, `ticket_price` | Booking and ticket revenue |
| `fact_crew_raw` | `crew_id`, `crew_name`, `employee_id`, `flight_id`, `ROLE` | Crew assignment |
| `fact_revenue` | `flight_id`, `revenue_date` | Revenue records; additional fields not visible |
| `dim_aircraft` | `aircraft_id`, `capacity`, `manufacturer`, `model`, `year_manufactured` | Aircraft attributes |
| `dim_airports` | `airport_code`, `airport_name`, `city`, `country`, `timezone` | Airport attributes |
| `dim_passengers` | `date_of_birth`, `email`, `full_name`, `LOYALTY_TIER`, `nationality`, `passenger_id`, `phone` | Passenger attributes |
| `Query1` | `Date` | Appears to be a calendar table |
| `Revenue Table` | `Components`, `Order` | Appears to support revenue-component ordering/reporting |

**Important:** This table reproduces only fields legible in the supplied model screenshot. It is not a complete source-system data dictionary. Confirm data types, definitions, and table lineage from the PBIX.

## 3. Data model

The project description specifies:
- Four fact tables.
- Three dimension tables.
- A calendar table.

The visible fact-like tables are `flights_raw`, `Fact_bookings`, `fact_crew_raw`, and `fact_revenue`. The visible dimensions are `dim_aircraft`, `dim_airports`, and `dim_passengers`.

![Power BI model screenshot](../assets/screenshots/power_bi_data_model.webp)

### Relationship documentation status

The screenshot displays relationship connectors and cardinality markers, but the exact join columns and all relationship settings are not sufficiently legible to reproduce as a reliable schema specification.

Verify in Power BI:
- Relationship key columns.
- One-to-many / many-to-one cardinality.
- Active and inactive relationships.
- Single- or bidirectional cross-filtering.
- Date relationships used by each measure.
- Whether airport origin and destination use separate role-playing dimension relationships.

## 4. Data transformation logic

Power Query (M) was used to clean the source data. The project description confirms duplicate keys and mixed date formats as data issues.

The exact M steps are not available in the supplied materials. Add the actual transformation sequence here after inspecting **Transform data → Applied Steps** in Power BI. Do not assume a particular deduplication, merge, locale, or null-handling rule.

## 5. KPI and calculation catalogue

| Metric | Business meaning | Verification needed |
|---|---|---|
| Total revenue | Revenue represented by the selected report context | Revenue components included and aggregation logic |
| Total flights | Count of flights in the selected context | Whether based on distinct `flight_id` |
| On-time rate | On-time flights as a proportion of eligible flights | Status mapping and denominator |
| Average delay | Average delay in the selected context | Unit, treatment of early flights, and eligible statuses |
| Cancellation rate | Cancelled flights as a proportion of eligible flights | Denominator and status mapping |
| Ancillary revenue % | Ancillary revenue relative to a revenue base | Included components and denominator |
| Revenue per flight | Revenue relative to flight volume | Exact measure formula and blank/zero handling |
| Load factor | Capacity utilization | Passenger/load numerator and seat-capacity denominator |
| Passenger lifetime value | Passenger-level value used for customer ranking | Time horizon, included revenue, and calculation method |

The report screenshots show the following values in the captured view: total revenue **30.06M**, total flights **321**, on-time rate **22.74%**, average delay **119.44**, cancellation rate **26%**, ancillary revenue percentage **11.67%**, revenue per flight **75.14K**, and load factor **0.58%**. These are screenshot values, not independently reconciled results. Units and formulas require verification.

## 6. Dashboard page documentation

### Page 1 — Executive Overview

Purpose: Provide a high-level snapshot of airline revenue and flight operations.

Visible visuals:
- KPI cards for total revenue, total flights, and on-time rate.
- Revenue by route horizontal bar chart.
- Flight count by status column chart.
- Monthly revenue area chart.
- Revenue by fare-class donut chart.
- Load factor KPI.
- Fare-class and month slicers are visible.

![Executive Overview](../assets/screenshots/executive_overview.webp)

### Page 2 — On-Time Performance

Purpose: Focus on service reliability and operational disruption indicators.

Visible visuals:
- KPI cards for total flights, average delay, cancellation rate, and on-time rate.
- Flight count by status column chart.
- Cancellation rate and total revenue by route scatter chart.
- Average delay by month area chart.
- Slicers for aircraft model, country, and status.

![On-Time Performance](../assets/screenshots/on_time_performance.webp)

### Page 3 — Revenue and Loyalty Analysis

Purpose: Examine revenue composition, ancillary contribution, revenue per flight, and passenger value.

Visible visuals:
- KPI cards for total flights, on-time rate, ancillary revenue percentage, and revenue per flight.
- Revenue components visual.
- Top-five passengers by lifetime value table, including full name and loyalty tier.
- Route-level scatter plot comparing load factor, revenue per flight, and total flights.
- Slicers for fare class and loyalty tier.

![Revenue and Loyalty Analysis](../assets/screenshots/revenue_and_loyalty_analysis.webp)

## 7. Filters and interactions

Visible slicers across the screenshots:
- `fare_class`
- `Month`
- `model`
- `country`
- `status`
- `LOYALTY_TIER`

The screenshots indicate interactive slicers, but do not show the Edit interactions configuration. Confirm which visuals each slicer filters and whether any slicer interactions are disabled.

## 8. Technical implementation

| Layer | Technology | Confirmed project role |
|---|---|---|
| Data preparation | Power Query (M) | Cleaning and transformation |
| Data model | Power BI model view | Four fact tables, three dimensions, calendar table |
| Calculation | DAX | 10+ measures |
| Reporting | Power BI | Three interactive report pages |

## 9. Running the project

The PBIX and data files are not included in this package. Once obtained, follow [Setup Guide](SETUP_GUIDE.md). The report may require source-path updates and a data refresh.

## 10. Known limitations

- Exact dataset source, license, row counts, and date range are unknown.
- Exact Power Query M steps and DAX formulas were not supplied.
- Relationship keys and filter directions need confirmation.
- Some KPI units and denominators are unknown.
- Screenshot labels and categories should be checked in the PBIX; some appear truncated or repeated.
- Passenger fields such as email and phone are personal data. Do not publish real passenger-level records or identifiable data in a public repository.
