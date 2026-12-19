# Awesome-Observability-Data-Lakehouse

# Top Observability Data Lakehouse Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Telemetry Lakehouses, Open Table Formats & Self-Hosted Observability Storage*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability Data Lakehouses**. These platforms store logs, metrics, traces, and security events in a unified, schema-on-read data lakehouse—eliminating the indexing overhead, retention trade-offs, and cost unpredictability of traditional observability silos.

**Examples** include Dynatrace Grail, Snowflake Observe, Databricks Lakehouse, ClickHouse Observability, Axiom, Cribl Lake, Panther, CrowdStrike LogScale, Elastic Cloud, Sumo Logic, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the lakehouse-engine and observability-platform layers**, though the tools solve different problems. **Parseable** is purpose-built for observability on a columnar data lake architecture—single binary, OpenTelemetry-native, with alerting, dashboards, and anomaly detection . **TelemetryFlow** provides an enterprise-grade observability platform with ClickHouse storage, 100% OTLP compliance, and MCP servers for AI agents . **OpenObserve** offers a single-binary platform using Parquet storage with claimed up to 140× lower storage cost than ELK. The gap versus SaaS is **managed operations and AI-native investigation**—Dynatrace Grail's MPP causal lakehouse runs Davis AI across all data , Snowflake Observe bundles an AI SRE , and ClickHouse Observability includes the ClickStack MCP server for agent access .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Grail](https://www.dynatrace.com/platform/grail/)**  
  **The only causal data lakehouse with massively parallel processing (MPP)**—unifies observability, security, and business data in one schema-on-read store . **No indexes, no schemas, no storage management**—ingest, store, and run lightning-fast analytics at scale . **DQL (Dynatrace Query Language)** queries across all data without predefined schema—well-suited to observability events whose shape varies . **Davis AI** applies AI-driven analysis to all data in Grail, whether from OneAgent or OpenTelemetry ingestion . **Pricing**: consumption-based platform commitment with annual commitment, volume discounts, and flexible hourly pricing—**no monthly minimums, no per-user fees, no hidden surcharges** . **Best for**: Dynatrace customers wanting a causal lakehouse where AI and analytics operate on all telemetry without indexing overhead.

