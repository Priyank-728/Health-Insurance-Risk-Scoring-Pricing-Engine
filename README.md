# Health-Insurance-Risk-Scoring-Pricing-Engine
This project implements a fully SQL-driven workflow for transforming raw health insurance data into an interpretable, rules-based pricing engine.
# **SQL-Driven Health Insurance Risk Scoring & Pricing Engine**

*Comprehensive SQL analytics pipeline completed as part of the Google Data Analytics Professional Certificate.*

---

## **Project Summary**

This project implements a fully SQL-driven workflow for transforming raw health insurance data into an interpretable, rules-based pricing engine.
Every transformation—cleaning, feature engineering, validation, risk scoring, and premium assignment—is built directly inside PostgreSQL using structured, modular SQL files.

The repository demonstrates production-style data modelling, reproducibility, and query-intensive design suitable for analytics engineering and data analyst roles.

---

## **Objectives**

* Build a multi-layer SQL pipeline (raw → staging → features → analytics).
* Clean and standardize customer data using SQL transformations.
* Engineer categorical and numerical features (age groups, BMI buckets, smoker flags).
* Design a transparent, rule-based health risk scoring system in SQL.
* Map risk scores into premium pricing bands.
* Expose an analytics-ready SQL view for BI tools such as Tableau.
* Maintain reproducibility through sequenced SQL files.

---

## **Repository Structure**

```
insurance-pricing-engine/
│
├── README.md
│
├── data/
│   └── insurance.csv                  # optional public dataset sample
│
├── sql/
│   ├── 01_create_raw.sql              # defines raw table schema
│   ├── 02_stage.sql                   # cleans + standardizes raw data
│   ├── 03_features.sql                # engineered features
│   ├── 04_views.sql                   # analytics view
│   ├── 05_checks.sql                  # QA queries
│   ├── 06_risk_score.sql              # planned risk scoring logic
│   ├── 07_pricing_rules.sql           # planned premium mapping
│   └── 08_analytics_queries.sql       # advanced analytical SQL
│
└── docs/
    ├── data_flow.md                   # pipeline documentation
    └── table_definitions.md           # schema-level definitions
```

---

## **Pipeline Architecture**

### **1. Raw Layer (`insurance_raw`)**

* CSV imported in original form.
* No transformations applied.
* Serves as a permanent record of input data.

### **2. Staging Layer (`insurance_stage`)**

* Text normalization (lowercasing, trimming).
* Numeric type casting and null handling.
* Boolean conversion for smoker.
* Addition of surrogate primary key (`id`).
* Ensures clean, consistent, analysis-ready records.

### **3. Feature Layer (`insurance_features`)**

Feature engineering performed exclusively with SQL CASE logic:

* Age categories
* BMI classification
* Smoker indicator flag
* Children count feature
* Preserves interpretability for pricing logic

### **4. Risk Scoring Layer (upcoming)**

A rules-based scoring engine will assign risk points based on:

* Age group
* BMI bucket
* Smoking status
* Family load
  Purpose: create a transparent, auditable risk quantification framework.

### **5. Pricing Layer (upcoming)**

Maps total risk score into premium bands:

* Low
* Standard
* High
* Critical
  Executed using SQL CASE statements for full traceability.

### **6. Analytics View (`vw_insurance_analytics`)**

A consolidated view exposing the final enriched dataset for dashboards.
Tableau or BI tools read directly from this view.

---

## **Example Analytical Outputs**

* Customer distribution by age group, BMI bucket, and smoker status
* Feature-based segmentation and summary statistics
* Deviation of actual charges from segment averages
* Region-based comparisons (if extended)
* Pricing band distributions (after scoring module is added)

---

## **How to Run**

1. Set up a PostgreSQL database.
2. Execute the SQL scripts in the following order using pgAdmin or psql:

   * `01_create_raw.sql`
   * load CSV into `insurance_raw`
   * `02_stage.sql`
   * `03_features.sql`
   * `04_views.sql`
   * `05_checks.sql`
3. Connect Tableau to PostgreSQL.
4. Build dashboards using the `vw_insurance_analytics` view.

---

## **Skills Demonstrated**

* Advanced SQL (CTEs, CASE logic, transformations, data modelling)
* ETL pipeline design
* Feature engineering for analytical models
* Data quality validation
* Reproducible project organization
* BI-ready dataset publishing
* Insurance sector domain interpretation

---

## **Dataset**

Publicly used health insurance dataset containing:

* age
* sex
* BMI
* number of children
* smoker status
* region
* medical charges

Dataset included for demonstration; no sensitive data is used.

---

## **Future Enhancements**

* Full scoring engine and pricing module
* Window-function-based variance analysis
* Outlier and anomaly detection
* Segmentation using rule logic and statistical thresholds
* Dashboard publication via Tableau Public
* Automated audit logging for rule changes

---

## **Project Status**

Core ETL and feature engineering complete.
Risk scoring and pricing logic under development.

---
