# Technical Design Document
## Intelligent Compliance Examiner – AI Platform

**Author:** Jyoti Kansodariya  
**Version:** 1.0  
**Date:** December 2026  
**Environment:** Databricks Free Edition  
**Project Type:** Banking Compliance Technical Assessment

---

## 1. Executive Summary

The Intelligent Compliance Examiner is a data engineering and AI-assisted compliance assessment prototype designed to automate banking control testing, identify regulatory exceptions, prioritize risks, assemble supporting evidence and assist compliance examiners.

The solution uses Databricks, PySpark, Spark SQL, Delta Lake, Unity Catalog and a modular notebook-based architecture.

The platform separates deterministic compliance control execution from policy retrieval and examiner response generation to support transparency, explainability and human oversight.

## 2. Problem Statement

Traditional compliance examination processes often involve manual data collection, spreadsheet-based control testing, fragmented evidence and time-consuming policy reviews.

The proposed solution addresses these challenges through:

- Centralized compliance data processing.
- Configurable control testing.
- Automated exception identification.
- Risk-based prioritization.
- Evidence traceability.
- Policy-grounded examination workflows.
- Reporting and compliance KPI preparation.

## 3. High-Level Architecture

```mermaid
flowchart TD
    A[Synthetic Banking Data] --> B[Bronze Delta Tables]
    B --> C[Silver Delta Tables]
    C --> D[Metadata Driven Control Engine]
    M[Control Catalogue] --> D
    D --> E[Control Test Results]
    D --> F[Compliance Exceptions]
    F --> G[Risk Scoring]
    G --> H[Evidence Assembly]
    E --> I[Gold Compliance Layer]
    H --> I
    P[Policy Repository] --> R[Policy Retrieval]
    R --> J[Examiner Agent]
    I --> J
    I --> K[Compliance Reporting]
    J --> L[Human Review]
```

## 4. Technology Selection

| Component | Technology | Design Rationale |
|---|---|---|
| Processing platform | Databricks | Unified engineering and analytics |
| Data processing | PySpark | Distributed data transformations |
| Query engine | Spark SQL | Declarative compliance rules |
| Storage | Delta Lake | Transactional and reliable storage |
| Governance | Unity Catalog | Centralized data organization |
| Architecture | Medallion | Separation of processing responsibilities |
| Risk assessment | Rule-based scoring | Transparent prioritization |
| Policy retrieval | Python and Spark | Relevant policy context |
| Examiner workflow | Python orchestration | Modular examination logic |
| Reporting | Databricks SQL | Compliance KPI preparation |
| Version control | GitHub | Source management and reproducibility |

## 5. Data Architecture

### 5.1 Catalog

Catalog name:

`examiner_compliance`

### 5.2 Schema Organization

| Schema | Responsibility |
|---|---|
| bronze | Raw source data |
| silver | Standardized business datasets |
| gold | Compliance analytics and evidence |
| controls | Control metadata and exceptions |
| reference | Compliance policy information |
| features | Reserved for feature engineering |
| ml | Reserved for machine learning extensions |
| serving | Reserved for serving components |
| monitoring | Reserved for monitoring extensions |

Reserved schemas do not imply that all associated production capabilities have been implemented.

### 5.3 Bronze Layer

The Bronze layer ingests synthetic banking records and preserves source information for downstream processing and traceability.

### 5.4 Silver Layer

The Silver layer standardizes data types, prepares business entities and creates datasets suitable for compliance rule execution.

Principal Silver tables:

- silver_transaction
- silvercustomeraccount
- silveremployeeaccess
- silverregulatoryreporting
- silvercomplianceissues
- silvercontrolcatalogue

### 5.5 Gold Layer

The Gold layer provides compliance test results, risk-scored exceptions and supporting evidence.

Principal Gold tables:

- goldcontroltest_results
- goldcomplianceexceptions
- goldcomplianceevidence

## 6. Logical Data Model

```mermaid
erDiagram
    CUSTOMER_ACCOUNT ||--o{ TRANSACTION : contains
    CONTROL_CATALOGUE ||--o{ CONTROL_TEST_RESULT : defines
    CONTROL_CATALOGUE ||--o{ CONTROL_EXCEPTION : identifies
    CONTROL_EXCEPTION ||--o{ COMPLIANCE_EVIDENCE : supports
    COMPLIANCE_POLICY ||--o{ CONTROL_CATALOGUE : informs
```

This diagram represents conceptual business relationships rather than physically enforced foreign-key constraints.

## 7. Metadata-Driven Control Engine

The control engine retrieves active controls from a centralized control catalogue.

Control metadata includes:

