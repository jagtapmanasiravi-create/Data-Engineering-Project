
# Healthcare SQL Server to ADLS Gen2 Parquet Migration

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
