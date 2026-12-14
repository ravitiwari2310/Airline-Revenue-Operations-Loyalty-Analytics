# Solution Approach

## 1. Problem understanding

The project combines operational and commercial airline reporting. The required analysis spans flights, bookings, passengers, crew, aircraft, airports, and revenue. The stated challenge included duplicate keys and mixed date formats across seven raw tables.

## 2. Data collection

The project description identifies seven raw tables. The supplied Power BI model screenshot visibly contains the following objects:

- `flights_raw`
- `Fact_bookings`
- `fact_crew_raw`
- `fact_revenue`
- `dim_aircraft`
- `dim_airports`
- `dim_passengers`
- `Query1` (with a `Date` field)
- `Revenue Table` (with `Components` and `Order` fields)

The screenshot does not establish whether `Query1` and `Revenue Table` are source tables, calculated/helper tables, or how the seven raw inputs map to the displayed model objects. Confirm this in Power Query and Model view.

## 3. Data exploration

The project description confirms that duplicate keys and mixed date formats were present. The specific profiling checks, source row counts, null counts, and duplicate-resolution rules were not supplied.

For a reproducible handover, record:
- Source table and file names.
- Row counts before and after cleaning.
- Candidate primary keys and duplicate counts.
- Missing values in identifiers, dates, and metric columns.
- Date formats and valid date ranges.
- Distinct values for status, fare class, route, and loyalty tier.

These are documentation recommendations; they should not be represented as completed checks unless confirmed in the PBIX or source files.

## 4. Data cleaning and preprocessing

Power Query (M) was used for cleaning. The project description specifically mentions duplicate keys and mixed date formats.

The exact M transformations are unavailable. Document the actual applied steps from the PBIX before publishing details such as:
- Duplicate handling or key de-duplication rules.
- Date parsing and locale settings.
- Data type assignments.
- Null and error handling.
- Column renaming and removal.
- Merge and append operations.

## 5. Data transformation

The stated outcome was a consolidated reporting view. The visible model includes flight, booking, crew, revenue, aircraft, airport, and passenger objects. Exact merge logic and source-to-target lineage are not visible in the screenshot.

## 6. Data modelling

The resume description specifies four fact tables and three dimension tables, with a calendar table. The model screenshot visibly shows four fact-like objects (`flights_raw`, `Fact_bookings`, `fact_crew_raw`, `fact_revenue`) and three dimensions (`dim_aircraft`, `dim_airports`, `dim_passengers`), as well as `Query1` and `Revenue Table`.

The screenshot suggests relationships between several model objects, but not all join columns, cardinalities, or filter directions can be read confidently. Confirm the actual model in Power BI before documenting relationship details as definitive.

## 7. DAX implementation

The project description states that 10+ DAX measures were created for:
- On-time rate.
- Ancillary revenue.
- Customer loyalty analytics, including lifetime value by tier.
- Other operational and revenue reporting metrics shown in the dashboard.

The full measure list and formulas were not provided. See [DAX Measures](DAX_MEASURES.md) for a safe metric catalogue and the information still required.

## 8. KPI development

The dashboard screenshots display metrics including total revenue, total flights, on-time rate, average delay, cancellation rate, ancillary revenue percentage, revenue per flight, load factor, and passenger lifetime value.

The precise definitions, denominators, and formatting should be taken from the actual DAX measures. The screenshots alone do not establish those formulas.

## 9. Dashboard development

The report is described as a three-page interactive Power BI dashboard:

1. **Executive Overview** — high-level revenue, flight volume, on-time rate, monthly trend, flight status, route revenue, and fare-class revenue.
2. **On-Time Performance** — total flights, average delay, cancellation rate, on-time rate, flight status, route-level cancellation comparison, and monthly average delay.
3. **Revenue and Loyalty Analysis** — total flights, on-time rate, ancillary revenue percentage, revenue per flight, revenue components, passenger lifetime-value ranking, and route-level comparison.

Visible slicers include fare class, month, model, country, status, and loyalty tier across the pages.

## 10. Validation and testing

No formal test results were supplied. Before release, validate:
- Fact-table key uniqueness at the intended grain.
- Referential integrity between facts and dimensions.
- Date-table coverage and relationships.
- KPI totals against source-level control totals.
- Filter behaviour across all pages.
- Blank, zero, and missing-value handling.
- Duplicate categories and visual labels.
- Results under single and combined slicer selections.

## 11. Final implementation

The supplied screenshots demonstrate the report layout and model view. The `.pbix` file was not included, so this repository contains documentation and screenshots only. Add the PBIX and permitted source data to make the project directly inspectable and reproducible.
