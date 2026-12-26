# Awesome-Financial-ERP-Analytics

# Awesome-Financial-ERP-Analytics

# Top Financial & ERP Analytics Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on ERP & General Ledger Analytics, Multi-Entity Consolidation & Close Intelligence, Universal Semantic Metric Layers, Lakehouse & In-Memory OLAP Engines, BI-as-Code & Self-Service Dashboards*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial & ERP Analytics**. These analytics suites, semantic metric engines, ELT connectors, and columnar OLAP databases unify ERP financials (GL, AP/AR, Procurement, Inventory, Payroll) with CRM and billing telemetry—delivering real-time P&L, Balance Sheet, Cash Flow, working capital, budget-vs-actual variance, and multi-subsidiary consolidation intelligence.

**Examples** include Oracle Fusion ERP Analytics, Workday Prism Analytics, BlackLine, Planful, Anaplan, OneStream, Cube Cloud, Mosaic (HiBob FP&A), Jirav, and Incorta (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, enterprise BI & ERP analytics platforms (Apache Superset, Metabase, Frappe Insights, Lightdash, Evidence), universal semantic layers & SQL transformation frameworks (Cube, dbt Core, MetricFlow, Wren AI), high-speed OLAP & direct-query lakehouse engines (ClickHouse, StarRocks, DuckDB, Trino), and open-source ERP suites with native financial analytics (ERPNext, Odoo Community) — ideal for CFOs, ERP architects, FP&A leaders, financial controllers, and analytics engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Fusion ERP Analytics](https://oracle.com)**  
  Pre-built cloud financial and ERP analytics application built on Oracle Analytics Cloud featuring pre-packaged General Ledger, Payables, Receivables, Procurement, and Project KPIs.

- **[Workday Prism Analytics](https://workday.com)**  
  Self-service enterprise data hub and analytics platform uniting external ERP, POS, and operational datasets directly with Workday Financial Management and HCM data under one security model.

- **[BlackLine](https://blackline.com)**  
  Market-leading financial close and account reconciliation SaaS offering real-time close progress analytics, high-volume transaction matching, and balance sheet risk intelligence.

- **[Planful](https://planful.com)**  
  Cloud Financial Performance Management (FPM) platform automating financial consolidation, rolling forecasts, cash-flow analytics, and executive management reporting.

- **[Anaplan](https://anaplan.com)**  
  Cloud-native Connected Planning platform powered by the in-memory Hyperblock engine linking financial, supply chain, workforce, and sales capacity analytics in real time.

- **[OneStream](https://onestream.com)**  
  Unified Corporate Performance Management (CPM) platform built on Extensible Dimensionality uniting financial consolidation, close management, planning, and embedded financial analytics.

- **[Cube Cloud](https://cube.dev)**  
  Universal semantic layer and FP&A analytics hub featuring native Excel and Google Sheets add-ins (`Cube for Excel`) that sync governed ERP warehouse metrics bi-directionally.

- **[Mosaic (Strategic Finance / HiBob FP&A)](https://mosaic.tech)**  
  Strategic finance analytics platform connecting ERP, CRM, HRIS, and billing data in real time to automate SaaS metrics, headcount analytics, and dynamic cash-flow forecasting.

- **[Jirav](https://jirav.com)**  
  All-in-one FP&A and financial analytics software built for SMBs and mid-market firms uniting driver-based financial modeling, workforce planning, and executive KPI scorecards.

- **[Incorta](https://incorta.com)**  
  Direct Data Platform engineered for complex ERP analytics (Oracle EBS, SAP, NetSuite, Salesforce) using Direct Data Mapping to query unflattened operational tables at in-memory speed without star-schema ETL.

## Open-Source GitHub Projects

- **[Apache Superset (`apache/superset`)](https://github.com)**  
  Flagship enterprise-grade open-source Business Intelligence and ERP analytics platform offering 40+ visualization types, SQL Lab, RBAC/row-level security, scheduled reports, and high-concurrency caching.

- **[Metabase (`metabase/metabase`)](https://github.com)**  
  User-friendly open-source BI and analytics platform empowering finance and operations teams to build drill-down P&L, cash-flow, and inventory dashboards with automated email/Slack digests.

- **[Frappe Insights (`frappe/insights`)](https://github.com)**  
  Modern open-source BI and visual query builder pairing natively with `ERPNext` and SQL databases to build drill-down Trial Balance, aging receivable/payable, and margin dashboards.

- **[Cube (`cube-js/cube`)](https://github.com)**  
  Leading open-source universal semantic layer and headless BI engine providing centralized ERP financial KPI definitions, pre-aggregations, entity-level row security, and SQL/REST/GraphQL APIs.

- **[dbt Core (`dbt-labs/dbt-core`) & MetricFlow (`dbt-labs/metricflow`)](https://github.com)**  
  Industry-standard open-source SQL transformation and semantic metric frameworks codifying GAAP/IFRS Chart of Accounts rollups, intercompany eliminations, FX conversions, and working-capital KPIs in Git.

- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  
  Innovative open-source Business Intelligence-as-Code framework building interactive, audit-ready financial management packs and board reports using Markdown and SQL over DuckDB, PostgreSQL, or Snowflake.

- **[Lightdash (`lightdash/lightdash`)](https://github.com)**  
  Modern open-source Looker alternative built natively on `dbt`—exposing governed `dbt` semantic models, dimensions, and financial metrics as self-service BI explorations.

- **[ERPNext (`frappe/erpnext`) & Odoo Community Edition (`odoo/odoo`)](https://github.com)**  
  Flagship open-source enterprise ERP suites offering built-in multi-company General Ledger analytics, Trial Balance, P&L, Balance Sheet, Cash Flow, cost-center variance, and live spreadsheet formulas.

- **[StarRocks (`StarRocks/starrocks`) & Apache Doris (`apache/doris`)](https://github.com)**  
  Next-generation open-source vectorized MPP analytical engines delivering Incorta-style sub-second multi-table joins directly over unflattened ERP fact/dimension tables and Apache Iceberg lakes.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  Blazing-fast open-source column-oriented OLAP database capable of aggregating billions of General Ledger journal lines, order items, and billing events in milliseconds.

- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  
  Ultra-fast open-source in-process analytical SQL database powering zero-ops financial analytics across PostgreSQL, MySQL, S3 Parquet extracts, and `.xlsx` trial balances.

- **[Trino (`trinodb/trino`)](https://github.com)**  
  Leading open-source distributed MPP SQL query engine federating live queries across heterogeneous ERP databases (Oracle, SQL Server, PostgreSQL, MySQL) and cloud data lakes in a single query.

- **[Airbyte (`airbytehq/airbyte`) & dlt (`dlt-hub/dlt`)](https://github.com)**  
  Premier open-source ELT data ingestion platforms automatically extracting General Ledger, AP/AR, and order records from NetSuite, SAP, Xero, QuickBooks, Stripe, and Salesforce into analytical warehouses.

- **[Debezium (`debezium/debezium`) & PeerDB (`PeerDB-io/peerdb`)](https://github.com)**  
  High-throughput open-source Change Data Capture (CDC) engines streaming real-time row-level ERP database mutations into ClickHouse, StarRocks, Kafka, or Iceberg for near-real-time financial reporting.

- **[Wren AI (`Canner/WrenAI`)](https://github.com)**  
  Open-source Generative BI (GenBI) engine centered on a semantic Modeling Definition Language (MDL) enabling CFOs and controllers to query ERP financial databases in plain English with verifiable SQL.

- **[Grist (`gristlabs/grist-core`) & xlwings (`xlwings/xlwings`)](https://github.com)**  
  Modern open-source relational spreadsheet-database hybrid and Python-Excel bridge empowering FP&A teams to build scenario models and live ERP-connected Excel workbooks.

- **[Rill Data (`rilldata/rill`)](https://github.com)**  
  Fast open-source operational BI tool powered by DuckDB and ClickHouse delivering sub-second interactive dimensional slice-and-dice exploration over ERP revenue and spend streams.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com)**  
  Industry-standard open-source data quality framework enforcing automated financial reconciliation gates (`SUM(debits) == SUM(credits)`, balanced trial balances) before dashboards refresh.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com)**  
  Unified open-source metadata catalog, business glossary, and column-level lineage platform proving end-to-end audit provenance from raw ERP tables to executive financial KPIs.

- **[n8n (`n8n-io/n8n`)](https://github.com)**
