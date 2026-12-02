# AtliQ Grands | Hospitality Revenue & Performance Analytics

**Business Intelligence · Data Preparation · Data Modelling · Power BI · DAX**

An end-to-end business intelligence project built around a hospitality revenue-management use case. The objective is to help AtliQ Grands understand hotel performance across properties, cities, room classes, dates, and booking platforms, then use those insights to support better revenue and operational decisions.

> **Project context:** AtliQ Grands is a fictional hotel chain used in the Codebasics Hospitality Domain Resume Project Challenge. The business scenario focuses on declining market share and revenue in a competitive luxury and business hotel market.

---

## 1. Business Problem

AtliQ Grands operates multiple hotels and needs a clearer view of what is driving its revenue and occupancy performance. The revenue team has booking and property data, but needs a consistent way to monitor key hospitality metrics and compare performance across different business dimensions.

The project addresses the following questions:

- How much revenue is the business realizing, and how does it change over time?
- Which cities, properties, and room classes contribute most to revenue?
- Are properties generating revenue through higher room rates, stronger occupancy, or both?
- How do weekday and weekend performance differ?
- Which booking platforms contribute the most bookings?
- How much booking activity is lost through cancellations and no-shows?
- How effectively are booked room nights converted into actual stays?

The intended users are the **revenue management team and hotel leadership**. The report is designed to support investigation and comparison, rather than simply display a collection of charts.

## 2. Project Objectives

1. Prepare the supplied booking, hotel, room, and date data for analysis.
2. Build a consistent analytical model that supports property, room, platform, and time-based filtering.
3. Define hospitality KPIs using reusable DAX measures.
4. Develop an interactive Power BI report based on stakeholder requirements and the supplied dashboard mock-up.
5. Highlight performance differences and operational areas that deserve further investigation.

## 3. Solution Overview

The implementation follows a practical BI workflow:

```text
Source CSV files
      |
      v
Power Query
- Import source tables
- Apply data preparation steps
- Set and verify data types
      |
      v
Power BI semantic model
- Date, hotel, and room dimensions
- Booking and aggregated booking facts
- Defined table relationships
      |
      v
DAX measures
- Revenue and booking KPIs
- Occupancy and room-night KPIs
- Cancellation and realization metrics
- Week-over-week comparisons
      |
      v
Interactive Power BI report
- Executive performance overview
- Financial and operational analysis
- Property, city, room, and platform filters
```

The data preparation and reporting workflow is implemented in Power BI. Power Query is used for the extract, transform, and load steps, while the Power BI model and DAX measures provide the reporting layer.

## 4. Data Sources

The project uses the CSV files supplied with the Codebasics challenge.

| File | Purpose | Analytical role |
|---|---|---|
| `dim_date.csv` | Calendar attributes, including date, week number, and day type | Time dimension |
| `dim_hotels.csv` | Property details such as property ID, property name, hotel category, and city | Hotel dimension |
| `dim_rooms.csv` | Room identifiers and room-class attributes | Room dimension |
| `fact_bookings.csv` | Booking-level information, booking status, platform, ratings, and revenue fields | Booking fact |
| `fact_aggregated_bookings.csv` | Aggregated bookings and room capacity by property, check-in date, and room category | Capacity and occupancy fact |

### Data grain

Understanding the grain of each fact table is important because the tables describe different levels of detail:

- **`fact_bookings`** contains individual booking records. It supports analysis of booking status, booking platform, guest ratings, and realized revenue.
- **`fact_aggregated_bookings`** contains aggregated room availability and successful-booking figures by property, check-in date, and room category. It supports occupancy and capacity-related calculations.

The dimension tables provide shared descriptive attributes for slicing and comparing the facts. Measures should use the appropriate fact table and denominator; for example, occupancy is calculated from successful bookings and room capacity, not from the count of booking records.

## 5. Data Preparation & Modelling

### Data preparation

The source files are loaded into Power BI and prepared in Power Query before being used in the report. The preparation workflow focuses on making the tables consistent and suitable for analysis:

- Review the source columns and assign appropriate data types.
- Prepare date and categorical fields for time-based and business filtering.
- Check the identifiers used to connect booking records with hotel, room, and date attributes.
- Preserve the distinction between `revenue_generated` and `revenue_realized`.
- Keep booking-level and aggregated booking data at their original grains to avoid duplicating counts or capacity when tables are combined.

