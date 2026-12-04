# Awesome-Big-Data-Hadoop-Platform

# Top Big Data & Hadoop Platform Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![Awesome](https://awesome.re)](https://github.com)
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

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

> The global Big Data and Data Lakehouse platform market exceeds **$70 billion** annually and is defined by the rapid modernization of on-premise **Hadoop** estates into **cloud-native and hybrid lakehouses**. Hyperscalers (**Amazon EMR**, **Google Cloud Dataproc**, **Azure HDInsight**, **Oracle Big Data Service**) and **Cloudera Data Platform (CDP)** provide direct lift-and-shift and hybrid upgrades for `HDFS`/`Hive`/`Spark` workloads, while **Databricks**, **Snowflake**, **Starburst**, and **Dremio** lead the open-table-format (`Apache Iceberg` & `Delta Lake`) lakehouse wave.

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
