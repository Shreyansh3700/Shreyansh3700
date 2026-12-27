
<div align="center">

# Hi, I'm Shreyansh 👋

### Data Engineer | AI Engineer | Distributed Data Systems

Building scalable data platforms, real-time streaming systems, and AI-powered applications.

<p>
  <a href="https://github.com/Shreyansh3700">
    <img src="https://img.shields.io/badge/GitHub-Shreyansh3700-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://linkedin.com/in/shreyans370">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://shreyanshpandey.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-Visit-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/>
  </a>
</p>

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=18&pause=1000&color=2F81F7&center=true&vCenter=true&width=750&lines=Data+Engineering+%7C+Spark+%26+Kafka;Lakehouse+Architecture+%7C+CDC+Pipelines;AI+Engineering+%7C+RAG+%26+Vector+Search;Production+Systems+%7C+Data+Quality" alt="Typing SVG"/>

</div>

---

## 🚀 About Me

I'm a **Data Engineer with 2.5+ years of experience** building and optimizing production data systems at Sprouts.ai.

My work spans distributed data processing, real-time streaming, lakehouse architecture, backend engineering, and AI-powered applications.

- 🔭 **Currently:** Building Spark, Kafka, and Iceberg/Nessie data platforms at Sprouts.ai.
- ⚡ **Pipeline Automation:** Reduced vendor data go-live time from 7 days to 3 days through automated, gated data promotion.
- 📊 **Real-Time Processing:** Built Kafka and Spark Streaming pipelines processing ~50 GB/day, improving data freshness from ~4 hours to under 30 minutes.
- 🚀 **Performance Optimization:** Reduced a Spark pipeline stage from ~170 minutes to 50–70 minutes.
- 🔍 **Data Reliability:** Investigated and fixed a 104.7M-row data loss issue in a 311M-row Snowflake-to-S3 export.
- 🤖 **AI Engineering:** Built RAG systems, semantic caching, vector search services, and LLM observability infrastructure.
- 💬 **Interests:** Distributed systems, data platform engineering, lakehouses, RAG architectures, and production AI systems.

---

## 🛠️ Tech Stack

### Languages & Backend

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
</p>

### Data Engineering & Distributed Systems

<p>
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="Apache Spark"/>
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Apache Kafka"/>
  <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Apache Airflow"/>
</p>

**Additional technologies:** Apache Iceberg · Project Nessie · Debezium · CDC · ETL/ELT · Lakehouse Architecture

### AI & LLM Engineering

<p>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain"/>
</p>

**Additional technologies:** RAG · Milvus · Vector Search · Hybrid Retrieval · BM25 · Cross-Encoder Reranking · Semantic Caching · LLM Observability

### Databases & Storage

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white" alt="Elasticsearch"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB"/>
</p>

**Additional storage:** MinIO · Amazon S3 · Azure Blob Storage · Google Cloud Storage

### Infrastructure, Quality & Observability

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana"/>
</p>

**Additional tools:** Great Expectations · Pytest · Data Reconciliation · Pipeline Monitoring

---

## 📌 Featured Projects

### 1. Real-Time Commerce Lakehouse Platform

**[View Repository →](https://github.com/Shreyansh3700/commerce-lakehouse-platform)**

An end-to-end CDC platform streaming PostgreSQL changes through Debezium, Kafka, and Spark Structured Streaming into an Apache Iceberg lakehouse.

**Tech Stack:** PySpark · Kafka · Debezium · Iceberg · Nessie · PostgreSQL · MinIO

- Built Bronze, Silver, and Gold lakehouse layers handling 1M+ orders and 2M+ order items.
- Implemented WAL LSN-based ordering to handle duplicate and out-of-order CDC events safely.
- Designed schema evolution using expand-contract patterns.
- Integrated Great Expectations quality gates and entity-level dead-letter queues.
- Built six analytics-ready Gold tables covering sales, customers, inventory, fulfillment, and payments.

### 2. Nexus Knowledge Engine | RAG Platform

**[View Repository →](https://github.com/Shreyansh3700/nexus-rag)**

A document intelligence platform using Retrieval-Augmented Generation to deliver context-aware answers with page-level citations.

**Tech Stack:** Python · FastAPI · LangChain · OpenAI · Milvus · Redis · PostgreSQL · Docker

- Built asynchronous document ingestion with idempotent retries, exponential backoff, and SHA-256 deduplication.
- Implemented hybrid retrieval using dense vector search and BM25 with Reciprocal Rank Fusion.
- Added a dedicated cross-encoder reranking service with graceful fallback.
- Implemented authenticated multi-session conversations and persistent chat history.
- Enabled real-time response streaming through Server-Sent Events (SSE).

### 3. Incremental ARR Data Warehouse

**[View Repository →](https://github.com/Shreyansh3700/incremental-arr-warehouse)**

An incremental data warehouse transforming technology-news data into structured, queryable ARR observations.

**Tech Stack:** Python · DuckDB · RapidFuzz · Sentence Transformers · Pytest

- Designed Bronze, Silver, and Gold processing layers with idempotent ingestion.
- Implemented watermark-based incremental processing and backfills.
- Built entity resolution using exact and fuzzy company-name matching.
- Developed semantic and hybrid search over processed articles.
- Created 37 automated tests covering duplicates, corrections, and late-arriving records.

---

## 📈 Production Engineering Highlights

| Area | Engineering Impact |
|---|---|
| Batch Processing | Checkpointed Spark processing across ~700M records |
| Streaming | ~50 GB/day through Kafka and Spark Streaming |
| Data Freshness | Improved from ~4 hours to under 30 minutes |
| Pipeline Optimization | Reduced processing stage from ~170 to 50–70 minutes |
| Query Optimization | ~70% improvement versus unpartitioned Parquet |
| Data Reliability | Fixed 104.7M missing rows in a 311M-row export |
| API Optimization | 40% fewer external API calls using semantic caching |
| API Latency | Reduced from 450ms to 200ms |
| Search Optimization | Reduced Elasticsearch search latency from 1s to 20ms |

---

## 🌐 Connect With Me

<p align="center">
  <a href="https://github.com/Shreyansh3700">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://linkedin.com/in/shreyans370">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://shreyanshpandey.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/>
  </a>
  <a href="mailto:pandeyshreyansh46@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

<div align="center">

*Building reliable data systems and exploring the intersection of Data Engineering and AI.*

</div>
