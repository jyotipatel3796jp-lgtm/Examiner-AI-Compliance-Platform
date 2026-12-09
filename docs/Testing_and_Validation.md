# Testing and Validation Report

## Intelligent Compliance Examiner – AI Platform

**Author:** Jyoti Kansodariya
**Version:** 1.0
**Environment:** Databricks Free Edition
**Testing Framework:** Python, PySpark and Spark SQL
**Data Classification:** Synthetic Banking Data

---

## 1. Testing Objective

The objective of this testing framework is to validate the functionality, accuracy, reliability and traceability of the Intelligent Compliance Examiner prototype.

Testing covers the complete data processing lifecycle, from synthetic data ingestion to compliance examination and reporting.

## 2. Testing Scope

- Synthetic data generation
- Bronze data ingestion
- Silver data transformation
- Metadata-driven control execution
- Compliance exception detection
- Risk scoring
- Evidence assembly
- Policy retrieval
- Examiner agent orchestration
- Gold reporting datasets
- Data quality and governance

## 3. Test Environment

| Component | Configuration |
|---|---|
| Platform | Databricks Free Edition |
| Processing | PySpark and Spark SQL |
| Storage | Delta Lake |
| Catalog | examiner_compliance |
| Test data | Synthetic banking records |
| Reporting period | November 2026 |
| Testing notebook | 10_testing |

## 4. Functional Test Cases

| Test ID | Component | Test Scenario | Expected Result |
|---|---|---|---|
| TC001 | Setup | Validate catalog creation | Required catalog exists |
| TC002 | Setup | Validate schema creation | Required schemas exist |
| TC003 | Synthetic Data | Generate banking records | Source datasets are available |
| TC004 | Bronze | Ingest source records | Bronze tables contain records |
| TC005 | Silver | Validate data transformation | Standardized datasets are available |
| TC006 | Silver | Validate data types | Required columns have compatible types |
| TC007 | Controls | Load active control metadata | Active rules are available |
| TC008 | Controls | Execute configurable rules | Control results are generated |
| TC009 | Exceptions | Identify control violations | Exception records are generated |
| TC010 | Risk Scoring | Calculate risk scores | Exceptions receive risk scores |
| TC011 | Risk Scoring | Assign risk categories | Risk bands are populated |
| TC012 | Evidence | Assemble supporting evidence | Evidence is linked to exceptions |
| TC013 | Policy Retrieval | Retrieve relevant policies | Relevant policy context is returned |
| TC014 | Examiner Agent | Execute domain examination | Structured examination output is returned |
| TC015 | Reporting | Calculate compliance KPIs | Reporting metrics are available |
| TC016 | Governance | Validate source traceability | Findings can be traced to source records |
| TC017 | Data Quality | Validate mandatory identifiers | Required identifiers are populated |
| TC018 | Reproducibility | Execute in a clean environment | Pipeline completes consistently |

## 5. Compliance Control Testing

### CTRL001 – Unapproved High-Value Transactions

Positive scenario:
- Transaction amount exceeds 10,000.
- Transaction status is UNAPPROVED.

Expected result:
- Compliance exception is generated.

Negative scenario:
- Transaction amount does not exceed the threshold.
- Or transaction status is approved.

Expected result:
- No exception for this rule.

### CTRL002 – Restricted Country Transactions

Positive scenario:
- Transaction country code is XZ.

Expected result:
- Compliance exception is generated.

Negative scenario:
- Transaction country code is not XZ.

Expected result:
- No exception for this rule.

XZ is a synthetic demonstration country code.

### CTRL003 – Dormant Account Activity

Positive scenario:
- Account status is DORMANT.
- Transaction amount exceeds 1,000.

Expected result:
- Compliance exception is generated.

Negative scenario:
- Account is active or transaction amount does not exceed the threshold.

Expected result:
- No exception for this rule.

### CTRL004 – Employee Access Review

Positive scenarios:
- Privileged employee access review is overdue.
- Privileged employee access review date is missing.
- Employee termination date is on or before the assessment date.

