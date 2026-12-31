# Awesome-Time-Series-Data-Streaming

## Top Time-Series Data Streaming Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Real-Time Ingestion, Time-Partitioned Storage & Self-Hosted TSDB Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Time-Series Data Streaming**. These tools ingest high-frequency event streams—metrics, sensor readings, financial ticks, observability data—and make them immediately queryable with time-aware SQL, downsampling, and retention policies, without batch delays or manual partitioning.

**Examples** include InfluxDB Cloud, Timescale Cloud (Tiger Data), QuestDB Cloud, VictoriaMetrics Cloud, Grafana Cloud, Confluent Cloud, Tinybird, Elastic Cloud, Ably, Pusher, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the database engine and streaming layers**. **ClickHouse**, **VictoriaMetrics**, **QuestDB**, and **TimescaleDB** are open-source time-series engines with dramatically different performance profiles—VictoriaMetrics stores 52M points in **0.63 bytes/point** and aggregates across 20,000 series in **109 ms**, while TimescaleDB takes **1.2 s** for the same cardinality test [citation:12]. **InfluxDB 3 Core** is open source under MIT/Apache 2.0 but caps queries at **432 Parquet files** (~72 hours) without compaction [citation:16]. The gap versus SaaS is **managed operations and compaction**—Tiger Cloud starts at **$30/month** with published plans, while InfluxDB Enterprise (which fixes the file cap) is quote-only [citation:1][citation:16].

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Tiger Cloud (Timescale)](https://www.timescale.com/)**  
  **Managed TimescaleDB with three published tiers**—Performance from **$30/month**, Scale from **$36/month**, Enterprise custom [citation:1]. **Storage**: **$0.177/GB-month** on Performance, **$0.212/GB-month** on Scale—both assume **5× compression**; tiered storage to object storage at **$0.021/GB-month** (billed on uncompressed size) [citation:1]. **Region pricing varies**: 1 CPU/4 GB Scale costs **$0.242/hour** in us-east-1, **$0.3424** in eu-west-1, **$0.492** in sa-east-1 [citation:1]. **Best for**: teams wanting Postgres-compatible time-series with published pricing—accepting that storage costs assume 5× compression.

- **[InfluxDB Cloud Serverless](https://www.influxdata.com/)**  
  **Usage-based managed InfluxDB with published rates**—**$0.0025/MB written**, **$0.012 per 100 queries**, **$0.002/GB-hour stored** (~$1.46/GB-month), **$0.09/GB data out** [citation:16]. **Free plan**: **5 MB writes per 5 minutes**, 2 buckets, 30-day retention [citation:16]. **$250 starting credit**, no credit card required [citation:16]. **Critical limitation**: Cloud Serverless is multi-tenant; Cloud Dedicated (single-tenant) and Clustered (self-managed Kubernetes) are **quote-only** [citation:16]. **Best for**: teams wanting managed InfluxDB with transparent Serverless rates—accepting that long-history production requires quote-only editions.

- **[QuestDB Cloud](https://questdb.com/)**  
  **Fully hosted QuestDB from $0.345/hour** (~$252/month estimated) [citation:5]. **Storage efficiency**: up to **80% compression ratio**; 80 GB uncompressed storage equivalent saves up to **$53/month** [citation:5]. **Capabilities**: elastic and highly available, role-based permissions [citation:5]. **Best for**: teams wanting QuestDB's high-ingestion performance (2.38M points/s in one benchmark [citation:12]) with managed operations—accepting hourly pricing.

- **[VictoriaMetrics Cloud](https://victoriametrics.com/)**  
  **Managed VictoriaMetrics with Compute Unit pricing**—starts from **less than $200/month**; **4 CU** benchmarked for **~32K logs/second** (>1 TB/day before compression) . **Cluster tiers**: scale from **~1 million to 100 million active time series**; move between tiers without support intervention . **Same pricing model for metrics, logs, and traces**—Compute Units across all signals . **99.95% SLA** on all cluster tiers; **no per-seat costs** . **Best for**: teams wanting VictoriaMetrics' high-cardinality performance with managed operations—accepting CU-based pricing.

- **[Grafana Cloud](https://grafana.com/)**  
  **Managed LGTM stack with granular pricing**—**$19/month platform fee** includes **10k active series** (Metrics), **50 GB logs** (Loki), **2,232 host hours** (Kubernetes Monitoring) [citation:7]. **Beyond allowances**: Metrics **$6.50/1k series** (down to **$3/1k** with volume), Logs **$0.050/GB process + $0.400/GB write**, Kubernetes **$0.01/host hour** [citation:7]. **Best for**: teams already on Grafana wanting managed metrics/logs/traces with predictable platform fee and volume discounts.

- **[Confluent Cloud (Real-Time Context Engine)](https://www.confluent.io/)**  
  **Kafka-native materialized views and queries**—**Storage $0.029/GB-month**, **Compute $0.105/CCU-hour** . **CCU definition**: whichever meter is highest—**40 GB hot storage**, **80 GB query scan/hour**, or **10 MBps ingest** . **Critical billing behavior**: **no charge when idle** (no streaming, no queries—only storage); charges resume when either data streams in or queries run . **Best for**: Kafka-centric teams wanting queryable materialized views without a separate database—accepting CCU-based compute pricing.

- **[Tinybird](https://www.tinybird.co/)**  
  **Real-time analytics API platform built on ClickHouse**—**unlimited seats, source connections, tables, pipes, and endpoints** on all plans [citation:4]. **Tiers**: Free, Developer (up to 8 vCPUs on shared infrastructure), SaaS (4+ vCPUs with 12-month commitment), Enterprise (dedicated ClickHouse cluster) [citation:4]. **On-demand CPUs** for large jobs—**32-core instances** at **0.0029 credits/core/minute** in AWS us-east-1 [citation:4]. **Best for**: teams wanting ClickHouse-powered APIs with unlimited seats—accepting that SaaS/Enterprise require sales contact.

- **[Elastic Cloud Hosted](https://www.elastic.co/)**  
  **Managed Elasticsearch with tiered plans**—**Standard $99/month** (120 GB storage/2 zones), **Gold $114/month**, **Platinum $131/month** (99.95% SLA), **Enterprise $184/month** (searchable snapshots, ES|QL federation to S3, SAML SSO) [citation:10]. **Best for**: Elastic-centric teams wanting managed Elasticsearch with tiered observability capabilities.

- **[Ably](https://ably.com/)**  
  **Realtime messaging with MAU-based pricing**—**Free up to 500 MAU**, **Pro from $29/month for 1,000 users** down to **2.3 cents/user/month at 50,000** [citation:8]. **What counts**: a person who opens a realtime connection or makes a REST request, identified by `clientId`—servers and agents don't count [citation:8][citation:25]. **Add products, pay the same**: Chat, Spaces, AI Transport don't change the MAU price within fair usage [citation:8]. **Best for**: teams wanting predictable realtime pricing based on user count, not message volume—accepting that `clientId` is required on end-user connections.

- **[Pusher Channels](https://pusher.com/)**  
  **Realtime messaging with fixed daily tiers**—**Sandbox free** (200K messages/day, 100 connections); **Startup $49/month** (1M messages, 500 connections); **Pro $99** (4M, 2,000); **Business $299** (10M, 5,000); **Growth $699** (40M, 15,000) [citation:26]. **Fan-out cost**: one publish to 50 subscribers = **51 messages** [citation:18][citation:26]. **Critical difference from Ably**: **concurrent connections are a hard limit**—once reached, new connections are blocked [citation:26]. **Best for**: teams wanting simple fixed-tier realtime pricing—accepting that fan-out consumes message quota quickly and connections are capped.

## Open-Source GitHub Projects

- **[VictoriaMetrics (open source)](https://github.com/VictoriaMetrics/VictoriaMetrics)**  
  **Fast, cost-effective time-series database**—single-node and cluster versions under Apache 2.0 [citation:20]. **Performance**: **10.2M points/s ingest**, **0.63 bytes/point** storage, **109 ms** for 20,000-series aggregation in one benchmark [citation:12]. **Capabilities**: PromQL-like MetricsQL, high cardinality optimization, up to **70× compression** vs. TimescaleDB, high-latency IO optimization [citation:20]. **Best for**: teams wanting the highest ingestion and compression performance—accepting that it is metrics-focused, not full SQL.

- **[QuestDB (open source)](https://github.com/questdb/questdb)**  
  **High-performance time-series database with three-tier storage**—**WAL hot ingest**, **real-time SQL on live data**, **Parquet cold storage** [citation:19]. **SQL extensions**: `SAMPLE BY`, `LATEST ON`, `ASOF JOIN`, `WINDOW JOIN`, `HORIZON JOIN` [citation:19][citation:27]. **Performance**: **2.38M points/s ingest**, **20.4 bytes/point** storage, **84.5 ms** for 20,000-series aggregation [citation:12]. **Best for**: teams wanting SQL-native time-series with market-data joins and Parquet archival—accepting that it is not a general-purpose OLAP engine.

- **[TimescaleDB (open source)](https://github.com/timescale/timescaledb)**  
  **Postgres extension for time-series**—hypertables, continuous aggregates, compression [citation:1]. **Performance**: **1.2M points/s ingest**, **25.1 bytes/point** storage, **1.2 s** for 20,000-series aggregation [citation:12]. **Best for**: teams already on Postgres wanting time-series capabilities—accepting that purpose-built engines outperform it on ingestion, compression, and high-cardinality queries [citation:12].

- **[InfluxDB 3 Core (open source)](https://github.com/influxdata/influxdb)**  
  **Free, open-source InfluxDB 3** (MIT/Apache 2.0)—single-node workloads querying recent data [citation:16]. **Critical limitation**: **432 Parquet files per query** (~72 hours per table) with **no compaction**—long-history analytics require Enterprise (quote-only) [citation:16][citation:24]. **Performance**: InfluxDB 2.x showed **6.1 s** for 20,000-series aggregation in one benchmark—the "cardinality collapse" [citation:12]. **Best for**: recent-data monitoring and edge nodes that don't need HA—accepting the file cap and cardinality limitations.

- **[ClickHouse (open source)](https://github.com/ClickHouse/ClickHouse)**  
  **Columnar OLAP database with time-series capabilities**—**12.2M points/s ingest**, **~0.5 bytes/point** storage, **59 ms** for 20,000-series aggregation [citation:12]. **Time-series features**: `SAMPLE BY`, materialized views, Kafka engine for near-real-time [citation:11]. **Best for**: teams wanting the highest ingestion and query performance for time-series and logs—accepting that it is not a dedicated TSDB and lacks native time-series optimizations.

### Additional Strong Open-Source Options

- **Apache Druid** — Real-time analytics database optimized for fixed-dimension time-series with ingest-time rollup [citation:11]. **Best for**: teams needing cheap dashboard queries with pre-aggregation—accepting complex multi-role operations.
- **Apache Pinot** — Real-time distributed OLAP datastore for high-QPS user-facing analytics [citation:11]. **Best for**: teams needing sub-second p99 at high concurrency—accepting denormalized table requirements.
- **Grafana Alloy / OpenTelemetry Collector** — Collection pipelines for time-series metrics and traces [citation:7]. **Best for**: teams building custom ingestion pipelines.

**Frameworks for building custom systems**: For **maximum ingestion and compression performance**, **VictoriaMetrics** delivers 10.2M points/s and 0.63 bytes/point—accepting metrics-focused capabilities [citation:12][citation:20]. For **SQL-native time-series with market-data joins**, **QuestDB** provides `ASOF JOIN`, `WINDOW JOIN`, and `HORIZON JOIN` with Parquet archival [citation:19][citation:27]. For **Postgres compatibility**, **TimescaleDB** provides hypertables and continuous aggregates—accepting slower high-cardinality performance [citation:12]. For **free recent-data monitoring**, **InfluxDB 3 Core** is MIT/Apache 2.0—accepting the 432-file cap [citation:16]. For **ad-hoc SQL and logs**, **ClickHouse** delivers 59 ms cardinality queries—accepting that it is not a dedicated TSDB [citation:12]. **No open-source project matches Tiger Cloud's managed operations with published pricing** or **Confluent's Kafka-native materialized views with idle-zero billing** [citation:1].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Time-series engines have dramatically different performance profiles**: VictoriaMetrics stores **0.63 bytes/point** and aggregates 20,000 series in **109 ms**; TimescaleDB takes **1.2 s** for the same test; InfluxDB 2.x takes **6.1 s**—the "cardinality collapse" [citation:12]. Choose based on your actual cardinality and query patterns, not vendor benchmarks.
- **InfluxDB 3 Core has a 432-file cap**: It writes one Parquet file per 10-minute block per table and never compacts—**432 files ≈ 72 hours** per table [citation:16][citation:24]. Long-history analytics require Enterprise (quote-only) or Cloud Dedicated [citation:16].
- **Tiger Cloud storage costs assume 5× compression**: **$0.177/GB-month** (Performance) and **$0.212/GB-month** (Scale) only hold if your data compresses 5× [citation:1]. Tiered storage to object storage at **$0.021/GB-month** bills the **original uncompressed size**—1 TB raw costs ~$21/month regardless of compression [citation:1].
- **Confluent's Real-Time Context Engine bills when streaming even without queries**: If data is streaming in but no queries run, you are **still charged for compute** to keep the table materialized . Charges scale to zero only when **both** throughput and queries stop .
- **Ably vs. Pusher pricing models are fundamentally different**: Ably prices by **MAU**—add products, pay the same within fair usage [citation:8]. Pusher prices by **fixed daily tiers** of messages and connections—**fan-out consumes message quota** (one publish to 50 subscribers = 51 messages), and **concurrent connections are a hard limit** [citation:18][citation:26].
- **QuestDB Cloud pricing is hourly**: **$0.345/hour** (~$252/month estimated)—storage savings come from up to **80% compression** [citation:5]. Verify current rates and region availability before committing.

---

**Made for data engineers, platform teams, and architects evaluating time-series data streaming and storage infrastructure.**  
Let's make time-series choices more open, cardinality-aware, and honestly scoped.
