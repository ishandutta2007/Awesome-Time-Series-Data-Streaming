<p align="center">
  <img src="assets/banner.svg" alt="Awesome Time-Series Data Streaming Banner" width="100%" />
</p>

# Awesome Time-Series Data Streaming

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Top Time-Series Data Streaming, TSDB & Real-Time Analytics Ecosystem

**Curated List of Managed SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Real-Time Event Ingestion, Time-Partitioned Storage, High-Cardinality Queries & Self-Hosted TSDB Engines*  
**Last updated: March 2026**

This repository tracks the leading **SaaS platforms** and **open-source projects** for **Time-Series Data Streaming** and **real-time analytics**. These tools ingest high-frequency event streams—IoT sensor telemetry, observability metrics, financial market ticks, and application logs—and make them immediately queryable with time-aware SQL, downsampling, and retention policies, without batch delays or manual partitioning.

**Examples** include InfluxDB Cloud, Timescale Cloud (Tiger Data), QuestDB Cloud, VictoriaMetrics Cloud, Grafana Cloud, Confluent Cloud, Tinybird, Elastic Cloud, Ably, Pusher, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the database engine and streaming layers**. **ClickHouse**, **VictoriaMetrics**, **QuestDB**, and **TimescaleDB** are open-source time-series engines with dramatically different performance profiles—VictoriaMetrics stores 52M points in **0.63 bytes/point** and aggregates across 20,000 series in **109 ms**, while TimescaleDB takes **1.2 s** for the same cardinality test [citation:12]. **InfluxDB 3 Core** is open source under MIT/Apache 2.0 but caps queries at **432 Parquet files** (~72 hours) without compaction [citation:16]. The gap versus SaaS is **managed operations and compaction**—Tiger Cloud starts at **$30/month** with published plans, while InfluxDB Enterprise (which fixes the file cap) is quote-only [citation:1][citation:16].

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## 📊 Sector Overview & Market Dynamics

