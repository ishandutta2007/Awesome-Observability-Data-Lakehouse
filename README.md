<p align="center">
  <img src="assets/banner.svg" alt="Awesome Observability Data Lakehouse" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Observability-Data-Lakehouse

## 🌟 Top Observability Data Lakehouse Ecosystem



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



## 📊 Sector Overview & Market Dynamics

The global observability and telemetry data lakehouse market is estimated at **$25B–$35B+ annually** (spanning cloud observability, SIEM, and log/telemetry analytics) and is growing rapidly as enterprises decouple storage from compute using open table formats like Apache Iceberg and Parquet. The sector is **moderately fragmented** rather than winner-take-all: hyperscale data platforms (Databricks, Snowflake) and cybersecurity/APM giants (CrowdStrike, Dynatrace, Elastic) compete alongside specialized high-growth challengers (ClickHouse, Cribl, Axiom) and strong open-source alternatives.

## ☁️ SaaS/Hosted Platforms

| Platform | Key Capabilities | Pricing | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[CrowdStrike Falcon LogScale](https://www.crowdstrike.com/)** | Next-Gen SIEM integrated with Falcon XDR; Splunk HEC-compatible endpoint (`/api/v1/ingest/hec`). | Custom enterprise quote per GB/day ingested & retention (Falcon Go endpoint starts at $59.99/device/yr; LogScale/SIEM is an add-on). | Free Tier: 10 GB/day third-party ingest (7-day retention) for Falcon Insight XDR customers; 15-day trial (read-only UI, no HEC ingest). | ~$240B market cap ($5.75B TTM revenue) |
| **[Databricks Lakehouse](https://www.databricks.com/product/data-lakehouse)** | Serverless data lakehouse with Photon query engine, Unity Catalog governance, and native AI. | Pay-as-you-go per DBU: Data Engineering from $0.15/DBU, SQL Warehousing from $0.22/DBU, Interactive from $0.40/DBU, GenAI from $0.07/DBU. | Free Forever: Databricks Community Edition (shared micro-cluster, basic Spark/Delta Lake); Cloud trials via AWS/Azure/GCP free credits. | $236B valuation ($8B+ ARR) |
| **[Snowflake Observe](https://www.snowflake.com/en/product/features/observe/)** | AI-powered observability on Snowflake with integrated AI SRE and Observe on Apache Iceberg (S3). | Logs from $0.49/GiB (30-day retention), Metrics from $0.008/DPM (13-mo retention), Traces from $0.59/GiB (30-day retention); unlimited retention $0.01/GiB/mo. | Free Trial: 14-day trial (no credit card; max 20 monitors, 10 alerts/hr, capped compute credits). Core Snowflake: 30-day trial with $400 credits. | ~$100B market cap ($4.68B–$5.9B revenue) |
| **[ClickHouse Observability](https://clickhouse.com/observability)** | Fully managed observability on ClickHouse Cloud powered by ClickStack UI & ClickStack MCP server. | Logs & traces $0.20/GB ingested; metrics $0.10/M data points (50% public beta discount to $0.10/GB and $0.05/M; 30-day retention). | Free Trial: 30-day ClickHouse Cloud trial with $300 in free usage credits. | $25B valuation ($250M–$350M+ ARR) |
| **[Dynatrace Grail](https://www.dynatrace.com/platform/grail/)** | Causal MPP data lakehouse unifying observability, security, and business data with DQL & Davis AI. | DPS consumption: Full-Stack $0.01/memory-GiB-hr; Grail logs/traces ingest $0.20/GiB, standard retention $0.0007/GiB-day, query scan $0.0035/GiB. | Free Trial: 15-day full-stack evaluation trial (time-bound, evaluation workload limits; no permanent free tier). | ~$13.5B market cap ($2.02B revenue) |
| **[Elastic Cloud Hosted](https://www.elastic.co/pricing/)** | Managed Elasticsearch, Kibana, and Observability on AWS, Azure, or GCP with Elastic AI Assistant. | Standard from $99/mo (120GB storage/2 zones); Gold $114/mo; Platinum $131/mo; Enterprise $184/mo. | Free Trial: 14-day trial (1 active deployment, max 4 GB RAM/AZ up to 2 AZs, 4 GB ML node, no custom plugins). | ~$8.3B market cap ($1.87B TTM revenue) |
| **[Cribl Lake](https://cribl.io/cribl-lake/)** | Cribl-managed telemetry data lake storing open formats (Parquet) with FinOps Center visibility. | 1 credit = $1: Cribl-Managed Lake $0.05/GB/mo, Direct Access $0.10/GB, Self-Managed BYOS $0.02/GB/mo. | Free Forever: Up to 1 TB/day ingest (Cribl Stream) and 50 GB Cribl Lake storage (1 worker group, 100 edge nodes). | $3.5B valuation ($300M+ ARR) |
| **[Sumo Logic](https://www.sumologic.com/)** | Cloud-native SIEM and observability with 900+ Insight Rules, UEBA, and Supervised Active Intelligence. | Cloud Flex Credits: Essentials starts ~$3,000+/yr (custom volume packs; $0 ingest fee, ~$2.00–$3.15/TB scanned). | Free Forever: ~20 daily credits, up to 3 users, 7-day log retention; plus 14- to 30-day unthrottled enterprise trial. | $1.7B acquisition valuation (~$250M revenue) |
| **[Panther](https://panther.com/)** | Detection-as-code SIEM on a single-tenant security data lake with SOC2/ISO27001/PCI compliance. | AWS Marketplace anchor: $50,000/yr per 1 TB/mo log ingestion (12-mo contract, 1-yr retention); mid-market ~50 GB/day runs $75K–$90K+/yr. | Free Trial: Guided PoC/evaluation trial via sales (time- and volume-limited; no permanent public free tier). | $1.4B valuation (~$56.6M revenue; acquired by Databricks) |
| **[Axiom](https://axiom.co/)** | EventDB-based log management and event intelligence with Axiom Processing Language (APL). | Axiom Cloud starts at $25/mo base fee + usage (includes 1 TB loading, 100 GB-hrs query compute, 100 GB storage). | Free Forever: Personal plan $0/mo (500 GB/mo data loading, 10 GB-hrs query compute, 25 GB storage, 30-day retention). | Private ($41.4M VC raised; valuation undisclosed) |



## 🛠️ Open-Source GitHub Projects

- **[SigNoz](https://github.com/SigNoz/signoz)** <a href="https://github.com/SigNoz/signoz/stargazers"><img src="https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white" alt="SigNoz Stars"/></a>  
  **Open-source APM and observability platform** (Apache 2.0) built natively on OpenTelemetry and ClickHouse—unifies logs, metrics, and traces with out-of-the-box dashboards, flamegraphs, and alerting. **Best for**: teams wanting a full-stack open-source alternative to Datadog/New Relic on ClickHouse.

- **[Grafana Loki](https://github.com/grafana/loki)** <a href="https://github.com/grafana/loki/stargazers"><img src="https://img.shields.io/github/stars/grafana/loki?style=social&color=white" alt="Grafana Loki Stars"/></a>  
  **Horizontally scalable, multi-tenant log aggregation system** inspired by Prometheus—indexes only metadata labels rather than full-text log content, storing compressed chunks in object storage (S3/GCS/Azure). **Best for**: Kubernetes and Prometheus-centric teams wanting cost-effective log storage.

- **[OpenObserve](https://github.com/openobserve/openobserve)** <a href="https://github.com/openobserve/openobserve/stargazers"><img src="https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white" alt="OpenObserve Stars"/></a>  
  **Cloud-native observability platform** built in Rust using Parquet on object storage—combines logs, metrics, traces, and RUM in a single binary with claimed up to 140× lower storage cost than Elasticsearch. **Best for**: teams wanting an all-in-one Rust/Parquet observability lakehouse.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** <a href="https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers"><img src="https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white" alt="VictoriaMetrics Stars"/></a>  
  **Fast, cost-effective time-series database and monitoring solution** (with VictoriaLogs for logs)—supports PromQL/MetricsQL, high-cardinality workloads, and horizontal clustering. **Best for**: high-scale metrics and time-series observability with minimal RAM/disk footprint.

- **[Quickwit](https://github.com/quickwit-oss/quickwit)** <a href="https://github.com/quickwit-oss/quickwit/stargazers"><img src="https://img.shields.io/github/stars/quickwit-oss/quickwit?style=social&color=white" alt="Quickwit Stars"/></a>  
  **Cloud-native search engine for logs and traces** written in Rust—queries data directly on S3/object storage with sub-second latency, stateless compute, and native OpenTelemetry ingestion. **Best for**: sub-second full-text search over petabyte-scale logs in object storage.

- **[Uptrace](https://github.com/uptrace/uptrace)** <a href="https://github.com/uptrace/uptrace/stargazers"><img src="https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white" alt="Uptrace Stars"/></a>  
  **Open-source APM powered by OpenTelemetry and ClickHouse**—provides distributed tracing, metrics, logs, and SQL-like query capabilities in a lightweight deployment. **Best for**: teams wanting a simple, fast OpenTelemetry APM backed by ClickHouse.

- **[Parseable](https://github.com/parseablehq/parseable)** <a href="https://github.com/parseablehq/parseable/stargazers"><img src="https://img.shields.io/github/stars/parseablehq/parseable?style=social&color=white" alt="Parseable Stars"/></a>  
  **Open-source, unified infrastructure observability platform** built in Rust on a **data lake architecture**—tracks logs, metrics, traces, and events across apps, agents, and systems. **Storage cost reduction**: up to **90% through columnar telemetry compression**. **Stateless compute over object storage**—storage and compute scale independently. **Single binary** with alerting, dashboards, anomaly detection, APM, PromQL, and SQL. **Best for**: teams wanting a purpose-built observability data lake in a single binary with OpenTelemetry support.

- **[TelemetryFlow](https://github.com/telemetryflow/telemetryflow-overview)** <a href="https://github.com/telemetryflow/telemetryflow-overview/stargazers"><img src="https://img.shields.io/github/stars/telemetryflow/telemetryflow-overview?style=social&color=white" alt="TelemetryFlow Stars"/></a>  
  **Enterprise-grade observability platform** (Apache 2.0, v1.4.0, production ready)—**100% OpenTelemetry Protocol (OTLP) compliant**. **Unified telemetry**: metrics, logs, traces, and exemplars in one platform with **ClickHouse storage** and pre-aggregation materialized views. **AI intelligence**: **MCP servers for Claude AI**, TFQL natural language queries. **Best for**: teams wanting a self-hosted Datadog/New Relic alternative with ClickHouse storage, OTLP compliance, and AI agent integration.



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



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Observability-Data-Lakehouse&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Observability-Data-Lakehouse&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Observability-Data-Lakehouse&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Observability-Data-Lakehouse&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-Observability-Data-Lakehouse**! 🙏  
If you found this curated list helpful, please consider giving it a ⭐ **star**, **forking** it, or **sharing** it with your team.

☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing curation and maintenance!

---

**Made for platform engineers, SREs, and architects evaluating observability data lakehouse and telemetry storage infrastructure.**  

Let's make observability lakehouse choices more open, format-aware, and honestly scoped.
