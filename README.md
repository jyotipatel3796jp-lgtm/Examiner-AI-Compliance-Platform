# Examiner-AI-Compliance-Platform
AI-powered compliance monitoring and regulatory controls platform using Databricks, PySpark, Delta Lake, policy retrieval and agent orchestration.
# Intelligent Compliance Examiner – AI Platform

## Project Overview

The Intelligent Compliance Examiner is a banking compliance monitoring and regulatory control assessment prototype developed using Databricks, PySpark, SQL, Delta Lake, policy retrieval, and agent orchestration.

The platform is designed to automate control testing, identify compliance exceptions, prioritize risks, assemble audit evidence, and support compliance examination through policy-grounded responses.

## Business Objectives

- Automate regulatory compliance control testing.
- Identify suspicious transactions and operational control violations.
- Detect employee access and segregation-of-duties exceptions.
- Prioritize compliance exceptions using risk-based scoring.
- Generate traceable audit evidence.
- Support policy-grounded compliance examination.
- Reduce manual compliance investigation efforts.

## Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Data engineering and analytics platform |
| Python | Business logic and orchestration |
| PySpark | Data processing and transformation |
| Spark SQL | Control testing and analytics |
| Delta Lake | Reliable data storage |
| Unity Catalog | Data organization and governance |
| Medallion Architecture | Bronze, Silver and Gold processing |
| Policy Retrieval | Relevant compliance policy retrieval |
| Examiner Agent | Compliance examination workflow |
| Databricks SQL | Reporting and KPI preparation |
| GitHub | Source control and documentation |

## Solution Architecture

```mermaid

## Medallion Architecture

### Bronze Layer

- Ingest synthetic banking datasets.
- Preserve source records.
- Maintain raw data for traceability.

### Silver Layer

- Clean and standardize source data.
- Apply data type conversions.
- Prepare datasets for compliance control execution.
- Integrate customer, transaction and employee information.

### Gold Layer

- Compliance control test results.
- Risk-scored compliance exceptions.
- Compliance evidence records.
- Reporting datasets and compliance KPIs.

## Source Datasets

The prototype uses synthetic datasets representing:

- Customer accounts
- Banking transactions
- Employee access records
- Regulatory reporting
- Compliance issues
- Compliance control catalogue
- Compliance policies

No real customer banking data is required.

## Compliance Control Framework

| Control ID | Control Description |
|---|---|
| CTRL001 | High-value unapproved transactions |
| CTRL002 | Restricted-country transactions |
| CTRL003 | High-value dormant account activity |
| CTRL004 | Privileged access review and termination exceptions |
| CTRL005 | Segregation-of-duties violations |
| CTRL006 | Regulatory reporting exceptions |

The control engine uses configurable rules, thresholds, severity levels, ownership information and policy references.

## Risk Scoring

Compliance exceptions are enriched with risk-related attributes, including:

- Severity score
- Risk score
- Risk band
- Overdue status
- Top risk factors
- Recommended priority
- Human review requirement

Risk scoring supports prioritization and does not replace human compliance judgment.

## Evidence Assembly

The evidence assembly process is designed to associate compliance exceptions with:

- Control identifiers
- Source records
- Detection timestamps
- Policy references
- Risk assessment information
- Remediation recommendations
- Evidence references
- Test run identifiers

This supports auditability and traceability.

## Policy Retrieval and Examiner Agent

The examiner workflow combines compliance control results, exception records, risk information and relevant policy references.

The intended workflow includes:

1. Receive a compliance examination request.
2. Identify the relevant control domain and reporting period.
3. Retrieve control testing results.
4. Retrieve compliance exceptions and supporting evidence.
5. Retrieve relevant compliance policies.
6. Assemble a structured examination response.
7. Support human review and remediation decisions.

## Repository Structure

```text
Examiner-AI-Compliance-Platform/
|
|-- notebooks/
|   |-- 00_setup.ipynb
|   |-- 01_generate_synthetic_data.ipynb
|   |-- 02_bronze_ingestion.ipynb
|   |-- 03_silver_transformation.ipynb
|   |-- 04_control_engine.ipynb
|   |-- 05_risk_scoring.ipynb
|   |-- 06_evidence_assembly.ipynb
|   |-- 07_policy_rag.ipynb
|   |-- 08_examiner_agent.ipynb
|   |-- 09_gold_dashboards.ipynb
|   |-- 10_testing.ipynb
|
|-- .gitignore
|-- README.md
```

## Notebook Execution Order

| Notebook | Purpose |
|---|---|
| 00_setup | Initialize catalog and schemas |
| 01_generate_synthetic_data | Generate synthetic banking datasets |
| 02_bronze_ingestion | Ingest raw source datasets |
| 03_silver_transformation | Clean and transform source data |
| 04_control_engine | Execute compliance control rules |
| 05_risk_scoring | Calculate exception risk scores |
| 06_evidence_assembly | Assemble compliance evidence |
| 07_policy_rag | Implement policy retrieval |
| 08_examiner_agent | Execute examination workflow |
| 09_gold_dashboards | Prepare reporting datasets and KPIs |
| 10_testing | Validate platform components |

## Key Gold Tables

- examiner_compliance.gold.goldcontroltest_results
- examiner_compliance.gold.goldcomplianceexceptions
- examiner_compliance.gold.goldcomplianceevidence

## Getting Started

### Prerequisites

- Databricks workspace
- Spark compute environment
- Unity Catalog access
- Permission to create catalogs, schemas and tables

### Execution

1. Clone or import this repository into Databricks.
2. Open the notebooks directory.
3. Review catalog configuration and environment dependencies.
4. Execute notebooks in numerical order.
5. Validate intermediate and final Delta tables.
6. Review the examiner workflow and testing notebook.

## Testing and Validation

The testing notebook supports validation of:

- Data ingestion
- Data transformation
- Compliance rule execution
- Exception generation
- Risk scoring
- Evidence assembly
- Policy retrieval
- Examiner workflow
- Reporting datasets

Review notebook execution outputs to confirm actual test results.

## Security and Governance

- Synthetic data for development and demonstration.
- Catalog and schema-based data organization.
- Traceable compliance control identifiers.
- Policy references and evidence tracking.
- Human oversight for compliance decisions.
- No credentials should be stored in source control.

## Implementation Limitations

- Developed as a technical assessment prototype.
- Uses a limited synthetic dataset.
- Interactive dashboard implementation is partial.
- Production-scale performance has not been validated.
- Production deployment, security hardening and automated scheduling require further implementation.
- Policy retrieval and examiner responses require further evaluation before production use.
- End-to-end reproducibility and test results should be independently verified.

## Future Enhancements

- Databricks Workflows orchestration
- Automated CI/CD deployment
- Advanced semantic policy retrieval
- MLflow-based evaluation and monitoring
- Production-grade access controls
- Real-time compliance monitoring
- Automated remediation workflows
- Enhanced compliance dashboards

## Author

Jyoti Kansodariya

Data Engineer | Databricks | Azure | Data & AI Engineering

## Disclaimer

This project is a technical assessment prototype developed for demonstration and evaluation purposes. It is not an official banking production system or a substitute for professional regulatory compliance judgment.
