<div align="center">

<img src="assets/banner.svg" alt="Awesome Big Data &amp; Hadoop Platform Banner" width="100%" />

<br/><br/>

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Big-Data-Hadoop-Platform?style=flat-square)](https://github.com/ishandutta2007/Awesome-Big-Data-Hadoop-Platform/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Big-Data-Hadoop-Platform?style=flat-square)](https://github.com/ishandutta2007/Awesome-Big-Data-Hadoop-Platform/network/members)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>



---



# 🚀 Awesome Big Data & Hadoop Platform



> 🌟 A curated directory of leading managed cloud Big Data & Hadoop services, modern Data Lakehouse platforms, open-source distributed storage & compute engines (`HDFS`, `Spark`, `Flink`, `Trino`), open table formats (`Iceberg`, `Delta Lake`, `Hudi`), and petabyte-scale OLAP engines for **Distributed Data Processing**, **Hybrid Data Lakes**, and **Enterprise Lakehouse Analytics**.



---



## 📌 Overview



As enterprise data architectures evolve from on-premise **Apache Hadoop** clusters (`HDFS`, `YARN`, `Hive`, `HBase`) to cloud-native **Open Data Lakehouses** built on object storage (`S3`, `ADLS`, `GCS`, `MinIO`) and open table formats (`Apache Iceberg`, `Delta Lake`, `Apache Hudi`), **Big Data & Hadoop Platforms** remain the backbone of petabyte-scale ETL, SQL federation, and streaming analytics.



This repository tracks the end-to-end big data and Hadoop ecosystem:

- ☁️ **SaaS / Hosted Platforms**: Managed Hadoop/Spark cloud clusters (**Amazon EMR**, **Google Cloud Dataproc**, **Azure HDInsight**, **Oracle Big Data Service**, **Cloudera Data Platform**), unified lakehouse & warehouse platforms (**Databricks**, **Snowflake**), high-speed SQL query engines (**Starburst**, **Dremio**), and managed event streaming (**Confluent Cloud**).

- 🛠️ **Open-Source GitHub Projects**: Core Hadoop & distributed compute engines (**Apache Hadoop**, **Apache Spark**, **Apache Flink**, **Trino**, **Presto**), distributed storage & NoSQL databases (**MinIO**, **Apache HBase**, **Apache Cassandra**, **ClickHouse**, **Apache Doris**, **StarRocks**), open lakehouse table formats (**Apache Iceberg**, **Delta Lake**, **Apache Hudi**), and metadata/governance catalogs (**Apache Hive**, **Apache Polaris**, **Unity Catalog**, **Apache Ranger**, **Apache NiFi**).

- 📑 **Open Storage & Compute Standards**: Columnar file formats (`Apache Parquet`, `Apache ORC`, `Apache Avro`), in-memory interchange (`Apache Arrow`), and ACID lakehouse catalogs (`Iceberg REST Catalog`, `Hive Metastore`).



---



## 📑 Table of Contents



- [💡 What is a Big Data & Hadoop Platform?](#-what-is-a-big-data--hadoop-platform)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 What is a Big Data & Hadoop Platform?



| Architecture / Layer | Core Technologies | Primary Focus |

|:---|:---|:---|

| **Classic Managed Hadoop & Spark** | `HDFS`, `YARN`, `Hive`, `HBase`, `Spark`, `Presto` | 🐘 Managed elastic or hybrid clusters running legacy and modern Hadoop ecosystem workloads with enterprise security (`Kerberos`, `Ranger`, `Atlas`). |

| **Open Data Lakehouse** | `Iceberg`, `Delta Lake`, `Hudi`, `Parquet` + Object Storage | 🏠 Decoupling compute from cloud/on-prem object storage (`S3`, `GCS`, `MinIO`) while bringing ACID transactions, time travel, and schema evolution to data lakes. |

| **MPP SQL & Federated Query Engines** | `Trino`, `Presto`, `Dremio`, `StarRocks`, `ClickHouse` | ⚡ Sub-second distributed SQL analytics and cross-source federation across data lakes, relational databases, and streaming topics without data movement. |



---



## 📊 Sector Overview & Market Dynamics

> 🌐 **Market Size & Concentration:** The global Big Data and Data Lakehouse platform market exceeds **$70 billion** annually and is **moderately concentrated** at the infrastructure and lakehouse layer—where cloud hyperscalers (**AWS**, **Microsoft Azure**, **Google Cloud**, **Oracle**) alongside **Databricks** and **Snowflake** capture the majority of enterprise spend—while remaining **highly fragmented** across specialized open-source query engines, streaming brokers, and table-format tooling. As enterprises modernize on-premise **Hadoop** estates (`HDFS`, `Hive`, `Spark`) into **cloud-native and hybrid lakehouses** (`Apache Iceberg`, `Delta Lake`), open standards increasingly decouple storage from compute.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial managed Big Data, Hadoop, and Data Lakehouse platforms. Companies are **sorted by size (market cap/valuation/revenue, descending)**:



| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Supported Engines & Formats | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Azure HDInsight (Microsoft)](https://microsoft.com)** | **~$3.1T+ Market Cap** (NASDAQ: MSFT; $245B+ Microsoft annual revenue) | 🔷 Managed open-source analytics service in Azure for deploying enterprise **Apache Hadoop**, **Spark**, **Hive**, **HBase**, **Kafka**, and **Trino** (HDInsight on AKS) clusters. | Hadoop, Spark, Hive LLAP, HBase, Kafka, Flink, Trino | **Pay-as-you-go VM + HDInsight node surcharge** (Starts **~$0.016–$0.08/core-hr** + underlying Azure VM cost) | **$200 free credit for 30 days** for new Azure accounts |

| **[Amazon EMR (AWS)](https://amazon.com)** | **~$2.3T+ Market Cap** (NASDAQ: AMZN; $100B+ AWS annual revenue run rate) | 🟠 Industry-leading cloud big data platform running **Apache Spark**, **Hadoop**, **Hive**, **HBase**, **Flink**, and **Trino** on EC2, EKS, Outposts, or **EMR Serverless**. | Hadoop, Spark, Hive, HBase, Presto, Trino, Flink, Iceberg, Hudi, Delta | **Pay-as-you-go EMR surcharge** (Starts **~$0.011–$0.07/hr** per instance on top of EC2; Serverless by vCPU/GB-hr) | **No permanent free tier** for EMR clusters; AWS Free Tier covers small EC2/S3 usage |

| **[Google Cloud Dataproc](https://google.com)** | **~$2.2T+ Market Cap** (NASDAQ: GOOGL; $40B+ Google Cloud annual run rate) | ☁️ Fast, easy-to-use managed **Apache Spark** and **Apache Hadoop** service with 90-second cluster spin-up, autoscaling, and **Dataproc Serverless** for Spark. | Hadoop, Spark, Hive, Pig, Presto, Trino, Flink, Hudi, Iceberg | **Pay-as-you-go vCPU surcharge** (**$0.010 per vCPU-hour** on top of Compute Engine VM & storage costs) | **$300 in free credits for 90 days** for new Google Cloud accounts |

| **[Oracle Big Data Service (OCI)](https://oracle.com)** | **~$400B+ Market Cap** (NYSE: ORCL; $53B+ Oracle annual revenue) | 🔴 Automated, enterprise-grade managed **Apache Hadoop** and **Spark** clusters on Oracle Cloud Infrastructure with Kerberos security, Auto Scaling, and OCI Object Storage. | Hadoop (`HDFS`/`YARN`), Spark, Hive, HBase, Kafka, Trino, Iceberg, Delta | **Pay-as-you-go OCPU-hour** (Starts **~$0.04–$0.06/OCPU-hr** + underlying OCI compute/block storage) | **$300 in free credits for 30 days** for new Oracle Cloud accounts |

| **[Databricks](https://databricks.com)** | **$62B+ Valuation** ($10B+ raised, Series J; $3B+ ARR) | ⚡ Unified Data Intelligence Platform built by the creators of **Apache Spark** and **Delta Lake**, featuring **Photon** vectorized SQL, Unity Catalog, and Mosaic AI. | Apache Spark, Photon SQL, Delta Lake, Apache Iceberg, MLflow | **Pay-as-you-go DBU** (Starts **~$0.07–$0.15/DBU** for Jobs; **~$0.22–$0.55/DBU** for SQL/All-Purpose compute) | **14-day free trial** on AWS/Azure/GCP + **Databricks Free Edition** for learning |

| **[Snowflake](https://snowflake.com)** | **~$55B+ Market Cap** (NYSE: SNOW; $3.6B+ annual revenue) | ❄️ Cloud data warehouse and lakehouse platform supporting external and Snowflake-managed **Apache Iceberg** tables, **Snowpark** (Spark-compatible API), and multi-cloud sharing. | SQL, Snowpark (Python/Java/Scala), Apache Iceberg, Parquet | **Consumption-based credits** (Starts **~$2.00–$4.00 per Snowflake Credit** + cloud storage pass-through) | **$400 in free credits for 30 days** with full Iceberg & Snowpark access |

| **[Confluent Cloud](https://confluent.io)** | **~$8B+ Market Cap** (NASDAQ: CFLT; $960M+ annual revenue) | 🔄 Cloud-native data streaming platform built around **Apache Kafka**, **Apache Flink**, and **Tableflow** (materializing Kafka streams directly into **Apache Iceberg** & **Delta Lake**). | Apache Kafka, Apache Flink, Kafka Connect, Iceberg, Delta Lake | **Pay-as-you-go usage** (Basic clusters from **~$0.00** idle; Dedicated clusters from **~$1.50/hr**) | **$400 in free credits for 30 days** + free Basic tier quota |


---

## 🛠️ Open-Source GitHub Projects

### 🏆 Top Open-Source Repositories (Ranked by Stars)

| Repository | GitHub_Stars | Category | Description |
|:---|:---|:---|:---|
| **[minio/minio](https://github.com/minio/minio)** | [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers) | 🗄️ Object Storage | High-performance, S3-compatible object storage for cloud-native data lakes and AI/ML workloads. |
| **[ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse)** | [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) | ⚡ OLAP Database | Column-oriented real-time analytics DBMS for petabyte-scale SQL queries. |
| **[apache/spark](https://github.com/apache/spark)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers) | 🔥 Distributed Compute | Unified analytics engine for large-scale data processing, SQL, streaming, and ML. |
| **[apache/kafka](https://github.com/apache/kafka)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers) | 🔄 Event Streaming | Distributed event streaming platform for high-throughput data pipelines and integration. |
| **[apache/flink](https://github.com/apache/flink)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers) | 🌊 Stream Processing | Stateful computations over unbounded and bounded data streams at scale. |
| **[prestodb/presto](https://github.com/prestodb/presto)** | [![GitHub_Stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers) | 🔍 SQL Query Engine | Distributed SQL query engine for interactive analytics across heterogeneous data sources. |
| **[apache/doris](https://github.com/apache/doris)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) | 📊 MPP Analytical DB | Easy-to-use, high-performance, real-time analytical database based on MPP architecture. |
| **[apache/hadoop](https://github.com/apache/hadoop)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/hadoop?style=social&color=white)](https://github.com/apache/hadoop/stargazers) | 🐘 Core Hadoop | Foundational distributed storage (`HDFS`) and resource management (`YARN`) framework. |
| **[trinodb/trino](https://github.com/trinodb/trino)** | [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers) | 🚀 Federated SQL | Fast distributed SQL query engine for big data analytics and data lakehouse federation. |
| **[StarRocks/starrocks](https://github.com/StarRocks/starrocks)** | [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers) | ⭐ Lakehouse OLAP | Next-generation sub-second MPP OLAP database for real-time and lakehouse analytics. |
| **[apache/cassandra](https://github.com/apache/cassandra)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/cassandra?style=social&color=white)](https://github.com/apache/cassandra/stargazers) | 🗃️ NoSQL Database | Highly scalable, distributed wide-column NoSQL database designed for high availability. |
| **[apache/iceberg](https://github.com/apache/iceberg)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers) | 🧊 Open Table Format | High-performance open table format for huge analytic datasets with ACID transactions. |
| **[delta-io/delta](https://github.com/delta-io/delta)** | [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers) | 🔺 Open Table Format | Open-source storage framework enabling Lakehouse architectures with ACID guarantees. |
| **[apache/hudi](https://github.com/apache/hudi)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers) | ⚡ Data Lakehouse | Transactional data lake platform bringing stream processing and incremental updates to lakes. |
| **[apache/nifi](https://github.com/apache/nifi)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers) | 🔀 Data Ingestion | Easy-to-use, powerful, and reliable system to process and distribute data. |
| **[apache/hive](https://github.com/apache/hive)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/hive?style=social&color=white)](https://github.com/apache/hive/stargazers) | 🐝 Data Warehouse | Fault-tolerant distributed data warehouse system for querying large datasets in Hadoop. |
| **[apache/hbase](https://github.com/apache/hbase)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/hbase?style=social&color=white)](https://github.com/apache/hbase/stargazers) | 📦 Wide-Column Store | Distributed, scalable, big data store modeled after Google's Bigtable on HDFS. |
| **[unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog)** | [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers) | 📚 Open Catalog | Open, multi-modal catalog for data & AI across formats like Delta Lake and Iceberg. |
| **[apache/polaris](https://github.com/apache/polaris)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers) | 🧭 Iceberg Catalog | Open-source, interoperable catalog for Apache Iceberg built on the Iceberg REST spec. |
| **[apache/ranger](https://github.com/apache/ranger)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers) | 🛡️ Data Governance | Framework to enable, monitor, and manage comprehensive data security across Hadoop. |

---

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Big-Data-Hadoop-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Big-Data-Hadoop-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Big Data & Hadoop Platform**! 🙏 If you find this repository helpful, please consider:

- ⭐ **Starring** the repository on GitHub
- 🍴 **Forking** it to customize or contribute
- 📢 **Sharing** it with your team and the data engineering community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!

---

## 🤝 How to Contribute

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

---

## ⚖️ Disclaimer

Pricing, valuations, and Stars_Counts are subject to change. Always verify official vendor documentation for the latest figures.