The date dimension also provides week and day-type attributes. In this hospitality dataset, **Friday and Saturday are treated as weekend days** for weekday/weekend analysis.

### Data model

The semantic model uses a star-schema-style layout, with descriptive dimensions filtering the relevant fact tables. The two fact tables are kept separate because they have different grains and serve different analytical purposes.

```text
                    dim_date
                       |
                       |
 dim_hotels ---- fact_bookings ---- dim_rooms
                       |
                       |
              Booking / revenue analysis

                    dim_date
                       |
                       |
 dim_hotels -- fact_aggregated_bookings -- dim_rooms
                       |
                       |
             Capacity / occupancy analysis
```

The diagram is conceptual. The actual relationships in the `.pbix` file should be checked against the supplied column names and keys. Avoid creating many-to-many relationships or joining the two fact tables directly just to place their columns in one visual.

### Important revenue distinction

The source dataset contains both `revenue_generated` and `revenue_realized`. They are not interchangeable. The revenue KPI in this project uses **`revenue_realized`**, which reflects the amount retained by the hotel according to the booking outcome. This distinction matters when analyzing cancellations and no-shows.

## 6. Key Business Metrics

The following measures provide a consistent view of hotel financial and operational performance. They are designed to respond to the report's date, city, property, room-class, and booking-platform filters where those dimensions apply.

| KPI | Business definition | Calculation logic |
|---|---|---|
| **Revenue** | Revenue realized by the hotel | `SUM(fact_bookings[revenue_realized])` |
| **Total Bookings** | Number of booking records | `COUNT(fact_bookings[booking_id])` |
| **Occupancy %** | Share of available room capacity occupied through successful bookings | `Successful Bookings / Total Capacity` |
| **ADR** | Average realized revenue per booking, following the supplied project metric definition | `Revenue / Total Bookings` |
| **RevPAR** | Revenue generated per available room | `Revenue / Total Capacity` |
| **Cancellation %** | Share of bookings with a cancelled status | `Cancelled Bookings / Total Bookings` |
| **No-show %** | Share of bookings where the guest did not arrive | `No-show Bookings / Total Bookings` |
| **Realization %** | Share of bookings that convert into utilized stays | `1 - Cancellation % - No-show %` |
| **DBRN** | Average daily booked room nights | `Total Bookings / Number of Days` |
| **DSRN** | Average daily sellable room nights | `Total Capacity / Number of Days` |
| **DURN** | Average daily utilized room nights | `Checked-out Bookings / Number of Days` |
| **Average Rating** | Average guest rating recorded for bookings | `AVERAGE(fact_bookings[ratings_given])` |
| **Revenue WoW Change %** | Percentage change in revenue compared with the previous week | `(Current Week Revenue / Previous Week Revenue) - 1` |

**Metric note:** ADR is often defined in hospitality reporting using rooms sold or occupied room nights as its denominator. This project follows the supplied challenge measure, `Revenue / Total Bookings`, so the metric remains consistent with the project specification. The definition should be revisited if the business later supplies a separate room-night or stay-level measure.

## 7. Dashboard & Analysis

The report is intended to provide both a consolidated management view and more focused financial analysis.

### Performance overview

- Monitor revenue, occupancy, and average guest rating.
- Compare weekly trends and week-over-week movement.
- Review differences between cities and individual properties.
- Compare weekday and weekend performance.

### Financial analysis

- Compare revenue, ADR, and RevPAR across cities, properties, and room classes.
- Identify properties with different revenue and occupancy profiles.
- Investigate whether performance is being driven by room pricing, room utilization, or a combination of both.

### Booking and operational analysis

- Review booking contribution by platform.
- Compare cancellations and no-shows across relevant business dimensions.
- Use DBRN, DSRN, and DURN to compare booked, sellable, and utilized room nights.
- Review average ratings alongside hotel and room-class performance.

### Report filters

The report supports analysis using relevant combinations of:

- Date, month, and week
- City and property
- Room class
- Booking status
- Booking platform
- Day type (weekday or weekend)

## 8. Data Validation Considerations

