<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Financial &amp; ERP Analytics Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-ERP-Analytics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Financial-ERP-Analytics?style=flat-square&color=gold" alt="GitHub Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-ERP-Analytics/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💰 Awesome Financial & ERP Analytics

**Curated List of Top SaaS/Commercial Platforms & Open-Source GitHub Projects for Financial & ERP Analytics**  
*Focused on ERP & General Ledger (GL) Analytics, Multi-Entity Consolidation & Close Intelligence, Universal Semantic Metric Layers, Lakehouse & In-Memory OLAP Engines, and BI-as-Code & Self-Service Dashboards.*

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial & ERP Analytics**. These analytics suites, semantic metric engines, ELT connectors, and columnar OLAP databases unify ERP financials (GL, AP/AR, Procurement, Inventory, Payroll) with CRM and billing telemetry—delivering real-time P&L, Balance Sheet, Cash Flow, working capital, budget-vs-actual variance, and multi-subsidiary consolidation intelligence.

> **Who is this for?** CFOs, VP of Finance, FP&A leaders, financial controllers, ERP architects, and analytics engineers evaluating modern financial reporting, close automation, and self-hosted BI stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Financial & ERP Analytics** market (spanning Enterprise Performance Management, FP&A, and Financial Close Automation) is estimated at **$15B–$20B+ annually** and growing at **10%–14% CAGR**, driven by cloud ERP migrations, real-time cash-flow visibility, and AI-assisted forecasting. The sector is **moderately concentrated at the enterprise tier**—where mega-suites like Oracle, Workday, Anaplan, and OneStream capture the majority of Fortune 500 budgets—while remaining **highly fragmented in the mid-market and open-source ecosystem** across specialized FP&A, semantic layer, and OLAP tooling.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle Fusion ERP Analytics](https://oracle.com)** | Pre-built cloud financial and ERP analytics application built on Oracle Analytics Cloud featuring pre-packaged General Ledger, Payables, Receivables, Procurement, and Project KPIs. | From ~$175–$625/user/month (core Fusion Cloud ERP modules; analytics licensed separately) | No self-serve free tier; 10-day guided *AI & Analytics Innovation Sprint* for existing customers (up to 10 prebuilt metrics, 10 users) | ~$67.36B FY26 revenue |
| **[Workday Prism Analytics](https://workday.com)** | Self-service enterprise data hub and analytics platform uniting external ERP, POS, and operational datasets directly with Workday Financial Management and HCM data under one security model. | Enterprise add-on module; custom quote based on worker count & data volume (avg. ~18% negotiated discount off list) | No free tier or public free trial; requires an active enterprise contract & provisioned sandbox | ~$9.55B FY26 revenue ($45B–$55B market cap) |
| **[Anaplan](https://anaplan.com)** | Cloud-native Connected Planning platform powered by the in-memory Hyperblock engine linking financial, supply chain, workforce, and sales capacity analytics in real time. | From ~$30,000–$50,000/year (entry-level team/use case; median ~$100,000–$115,000/year) | No public commercial free trial; temporary workspace trials only via *Anaplan Academy* L1/L2 certification | $1B+ ARR ($11B buyout valuation) |
| **[BlackLine](https://blackline.com)** | Market-leading financial close and account reconciliation SaaS offering real-time close progress analytics, high-volume transaction matching, and balance sheet risk intelligence. | From ~$17,500/year (entry-level; median ~$34,000–$77,000+/year; setup $40k–$120k+) | No free tier or free trial; evaluation via scheduled sales demo and custom PoC only | ~$747M TTM revenue ($1.41B market cap) |
| **[OneStream](https://onestream.com)** | Unified Corporate Performance Management (CPM) platform built on Extensible Dimensionality uniting financial consolidation, close management, planning, and embedded financial analytics. | From ~$50,000–$100,000/year (entry-level; typical enterprise $150,000–$300,000+/year) | No free tier or free trial; access via scheduled demo and guided PoC only | ~$602M FY25 revenue ($6.4B acquisition valuation) |
| **[Planful](https://planful.com)** | Cloud Financial Performance Management (FPM) platform automating financial consolidation, rolling forecasts, cash-flow analytics, and executive management reporting. | From ~$15,000–$19,000/year (entry-level; median ~$42,700/year) | No free tier or free trial; evaluation via scheduled product demo and custom scoping only | ~$140M–$145M est. annual revenue (PE-backed) |
| **[Incorta](https://incorta.com)** | Direct Data Platform engineered for complex ERP analytics (Oracle EBS, SAP, NetSuite, Salesforce) using Direct Data Mapping to query unflattened operational tables at in-memory speed without star-schema ETL. | From ~$100,000–$300,000+/year (base cloud production environment) | Targeted event/rollout trials (e.g., 20,000 free Incorta credits); otherwise demo/PoC via sales | ~$30M–$57M est. ARR (~$500M est. valuation) |
| **[Mosaic (HiBob FP&A)](https://mosaic.tech)** | Strategic finance analytics platform connecting ERP, CRM, HRIS, and billing data in real time to automate SaaS metrics, headcount analytics, and dynamic cash-flow forecasting. | Sold as *Bob Finance* via HiBob; custom quote based on headcount & HR/Finance bundle | No free tier or self-serve free trial; requires sales demo and scoping | Private (acquired by HiBob Feb 2025) |
| **[Cube Cloud](https://cube.dev)** | Universal semantic layer and FP&A analytics hub featuring native Excel and Google Sheets add-ins (`Cube for Excel`) that sync governed ERP warehouse metrics bi-directionally. | Starter from $40/dev/month + ~$0.10/CCU ($99/month minimum); Premium $80/dev/month | Free forever tier: $0 for up to 2 single-instance deployments, 1,000 queries/day, 1 API instance, 2 Cube Store workers | ~$7.9M est. ARR ($46.7M raised) |
| **[Jirav](https://jirav.com)** | All-in-one FP&A and financial analytics software built for SMBs and mid-market firms uniting driver-based financial modeling, workforce planning, and executive KPI scorecards. | Direct Starter from ~$10,000/year (Pro ~$15,000/year); Accounting firms from $50/month | No free tier or self-serve free trial; requires guided demo and onboarding | Multi-million est. ARR ($33.6M raised) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub stars (descending).

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code workflow automation platform connecting ERP APIs (NetSuite, SAP, Odoo, Stripe) to data warehouses, Slack close alerts, and automated invoice/reconciliation pipelines.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Flagship enterprise-grade open-source Business Intelligence and ERP analytics platform offering 40+ visualization types, SQL Lab, RBAC/row-level security, scheduled reports, and high-concurrency caching.

- **[Odoo Community Edition (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source ERP suite with integrated accounting, invoicing, inventory, and operational financial reporting dashboards.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  High-speed columnar OLAP database engine powering real-time sub-second aggregations over billions of general ledger, billing, and ERP transaction rows.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  User-friendly open-source BI and analytics platform empowering finance and operations teams to build drill-down P&L, cash-flow, and inventory dashboards with automated email/Slack digests.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  In-process analytical SQL database ideal for local financial modeling, Parquet/CSV ledger reconciliation, and embedded BI-as-code workflows.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![GitHub stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Flagship open-source enterprise ERP suite offering built-in multi-company General Ledger analytics, Trial Balance, P&L, Balance Sheet, Cash Flow, cost-center variance, and live spreadsheet formulas.

- **[Redash (`getredash/redash`)](https://github.com/getredash/redash)** [![GitHub stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers)  
  Lightweight open-source SQL query and dashboarding tool for finance and ops teams to query ERP databases and share scheduled KPI reports.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Leading open-source universal semantic layer and headless BI engine providing centralized ERP financial KPI definitions, pre-aggregations, entity-level row security, and SQL/REST/GraphQL APIs.

- **[Wren AI (`Canner/WrenAI`)](https://github.com/Canner/WrenAI)** [![GitHub stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
  Open-source GenBI (Generative BI) and semantic layer agent enabling finance teams to ask natural-language questions over ERP and warehouse schemas with governed SQL.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com/open-metadata/OpenMetadata)** [![GitHub stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata catalog, business glossary, and column-level lineage platform proving end-to-end audit provenance from raw ERP tables to executive financial KPIs.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source SQL transformation framework codifying GAAP/IFRS Chart of Accounts rollups, intercompany eliminations, FX conversions, and working-capital KPIs in Git.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine enabling federated analytics across disparate ERP databases, data lakes, and operational stores without moving data.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation MPP lakehouse OLAP engine delivering real-time multi-table joins for unflattened ERP schemas and high-concurrency executive dashboards.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com/great-expectations/great_expectations)** [![GitHub stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Industry-standard open-source data quality framework enforcing automated financial reconciliation gates (`SUM(debits) == SUM(credits)`, balanced trial balances) before dashboards refresh.

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Innovative open-source Business Intelligence-as-Code framework building interactive, audit-ready financial management packs and board reports using Markdown and SQL over DuckDB, PostgreSQL, or Snowflake.

- **[Lightdash (`lightdash/lightdash`)](https://github.com/lightdash/lightdash)** [![GitHub stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  Modern open-source Looker alternative built natively on `dbt`—exposing governed `dbt` semantic models, dimensions, and financial metrics as self-service BI explorations.

- **[Rill Data (`rilldata/rill`)](https://github.com/rilldata/rill)** [![GitHub stars](https://img.shields.io/github/stars/rilldata/rill?style=social&color=white)](https://github.com/rilldata/rill/stargazers)  
  Fast open-source operational BI tool powered by DuckDB and ClickHouse delivering sub-second interactive dimensional slice-and-dice exploration over ERP revenue and spend streams.

- **[Frappe Insights (`frappe/insights`)](https://github.com/frappe/insights)** [![GitHub stars](https://img.shields.io/github/stars/frappe/insights?style=social&color=white)](https://github.com/frappe/insights/stargazers)  
  Modern open-source BI and visual query builder pairing natively with `ERPNext` and SQL databases to build drill-down Trial Balance, aging receivable/payable, and margin dashboards.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Financial-ERP-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Financial-ERP-Analytics&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Financial & ERP Analytics**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your finance, FP&A, and data engineering network

☕ **Buy me a coffee / Sponsor my work:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
