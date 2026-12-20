<!-- =========================================================
     ILIASS GZOULI — CLOUD DATA ENGINEER
========================================================== -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:020617,50:0f172a,100:0369a1&text=Iliass%20Gzouli&fontSize=44&fontColor=f8fafc&fontAlignY=36&desc=Cloud%20Data%20Engineer%20%E2%80%A2%20Batch%20%26%20Streaming%20Pipelines&descAlignY=58&descSize=16&animation=fadeIn"/>

<a href="https://www.linkedin.com/in/iliass-gzouli-b0615a324/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:iliassgzouli@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://github.com/IliassGzouli/data-engineering-labs"><img src="https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=github&logoColor=white"/></a>
<img src="https://img.shields.io/badge/Open%20to-PFE%20Internship%202027-059669?style=for-the-badge"/>

</div>

<br>

## 👋 About me

I'm a **Data Engineering student** (engineering cycle in Data Science & IoT, SupMTI Rabat) focused on building **reliable, tested and reproducible data pipelines**, from ingestion to analytics-ready data.

- ☁️ I build **cloud data pipelines on AWS** (S3, Glue, Athena), orchestrated with **Airflow**
- 🧱 I model analytics warehouses with **dbt** using a **Bronze / Silver / Gold** architecture
- ⚡ I'm building a **streaming pipeline** with **Kafka → PySpark → Delta Lake**
- 🧪 I treat data quality as code: validation, quarantine, pytest, dbt tests, CI on every push
- 🎯 **Looking for a PFE internship (2027)** in Data Engineering, in Rabat / Casablanca / Remote

<br>

## 🛠️ Tech stack

<table>
<tr>
<td width="180"><b>Languages</b></td>
<td>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white"/>
</td>
</tr>
<tr>
<td><b>Cloud</b></td>
<td>
<img src="https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20Glue-8C4FFF?style=flat-square&logo=amazonwebservices&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20Athena-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/>
</td>
</tr>
<tr>
<td><b>Orchestration & Streaming</b></td>
<td>
<img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white"/>
<img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white"/>
</td>
</tr>
<tr>
<td><b>Processing</b></td>
<td>
<img src="https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Parquet-50ABF1?style=flat-square&logo=apacheparquet&logoColor=white"/>
</td>
</tr>
<tr>
<td><b>Storage & Modeling</b></td>
<td>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black"/>
<img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white"/>
</td>
</tr>
<tr>
<td><b>Quality & DevOps</b></td>
<td>
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
</td>
</tr>
<tr>
<td><b>BI</b></td>
<td>
<img src="https://img.shields.io/badge/Metabase-509EE3?style=flat-square&logo=metabase&logoColor=white"/>
</td>
</tr>
<tr>
<td><b>In progress</b></td>
<td>
<img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white"/>
<img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat-square&logo=delta&logoColor=white"/>
<img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white"/>
<img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white"/>
</td>
</tr>
</table>

<br>

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### ☁️ NYC Taxi — Cloud Lakehouse
Monthly AWS pipeline that turns raw NYC Yellow Taxi trips into partitioned, queryable data.

- Airflow DAG → S3 zones (raw / processed / quality)
- Partitioning by year & month, Glue crawlers → Athena
- Invalid trips quarantined, not silently dropped

**~3.7M rows / month · 45,802 rows quarantined · 40 tests**

<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/>
<img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>