Before publishing or refreshing the report, the following checks help protect KPI accuracy:

- Confirm that `booking_id` is unique in the booking-level fact table.
- Check for missing or unmatched property, room-category, and date keys.
- Confirm that capacity values are valid and that successful bookings do not exceed capacity for the same aggregated record.
- Check that booking statuses use the expected categories, such as checked out, cancelled, and no-show.
- Review null ratings separately rather than treating missing ratings as zero.
- Reconcile total revenue to the sum of `revenue_realized` and verify that filters do not multiply revenue or capacity through incorrect relationships.
- Test KPI totals at more than one level—for example, overall, by city, and by property—to identify relationship or filter-context issues.

These checks are especially important when combining booking-level and aggregated data, because an incorrect join can duplicate booking values or room capacity.

## 9. Tools & Skills

| Area | Tools / concepts |
|---|---|
| Data ingestion and preparation | Power BI, Power Query, CSV |
| Data modelling | Fact and dimension tables, relationship design, analytical grain |
| Business calculations | DAX measures, filter context, time-based comparisons |
| Business intelligence | KPI design, dashboard layout, drill-down analysis, data storytelling |
| Hospitality domain | Revenue management, occupancy, ADR, RevPAR, room-night metrics, booking realization |
| Project workflow | Requirements interpretation, stakeholder feedback, documentation, Git/GitHub (for project versioning) |

## 10. Repository Structure

A practical structure for this project is:

```text
atliq-hospitality-revenue-insights/
|
|-- README.md
|-- powerbi/
|   `-- AtliQ_Hospitality_Revenue_Insights.pbix
|
|-- docs/
|   |-- data_model.png
|   `-- dashboard_screenshots/
|
`-- data/                         # Local data files; do not commit restricted source data
```

Adjust the file and folder names to match the actual repository. The source CSV files are not included in this template because they are distributed under the Codebasics learning-resource terms.

## 11. How to Run the Project

1. Install **Power BI Desktop**.
2. Download the project materials from the [official Codebasics resource page](https://codebasics.io/resources/end-to-end-data-analyst-project) and review the usage terms.
3. Extract the CSV files locally.
4. Open `AtliQ_Hospitality_Revenue_Insights.pbix` in Power BI Desktop.
5. If prompted, update the Power Query source paths so they point to the local CSV files.
6. Refresh the model and check that all tables load successfully.
7. Review the model relationships and confirm that the report filters work as expected.
8. Open the report pages and explore the metrics by date, city, property, room class, and booking platform.

## 12. Scope & Next Steps

This project demonstrates a file-based BI workflow: source data is prepared in Power Query, modelled in Power BI, and exposed through DAX measures and interactive reports. It does **not** claim to be a production data platform with a separate warehouse, orchestration service, streaming ingestion, or automated deployment.

Possible next steps for a more complete data engineering implementation include:

- Load the CSV sources into a relational staging area such as SQL Server or PostgreSQL.
- Implement repeatable SQL transformation and data-quality checks before the reporting layer.
- Separate raw, cleaned, and reporting-ready data to make lineage and troubleshooting clearer.
- Automate refresh and monitoring through an appropriate scheduler or cloud data platform.
- Add role-based access and a governed Power BI Service deployment if the report is used by multiple business teams.

These are extension ideas, not components claimed as part of the current implementation.

## 13. Limitations

- The analysis is based on the historical challenge dataset and does not represent live hotel operations.
- The dataset does not provide a complete operating-cost model, so revenue metrics should not be interpreted as profit or margin.
- Booking-level and aggregated capacity data have different grains; calculations must respect the correct fact table.
- The report supports performance monitoring and investigation, but it does not establish that a recommendation will produce a specific revenue increase.

## 14. References & Attribution

- [Codebasics – End-to-End Data Analytics Project: Hospitality Domain (video)](https://www.youtube.com/watch?v=tT4V7zguCnc)
- [Codebasics – Official project resources and dataset materials](https://codebasics.io/resources/end-to-end-data-analyst-project)

This project is based on the educational AtliQ Grands hospitality scenario from the Codebasics Resume Project Challenge. Please obtain the source files from the official resource page and follow its terms. The resource page states that the materials are intended for learning purposes and restricts unauthorized commercial use and redistribution.