Expected result:
- Access-related compliance exception is generated.

Negative scenario:
- Employee is active and privileged access review is within the permitted period.

Expected result:
- No exception for this rule.

### CTRL005 – Segregation of Duties

Positive scenario:
- Employee has both initiator and approver roles.

Expected result:
- Segregation-of-duties exception is generated.

Negative scenario:
- Employee has only one of the conflicting roles.

Expected result:
- No exception for this rule.

### CTRL006 – Regulatory Reporting

Positive scenarios:
- Submission status is not SUBMITTED.
- Approval status is not APPROVED.
- Submission timestamp is missing.

Expected result:
- Regulatory reporting exception is generated.

Negative scenario:
- Report is submitted and approved with a valid submission timestamp.

Expected result:
- No exception for this rule.

## 6. Data Quality Validation

The following data quality checks are included in the validation strategy:

| Check | Expected Outcome |
|---|---|
| Table availability | Required tables exist |
| Mandatory identifiers | No unexpected null identifiers |
| Schema validation | Required columns exist |
| Duplicate detection | Duplicate business keys are investigated |
| Referential integrity | Exceptions reference valid controls |
| Evidence integrity | Evidence references valid exceptions |
| Risk score completeness | Required risk scores are populated |
| Reporting period | Period matches assessment scope |
| Run identifier consistency | Related outputs reference the same execution |
| Control reconciliation | Total equals passed plus failed plus unknown |

## 7. SQL Validation Queries

### 7.1 Validate Control Test Results

```sql
SELECT
    control_id,
    control_domain,
    total_records,
    passed_records,
    failed_records,
    unknown_records,
    failure_rate,
    test_status
FROM examiner_compliance.gold.goldcontroltest_results
ORDER BY control_id;
```

### 7.2 Validate Compliance Exceptions

```sql
SELECT
    control_id,
    severity,
    COUNT(*) AS exception_count
FROM examiner_compliance.gold.goldcomplianceexceptions
GROUP BY control_id, severity
ORDER BY control_id;
```

### 7.3 Validate Risk Distribution

```sql
SELECT
    risk_band,
    COUNT(*) AS exception_count,
    AVG(risk_score) AS average_risk_score
FROM examiner_compliance.gold.goldcomplianceexceptions
GROUP BY risk_band;
```

### 7.4 Validate Control Reconciliation

```sql
SELECT *
FROM examiner_compliance.gold.goldcontroltest_results
WHERE total_records <>
      passed_records + failed_records + unknown_records;
```

Expected result: zero reconciliation violations.

### 7.5 Validate Missing Risk Scores

```sql
SELECT COUNT(*) AS missing_risk_scores
FROM examiner_compliance.gold.goldcomplianceexceptions
WHERE risk_score IS NULL;
```

Expected result: zero missing risk scores.

### 7.6 Validate Evidence Availability

```sql
SELECT COUNT(*) AS evidence_count
FROM examiner_compliance.gold.goldcomplianceevidence;
```

Expected result: evidence records are available for detected exceptions.

### 7.7 Validate Duplicate Exception Identifiers

```sql
SELECT
    exception_id,
    COUNT(*) AS duplicate_count
FROM examiner_compliance.gold.goldcomplianceexceptions
GROUP BY exception_id
HAVING COUNT(*) > 1;
```

Expected result: zero duplicate exception identifiers.

### 7.8 Validate Reporting Period

```sql
SELECT
    reporting_period,
    COUNT(*) AS control_count
FROM examiner_compliance.gold.goldcontroltest_results
GROUP BY reporting_period;
```

Expected reporting period: 2026-11.

### 7.9 Validate Test Run Identifiers

```sql
SELECT DISTINCT test_run_id
FROM examiner_compliance.gold.goldcontroltest_results;

SELECT DISTINCT test_run_id
FROM examiner_compliance.gold.goldcomplianceexceptions;
```

Expected result: related control results and exceptions have consistent run identifiers.

## 8. Examiner Agent Validation

The examiner workflow should be tested using the following scenarios:

| Scenario | Expected Behavior |
|---|---|
| Access examination | Retrieve access-related findings |
| Transaction examination | Retrieve transaction-related findings |
| Reporting examination | Retrieve regulatory reporting findings |
| Invalid domain | Return a controlled response |
| Empty reporting period | Handle unavailable records safely |
| Missing policy context | Avoid unsupported policy conclusions |
| High-risk exception | Highlight human review requirements |

The examiner agent must not independently approve or close regulatory findings.

## 9. Risk Scoring Validation

Risk scoring validation focuses on:

- Score completeness.
- Consistent severity handling.
- Risk band assignment.
- Explainable risk factors.
- Recommended remediation priority.
- Human review requirements.
- Scoring version traceability.

The current prototype uses rule-based risk scoring rather than a trained predictive model.

## 10. Evidence and Auditability

Evidence validation should confirm that compliance findings can be traced to:

- Source records.
- Control identifiers.
- Exception identifiers.
- Policy references.
- Execution timestamps.
- Risk assessment results.
- Test run identifiers.
- Remediation recommendations.

Evidence completeness and identifier consistency are required before production adoption.

## 11. Negative Testing

Negative testing scenarios include:

- Missing source records.
- Null mandatory fields.
- Duplicate identifiers.
- Invalid reporting periods.
- Unsupported control domains.
- Missing policy references.
- Empty control populations.
- Missing risk scores.
- Invalid control expressions.
- Inconsistent execution identifiers.

Expected behavior is controlled failure, explicit validation output or an appropriate exception rather than silent data corruption.

## 12. Testing Execution

The primary testing notebook is:

`notebooks/10_testing.ipynb`

The notebook should be executed after the required upstream processing notebooks.

Validation results should be reviewed against the expected outcomes documented in this report.

## 13. Execution Status

| Component | Status |
|---|---|
| Catalog and schema setup | Created |
| Synthetic data generation | Implemented |
| Bronze ingestion | Implemented |
| Silver transformation | Implemented |
| Metadata-driven controls | Implemented |
| Risk scoring | Implemented |
| Evidence assembly | Implemented |
| Policy retrieval | Implemented |
| Examiner agent | Implemented |
| Gold reporting tables | Created |
| Interactive dashboard | Requires final verification |
| Testing notebook | Created |
| Clean-environment integration testing | Requires verification |
| Production performance testing | Not performed |

Implementation status does not imply that every test case has passed.

Actual pass/fail results must be supported by notebook execution outputs.

## 14. Acceptance Criteria

The prototype is considered functionally validated when:

- Required tables are available.
- Configured compliance controls execute successfully.
- Expected synthetic violations are detected.
- Risk scores are populated.
- Evidence is traceable.
- Control counts reconcile.
- Policy retrieval returns relevant context.
- Examiner responses are supported by available data.
- Reporting metrics are consistent.
- Related execution identifiers are consistent.

## 15. Known Limitations

- Testing uses a limited synthetic dataset.
- Production-scale load testing has not been performed.
- Advanced AI retrieval quality requires further evaluation.
- Automated CI/CD testing is a future enhancement.
- End-to-end reproducibility requires final verification.
- Run identifier consistency requires validation.
- Production security and operational controls require additional testing.

## 16. Future Testing Enhancements

- Automated PyTest integration.
- Data quality expectations.
- Regression testing.
- Automated pipeline validation.
- Performance and scalability benchmarking.
- Security and access-control testing.
- Retrieval accuracy evaluation.
- Agent response groundedness evaluation.
- CI/CD quality gates.
- Production monitoring and alerting.

## 17. Conclusion

The testing framework provides a structured approach to validating the Intelligent Compliance Examiner across data ingestion, transformation, compliance controls, risk assessment, evidence assembly, policy retrieval and reporting.

The framework emphasizes explainability, traceability, reproducibility and human oversight.

Production readiness remains subject to additional integration, security, performance and operational validation.

---

**Prepared by:** Jyoti Kansodariya

**Project:** Intelligent Compliance Examiner – AI Platform
