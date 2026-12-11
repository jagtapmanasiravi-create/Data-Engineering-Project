# End-to-End Banking Data Analytics Platform

An Azure-based end-to-end banking data engineering project that ingests banking CSV datasets, processes them through a Medallion Lakehouse architecture, and produces analytics-ready Gold datasets.

> Portfolio note: This repository documents a learning/portfolio implementation. Add only sanitized exports and screenshots. Never publish subscription IDs, credentials, access tokens, tenant details, private customer data or live connection strings.

## Architecture

<img width="1050" height="653" alt="image" src="https://github.com/user-attachments/assets/efe04ba5-f5a8-4f0d-9640-6dc4a2a27917" />

## Objectives
- Centralize banking data in Azure Data Lake Storage Gen2.
- Implement Raw, Bronze, Silver and Gold layers.
- Use Databricks and PySpark for distributed data processing.
- Apply data quality, cleansing, standardization and banking business rules.
- Create analytical datasets for customer, transaction, loan, fraud and operational reporting.
- Organize Delta tables and access through Unity Catalog.
- Orchestrate ingestion and processing with Azure Data Factory and Databricks Jobs/Workflows.

## Source datasets
The project document defines 12 CSV datasets:

| Dataset | Prefix | Sample records |
|---|---:|---:|
| Customer | CST | 20,000 |
| Account | ACC | 30,000 |
| Transaction | TRN | 100,000 |
| Branch | BRN | 50 |
| Product | PRD | 30 |
| Transaction Master | TRM | 10 |
| Joint Holder | JTH | 6,000 |
| Loan | LRN | 200 |
| Credit Card | CDA | 5,000 |
| Fraud Transaction | FRT | 1,500 |
| Insurance | INS | 1,000 |
| Employee | EMP | 1,000 |

## Technology stack
- Microsoft Azure
- Azure Data Factory
- Azure Data Lake Storage Gen2
- Azure Databricks
- PySpark
- Delta Lake
- Unity Catalog
- Azure Key Vault
- Azure DevOps
- Azure Synapse Analytics workspace (included in documented infrastructure setup)

## End-to-end flow
1. Client-provided banking CSV files are placed in Azure Blob Storage.
2. Azure Data Factory identifies available files and uses Copy Activity to move them into the ADLS Gen2 Raw container.
3. Raw retains original CSV files.
4. Bronze converts the 12 datasets to Delta tables, applies schemas/data types and adds ingestion metadata (timestamp, source file and batch ID).
5. Silver applies duplicate handling, mandatory-key checks, null handling, type conversion, standardization and banking-specific business rules.
6. Gold joins and aggregates Silver datasets into nine analytical outputs.
7. Unity Catalog organizes tables in `banking_catalog` under `bronze`, `silver` and `gold`.
8. Validation and operations include record-count/schema checks, ADF and Databricks monitoring, and Delta table maintenance.

## Medallion outputs

### Bronze
12 source-aligned Delta tables.

### Silver
12 cleansed and standardized Delta tables. Examples include account type/status mapping, customer contact normalization and age groups, transaction channel/type standardization, credit utilization metrics, fraud risk categories, loan status/interest calculations, and insurance policy classifications.

### Gold
Nine analytical outputs:
1. Customer details / Customer 360
2. Branch performance
3. Loan portfolio
4. Fraud analysis
5. Daily transaction trends
6. Monthly financial summary
7. Employee performance
8. Cross-sell insights
9. Account balance distribution

## Unity Catalog structure
```text
banking_catalog
├── bronze  (12 Bronze Delta tables)
├── silver  (12 Silver Delta tables)
└── gold    (9 analytical Delta tables)
```

## Suggested repository structure
```text
banking-data-analytics-platform/
├── README.md
├── docs/
│   └── Banking_Analytics_Project_Overview.docx
├── images/
│   ├── Banking_Analytics_Architecture_Diagram.png
│   └── Banking_Analytics_Diagram_Symbol_Legend.png
├── adf/
│   ├── pipeline/
│   ├── dataset/
│   └── linkedService/
├── databricks/
│   ├── 01_bronze/
│   ├── 02_silver/
│   ├── 03_gold/
│   ├── 04_validation/
│   └── 05_optimization/
├── sql/
│   └── unity_catalog/
└── .gitignore
```
Only add exported ADF JSON, notebooks, SQL scripts, screenshots and configuration samples that actually exist and have been sanitized.

## Prerequisites
- Azure subscription with permissions to create required resources.
- ADLS Gen2 storage with hierarchical namespace enabled.
- Azure Data Factory and Azure Databricks workspaces.
- Unity Catalog configured with an access connector/managed identity and suitable storage permissions.
- Source CSV files matching the expected schemas and business keys.
- Key Vault or an approved secret-management method.

## Validation and maintenance
The project documentation describes source file/schema checks, record-count comparisons across Raw/Bronze/Silver/Gold, mandatory-field and duplicate checks, business-rule validation, Unity Catalog registration checks, ADF/Databricks monitoring, and a separate optimization notebook using Delta `OPTIMIZE` and `ANALYZE TABLE`.

## Implementation boundaries
- The documented Bronze and Silver writes use overwrite mode. Do not describe the current implementation as incremental or CDC unless separately implemented and tested.
- The source document describes nine Gold outputs; it does not document a completed Power BI dashboard build.
- Some working configuration examples contain environment-specific identifiers. Replace these with placeholders before publishing code or screenshots.
- Describe SCD Type 1/2, CI/CD, automated tests and production alerting as future enhancements unless you have implemented and validated them.

## Security checklist
- [ ] Remove subscription, tenant and unnecessary resource identifiers.
- [ ] Remove keys, SAS tokens, passwords, access tokens and connection strings.
- [ ] Use placeholders for storage URLs and environment-specific paths.
- [ ] Do not publish real customer or financial data.
- [ ] Inspect ADF linked service exports and notebook outputs for credentials.
- [ ] Add `.gitignore` for local configuration, secrets and temporary files.

## Interview discussion points
Be ready to explain the Medallion architecture, ADF versus Databricks responsibilities, PySpark data-quality rules, Unity Catalog and managed identity, the nine Gold outputs, record-count validation, monitoring, and which capabilities are implemented versus future enhancements.
