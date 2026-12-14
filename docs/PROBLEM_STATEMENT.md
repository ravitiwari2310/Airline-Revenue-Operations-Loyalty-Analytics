# Problem Statement

## 1. Industry background

Airline performance is influenced by operational execution and commercial outcomes. Flight delays, cancellations, and on-time performance describe service reliability. Ticket revenue and ancillary services contribute to commercial performance, while passenger loyalty information provides a way to examine customer value.

These areas are connected, but the information may be distributed across flight, booking, passenger, crew, aircraft, airport, and revenue records.

## 2. Existing business challenge

The project addresses a reporting challenge involving multiple airline data sources. According to the project description, seven raw tables contained duplicate keys and mixed date formats. Such inconsistencies can make it difficult to combine records reliably and produce consistent reporting.

Without a prepared reporting model, analysts and decision-makers may have to review operational and revenue information separately, making it harder to compare performance across routes, dates, fare classes, and passenger loyalty tiers.

## 3. Problem definition

Create a consolidated Power BI reporting view from airline flight, booking, passenger, and revenue data. Clean and transform the data, organize it into a dimensional model, define analytical measures, and present the results through an interactive three-page dashboard.

The dashboard should support analysis of:
- Flight volume and status.
- On-time performance, delays, and cancellations.
- Revenue by route, month, and fare class.
- Ancillary revenue and revenue per flight.
- Passenger lifetime value and loyalty tier.

## 4. Why the problem matters

A consistent reporting layer can help decision-makers:
- Review operational performance using common definitions.
- Identify routes and periods that warrant further investigation.
- Compare revenue composition and revenue per flight.
- Explore passenger value across loyalty tiers.
- Filter reports without manually combining multiple source tables.

The dashboard is a decision-support view; it does not by itself establish the causes of delays, cancellations, or revenue differences.

## 5. Project objectives

1. Consolidate data from seven raw tables into a reporting view.
2. Address duplicate keys and mixed date formats during data preparation.
3. Use Power Query (M) for cleaning and transformation.
4. Build a model containing four fact tables, three dimension tables, and a calendar table.
5. Develop 10+ DAX measures for operational, revenue, ancillary, and loyalty analysis.
6. Structure a three-page interactive Power BI dashboard.
7. Provide filters for relevant dimensions such as fare class and loyalty tier.

## 6. Business questions

### Operations
- How many flights are represented in the selected period?
- What proportion of flights are on time?
- What are the average delays and cancellation rates?
- How do flight statuses vary by month, route, aircraft model, or country?

### Revenue
- What is the total revenue in the selected context?
- Which routes contribute the most revenue?
- How does revenue vary by month and fare class?
- What share of reported revenue is ancillary?
- What is the revenue per flight?

### Passenger loyalty
- Which passengers have the highest calculated lifetime value?
- How does passenger value vary by loyalty tier?
- How do fare-class and loyalty-tier filters affect the reported revenue and customer metrics?

## 7. Expected outcomes

The intended project outputs are:
- A cleaned and consolidated reporting layer.
- A Power BI model with fact and dimension tables plus a calendar table.
- 10+ DAX measures.
- Three dashboard pages: Executive Overview, On-Time Performance, and Revenue and Loyalty Analysis.
- Interactive reporting using filters and visual comparisons.

The supplied screenshots demonstrate dashboard pages and a model view. The PBIX and source datasets were not supplied with the documentation request, so the underlying implementation cannot be independently reproduced from this package alone.

## 8. Project scope

### Included
- Data preparation using Power Query (M).
- Data modelling in Power BI.
- DAX-based metric development.
- Executive, operational, revenue, and loyalty reporting.
- Dashboard filters and visualizations.

### Not established by the supplied materials
- Live airline-system integration.
- Forecasting or predictive modelling.
- Causal analysis of operational disruptions.
- Automated data pipelines or scheduled cloud refresh.
- Deployment to a production Power BI workspace.

## 9. Limitations

- Dataset source, license, date coverage, and row counts are unknown.
- Exact transformation steps and DAX formulas were not supplied.
- Some KPI definitions, units, and denominators require confirmation.
- The screenshots show a reporting snapshot and do not establish current or live airline performance.
- Dashboard visuals should be checked in the PBIX for duplicated categories, truncated labels, and formatting issues.
