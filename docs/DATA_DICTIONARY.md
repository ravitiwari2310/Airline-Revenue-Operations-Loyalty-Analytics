# Data Dictionary

This dictionary lists fields that can be read in the supplied Power BI model screenshot. Definitions below are concise interpretations based on field names; validate them against the source data and PBIX before treating them as authoritative.

## `flights_raw`

| Column | Interpretation |
|---|---|
| `actual_arrival` | Actual arrival timestamp |
| `actual_departure` | Actual departure timestamp |
| `aircraft_id` | Aircraft identifier |
| `airline` | Airline name or code |
| `delay_minutes` | Flight delay value in minutes, subject to source definition |
| `destination` | Destination airport identifier or code |
| `flight_id` | Flight identifier |
| `flight_number` | Commercial flight number |
| `origin` | Origin airport identifier or code |
| `Route` | Route label, apparently origin-to-destination |
| `scheduled_arrival` | Scheduled arrival timestamp |
| `scheduled_departure` | Scheduled departure timestamp |
| `status` | Flight status category |

## `Fact_bookings`

| Column | Interpretation |
|---|---|
| `booking_date` | Date of booking |
| `booking_id` | Booking identifier |
| `booking_status` | Booking status |
| `fare_class` | Fare class/category |
| `flight_id` | Associated flight identifier |
| `passenger_id` | Associated passenger identifier |
| `payment_method` | Payment method |
| `ticket_price` | Ticket price/value |

## `fact_crew_raw`

| Column | Interpretation |
|---|---|
| `crew_id` | Crew identifier |
| `crew_name` | Crew member name |
| `employee_id` | Employee identifier |
| `flight_id` | Associated flight identifier |
| `ROLE` | Crew role |

## `fact_revenue`

| Column | Interpretation |
|---|---|
| `flight_id` | Associated flight identifier |
| `revenue_date` | Date associated with the revenue record |

Additional columns are not visible in the screenshot.

## `dim_aircraft`

| Column | Interpretation |
|---|---|
| `aircraft_id` | Aircraft identifier |
| `capacity` | Aircraft capacity |
| `manufacturer` | Aircraft manufacturer |
| `model` | Aircraft model |
| `year_manufactured` | Manufacturing year |

## `dim_airports`

| Column | Interpretation |
|---|---|
| `airport_code` | Airport code |
| `airport_name` | Airport name |
| `city` | Airport city |
| `country` | Airport country |
| `timezone` | Airport time zone |

## `dim_passengers`

| Column | Interpretation |
|---|---|
| `date_of_birth` | Passenger date of birth |
| `email` | Passenger email address |
| `full_name` | Passenger full name |
| `LOYALTY_TIER` | Passenger loyalty tier |
| `nationality` | Passenger nationality |
| `passenger_id` | Passenger identifier |
| `phone` | Passenger phone number |

**Privacy warning:** Do not commit real passenger names, dates of birth, email addresses, phone numbers, or other personal information to a public repository. Use anonymized or synthetic data.

## Additional model objects

| Object | Visible columns | Notes |
|---|---|---|
| `Query1` | `Date` | Appears to be a date/calendar table; confirm its DAX or Power Query definition and date-table marking |
| `Revenue Table` | `Components`, `Order` | Appears to provide revenue component labels and ordering; exact purpose requires verification |

## Items to complete from the source

For each field, add:
- Data type.
- Business definition.
- Nullable / non-nullable status.
- Key status.
- Source table and transformation lineage.
- Example value using anonymized data.