The global time-series database and real-time data streaming market is estimated at **$12B–$15B+**, driven by IoT telemetry, financial tick processing, and cloud-native observability workloads. The sector is **moderately fragmented**, with hyperscale observability/streaming leaders (Elastic, Confluent, Grafana) coexisting alongside specialized high-performance TSDB engines (InfluxDB, Timescale, QuestDB, VictoriaMetrics) rather than a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Elastic Cloud Hosted](https://www.elastic.co/)** | Managed Elasticsearch with searchable snapshots, ES\|QL federation to S3, and SAML SSO. | From **$99/mo** (Standard, 120 GB storage/2 zones) | **14-day free trial**, no CC required | **~$1.5B ARR** (~$10B market cap) |
| **[Confluent Cloud](https://www.confluent.io/)** | Kafka-native Real-Time Context Engine with materialized views and idle-zero billing. | **$0.105/CCU-hr** compute, **$0.029/GB-mo** storage | **$400 free credit** valid for 30 days | **~$1.0B+ ARR** (~$8B market cap) |
| **[Grafana Cloud](https://grafana.com/)** | Managed LGTM observability stack with metrics, Loki logs, traces, and Kubernetes monitoring. | From **$19/mo** platform fee (Pro) + usage | **Free forever**: 10k metrics series, 50 GB logs, 50 GB traces | **$6.0B valuation** ($250M+ ARR) |
| **[InfluxDB Cloud Serverless](https://www.influxdata.com/)** | Usage-based managed InfluxDB with multi-tenant serverless ingestion and querying. | **$0.0025/MB** written, **$0.002/GB-hr** stored, **$0.012/100 queries** | **5 MB writes/5 min**, 2 buckets, 30-day retention (+$250 credit) | **~$150M+ est. rev** ($1.7B+ valuation) |
| **[Tiger Cloud (Timescale)](https://www.timescale.com/)** | Managed TimescaleDB with Postgres compatibility, tiered object storage, and 5× compression. | From **$30/mo** (Performance); **$0.177/GB-mo** storage | **30-day free trial**, full features, no CC required | **~$100M+ est. rev** ($180M+ funding) |
| **[Ably](https://ably.com/)** | Realtime messaging platform with MAU-based pricing across Chat, Spaces, and AI Transport. | From **$29/mo** (Pro, 1,000 MAU) | **Free forever**: up to 500 MAU, 6M messages/mo | **~$30M est. rev** ($70M+ funding) |
| **[Tinybird](https://www.tinybird.co/)** | Real-time analytics API platform built on ClickHouse with unlimited seats and endpoints. | From **$25/mo** (Developer) or **$0.0029 credits/core/min** | **Free forever**: 10 GB storage, 1,000 queries/day, unlimited seats | **~$15M+ est. rev** ($30M+ funding) |
| **[VictoriaMetrics Cloud](https://victoriametrics.com/)** | Managed VictoriaMetrics with Compute Unit pricing across metrics, logs, and traces (99.95% SLA). | From **<$200/mo** (Compute Unit pricing, no per-seat fees) | **14-day free trial** on managed clusters | **~$15M est. rev** |
| **[Pusher Channels](https://pusher.com/)** | Realtime messaging with fixed daily message and concurrent connection tiers. | From **$49/mo** (Startup: 1M msgs/day, 500 connections) | **Sandbox free**: 200K messages/day, 100 connections | **~$15M est. rev** (acq. by MessageBird) |
| **[QuestDB Cloud](https://questdb.com/)** | Fully hosted high-ingestion QuestDB with up to 80% compression and RBAC. | From **$0.345/hr** (~$252/mo est.) | **$200 free trial credit** for new accounts | **~$10M est. rev** ($15M+ funding) |

## 🛠️ Open-Source GitHub Projects

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  **Columnar OLAP database with time-series capabilities**—**12.2M points/s ingest**, **~0.5 bytes/point** storage, **59 ms** for 20,000-series aggregation [citation:12]. **Time-series features**: `SAMPLE BY`, materialized views, Kafka engine for near-real-time [citation:11]. **Best for**: teams wanting the highest ingestion and query performance for time-series and logs—accepting that it is not a dedicated TSDB and lacks native time-series optimizations.

- **[InfluxDB 3 Core](https://github.com/influxdata/influxdb)** [![GitHub stars](https://img.shields.io/github/stars/influxdata/influxdb?style=social&color=white)](https://github.com/influxdata/influxdb/stargazers)  
  **Free, open-source InfluxDB 3** (MIT/Apache 2.0)—single-node workloads querying recent data [citation:16]. **Critical limitation**: **432 Parquet files per query** (~72 hours per table) with **no compaction**—long-history analytics require Enterprise (quote-only) [citation:16][citation:24]. **Performance**: InfluxDB 2.x showed **6.1 s** for 20,000-series aggregation in one benchmark—the "cardinality collapse" [citation:12]. **Best for**: recent-data monitoring and edge nodes that don't need HA—accepting the file cap and cardinality limitations.

- **[TimescaleDB](https://github.com/timescale/timescaledb)** [![GitHub stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)  
  **Postgres extension for time-series**—hypertables, continuous aggregates, compression [citation:1]. **Performance**: **1.2M points/s ingest**, **25.1 bytes/point** storage, **1.2 s** for 20,000-series aggregation [citation:12]. **Best for**: teams already on Postgres wanting time-series capabilities—accepting that purpose-built engines outperform it on ingestion, compression, and high-cardinality queries [citation:12].

- **[QuestDB](https://github.com/questdb/questdb)** [![GitHub stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  **High-performance time-series database with three-tier storage**—**WAL hot ingest**, **real-time SQL on live data**, **Parquet cold storage** [citation:19]. **SQL extensions**: `SAMPLE BY`, `LATEST ON`, `ASOF JOIN`, `WINDOW JOIN`, `HORIZON JOIN` [citation:19][citation:27]. **Performance**: **2.38M points/s ingest**, **20.4 bytes/point** storage, **84.5 ms** for 20,000-series aggregation [citation:12]. **Best for**: teams wanting SQL-native time-series with market-data joins and Parquet archival—accepting that it is not a general-purpose OLAP engine.

- **[Apache Druid](https://github.com/apache/druid)** [![GitHub stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers)  
  **Real-time analytics database** optimized for fixed-dimension time-series with ingest-time rollup [citation:11]. **Best for**: teams needing cheap dashboard queries with pre-aggregation—accepting complex multi-role operations.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  **Fast, cost-effective time-series database**—single-node and cluster versions under Apache 2.0 [citation:20]. **Performance**: **10.2M points/s ingest**, **0.63 bytes/point** storage, **109 ms** for 20,000-series aggregation in one benchmark [citation:12]. **Capabilities**: PromQL-like MetricsQL, high cardinality optimization, up to **70× compression** vs. TimescaleDB, high-latency IO optimization [citation:20]. **Best for**: teams wanting the highest ingestion and compression performance—accepting that it is metrics-focused, not full SQL.

- **[Apache IoTDB](https://github.com/apache/iotdb)** [![GitHub stars](https://img.shields.io/github/stars/apache/iotdb?style=social&color=white)](https://github.com/apache/iotdb/stargazers)  
  **IoT-native time-series database** with TsFile columnar format, edge-cloud sync, and high-throughput ingestion for industrial telemetry.

- **[Apache Pinot](https://github.com/apache/pinot)** [![GitHub stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  **Real-time distributed OLAP datastore** for high-QPS user-facing analytics [citation:11]. **Best for**: teams needing sub-second p99 at high concurrency—accepting denormalized table requirements.

- **[GreptimeDB](https://github.com/GreptimeTeam/greptimedb)** [![GitHub stars](https://img.shields.io/github/stars/GreptimeTeam/greptimedb?style=social&color=white)](https://github.com/GreptimeTeam/greptimedb/stargazers)  
  **Cloud-native distributed time-series database** written in Rust, combining SQL/PromQL unified queries with object-storage scalability.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  **Vendor-agnostic telemetry pipeline** for receiving, processing, and exporting time-series metrics, logs, and traces [citation:7].

**Frameworks for building custom systems**: For **maximum ingestion and compression performance**, **VictoriaMetrics** delivers 10.2M points/s and 0.63 bytes/point—accepting metrics-focused capabilities [citation:12][citation:20]. For **SQL-native time-series with market-data joins**, **QuestDB** provides `ASOF JOIN`, `WINDOW JOIN`, and `HORIZON JOIN` with Parquet archival [citation:19][citation:27]. For **Postgres compatibility**, **TimescaleDB** provides hypertables and continuous aggregates—accepting slower high-cardinality performance [citation:12]. For **free recent-data monitoring**, **InfluxDB 3 Core** is MIT/Apache 2.0—accepting the 432-file cap [citation:16]. For **ad-hoc SQL and logs**, **ClickHouse** delivers 59 ms cardinality queries—accepting that it is not a dedicated TSDB [citation:12]. **No open-source project matches Tiger Cloud's managed operations with published pricing** or **Confluent's Kafka-native materialized views with idle-zero billing** [citation:1].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Time-series engines have dramatically different performance profiles**: VictoriaMetrics stores **0.63 bytes/point** and aggregates 20,000 series in **109 ms**; TimescaleDB takes **1.2 s** for the same test; InfluxDB 2.x takes **6.1 s**—the "cardinality collapse" [citation:12]. Choose based on your actual cardinality and query patterns, not vendor benchmarks.
- **InfluxDB 3 Core has a 432-file cap**: It writes one Parquet file per 10-minute block per table and never compacts—**432 files ≈ 72 hours** per table [citation:16][citation:24]. Long-history analytics require Enterprise (quote-only) or Cloud Dedicated [citation:16].
- **Tiger Cloud storage costs assume 5× compression**: **$0.177/GB-month** (Performance) and **$0.212/GB-month** (Scale) only hold if your data compresses 5× [citation:1]. Tiered storage to object storage at **$0.021/GB-month** bills the **original uncompressed size**—1 TB raw costs ~$21/month regardless of compression [citation:1].
- **Confluent's Real-Time Context Engine bills when streaming even without queries**: If data is streaming in but no queries run, you are **still charged for compute** to keep the table materialized . Charges scale to zero only when **both** throughput and queries stop .
- **Ably vs. Pusher pricing models are fundamentally different**: Ably prices by **MAU**—add products, pay the same within fair usage [citation:8]. Pusher prices by **fixed daily tiers** of messages and connections—**fan-out consumes message quota** (one publish to 50 subscribers = 51 messages), and **concurrent connections are a hard limit** [citation:18][citation:26].
- **QuestDB Cloud pricing is hourly**: **$0.345/hour** (~$252/month estimated)—storage savings come from up to **80% compression** [citation:5]. Verify current rates and region availability before committing.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Time-Series-Data-Streaming&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Time-Series-Data-Streaming&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Time-Series Data Streaming**! If you found this curated list helpful, please consider **starring**, **forking**, and **sharing** this repository with your team.

[![Buy Me A Coffee / Sponsor](https://img.shields.io/badge/Sponsor-ishandutta2007-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)

---

**Made for data engineers, platform teams, and architects evaluating time-series data streaming and storage infrastructure.**  
Let's make time-series choices more open, cardinality-aware, and honestly scoped.