[**→ View repository**](https://github.com/IliassGzouli/data-engineering-labs/tree/main/nyc-taxi-cloud-lakehouse)

</td>
<td width="50%" valign="top">

### 🛒 E-commerce Analytics Warehouse
Star-schema warehouse built on the Olist dataset, ready for BI.

- Bronze / Silver / Gold layers with dbt on DuckDB
- Dimensions + facts (orders, items, payments, reviews)
- dbt tests + quarantine of invalid records
- CI runs `pytest` and `dbt build` on every push

**~1.2M rows modeled · Metabase dashboards**

<img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white"/>
<img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black"/>
<img src="https://img.shields.io/badge/CI-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>

[**→ View repository**](https://github.com/IliassGzouli/data-engineering-labs)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🌍 AERIS — Morocco Air Quality
Hourly air-quality tracking for 9 Moroccan cities.

- Open-Meteo API → Airflow 3 → PostgreSQL 17
- Dynamic task mapping (one task per city)
- Incremental & idempotent loads, historical backfill
- Retries, timeouts, Dockerized, CI

**9 cities · hourly runs · safe re-execution**

<img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>

[**→ View repository**](https://github.com/IliassGzouli/data-engineering-labs)

</td>
<td width="50%" valign="top">

### ⚡ Realtime Commerce Lakehouse
Streaming pipeline for real-time e-commerce events. *(in progress)*

- ✅ Event generator + Kafka producer
- ✅ `commerce.events` topic, 3 partitions, Dockerized Kafka
- 🔄 PySpark Structured Streaming consumer
- 🔄 Delta Lake Bronze / Silver layers

**Kafka → PySpark → Delta Lake**

<img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white"/>
<img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white"/>
<img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat-square&logo=delta&logoColor=white"/>

[**→ View repository**](https://github.com/IliassGzouli/data-engineering-labs/tree/main/realtime-commerce-lakehouse)

</td>
</tr>
</table>

<br>

## 📊 GitHub activity

<div align="center">

<img height="165" src="https://github-stats-extended.vercel.app/api?username=IliassGzouli&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=38bdf8&text_color=c9d1d9&icon_color=38bdf8&hide=issues"/>
<img height="165" src="https://streak-stats.demolab.com?user=IliassGzouli&hide_border=true&background=0D1117&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8&sideLabels=C9D1D9&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=8B949E"/>

<br>

<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=IliassGzouli&bg_color=0d1117&color=8b949e&line=38bdf8&point=f8fafc&area=true&area_color=0369a1&hide_border=true&radius=6&custom_title=Contribution%20activity"/>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IliassGzouli/IliassGzouli/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/IliassGzouli/IliassGzouli/output/github-contribution-grid-snake.svg"/>
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/IliassGzouli/IliassGzouli/output/github-contribution-grid-snake-dark.svg"/>
</picture>

</div>

<br>

## 🧭 How I build pipelines

| Principle | In practice |
|---|---|
| **Fail fast on bad data** | Validation rules and quarantine zones, never silent drops |
| **Idempotent by design** | Any run can be replayed without duplicates |
| **Tested** | pytest for Python logic, dbt tests for models |
| **Automated** | CI on every push, scheduled orchestration with Airflow |
| **Reproducible** | Dockerized environments, clean repo structure, meaningful commits |

<br>

## 🏅 Certifications

<img src="https://img.shields.io/badge/Databricks-Platform%20Administrator%20Accreditation-FF3621?style=flat-square&logo=databricks&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-AI%20Fundamentals%20and%20the%20Cloud-232F3E?style=flat-square&logo=amazonwebservices&logoColor=FF9900"/>
<img src="https://img.shields.io/badge/UC%20Davis-SQL%20for%20Data%20Science-0056D2?style=flat-square&logo=coursera&logoColor=white"/>

<br>

## 📫 Let's connect

<div align="center">

I'm open to **PFE internship** opportunities and conversations about data engineering.

<a href="https://www.linkedin.com/in/iliass-gzouli-b0615a324/"><img src="https://img.shields.io/badge/LinkedIn-Iliass%20Gzouli-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<a href="mailto:iliassgzouli@gmail.com"><img src="https://img.shields.io/badge/Email-iliassgzouli@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"/></a>

<sub>Rabat, Morocco 🇲🇦</sub>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=100&section=footer&color=0:0369a1,50:0f172a,100:020617"/>
