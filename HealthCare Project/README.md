
# SQL Server to ADLS Gen2 Parquet Migration

A metadata-driven healthcare data migration project built on Microsoft
Azure. The solution extracts healthcare relational data from an
on-premises SQL Server database and lands it in Azure Data Lake Storage
Gen2 (ADLS Gen2) in Parquet format. Azure Data Factory (ADF)
orchestrates table-level extraction through reusable parent and child
pipelines, with a SQL Server watermark control table managing load
progress.

Project scope: This repository covers the SQL Server → Azure Data
Factory → ADLS Gen2 migration workflow. Databricks Lakehouse
processing (Raw/Bronze/Silver/Gold), Unity Catalog and Synapse
analytics described in the separate healthcare analytics reference are
downstream components, not part of this migration unless implemented
and added separately.


🎯 Project Objectives
- Migrate healthcare relational data from on-premises SQL Server to
  ADLS Gen2.
- Store extracted data in Parquet format.
- Use a metadata-driven design instead of creating a separate
  hard-coded pipeline for every table.
- Implement an initial full-load path and a framework for subsequent
  incremental loads.
- Maintain table-level load progress in a SQL Server watermark control
  table.
- Update a table's watermark only after its corresponding Copy
  Activity succeeds.
- Use parameterized ADF datasets and reusable child pipelines.
- Organize output by source table and load date.
- Validate source-to-target data movement and pipeline execution.


## Technology Stack

-   **Source:** Microsoft SQL Server
-   **Orchestration:** Azure Data Factory
-   **Connectivity:** Self-hosted Integration Runtime (SHIR)
-   **Storage:** Azure Data Lake Storage Gen2
-   **File format:** Parquet
-   **Watermark management:** T-SQL stored procedure

## Architecture

``` text
Healthcare SQL Server
        |
Self-hosted Integration Runtime
        |
Azure Data Factory
  |-- Parent Pipeline (metadata lookup and ForEach)
  |-- Child Pipeline (full/incremental extraction)
  |-- Watermark Update Pipeline
        |
ADLS Gen2 (Parquet files)
```

## Key Implementation

-   ADF parent pipeline reads table metadata from a SQL Server watermark
    control table.
-   A ForEach activity invokes a reusable child pipeline for each
    configured table.
-   The child pipeline determines whether to perform a full or
    incremental load.
-   Copy Activity writes the extracted data to ADLS Gen2 in Parquet
    format.
-   The watermark is updated only after the corresponding copy succeeds.

## Important Watermark Note

The healthcare dataset uses string identifiers such as `patient_id` and
`encounter_id`, while the documented watermark procedure uses `BIGINT`.
These identifiers cannot be used directly with that procedure. Confirm a
compatible numeric or date/time watermark column for each table before
enabling incremental loading. An ID-only watermark will not detect
updates to existing rows.

## Target Folder Structure

``` text
healthcare/
├── patients/yyyy/MM/dd/
├── encounters/yyyy/MM/dd/
├── diagnoses/yyyy/MM/dd/
├── procedures/yyyy/MM/dd/
├── medications/yyyy/MM/dd/
├── doctors/yyyy/MM/dd/
├── departments/yyyy/MM/dd/
├── insurance_providers/yyyy/MM/dd/
├── appointments/yyyy/MM/dd/
└── billing/yyyy/MM/dd/
```

## Validation

-   Verify SQL Server connectivity and source table access.
-   Validate full and incremental extraction logic.
-   Check Parquet files and source-to-target record counts.
-   Confirm failed copies do not advance the watermark.
-   Monitor ADF pipeline runs and SHIR performance.

## Repository Structure

``` text
Healthcare_SQL_Server_to_ADLS_Parquet_Migration/
├── README.md
├── docs/
├── adf/
│   ├── pipeline/
│   ├── dataset/
│   └── linkedService/
├── sql/
└── images/
```

## Security

Do not commit credentials, access keys, connection strings or
identifiable patient information. Use Azure Key Vault for secrets and
synthetic or de-identified data in public repositories.

## Scope

This repository covers **SQL Server → ADF → ADLS Gen2** migration.
Databricks, Delta Lake, Unity Catalog, Medallion processing and Synapse
analytics belong to the separate healthcare analytics solution unless
added as part of this implementation.