- **[Snowflake Observe](https://www.snowflake.com/en/product/features/observe/)**  
  **AI-powered observability at scale**—unifies logs, metrics, and traces on Snowflake's lakehouse with an **integrated AI SRE** . **Pricing**: logs **$0.49/GiB** (compute included, 30-day retention); metrics **$0.008/DPM** (13-month retention); traces **$0.59/GiB** (30-day retention); unlimited retention for **$0.01/GiB/month** . **No overages**—if over committed volume, Snowflake works to right-size capacity . **Unlimited users, alerts, dashboards, and data sources** . **Observe on Apache Iceberg** (GA): telemetry stored as Iceberg tables in **your own S3 bucket**—open format readable by any Iceberg-compatible engine (Spark, DuckDB, Trino, PyIceberg) via read-only Iceberg REST Catalog . **Best for**: teams wanting observability data in open formats under their own governance, with Snowflake-managed compaction and an AI SRE.

- **[Databricks Lakehouse](https://www.databricks.com/product/data-lakehouse)**  
  **Open, serverless data lakehouse** unifying data and analytics with native AI . **Predictive optimization** reduces manual tuning and operational costs . **Photon query engine** delivers extreme query performance at low cost—**9× better price/performance for ETL**, queries **5× faster than three years ago** . **Unity Catalog** provides unified governance and security. **Usage-based pricing with per-second billing**—pay only for products used . **Best for**: organizations wanting a unified lakehouse for BI, ETL, and AI workloads where observability data can live alongside business data.

- **[ClickHouse Observability](https://clickhouse.com/observability)**  
  **Public beta**—fully managed observability on ClickHouse Cloud, powered by open-source ClickStack . **Managed OTLP endpoint**: point OpenTelemetry collectors at the endpoint; ClickHouse handles ingestion, schemas, and storage . **Pricing**: logs and traces **$0.20/GB ingested**; metrics **$0.10/million data points** (50% discount during public beta to $0.10/GB and $0.05/M) . **ClickStack UI**: search logs, explore metrics, follow traces; turn queries into dashboards and alerts . **ClickStack MCP server**: purpose-built tools for agents to search logs, follow traces, and analyze event patterns—SQL for deeper joins and historical comparisons . **Best for**: teams wanting ClickHouse query performance without sizing compute or tuning schemas, with agent-accessible telemetry.

- **[Axiom](https://axiom.co/)**  
  **Pay-as-you-grow pricing** on a re-imagined EventDB architecture built from the ground up . **Always Free**: 1,000 GB data loading, 100 GB-hours query compute, 100 GB storage . **Axiom Cloud**: **$25/month platform fee** plus data loading compute (0.12 credits/GB starting, down to 0.06 at high volume), query compute, and compressed storage—**1 credit = $1** by default . **Volume discounts automatic** as usage grows; pre-purchased compute credits at discount, non-expiring . **Enterprise features à la carte**: SAML SSO $100/month, Directory Sync $100/month, RBAC $50/month, Audit Logs $50/month . **Cost example**: 20TB/month data with 12 months retention and 8,000 GB-hours queries costs **less than $4,000/month**—over 50% savings vs. other vendors per Axiom . **Best for**: teams wanting transparent, usage-based pricing with automatic volume discounts and à la carte enterprise features.

- **[Cribl Lake](https://cribl.io/cribl-lake/)**  
  **Cribl-managed data lake** storing data in open formats for access via Cribl Stream . **Pricing**: **Cribl-Managed Data Lake $0.05/GB** (30 days storage); **Direct Access $0.10/GB** (high-volume, less frequently accessed log data); **Self-Managed BYOS $0.02/GB** (bring your own storage, centralize management across clouds) . **FinOps Center**: track data usage changes over time, tie to events, visibility into credit balance and consumption by product . **Editions**: Free (1TB/day, 50GB lake), Standard (5TB/day), Enterprise (unlimited TB/day, multi-workspace, RBAC, 24×7 support) . **Best for**: organizations wanting a managed data lake for telemetry with open formats and FinOps visibility.

- **[Panther](https://panther.com/)**  
  **Detection-as-code SIEM** built on a security data lake—zero-ops overhead, lightning-fast data processing . **Transparent pricing based on monthly data ingest**—no additional feature, infrastructure, or service fees; pricing scales cost-effectively with exponential data growth . **Compliance**: SOC2 Type II, ISO27001, PCI; **single-tenant architecture** for data privacy; data storage in geographic region of choice . **Best for**: security teams wanting detection-as-code on a cost-effective security data lake without hidden fees.

- **[CrowdStrike Falcon LogScale](https://www.crowdstrike.com/)**  
  **Next-Gen SIEM** integrated with Falcon XDR ecosystem . **Pricing**: community edition **1 GB/day free**; license-dependent beyond—per-GB/day or Falcon bundle . **Splunk HEC-compatible endpoint** (`/api/v1/ingest/hec`) for external data ingestion . **Critical caveat**: Falcon EDR trial includes read-only Next-Gen SIEM UI but **does not include HEC ingest functionality**—a paid Falcon Next-Gen SIEM license is required for external data ingestion . **Best for**: CrowdStrike customers wanting SIEM integrated with Falcon XDR.

- **[Elastic Cloud Hosted](https://www.elastic.co/pricing/)**  
  **Managed Elasticsearch, Kibana, and Observability** on AWS, Azure, or Google Cloud . **Pricing tiers**: Standard **$99/month minimum** (120GB storage/2 zones); Gold **$114/month** adds reporting, third-party alert actions, Watcher, multi-stack monitoring; Platinum **$131/month** adds AI-assisted pipelines and Streams, log classification, service maps, tail-based sampling, SLOs, APM correlation, domain-specific ML rules; Enterprise **$184/month** adds searchable snapshots for large log/metrics/APM data and Elastic AI Assistant for O11y . **Best for**: Elastic-centric organizations wanting managed Elasticsearch with tiered observability capabilities.

- **[Sumo Logic](https://www.sumologic.com/)**  
  **Cloud-native SIEM and observability** with **Insight Rules Engine (900+ out-of-the-box rules)**, UEBA behavioral models, and **Supervised Active Intelligence** combining multiple ML capabilities . **Premium threat intelligence**: CrowdStrike, Intel471, and native feeds . **Playbooks** for automated remediation; **Alert Response** for contextual insights . **Compliance**: PCI, SOC2 Type 2, CSA, ISO, HIPAA . **Best for**: security operations teams wanting SIEM with built-in threat intelligence and ML-driven insights.

## Open-Source GitHub Projects

- **[Parseable](https://github.com/parseablehq/parseable)**  
  **Open-source, unified infrastructure observability platform** built in Rust on a **data lake architecture**—tracks logs, metrics, traces, and events across apps, agents, and systems . **Storage cost reduction**: up to **90% through columnar telemetry compression** . **Stateless compute over object storage**—storage and compute scale independently . **Single binary** with alerting, dashboards, anomaly detection, APM, PromQL, and SQL—no stitching multiple tools . **OpenTelemetry native**: drop-in replacement for existing OTel Collector setups . **Agent ready**: observe AI agents or use LLMs to analyze telemetry natively . **Best for**: teams wanting a purpose-built observability data lake in a single binary with OpenTelemetry support and significant storage cost reduction.

- **[TelemetryFlow](https://github.com/telemetryflow/telemetryflow-overview)**  
  **Enterprise-grade observability platform** (Apache 2.0, v1.4.0, production ready)—**100% OpenTelemetry Protocol (OTLP) compliant** . **Unified telemetry**: metrics, logs, traces, and exemplars in one platform with **ClickHouse storage** and pre-aggregation materialized views (50–90% query speedup) . **Multi-tenancy**: Region → Organization → Workspace → Tenant hierarchical isolation . **Security**: JWT, MFA, SSO (Google/GitHub/Azure/Okta), 5-tier RBAC, API keys . **Compliance**: audit logging, GDPR, SOC2, HIPAA support . **AI intelligence**: **MCP servers for Claude AI**, TFQL natural language queries . **Infrastructure agent** replaces Prometheus, KSM, node-exporter, FluentBit . **Best for**: teams wanting a self-hosted Datadog/New Relic alternative with ClickHouse storage, OTLP compliance, and AI agent integration.

- **[OpenObserve](https://github.com/openobserve/openobserve)**  
  **Single-binary observability platform** (AGPL-3.0) for logs, metrics, traces, and RUM—**Parquet columnar storage** with claimed **up to 140× lower storage cost than ELK** . **No external database required** in local mode; built-in dashboards, alerts, pipelines, and OTLP/Prometheus/Loki ingest . **Best for**: teams wanting a self-hosted observability platform with minimal operational overhead and dramatically lower storage costs.

### Additional Strong Open-Source Options

- **SigNoz** — OpenTelemetry-native observability platform (Apache-2.0, open core) with logs, metrics, and traces in one ClickHouse-backed UI. **Best for**: teams wanting unified observability with vendor-neutral instrumentation.

**Frameworks for building custom systems**: For a **purpose-built observability data lake in a single binary**, **Parseable** provides columnar compression, OpenTelemetry native ingestion, and built-in alerting/dashboards/APM . For an **enterprise-grade OTLP-compliant platform with ClickHouse storage**, **TelemetryFlow** offers multi-tenancy, RBAC, and MCP servers for AI agents . For **minimal operational overhead with Parquet storage**, **OpenObserve** provides a single binary with claimed 140× lower storage cost than ELK . **No open-source project matches Dynatrace Grail's MPP causal lakehouse with Davis AI across all data** or **Snowflake Observe's Iceberg-backed telemetry in your own S3 bucket with an integrated AI SRE** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Observability lakehouses vs. general-purpose lakehouses are distinct**: Dynatrace Grail, Snowflake Observe, and ClickHouse Observability are **purpose-built for observability**—they handle logs, metrics, traces, and security events with observability-specific features (APM, AI SRE, MCP servers) . Databricks Lakehouse is a **general-purpose lakehouse** where observability data can live alongside business data—it does not provide observability-specific features out of the box . These solve different problems and are often combined.
- **Open table formats change the economics**: **Observe on Apache Iceberg** stores telemetry in **your own S3 bucket** as standard Iceberg tables—readable by Spark, DuckDB, Trino, and PyIceberg without going through Observe's data path . This decouples storage from compute and lets you retain months of telemetry at a fraction of proprietary observability costs . **Cribl Lake** and **Parseable** similarly use open formats and object storage.
- **Pricing models vary significantly**: Dynatrace uses consumption-based platform commitment with no per-user fees . Snowflake Observe charges per GiB/DPM with **no overages** . Axiom uses pay-as-you-grow credits with automatic volume discounts and **à la carte enterprise features** . ClickHouse Observability charges per GB ingested and per million data points—**not per unique time series** . Cribl Lake charges per GB stored . Model total cost against your data volume, retention, and query patterns.
- **CrowdStrike LogScale HEC ingest requires a paid license**: The Falcon EDR trial includes read-only SIEM UI access but **does not include HEC ingest functionality**—a paid Falcon Next-Gen SIEM license is required for external data ingestion . Do not assume trial access covers production ingestion.

---

**Made for platform engineers, SREs, and architects evaluating observability data lakehouse and telemetry storage infrastructure.**  
Let's make observability lakehouse choices more open, format-aware, and honestly scoped.
