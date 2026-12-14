Noodles Crypto Analytics

An end-to-end cryptocurrency data engineering and business intelligence solution built to ingest raw market data, transform and validate it through a Python ETL pipeline into a dimensional warehouse (NoodlesDW), and surface actionable market insights in Power BI.

Project Overview

Cryptocurrency markets generate high-frequency, noisy data across multiple assets and timeframes. This project turns raw crypto market records into clean, reliable analytics by combining:

* Automated ETL & Data Cleaning: Python (pandas) scripts that standardize schemas, handle missing or anomalous records, and run automated data quality checks.
* Dimensional Data Warehousing: A structured NoodlesDW star-schema database designed for fast analytical querying across assets, dates, and market metrics.
* Interactive Business Intelligence: Power BI dashboards tracking price trends, trading volume, volatility, and portfolio/market performance.
* Operational & End-User Documentation: Complete technical runbooks, data dictionaries, and dashboard guides for maintainability and handover.

Repository Structure

noodles-crypto-analytics/
├── README.md # Project overview and repository guide
└── docs/
├── architecture-diagram.png # End-to-end data pipeline and warehouse architecture
├── data-dictionary.xlsx # Table schemas, column definitions, and business rules
├── technical-runbook.md # ETL operations, NoodlesDW setup, monitoring, and troubleshooting
├── user-guide.md # Power BI dashboard navigation and metric definitions
├── demo-presentation.pptx # 12-slide executive summary and technical walkthrough
├── final-checklist.md # Project completion and QA verification checklist
└── screenshots/ # Dashboard, ETL validation, and model screenshots

Architecture & Tech Stack

* Data Processing & QA: Python (pandas), Jupyter Notebook
* Data Warehouse: MySQL (NoodlesDW dimensional star schema)
* Visualization & Reporting: Microsoft Power BI
* Documentation & Design: Markdown, Excel, draw.io

Getting Started

1. Explore the Architecture & Schema
* Review docs/architecture-diagram.png for a visual overview of data flow from ingestion to Power BI.
* Check docs/data-dictionary.xlsx for table relationships, field types, and calculation rules.


2. Run & Maintain the Pipeline

Follow docs/technical-runbook.md for database setup, manual/scheduled ETL execution, log monitoring, and troubleshooting steps.


3. Explore the Dashboards

Open docs/user-guide.md for step-by-step instructions on filtering and interpreting the Power BI reports.

View docs/demo-presentation.pptx for a concise walkthrough of the pipeline, data validation results, and key insights.



Repository Link

GitHub: [https://github.com/Victoria-cloud623/noodles-crypto-analytics](https://www.google.com/search?q=https://github.com/Victoria-cloud623/noodles-crypto-analytics)

Author

Victoria M
