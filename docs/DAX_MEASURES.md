# DAX Measures and KPI Definitions

The project description states that **10+ DAX measures** were developed. The screenshots expose several KPI names and values, but do not expose the actual DAX formulas or complete measure list.

To avoid inventing implementation details, this document records the visible metric catalogue and the formula information that must be confirmed in the PBIX.

## Visible KPI catalogue

| Metric name / label | Purpose | Formula details still required |
|---|---|---|
| Total Revenue | Summarizes revenue in the current filter context | Revenue table/column, included components, aggregation |
| Total Flights | Reports flight volume | `COUNT` vs `DISTINCTCOUNT`, eligible statuses |
| On Time Rate | Measures punctual flight share | On-time status condition and denominator |
| Avg Delay | Measures average delay | Delay column, unit, treatment of negative/blank values |
| Cancel Rate / Cancellation Rate | Measures cancelled-flight share | Cancelled status condition and denominator |
| Ancillary Revenue % | Measures ancillary contribution | Ancillary components and revenue denominator |
| Revenue Per Flight | Measures revenue relative to flight volume | Numerator and denominator |
| Load Factor | Measures capacity utilization | Passenger/load count and seat capacity |
| Passenger Lifetime Value | Ranks passengers by calculated value | Lifetime period, revenue components, aggregation |
| Revenue by Month | Supports monthly trend analysis | Date field and relationship used |
| Revenue by Route | Compares route-level revenue | Route field and revenue measure |
| Flights by Status | Compares flight status volume | Status categories and flight-count measure |

The list above includes labels visible in screenshots and metric themes stated in the project description. It does not claim that every label maps to a distinct named DAX measure.

## Displayed snapshot values

| Dashboard metric | Value visible in screenshot |
|---|---:|
| Total revenue | 30.06M |
| Total flights | 321 |
| On-time rate | 22.74% |
| Average delay | 119.44 |
| Cancellation rate | 26% |
| Ancillary revenue % | 11.67% |
| Revenue per flight | 75.14K |
| Load factor | 0.58% |

These values are provided for screenshot reference only. Confirm report filters, data refresh date, formatting, units, and measure definitions before quoting them as validated project results.

## Add verified DAX here

When the PBIX is available, copy the actual formulas from the model and replace this section with a table containing:
- Exact measure name.
- Full DAX expression.
- Referenced tables and columns.
- Filter-context behaviour.
- Business definition.
- Validation method and expected result.

Do not use generic placeholder formulas as if they were implemented project code.
