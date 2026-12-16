<p align="center">
  <img src="assets/banner.svg" alt="Awesome Data Integration &amp; ETL Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Category-Data%20Engineering%20%26%20ETL-blue?style=flat-square" alt="Data Engineering & ETL" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Data Integration & ETL

> **The definitive, curated directory of enterprise SaaS platforms and open-source GitHub projects for Data Integration, ETL, ELT, Change Data Capture (CDC), iPaaS, and Data Pipeline Orchestration.**

**Last updated: December 2026**

This repository tracks the top **cloud SaaS data integration platforms** and **open-source ETL/ELT tools** used by data engineers, analytics engineers, and platform architects. These tools extract, cleanse, transform, stream, and load structured and unstructured data across operational databases, enterprise ERPs, SaaS APIs, mainframes, and cloud data warehouses/lakehouses (Snowflake, BigQuery, Databricks, Redshift, ClickHouse) with automated schema management and fault tolerance.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Data Integration Platforms](#️-saas--hosted-data-integration-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🧩 Additional Open-Source Lakehouse, Quality & Lineage Tools](#-additional-open-source-lakehouse-quality--lineage-tools)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Data Integration & ETL market** is estimated at **$14.3B–$21.5B in 2026** (growing at ~9%–12% CAGR, projected to exceed $22B–$33B by 2030–2031), fueled by cloud warehouse modernization, real-time streaming, and AI/LLM data infrastructure demands. The market exhibits a **hybrid structure**: **concentrated at the enterprise top**—where hyperscalers and consolidated giants (Oracle, Informatica, Fivetran/dbt Labs, Boomi, Qlik/Talend) command core Fortune 500 budgets—yet **highly fragmented at the modern edge**, with dozens of agile open-source ELT, real-time CDC, and specialized pipeline tools competing vigorously.

---

## ☁️ SaaS / Hosted Data Integration Platforms

*Sorted by Company Size (Revenue / Valuation, descending).*

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| --- | --- | --- | --- | --- |
| **[Oracle Cloud Infrastructure (OCI) Data Integration](https://oracle.com)** | Fully managed serverless ETL/ELT and data pipeline service offering visual no-code dataflow designers, pushdown SQL execution, and deep Oracle Database/Autonomous Warehouse integration. | ~$67.4B annual revenue (FY26, NYSE: ORCL) | $0.16/hr workspace usage + $0.04/GB data processed + $0.30/execution hr | 30-day free trial with $300 OCI credit; recurring free allowance of 30 Pipeline Operator Execution hours/month per tenant |
| **[Fivetran](https://fivetran.com)** | Managed ELT data movement leader delivering 500+ automated, zero-maintenance connectors syncing SaaS applications, ERPs, and databases into cloud warehouses and lakehouses. | ~$10B+ implied valuation / ~$600M combined ARR (post-dbt Labs merger) | $5/month base charge per standard connection + ~$500/million MAR (Standard tier) | Free Forever plan up to 500,000 MAR/month (3,500 MAR for Activations, 5,000 Monthly Model Runs); plus 14-day free trial on new accounts & new connections |
| **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)** | Enterprise cloud data integration, ETL/ELT, data quality, and master data management suite powering high-volume batch, streaming, and hybrid multi-cloud workloads. | ~$7.5B–$8B enterprise value / ~$1.65B–$1.68B TTM revenue | ~$80,000–$130,000+/year (consumption-based in IPUs; ~$130,000+/year baseline on AWS Marketplace) | 30-day free trial for core modules (CDI, CDQ, API/App Integration) with sandbox/test resource & throughput limits; separate Free Data Loader utility available |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native Integration Platform as a Service (iPaaS) uniting low-code application/data integration, B2B/EDI management, API management, and Rivery ELT pipelines. | ~$4B valuation / $500M+ ARR (Francisco Partners & TPG) | $99/month (Pay-As-You-Go) + ~$0.05 per Boomi Message | 30-day free trial with full evaluation access to core integration, low-code tools, data mapping, and basic API features ($0 upfront) |
| **[Talend Data Fabric (by Qlik)](https://talend.com)** | Unified enterprise data integration, integrity, and governance platform combining visual ETL job design, data quality profiling, and API services. | ~$3B valuation / ~$650M–$750M+ combined Qlik+Talend revenue (Thoma Bravo) | ~$11,000–$12,000+/year (entry-level custom quote; metered by data volume, job executions & duration) | 14-day free trial for Qlik Talend Cloud (time-bound testing access, no credit card required; no permanent free tier) |
| **[Stitch (by Qlik)](https://stitchdata.com)** | Developer-focused cloud ETL service built on the open-source Singer specification for rapidly replicating SaaS and database sources into analytical data warehouses. | Part of Qlik (~$3B valuation / ~$650M–$750M+ revenue; Talend subsidiary) | $100/month (Standard plan, ~5M active rows/month) | 14-day free trial with unlimited rows and access to all integrations (no credit card required; no permanent free tier) |
| **[Matillion Data Productivity Cloud](https://matillion.com)** | Cloud-native ETL/ELT and data transformation platform built specifically for Snowflake, Databricks, Amazon Redshift, and Google BigQuery with AI pipeline generation. | $1.5B valuation / ~$90.1M annual revenue | ~$1,000–$2,000+/month (~$20,000–$35,000+/year; credit-based by task hours, separate warehouse compute) | 14-day free trial with 500 free usage credits (1 credit/task hr orchestration, 3 credits/task hr transformation) |
| **[Airbyte Cloud](https://airbyte.com)** | Hosted edition of the open-source ELT platform featuring 400+ pre-built connectors, AI-assisted Connector Builder, Change Data Capture (CDC), and flat-rate capacity pricing. | $1.5B valuation / ~$15M–$50M+ ARR | $20/month (Standard plan, includes 5 credits; $5 per additional credit) | 14-day free trial with 400 free credits (~100 GB syncs; ends at 14 days or 400 credits, whichever comes first; no credit card required) |
| **[SnapLogic](https://snaplogic.com)** | Generative integration and enterprise ETL/iPaaS platform featuring 700+ pre-built "Snaps" for streaming and batch data pipelines across cloud and on-premise systems. | ~$1B peak valuation ($400M–$550M modeled) / ~$75M–$90M ARR | ~$9,995/year (entry-level estimate; enterprise contracts typically $42,000–$125,000+/year) | No self-service free trial or free tier; guided proof-of-concept (PoC) / demo available via sales |
| **[Hevo Data](https://hevodata.com)** | No-code automated ELT pipeline platform providing 150+ plug-and-play connectors, real-time CDC replication, schema drift resolution, and Python transformations. | ~$400M–$500M+ modeled valuation / ~$45M–$50M+ ARR | $265/month billed annually ($299/month monthly) for Starter plan (5M+ events/month) | Free Forever plan up to 1M events/month (limited connectors, up to 5 users, no live chat); plus 14-day free trial with unlimited events |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Extensible workflow automation platform featuring 400+ pre-built SaaS and database nodes for low-code API integration, webhook ingestion, and operational ETL syncs.

- **[Apache Airflow (`apache/airflow`)](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Industry-standard open-source workflow orchestrator for authoring, scheduling, and monitoring complex batch ETL/ELT DAGs across hybrid cloud environments.

- **[Apache Spark (`apache/spark`)](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Foundational distributed compute engine powering petabyte-scale batch ETL, SQL analytics, and structured streaming across cloud object stores and lakehouses.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Event-driven, declarative YAML workflow orchestrator boasting hundreds of built-in plugins for extracting, transforming, and loading data across databases, cloud storage, and Python/R scripts.

- **[Apache Flink (`apache/flink`)](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Stateful, low-latency distributed stream processing engine for real-time streaming ETL, event-driven applications, and continuous CDC pipelines.

- **[Prefect (`PrefectHQ/prefect`)](https://github.com/PrefectHQ/prefect)** [![GitHub_Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Modern Python-native workflow orchestration platform turning any Python script into a resilient, observable, and scheduled data pipeline.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  The largest open-source ELT data integration platform featuring 350+ community and certified connectors, Docker/Kubernetes deployment, CDC replication, and a low-code Connector Builder.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Asset-centric open-source data orchestrator uniting ETL/ELT pipelines, dbt transformations, data quality checks, and lineage in a single control plane.

- **[Apache DolphinScheduler (`apache/dolphinscheduler`)](https://github.com/apache/dolphinscheduler)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/dolphinscheduler?style=social&color=white)](https://github.com/apache/dolphinscheduler/stargazers)  
  Distributed, decentralized visual DAG workflow scheduler designed for enterprise big data ETL, Spark/Flink jobs, and multi-tenant cloud-native orchestration.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  The industry-standard open-source ELT transformation CLI enabling analytics engineers to build modular SQL pipelines, automated data tests, and version-controlled DAG lineage.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Distributed open-source Change Data Capture (CDC) platform streaming real-time row-level database changes from PostgreSQL, MySQL, MongoDB, Oracle, and SQL Server into Kafka and data lakes.

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com/apache/seatunnel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  High-performance, distributed open-source data integration engine supporting unified batch and streaming ETL across 100+ databases, message queues, and lakehouse formats.

- **[Mage (`mage-ai/mage-ai`)](https://github.com/mage-ai/mage-ai)** [![GitHub_Stars](https://img.shields.io/github/stars/mage-ai/mage-ai?style=social&color=white)](https://github.com/mage-ai/mage-ai/stargazers)  
  Modern hybrid notebook-style open-source data pipeline tool for building, running, and orchestrating Python, SQL, and R ETL/ELT workflows.

- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Declarative, stateless stream processor written in Go (formerly Benthos) with Bloblang mapping for connecting, transforming, and routing high-volume events across Kafka, S3, HTTP, and SQL databases.

- **[Pentaho Data Integration / Kettle (`pentaho/pentaho-kettle`)](https://github.com/pentaho/pentaho-kettle)** [![GitHub_Stars](https://img.shields.io/github/stars/pentaho/pentaho-kettle?style=social&color=white)](https://github.com/pentaho/pentaho-kettle/stargazers)  
  Classic, widely deployed open-source graphical ETL engine offering rich step-based transformations, database lookups, and enterprise batch job scheduling.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com/cloudquery/cloudquery)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers)  
  High-performance open-source ELT framework written in Go using Apache Arrow to sync cloud infrastructure APIs (AWS, GCP, Azure, Kubernetes, SaaS) into SQL databases and data lakes.

- **[Apache NiFi (`apache/nifi`)](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Enterprise-grade visual dataflow and ETL platform automating high-throughput routing, transformation, protocol mediation, data provenance, and backpressure across edge and cloud.

- **[dlt (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Pythonic, lightweight open-source data ingestion library embedding directly into Python scripts, Airflow, or Dagster with automatic schema inference, normalization, and incremental state.

- **[SQLMesh (`TobikoData/sqlmesh`)](https://github.com/TobikoData/sqlmesh)** [![GitHub_Stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Next-generation open-source data transformation framework featuring multi-dialect SQL transpilation, Virtual Data Environments, and automated column-level lineage.

- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com/PeerDB-io/peerdb)** [![GitHub_Stars](https://img.shields.io/github/stars/PeerDB-io/peerdb?style=social&color=white)](https://github.com/PeerDB-io/peerdb/stargazers)  
  Purpose-built open-source PostgreSQL-to-data-warehouse CDC replication engine delivering ultra-fast initial loads and low-latency streaming into ClickHouse, BigQuery, Snowflake, and S3.

- **[Meltano (`meltano/meltano`)](https://github.com/meltano/meltano)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  GitOps-native open-source ELT and data pipeline hub orchestrating hundreds of Singer taps/targets, dbt transformations, and Great Expectations validations in version control.

- **[Bruin (`bruin-data/bruin`)](https://github.com/bruin-data/bruin)** [![GitHub_Stars](https://img.shields.io/github/stars/bruin-data/bruin?style=social&color=white)](https://github.com/bruin-data/bruin/stargazers)  
  All-in-one open-source CLI data pipeline tool combining ingestr-powered data ingestion, SQL/Python transformations, and built-in data quality checks.

- **[Embulk (`embulk/embulk`)](https://github.com/embulk/embulk)** [![GitHub_Stars](https://img.shields.io/github/stars/embulk/embulk?style=social&color=white)](https://github.com/embulk/embulk/stargazers)  
  Open-source parallel bulk data loader designed to transfer records reliably between relational databases, cloud object storages, and file formats with plugin extensibility.

- **[Apache Hop (`apache/hop`)](https://github.com/apache/hop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Metadata-driven, visual open-source data orchestration and ETL platform (modern successor to Pentaho Kettle) featuring hundreds of drag-and-drop input, transform, and output plugins.

- **[Sling (`slingdata-io/sling-cli`)](https://github.com/slingdata-io/sling-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/slingdata-io/sling-cli?style=social&color=white)](https://github.com/slingdata-io/sling-cli/stargazers)  
  Fast, lightweight CLI & Python library for moving data between databases, cloud storage (S3, GCS, Azure), and local files with minimal configuration.

---

## 🧩 Additional Open-Source Lakehouse, Quality & Lineage Tools

- **Apache Iceberg** & **Delta Lake** — Open ACID lakehouse table formats supporting schema evolution, partition evolution, and CDC upserts.
- **Great Expectations** & **Soda Core** — Automated ETL data quality validation and circuit-breaking gates.
- **OpenLineage** & **Marquez** — Open standards and metadata servers for capturing end-to-end dataset and column lineage across ETL jobs.
- **DuckDB** & **Polars** — Ultra-fast single-node Python/SQL ETL processing over Parquet, CSV, and JSON files.
- **Talend Open Studio Community Forks & Singer Taps** — Community-maintained open-source connectors for legacy ERPs and niche SaaS APIs.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update SaaS platforms or open-source ETL/ELT projects. Please keep descriptions factual, include official links, and follow the existing formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Integration-ETL&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Integration-ETL&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Data Integration & ETL**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own data engineering stack
- 📢 **Share** it with your data engineering & analytics teams
- ☕ **Buy me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
