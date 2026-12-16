# Awesome-Data-Integration-ETL

## Top Data Integration & ETL Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Enterprise ETL / ELT Pipelines, Visual Dataflow Orchestration, Change Data Capture (CDC), iPaaS Enterprise Integration & Warehouse Transformation Engines*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Integration & ETL**. These tools extract, cleanse, transform, stream, and load structured and unstructured data across operational databases, enterprise ERPs, SaaS APIs, mainframes, and cloud data warehouses/lakehouses with automated schema management and fault tolerance.



**Examples** include Oracle Data Integration (ODI / OCI Data Integration), Fivetran, Airbyte Cloud, Informatica Intelligent Data Management Cloud (IDMC), Talend (Qlik), Matillion, Stitch, Boomi, SnapLogic, and Hevo Data (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source ELT & connector platforms (`Airbyte`, `Meltano`, `dlt`, `Apache SeaTunnel`), visual enterprise ETL & dataflow designers (`Apache Hop`, `Apache NiFi`, `Pentaho Kettle`, `Talend Open Studio Forks`), SQL transformation & CDC engines (`dbt Core`, `SQLMesh`, `Debezium`, `PeerDB`), and distributed data processing & orchestration (`Apache Spark`, `Apache Flink`, `Apache Airflow`, `Dagster`, `Kestra`) — ideal for data engineers, integration architects, and platform teams building sovereign ETL/ELT stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| --- | --- | --- | --- |
| **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)** | Enterprise cloud data integration, ETL/ELT, data quality, and master data management suite powering high-volume batch, streaming, and hybrid multi-cloud workloads. | ~$80,000–$130,000+/year (consumption-based in IPUs; ~$130,000+/year baseline on AWS Marketplace) | 30-day free trial for core modules (CDI, CDQ, API/App Integration) with sandbox/test resource & throughput limits; separate Free Data Loader utility available |
| **[Oracle Cloud Infrastructure (OCI) Data Integration](https://oracle.com)** | Fully managed serverless ETL/ELT and data pipeline service offering visual no-code dataflow designers, pushdown SQL execution, and deep Oracle Database/Autonomous Warehouse integration. | $0.16/hr workspace usage + $0.04/GB data processed + $0.30/execution hr | 30-day free trial with $300 OCI credit; recurring free allowance of 30 Pipeline Operator Execution hours/month per tenant |
| **[Fivetran](https://fivetran.com)** | Managed ELT data movement leader delivering 500+ automated, zero-maintenance connectors syncing SaaS applications, ERPs, and databases into cloud warehouses and lakehouses. | $5/month base charge per standard connection + ~$500/million MAR (Standard tier) | Free Forever plan up to 500,000 MAR/month (3,500 MAR for Activations, 5,000 Monthly Model Runs); plus 14-day free trial on new accounts & new connections |
| **[Airbyte Cloud](https://airbyte.com)** | Hosted edition of the open-source ELT platform featuring 400+ pre-built connectors, AI-assisted Connector Builder, Change Data Capture (CDC), and flat-rate capacity pricing. | $20/month (Standard plan, includes 5 credits; $5 per additional credit) | 14-day free trial with 400 free credits (~100 GB syncs; ends at 14 days or 400 credits, whichever comes first; no credit card required) |
| **[Talend Data Fabric (by Qlik)](https://talend.com)** | Unified enterprise data integration, integrity, and governance platform combining visual ETL job design, data quality profiling, and API services. | ~$11,000–$12,000+/year (entry-level custom quote; metered by data volume, job executions & duration) | 14-day free trial for Qlik Talend Cloud (time-bound testing access, no credit card required; no permanent free tier) |
| **[Matillion Data Productivity Cloud](https://matillion.com)** | Cloud-native ETL/ELT and data transformation platform built specifically for Snowflake, Databricks, Amazon Redshift, and Google BigQuery with AI pipeline generation. | ~$1,000–$2,000+/month (~$20,000–$35,000+/year; credit-based by task hours, separate warehouse compute) | 14-day free trial with 500 free usage credits (1 credit/task hr orchestration, 3 credits/task hr transformation) |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native Integration Platform as a Service (iPaaS) uniting low-code application/data integration, B2B/EDI management, API management, and Rivery ELT pipelines. | $99/month (Pay-As-You-Go) + ~$0.05 per Boomi Message | 30-day free trial with full evaluation access to core integration, low-code tools, data mapping, and basic API features ($0 upfront) |
| **[SnapLogic](https://snaplogic.com)** | Generative integration and enterprise ETL/iPaaS platform featuring 700+ pre-built "Snaps" for streaming and batch data pipelines across cloud and on-premise systems. | ~$9,995/year (entry-level estimate; enterprise contracts typically $42,000–$125,000+/year) | No self-service free trial or free tier; guided proof-of-concept (PoC) / demo available via sales |
| **[Hevo Data](https://hevodata.com)** | No-code automated ELT pipeline platform providing 150+ plug-and-play connectors, real-time CDC replication, schema drift resolution, and Python transformations. | $265/month billed annually ($299/month monthly) for Starter plan (5M+ events/month) | Free Forever plan up to 1M events/month (limited connectors, up to 5 users, no live chat); plus 14-day free trial with unlimited events |
| **[Stitch (by Qlik)](https://stitchdata.com)** | Developer-focused cloud ETL service built on the open-source Singer specification for rapidly replicating SaaS and database sources into analytical data warehouses. | $100/month (Standard plan, ~5M active rows/month) | 14-day free trial with unlimited rows and access to all integrations (no credit card required; no permanent free tier) |



## Open-Source GitHub Projects



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  The largest open-source ELT data integration platform featuring 350+ community and certified connectors, Docker/Kubernetes deployment, CDC replication, and a low-code Connector Builder.



- **[Apache NiFi](https://github.com)**  

  Enterprise-grade visual dataflow and ETL platform automating high-throughput routing, transformation, protocol mediation, data provenance, and backpressure across edge and cloud.



- **[Apache Hop](https://github.com)**  

  Metadata-driven, visual open-source data orchestration and ETL platform (modern successor to Pentaho Kettle) featuring hundreds of drag-and-drop input, transform, and output plugins.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  The industry-standard open-source ELT transformation CLI enabling analytics engineers to build modular SQL pipelines, automated data tests, and version-controlled DAG lineage.



- **[dlt (data load tool)](https://github.com)**  

  Pythonic, lightweight open-source data ingestion library embedding directly into Python scripts, Airflow, or Dagster with automatic schema inference, normalization, and incremental state.



- **[Meltano](https://github.com)**  

  GitOps-native open-source ELT and data pipeline hub orchestrating hundreds of Singer taps/targets, dbt transformations, and Great Expectations validations in version control.



- **[Apache SeaTunnel](https://github.com)**  

  High-performance, distributed open-source data integration engine supporting unified batch and streaming ETL across 100+ databases, message queues, and lakehouse formats.



- **[Debezium](https://github.com)**  

  Distributed open-source Change Data Capture (CDC) platform streaming real-time row-level database changes from PostgreSQL, MySQL, MongoDB, Oracle, and SQL Server into Kafka and data lakes.



- **[Apache Spark](https://github.com)** & **[Apache Flink](https://github.com)**  

  Foundational distributed compute engines powering petabyte-scale batch ETL (`Spark`) and stateful, low-latency streaming ETL (`Flink`) across cloud object stores and warehouses.



- **[SQLMesh](https://github.com)**  

  Next-generation open-source data transformation framework featuring multi-dialect SQL transpilation, Virtual Data Environments, and automated column-level lineage.



- **[Apache Airflow](https://github.com)** & **[Dagster](https://github.com)**  

  Leading open-source workflow and data asset orchestrators scheduling, retrying, and observing end-to-end ETL/ELT pipelines across hybrid cloud environments.



- **[Redpanda Connect (formerly Benthos)](https://github.com)**  

  Declarative, stateless stream processor written in Go with Bloblang mapping for connecting, transforming, and routing high-volume events across Kafka, S3, HTTP, and SQL databases.



- **[Kestra](https://github.com)**  

  Event-driven, declarative YAML workflow orchestrator boasting hundreds of built-in plugins for extracting, transforming, and loading data across databases, cloud storage, and Python/R scripts.



- **[CloudQuery](https://github.com)**  

  High-performance open-source ELT framework written in Go using Apache Arrow to sync cloud infrastructure APIs (AWS, GCP, Azure, Kubernetes, SaaS) into SQL databases and data lakes.



- **[PeerDB](https://github.com)**  

  Purpose-built open-source PostgreSQL-to-data-warehouse CDC replication engine delivering ultra-fast initial loads and low-latency streaming into ClickHouse, BigQuery, Snowflake, and S3.



- **[Pentaho Data Integration / Kettle (Community Edition)](https://github.com)**  

  Classic, widely deployed open-source graphical ETL engine offering rich step-based transformations, database lookups, and enterprise batch job scheduling.



- **[n8n](https://github.com)**  

  Extensible workflow automation platform featuring 400+ pre-built SaaS and database nodes for low-code API integration, webhook ingestion, and operational ETL syncs.



- **[Embulk](https://github.com)**  

  Open-source parallel bulk data loader designed to transfer records reliably between relational databases, cloud object storages, and file formats with plugin extensibility.



### Additional Strong Open-Source Options



- **[Apache Iceberg](https://github.com)** and **[Delta Lake](https://github.com)** as open ACID lakehouse table formats supporting schema evolution, partition evolution, and CDC upserts.

- **[Great Expectations](https://github.com)** and **[Soda Core](https://github.com)** for automated ETL data quality validation and circuit-breaking gates.

- **[OpenLineage](https://github.com)** and **[Marquez](https://github.com)** for capturing end-to-end dataset and column lineage across ETL jobs.

- **[DuckDB](https://github.com)** and **[Polars](https://github.com)** for ultra-fast single-node Python/SQL ETL processing over Parquet, CSV, and JSON files.

- Many community **Talend Open Studio Community Forks & Singer Taps** maintaining open-source connectors for legacy ERPs and niche SaaS APIs.
