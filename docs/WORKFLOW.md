# Project Workflow

```text
Seven raw airline data tables
          |
          v
Data exploration and issue identification
          |
          v
Power Query (M)
- Data cleaning
- Duplicate-key handling
- Mixed date-format handling
          |
          v
Consolidated reporting layer
          |
          v
Power BI data model
- 4 fact tables
- 3 dimension tables
- Calendar table
          |
          v
DAX measures (10+)
- Operational metrics
- Revenue and ancillary metrics
- Passenger loyalty / lifetime value
          |
          v
Three-page interactive dashboard
- Executive Overview
- On-Time Performance
- Revenue and Loyalty Analysis
          |
          v
Decision-support reporting
```

## Workflow notes

The stages above reflect the project description. Exact query steps, table lineage, relationship keys, DAX expressions, and validation results were not included in the supplied files and should be added after reviewing the PBIX.

## Suggested reproducibility checks

1. Confirm all source tables load successfully.
2. Record source and transformed row counts.
3. Confirm the duplicate-key treatment.
4. Validate date parsing and date-table coverage.
5. Check relationship keys and cardinality.
6. Reconcile KPI values against source-level calculations.
7. Test each slicer and cross-filter interaction.
8. Refresh the report after updating source paths.
