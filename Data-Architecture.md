## Overview

The GDD application employs a lakehouse architecture, leveraging S3 (or MinIO for local development) as the data lake and DuckDB for efficient querying and transformation of data stored in Parquet format. The data flows through distinct layers: Bronze (raw data), Silver (cleaned, transformed data), and is then made available via an API.

![Data Lakehouse](https://raw.githubusercontent.com/wiki/datatribe-collective-oy/gdd-app/images/datalakehouse1.png)

## Guiding Principles for Data Modeling

### Lakehouse Strategy

The system architecture embraces a lakehouse model. This offers the advantage of flexible storage for both raw and processed data (via S3/MinIO) combined with the structured nature, transactional integrity, and performance characteristics of data warehouses. In this implementation, is being achieved through DuckDB for transformations.

### Schema Approach

The system uses a consistent schema approach via Parquet files, which provide schema enforcement and type safety. While there is some flexibility in how data can be queried with DuckDB, the implementation primarily relies on a well-defined and consistent schema across files, rather than a true schema-on-read approach. This ensures data integrity while still allowing for efficient querying of partitioned data directly from storage.

### Data Immutability

Data immutability is applied differently across layers:

- **Bronze Layer**: Data is not strictly immutable. The current implementation allows for updates to existing files when new data is fetched for dates that already have data. During this process, new data is merged with existing data, and duplicates are resolved by timestamp, keeping the most recent values. This approach ensures data completeness and accuracy rather than preserving the original state.

- **Silver Layer**: Data here follows a more immutable approach. Transformations applied to Bronze data create new datasets in the Silver layer without modifying the source data. If GDD calculations are rerun for specific dates (such as during reprocessing) and a file for that specific date, crop, and location already exists in the Silver layer, the current process **skips saving the new file**, effectively preserving the existing one. Overwriting would require a change in this logic or manual intervention.

This balanced approach prioritizes data completeness and accuracy in the Bronze layer while maintaining a more transformation-oriented approach in the Silver layer. The partitioning strategy supports this model by making it efficient to identify and process specific date ranges, crops, and locations independently.

## Data Partitioning Strategy

Data in both Bronze and Silver layers is organized into partitions based on date components (year, month) and key analytical dimensions (crop type, location). This organization is crucial for optimizing query performance and simplifying data management tasks.

The logic for partitioning is chiefly enacted during the data ingestion phase, where data is organized as it is written to the S3/MinIO storage. A standardized pattern is followed for constructing storage paths:

```
s3://<bucket-name>/<layer-name>/year=<YYYY>/month=<MM>/crop_id=<crop-identifier>/location_id=<location-identifier>/data_<YYYY-MM-DD>.parquet
```

### Core Aspects

- **Date-Centric Organization**: Files are arranged hierarchically by year, and then by month, mirroring the daily nature of data collection and GDD calculations. This allows efficient querying over date ranges.
- **Dimension-Based Organization**: Data is further segmented by `crop_id` and `location_id`, reflecting typical query patterns for specific crops and locations.
- **Handling of Existing Data**: Before new data is saved, a check is performed for existing data in that partition. If found, new data is merged, and duplicates are resolved by retaining the most recent version based on timestamps.
- **Data Filtering within Partitions**: Date-specific filtering ensures data within a given day's partition is consistent with that date.

### Practical Advantages

- **Improved Query Speed**: API requests can directly filter by `location_id` and `crop_id`.
- **Support for Parallel Operations**: Each unique combination of crop and location can be processed independently.
- **Simplified Data Operations**: The structure facilitates backfilling, reprocessing, archiving, and managing access controls.
- **Versatile Querying**: Supports precise lookups and range scans effectively.

This partitioning strategy is deeply integrated with the data validation, transformation, and retrieval processes.


## Data Processing Layers

### Bronze Layer: Raw Data Ingestion

#### Origin

- Weather information is initially sourced from an external provider, the Yr.no API.

#### Method

- The collection of this raw data is an automated process, scheduled and managed by an Airflow Directed Acyclic Graph (DAG) specifically designed for the Bronze layer.
- A dedicated Python package handles the fetching of data.
- This script in the package interacts with the external API to retrieve the weather details.
- The incoming data undergoes an initial validation step.
- Following validation, this raw data is stored in the Bronze layer within the S3/MinIO object storage system, whichever is chosen.

#### Storage Characteristics

- The data is preserved in the Parquet file format.
- It is partitioned by year, month, crop type, and location. Details of this strategy are described in the "Data Partitioning Strategy" section below.

#### Data Structure (Bronze)

- The data at this stage closely mirrors the structure of the source information, having undergone only basic validation.
- Essential information includes timestamps, air temperature readings, location identifiers and enriched with crop identifiers.

**Example Record (Bronze Layer - Parquet file content)**

```
{
  "timestamp": "2025-05-26T13:00:00+00:00",  // datetime64[UTC]
  "air_temperature": 21.6,                   // float64
  "location_id": "Belagavi",                 // string
  "crop_id": "maize"                         // string
}
```
### Silver Layer: Data Refinement and Transformation

#### Origin

- The process begins with the Parquet files stored in the Bronze layer of S3/MinIO.

#### Method

- The calculation of Growing Degree Days (GDD) and subsequent data transformation are scheduled and managed by an Airflow DAG dedicated to the Silver layer.
- A Python package for processing takes effect this stage.
- The script in the package accesses the partitioned Parquet data from the Bronze layer, utilizing DuckDB for this purpose.
- DuckDB is used to execute SQL queries directly over partitioned Parquet files stored in S3-compatible backends, enabling efficient filtering and aggregation without full in-memory loads. These transformations include:
  - Determining daily minimum and maximum temperatures.
  - Applying specific base temperatures relevant to different crops, sourced from a central configuration.
  - Calculating the daily GDD values.
- The resulting transformed and aggregated GDD data is then saved into the Silver layer.

#### Storage Characteristics

- This refined data is also stored in the Parquet format.
- It follows the same partitioning strategy as the Bronze layer, organizing files by year, month, crop type, and location. See the "Data Partitioning Strategy" section for details.

#### Data Structure (Silver)

- This layer contains data that has been aggregated and enriched, making it suitable for direct consumption.
- Key pieces of information include the date, crop and location identifiers, daily minimum, maximum, and average temperatures, the base temperature used for GDD calculation, and the calculated daily GDD. The `gdd_counter` package computes and stores these daily GDD values. 

**Example Record (Silver Layer - Parquet file content)**

```
{
  "date": "2025-05-26",           // date (derived from timestamp)
  "crop_id": "maize",             // string
  "location_id": "Belagavi",      // string
  "t_min_daily": 20.3,            // float64
  "t_max_daily": 21.6,            // float64
  "t_avg_daily": 20.95,           // float64
  "t_base_used": 10.0,            // float64
  "daily_gdd": 10.95              // float64
}
```

### Data Serving Layer (API)

#### Origin

- Data is sourced from the Parquet files residing in the Bronze and Silver layer of S3/MinIO.

#### Method

- A FastAPI application provides the necessary endpoints for accessing this processed data.
- A specific service module within the API is responsible for the logic of retrieving data from the layers.
- Functions within this service are designed to read Parquet files, with capabilities for filtering by criteria such as date range, location, and crop type, before returning the data.

#### Usage

- The application's user interface, built with Streamlit, interacts with these API endpoints (e.g., `/gdd/`, `/weather/`) to display information and in future, provide visualizations.

## Technologies Employed

- **Python**: Serves as the primary programming language for all data processing activities.
- **Pandas**: Utilized for manipulating data in memory within Python scripts.
- **DuckDB**: Enables high-performance, SQL-based querying and transformation of Parquet files, directly from S3/MinIO, especially in the GDD calculation stages.
- **Apache Parquet**: The chosen columnar storage format for data in S3/MinIO, known for its efficient compression and query performance.
- **S3/MinIO**: Acts as the distributed object storage, forming the data lake for both Bronze and Silver layer data.
- **Apache Airflow**: Used for the orchestration and scheduling of data pipelines, managing the Bronze and Silver layer DAGs.
- **FastAPI**: Provides the framework for serving the processed data through a RESTful API.