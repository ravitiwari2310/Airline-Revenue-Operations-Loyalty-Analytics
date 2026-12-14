# Setup Guide

## Current repository contents

This package includes:
- Markdown documentation.
- Four supplied Power BI screenshots.
- A placeholder README in `dashboard/`.
- A placeholder README in `data/`.

It does **not** include the `.pbix` file, source datasets, or extracted Power Query / DAX source.

## Requirements

- Microsoft Power BI Desktop.
- Authorized access to the original PBIX and its source data.
- Permission to use and redistribute any source data included in a public repository.

## Add the Power BI file

1. Obtain the original project `.pbix`.
2. Place it in `dashboard/`.
3. Update `dashboard/README.md` with its exact filename and any relevant version information.
4. Do not commit files containing credentials or sensitive passenger information.

## Configure data sources

1. Open the PBIX in Power BI Desktop.
2. Select **Transform data** to inspect Power Query queries and source paths.
3. Update local file paths or connection settings as required.
4. Review date parsing, data types, and query errors.
5. Select **Close & Apply**.
6. Refresh the model.

## Validate the model and report

1. Inspect Model view and document all relationship keys and cardinalities.
2. Confirm the calendar table and its date relationships.
3. Review each DAX measure and document its exact formula.
4. Reconcile the KPI cards with independently calculated control totals.
5. Test slicers on all report pages.
6. Check for duplicated categories, blank values, truncated labels, and inconsistent units.

## Open the dashboard

Open the `.pbix` file in Power BI Desktop and use the page tabs to navigate:
- Executive Overview
- On-Time Performance
- Revenue and Loyalty Analysis

## Publishing

Publishing to Power BI Service was not identified as part of the supplied project description. If you choose to publish:
- Confirm workspace permissions.
- Configure credentials and gateway requirements.
- Review scheduled refresh settings.
- Apply row-level security if the business use case requires it.
- Ensure that passenger personal data is not exposed to unauthorized users.