- Control ID and name
- Control domain
- Control description
- Source dataset
- Entity identifier
- Test logic
- Threshold
- Severity
- Control owner
- Policy reference
- Execution frequency
- Remediation action
- Active flag

The engine evaluates configurable expressions against the relevant datasets and produces control-level results and record-level exceptions.

### 7.1 Implemented Control Rules

| Control | Domain | Rule |
|---|---|---|
| CTRL001 | Transactions | Unapproved transaction exceeding 10,000 |
| CTRL002 | Transactions | Transaction associated with synthetic restricted country code XZ |
| CTRL003 | Accounts | Dormant account transaction exceeding 1,000 |
| CTRL004 | Access | Overdue or missing privileged access review, or terminated employee access record |
| CTRL005 | Access | Employee has both initiator and approver roles |
| CTRL006 | Reporting | Invalid submission status, approval status or missing submission timestamp |

Thresholds and country codes are demonstration parameters and are not represented as official regulatory requirements.

### 7.2 Control Test Results

The control execution framework captures:

- Test run identifier
- Control identifier
- Control domain
- Total records tested
- Passed records
- Failed records
- Unknown records
- Failure rate
- Test status
- Reporting period
- Execution timestamp

Unknown records are tracked separately rather than automatically treated as successful control outcomes.

### 7.3 Exception Management

Detected exceptions contain control metadata, entity identifiers, source record information, severity, policy references and remediation recommendations.

## 8. Risk Scoring Design

The risk scoring component enriches compliance exceptions with explainable risk-related attributes.

Risk assessment fields include:

- severity_score
- risk_score
- risk_band
- overdue
- topriskfactors
- recommended_priority
- modelorrule_version
- scoring_timestamp
- humanreviewrequired

The prototype uses rule-based prioritization. It does not claim to provide a statistically validated predictive machine learning model.

Human compliance reviewers retain responsibility for final decisions.

## 9. Evidence Assembly

The evidence assembly component is designed to associate each compliance exception with the information necessary for examination and audit review.

Evidence attributes include:

- Exception identifier
- Control identifier
- Source entity identifier
- Source record
- Source table
- Detection timestamp
- Test run identifier
- Policy reference
- Risk assessment
- Evidence reference
- Remediation recommendation

The design supports investigation traceability from compliance findings back to underlying records.

Consistent run identifiers across all output tables must be validated before production deployment.

## 10. Policy Retrieval

The policy retrieval component uses a centralized policy repository:

`examiner_compliance.reference.compliance_policies`

The retrieval workflow identifies relevant policy context for compliance examination requests.

The design separates policy retrieval from deterministic control testing.

This prevents generated narrative responses from directly changing the underlying control results.

Advanced vector search, embedding-based retrieval and retrieval quality evaluation are potential production enhancements.

## 11. Intelligent Examiner Agent

The examiner agent is designed to orchestrate the compliance examination workflow.

### 11.1 Inputs

- Control domain
- Reporting period
- Compliance examination request

### 11.2 Processing Workflow

```mermaid
flowchart TD
    A[Examination Request] --> B[Identify Domain and Period]
    B --> C[Retrieve Control Results]
    C --> D[Retrieve Exceptions]
    D --> E[Retrieve Evidence]
    E --> F[Retrieve Relevant Policies]
    F --> G[Assemble Examination Response]
    G --> H[Human Review]
```

### 11.3 Expected Outputs

- Examination summary
- Control testing results
- Identified exceptions
- Risk assessment
- Supporting evidence
- Relevant policy context
- Recommended remediation
- Human review requirements

The examiner is an assistive prototype and does not autonomously approve regulatory decisions.

## 12. Reporting and Analytics

The reporting layer prepares compliance metrics for management and examination purposes.

Available KPI fields include:

- Total controls
- Passed controls
- Failed controls
- Total records tested
- Passed records
- Failed records
- Unknown records
- Failure rate percentage
- Reporting period

The interactive dashboard is partially implemented. The underlying reporting datasets and KPI preparation are the primary deliverables for this component.

## 13. Notebook Architecture

| Notebook | Responsibility |
|---|---|
| 00_setup | Catalog and schema initialization |
| 01_generate_synthetic_data | Synthetic banking data generation |
| 02_bronze_ingestion | Raw data ingestion |
| 03_silver_transformation | Data standardization |
| 04_control_engine | Metadata-driven control execution |
| 05_risk_scoring | Risk-based exception prioritization |
| 06_evidence_assembly | Supporting evidence preparation |
| 07_policy_rag | Compliance policy retrieval |
| 08_examiner_agent | Examination orchestration |
| 09_gold_dashboards | Reporting dataset preparation |
| 10_testing | Component validation |

## 14. Security and Governance

The prototype incorporates the following design principles:

- Synthetic data instead of real banking customer records.
- Catalog and schema-based organization.
- Separation of raw and curated data.
- Traceable control and exception identifiers.
- Policy references and evidence tracking.
- Human oversight of compliance decisions.
- Separation of source code and credentials.

### Production Security Recommendations

- Role-based access control.
- Service principal authentication.
- Secret management.
- Column masking and row-level security.
- Sensitive data classification.
- Audit logging.
- Private networking.
- Environment separation.
- Formal data retention policies.

These production recommendations are not represented as fully implemented features.

## 15. Error Handling and Reliability

The design supports investigation through:

- Explicit control execution outcomes.
- Separate unknown-record counts.
- Exception records.
- Execution timestamps.
- Test run identifiers.
- Validation of intermediate and final datasets.

Recommended production improvements include automated retries, structured logging, alerting, quarantine tables and idempotent processing.

## 16. Testing Strategy

The validation strategy covers:

| Test Area | Validation Objective |
|---|---|
| Data ingestion | Verify source data availability |
| Silver transformation | Verify standardized schemas |
| Control engine | Verify rule evaluation |
| Exceptions | Verify detection of control violations |
| Risk scoring | Verify score and priority assignment |
| Evidence assembly | Verify evidence traceability |
| Policy retrieval | Verify relevant policy retrieval |
| Examiner agent | Verify structured examination output |
| Reporting | Verify compliance KPI calculations |
| Reproducibility | Verify consistent execution in a clean environment |

Actual test outcomes must be confirmed using the testing notebook and execution outputs.

## 17. Performance and Scalability

The prototype uses Spark DataFrames and Delta tables to provide a foundation for scalable processing.

Recommended production optimization techniques include:

- Incremental data processing.
- Adaptive Query Execution.
- Broadcast joins for small reference datasets.
- Appropriate partitioning or liquid clustering.
- Delta table optimization.
- Avoidance of unnecessary shuffles.
- Efficient control execution.
- Workload monitoring and compute optimization.

Production-scale performance benchmarking has not been completed.

## 18. Deployment and Execution

1. Clone the GitHub repository into Databricks.
2. Configure the required catalog and compute permissions.
3. Review notebook dependencies and configuration.
4. Execute notebooks in numerical order.
5. Validate Bronze and Silver datasets.
6. Execute compliance controls.
7. Review risk scores and evidence.
8. Execute policy retrieval and examiner workflows.
9. Validate Gold reporting datasets.
10. Review the testing notebook.

Before rerunning the complete pipeline, review table write modes and existing data to avoid duplicate records.

## 19. Design Decisions and Trade-offs

| Decision | Rationale |
|---|---|
| Synthetic data | Protect sensitive banking information |
| Rule-based controls | Improve explainability and auditability |
| Rule-based risk scoring | Provide transparent prioritization |
| Delta Lake | Support reliable analytical storage |
| Modular notebooks | Simplify development and troubleshooting |
| Metadata-driven rules | Improve maintainability and extensibility |
| Human review | Reduce risks from automated compliance decisions |
| Databricks Free Edition | Provide an accessible demonstration environment |

## 20. Known Limitations

- Limited synthetic data volume.
- Partial interactive dashboard implementation.
- No verified production-scale performance benchmark.
- No independently validated predictive ML model.
- Advanced semantic retrieval requires further evaluation.
- Production security hardening remains future work.
- Automated scheduling and CI/CD are not fully implemented.
- End-to-end execution from a clean environment requires further verification.
- Consistency of run identifiers across compliance outputs requires validation.

## 21. Future Roadmap

### Phase 1: Reliability

- Automated workflow orchestration.
- Consistent run identifiers.
- Idempotent processing.
- Automated integration testing.
- Centralized monitoring.

### Phase 2: Advanced AI

- Embedding-based policy retrieval.
- Vector search.
- Retrieval and response evaluation.
- MLflow experiment tracking.
- Model monitoring and governance.

### Phase 3: Enterprise Deployment

- CI/CD pipelines.
- Infrastructure as code.
- Enterprise access controls.
- Real-time compliance monitoring.
- Enhanced reporting dashboards.
- Governed remediation workflows.

## 22. Conclusion

The Intelligent Compliance Examiner demonstrates a modular approach to banking compliance automation using modern data engineering, metadata-driven controls, explainable risk scoring, evidence assembly and AI-assisted examination workflows.

The solution provides a foundation for an enterprise compliance platform while maintaining transparency regarding prototype limitations and production-readiness requirements.

---

**Prepared by:** Jyoti Kansodariya

**Project:** Intelligent Compliance Examiner – AI Platform

**Classification:** Technical Assessment Prototype
