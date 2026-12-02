#  Fleet & Delivery Performance Analytics
### End-to-End Data Engineering Project

An end-to-end Data Engineering project built using **Databricks, PySpark, Delta Lake, Lakeflow Spark Declarative Pipelines, and Databricks Workflows** to analyze fleet operations and delivery performance.

---

##  Project Overview

This project focuses on building an automated data engineering pipeline for a courier company operating across three major Indian cities:

- Delhi
- Mumbai
- Bengaluru

The company uses bikes, vans, and trucks to deliver parcels through city and intercity routes.

The project processes four CSV datasets containing driver, vehicle, route, and delivery information. It implements the Medallion Architecture to ingest raw data, clean and validate records, generate analytics-ready datasets, and build an interactive dashboard.

##  Business Problem

The company faces challenges in tracking delivery performance, identifying delayed routes, evaluating driver performance, and monitoring vehicle efficiency.

This project addresses the following questions:

- Which routes experience the most delivery delays?
- Which drivers have the highest on-time delivery rates?
- Which vehicles experience more breakdown-related delays?
- What are the major reasons for late deliveries?
- How does driver experience affect delivery performance?
- Which hubs perform better in terms of on-time deliveries?

##  Technologies Used

| Technology | Purpose |
|---|---|
| Databricks | Data Engineering platform |
| Python | Data processing |
| PySpark | Data transformation |
| Delta Lake | Data storage |
| Lakeflow Spark Declarative Pipelines | Pipeline development |
| Auto Loader | Automated CSV ingestion |
| Databricks Workflows | Workflow orchestration |
| Databricks AI/BI Dashboard | Data visualization |
| SQL | Data analysis |

##  Source Datasets

The project uses four synthetic CSV datasets covering January–June 2026.

| Dataset | Records | Description |
|---|---:|---|
| drivers.csv | 47 | Driver information |
| vehicles.csv | 38 | Vehicle details |
| routes.csv | 25 | Route information |
| deliveries.csv | 4,440 | Delivery transactions |

### Dataset Relationships

- `drivers.driver_id` → `deliveries.driver_id`
- `vehicles.vehicle_id` → `deliveries.vehicle_id`
- `routes.route_id` → `deliveries.route_id`

##  Project Architecture – Medallion Architecture

The project follows the Bronze, Silver, and Gold architecture.

###  1. Bronze Layer – Raw Data Ingestion

- Ingested all four CSV files using Databricks Auto Loader.
- Preserved original source records without transformations.
- Stored source columns as strings.
- Added ingestion timestamp and source file name.
- Created four Delta streaming tables.

**Tables:**
- bronze_drivers
- bronze_vehicles
- bronze_routes
- bronze_deliveries

###  2. Silver Layer – Data Cleaning & Validation

Performed data cleaning, standardization, and validation.

**Data Cleaning:**
- Removed leading and trailing spaces.
- Standardized text values.
- Converted dates and timestamps.
- Converted numeric columns into appropriate data types.
- Handled missing and invalid values.
- Identified duplicate records.

**Data Validation:**
- Checked missing IDs.
- Validated driver experience.
- Validated vehicle capacity.
- Checked route distance and route type.
- Validated delivery timestamps and statuses.
- Identified duplicate records.

**Created three datasets for each source:**
- Validated records
- Valid records
- Rejected records

###  3. Gold Layer – Business Analytics

Created four analytics-ready Gold tables using validated Silver data.

| Gold Table | Purpose |
|---|---|
| gold_delivery_performance | Delivery and delay analysis |
| gold_route_performance | Route performance analysis |
| gold_driver_performance | Driver performance analysis |
| gold_vehicle_performance | Vehicle and fleet analysis |

**Key Metrics:**
- Total deliveries
- Delivered deliveries
- On-time deliveries
- Late deliveries
- Average delay minutes
- On-time delivery percentage
- Failure rate
- Vehicle breakdown delays
- Load utilization percentage

##  Pipeline Development

Developed an end-to-end pipeline using **Lakeflow Spark Declarative Pipelines**.

Pipeline execution includes:

1. CSV ingestion into Bronze.
2. Data cleansing and validation in Silver.
3. Separation of valid and rejected records.
4. Business transformations in Gold.
5. Automated execution using Databricks Workflows.

##  Workflow Orchestration

Used Databricks Workflows to automate pipeline execution.

**Workflow Tasks:**

1. Execute Lakeflow SDP pipeline.
2. Run data validation checks.
3. Confirm successful execution.

##  Dashboard – Delivery & Fleet Analytics

Developed a Databricks AI/BI Dashboard with three pages.

### Page 1: Delivery Overview

- Total Deliveries
- On-Time Rate %
- Late Deliveries
- Average Delay Minutes
- Daily On-Time Delivery Trend
- Late Deliveries by Hub
- Delay Reasons
- City vs Intercity Performance

### Page 2: Routes & Drivers

- Total Routes
- Lowest Route On-Time Rate
- Total Drivers
- Drivers Below 70% On-Time Rate
- Route Performance Ranking
- Average Delay by Route
- Driver Performance Ranking
- Driver Experience Analysis

### Page 3: Vehicles & Fleet

- Total Vehicles
- Vehicle Breakdown Delays
- On-Time Rate
- Average Load Utilization
- Vehicle Type Performance
- Breakdown Delays by Vehicle
- Load Utilization Analysis

##  Key Business Insights

Based on the supplied dataset:

| Business Metric | Result |
|---|---:|
| Valid Deliveries | 4,291 |
| Delivered Deliveries | 4,154 |
| Failed Deliveries | 105 |
| In-Transit Deliveries | 32 |
| On-Time Deliveries | 3,109 |
| Late Deliveries | 1,045 |
| On-Time Delivery Rate | 74.84% |
| Average Delay | 231.28 minutes |
| Total Delay | 241,686 minutes |
| Vehicle Breakdown Delays | 207 |

### Important Findings

- Delhi achieved the highest hub on-time rate at 79.80%.
- Mumbai recorded the lowest hub on-time rate at 69.57%.
- City routes performed better than intercity routes.
- Traffic was the leading recorded delay reason.
- Mumbai to Nashik was among the lowest-performing routes.
- Vans had the highest breakdown-related concerns in the supplied dataset.
- Delivery on-time performance declined from January to June.

##  Final Project Deliverables

- Four source CSV datasets.
- Bronze Delta tables.
- Silver validated, valid, and rejected tables.
- Four Gold analytics tables.
- Lakeflow Spark Declarative Pipeline.
- Databricks Workflow.
- Data validation notebook (optional).
- Three-page AI/BI Dashboard.

##  Skills Demonstrated

- Data Ingestion
- ETL Pipeline Development
- PySpark Data Transformations
- Data Cleaning and Preprocessing
- Data Quality Validation
- Delta Lake
- Medallion Architecture
- Lakeflow Spark Declarative Pipelines
- Workflow Orchestration
- SQL and Data Analytics
- Dashboard Development
- Business Intelligence

##  Project Outcome

Successfully designed an end-to-end data engineering solution that transforms raw logistics data into reliable, analytics-ready datasets.

The solution demonstrates how data engineering can help organizations monitor delivery performance, identify operational problems, evaluate fleet efficiency, and make data-driven business decisions.

---

**Project Domain:** Logistics & Supply Chain Analytics

**Project Level:** Intermediate

**Developed Using:** Databricks | PySpark | Delta Lake | SQL | Python
