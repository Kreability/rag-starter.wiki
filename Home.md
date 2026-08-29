<html><head></head><body><h1>Enterprise RAG Starter Documentation</h1><p>Welcome to the <strong>Kreability RAG Starter</strong> documentation.</p><p>This repository provides an <strong>enterprise-ready, open-source Retrieval-Augmented Generation (RAG) boilerplate</strong> for building production-grade AI knowledge bases.</p><p>It combines a <strong>Django 5.1 REST backend</strong>, <strong>Next.js 16 (React 19) frontend</strong>, <strong>Qdrant vector database</strong>, asynchronous background processing, hybrid retrieval, and flexible LLM provider integrations into a complete RAG architecture.</p><hr><h2>Technical Stack &amp; Architecture</h2><pre><code class="language-text">             +-----------------------+
             |   Next.js 16 Frontend |
             |  (React 19 + Tailwind)|
             +-----------+-----------+
                         |
                  REST / JWT Auth
                         |
             +-----------v-----------+
             |   Django 5.1 Backend  |
             | (DRF + Celery Worker) |
             +-----+-----------+-----+
                   |           |
        Embeddings |           | Async Tasks
                   v           v
       +-----------+--+     +--+-----------+
       | Qdrant Vector|     | PostgreSQL 17 |
       |   Database   |     |   + Redis 7   |
       +--------------+     +---------------+
</code></pre><h3>Core Technologies</h3><ul><li><p><strong>Frontend:</strong> Next.js 16, React 19, Tailwind CSS</p></li><li><p><strong>Backend:</strong> Python 3.13, Django 5.1, Django REST Framework, Celery</p></li><li><p><strong>Vector Database:</strong> Qdrant with hybrid dense + sparse BM25 search</p></li><li><p><strong>Database:</strong> PostgreSQL 17</p></li><li><p><strong>Cache &amp; Message Broker:</strong> Redis 7</p></li><li><p><strong>Object Storage:</strong> MinIO (S3-compatible)</p></li><li><p><strong>Reranking:</strong> FlashRank cross-encoder</p></li><li><p><strong>Observability:</strong> Langfuse (optional tracing)</p></li></ul><hr><h2>Key Features</h2><h3>Hybrid Retrieval Pipeline</h3><p>Combines <strong>dense semantic embeddings</strong> with <strong>sparse BM25 keyword matching</strong> through Qdrant to improve retrieval accuracy across both semantic and exact-match queries.</p><h3>Cross-Encoder Reranking</h3><p>Uses <strong>FlashRank</strong> to re-score retrieved candidates and remove irrelevant context before passing information to the LLM.</p><h3>Flexible LLM Providers</h3><p>Supports both local and cloud-based inference providers, including:</p><ul><li><p>Ollama</p></li><li><p>vLLM</p></li><li><p>OpenAI</p></li><li><p>Azure OpenAI</p></li><li><p>OpenRouter</p></li></ul><h3>Multi-Format Ingestion</h3><p>Ingest knowledge from multiple sources and formats:</p><ul><li><p>PDF</p></li><li><p>DOCX</p></li><li><p>XLSX</p></li><li><p>Raw HTML</p></li><li><p>Web sitemaps</p></li><li><p>Confluence pages</p></li></ul><h3>Security &amp; Multi-Tenancy</h3><p>Designed for multi-user and multi-tenant environments with:</p><ul><li><p>Tenant-isolated data access</p></li><li><p>JWT authentication</p></li><li><p>Rate limiting</p></li><li><p>Prompt-injection protection</p></li><li><p>Controlled document access</p></li></ul><hr><h1>Quickstart Guide</h1><h2>Prerequisites</h2><p>Before getting started, make sure you have:</p><ul><li><p><a href="https://www.docker.com/products/docker-desktop/">Docker Desktop</a> installed</p></li><li><p>Git installed</p></li><li><p>Access to the repository</p></li></ul><hr><h2>1. Clone &amp; Setup Environment</h2><p>Clone the repository and create your local environment configuration:</p><pre><code class="language-bash">git clone https://github.com/Kreability/rag-starter.git
cd rag-starter
cp .env.example .env
</code></pre><p>Update the <code inline="">.env</code> file with the required configuration and API credentials.</p><hr><h2>2. Launch Services with Docker</h2><p>Run the complete stack with a single command:</p><pre><code class="language-bash">docker compose up -d --build
</code></pre><p>This starts the required services, including:</p><ul><li><p>Next.js frontend</p></li><li><p>Django API</p></li><li><p>Celery workers</p></li><li><p>PostgreSQL</p></li><li><p>Redis</p></li><li><p>Qdrant</p></li><li><p>MinIO</p></li></ul><hr><h2>3. Access Services</h2><p>Once the containers are running, the services are available at:</p>
Service | URL
-- | --
Web UI | http://localhost:3000
Django API | http://localhost:8000/api/
Qdrant Dashboard | http://localhost:6333/dashboard

<hr><h1>Architectural Deep Dive</h1><h2>Data Ingestion Flow</h2><p>The ingestion pipeline processes documents asynchronously before making them available for retrieval.</p><h3>1. Document Upload</h3><p>Users upload documents through the <strong>Next.js frontend</strong>.</p><p>Files are stored in <strong>MinIO</strong>, providing S3-compatible object storage.</p><h3>2. Background Processing</h3><p>After upload, a <strong>Celery background task</strong> processes the document.</p><p>The worker:</p><ol><li><p>Extracts the document text.</p></li><li><p>Cleans and normalizes the content.</p></li><li><p>Splits the content into manageable chunks.</p></li><li><p>Generates dense embeddings.</p></li><li><p>Generates sparse BM25 representations.</p></li><li><p>Associates metadata with each chunk.</p></li></ol><h3>3. Vector Indexing</h3><p>The generated dense and sparse vectors, along with their metadata, are indexed inside <strong>Qdrant</strong>.</p><p>This allows the system to perform hybrid retrieval against the processed knowledge base.</p><hr><h1>Retrieval &amp; Generation Flow</h1><h2>1. Query Rewriting</h2><p>When a user submits a question, the system first analyzes the query.</p><p>The query can be contextually rewritten to improve retrieval quality and produce better search queries.</p><hr><h2>2. Hybrid Search</h2><p>The rewritten query is used to perform hybrid retrieval inside <strong>Qdrant</strong>.</p><p>The retrieval pipeline combines:</p><ul><li><p><strong>Dense vector search</strong> for semantic similarity</p></li><li><p><strong>Sparse BM25 search</strong> for keyword and exact-term matching</p></li></ul><p>Combining both approaches helps retrieve relevant documents even when the user's wording differs from the source material.</p><hr><h2>3. Reranking</h2><p>The initial retrieval results are passed through <strong>FlashRank</strong>.</p><p>The cross-encoder evaluates the relationship between the user query and retrieved chunks and assigns relevance scores.</p><p>Low-quality or irrelevant candidates can then be removed before generation.</p><hr><h2>4. Context Construction</h2><p>The highest-ranking chunks are assembled into the context provided to the LLM.</p><p>The system uses the retrieved information as grounding context rather than relying exclusively on the model's internal knowledge.</p><hr><h2>5. LLM Generation</h2><p>The final context and user query are sent to the configured LLM provider.</p><p>Depending on the deployment configuration, the request can be handled by:</p><ul><li><p>Ollama</p></li><li><p>vLLM</p></li><li><p>OpenAI</p></li><li><p>Azure OpenAI</p></li><li><p>OpenRouter</p></li></ul><p>The LLM generates a response grounded in the retrieved knowledge.</p><hr><h1>Complete RAG Pipeline</h1><pre><code class="language-text">                    USER QUERY
                         |
                         v
                 +---------------+
                 | Query Rewrite |
                 +-------+-------+
                         |
                         v
              +---------------------+
              |   Hybrid Retrieval  |
              |                     |
              | Dense + Sparse BM25 |
              +----------+----------+
                         |
                         v
                +----------------+
                |   FlashRank    |
                |   Reranking    |
                +-------+--------+
                        |
                        v
                +---------------+
                | Context Build |
                +-------+-------+
                        |
                        v
                 +-------------+
                 | LLM Provider |
                 | Ollama/vLLM  |
                 | OpenAI/etc.  |
                 +------+------+
                        |
                        v
                   FINAL ANSWER
</code></pre><hr><h1>Observability</h1><p>The architecture optionally supports <strong>Langfuse</strong> for tracing and observability.</p><p>Langfuse can be used to monitor and analyze:</p><ul><li><p>LLM requests</p></li><li><p>Retrieval performance</p></li><li><p>Prompt and response traces</p></li><li><p>Latency</p></li><li><p>Token usage</p></li><li><p>Generation behavior</p></li></ul><p>This makes it easier to debug and optimize the RAG pipeline in production.</p><hr><h1>Project Goals</h1><p>The goal of <strong>Kreability RAG Starter</strong> is to provide a strong foundation for teams building AI-powered knowledge systems without having to implement the entire RAG infrastructure from scratch.</p><p>The architecture is designed to be:</p><ul><li><p><strong>Production-oriented</strong></p></li><li><p><strong>Self-hostable</strong></p></li><li><p><strong>Extensible</strong></p></li><li><p><strong>Multi-tenant</strong></p></li><li><p><strong>LLM-provider agnostic</strong></p></li><li><p><strong>Docker-first</strong></p></li><li><p><strong>Open-source friendly</strong></p></li></ul><p>From document ingestion to hybrid retrieval, reranking, and LLM generation, the starter provides the core building blocks required to build a modern RAG application.</p></body></html># Enterprise RAG Starter Documentation

Welcome to the **Kreability RAG Starter** documentation.

This repository provides an **enterprise-ready, open-source Retrieval-Augmented Generation (RAG) boilerplate** for building production-grade AI knowledge bases.

It combines a **Django 5.1 REST backend**, **Next.js 16 (React 19) frontend**, **Qdrant vector database**, asynchronous background processing, hybrid retrieval, and flexible LLM provider integrations into a complete RAG architecture.

---

## Technical Stack & Architecture

```text
             +-----------------------+
             |   Next.js 16 Frontend |
             |  (React 19 + Tailwind)|
             +-----------+-----------+
                         |
                  REST / JWT Auth
                         |
             +-----------v-----------+
             |   Django 5.1 Backend  |
             | (DRF + Celery Worker) |
             +-----+-----------+-----+
                   |           |
        Embeddings |           | Async Tasks
                   v           v
       +-----------+--+     +--+-----------+
       | Qdrant Vector|     | PostgreSQL 17 |
       |   Database   |     |   + Redis 7   |
       +--------------+     +---------------+
```

### Core Technologies

* **Frontend:** Next.js 16, React 19, Tailwind CSS
* **Backend:** Python 3.13, Django 5.1, Django REST Framework, Celery
* **Vector Database:** Qdrant with hybrid dense + sparse BM25 search
* **Database:** PostgreSQL 17
* **Cache & Message Broker:** Redis 7
* **Object Storage:** MinIO (S3-compatible)
* **Reranking:** FlashRank cross-encoder
* **Observability:** Langfuse (optional tracing)

---

## Key Features

### Hybrid Retrieval Pipeline

Combines **dense semantic embeddings** with **sparse BM25 keyword matching** through Qdrant to improve retrieval accuracy across both semantic and exact-match queries.

### Cross-Encoder Reranking

Uses **FlashRank** to re-score retrieved candidates and remove irrelevant context before passing information to the LLM.

### Flexible LLM Providers

Supports both local and cloud-based inference providers, including:

* Ollama
* vLLM
* OpenAI
* Azure OpenAI
* OpenRouter

### Multi-Format Ingestion

Ingest knowledge from multiple sources and formats:

* PDF
* DOCX
* XLSX
* Raw HTML
* Web sitemaps
* Confluence pages

### Security & Multi-Tenancy

Designed for multi-user and multi-tenant environments with:

* Tenant-isolated data access
* JWT authentication
* Rate limiting
* Prompt-injection protection
* Controlled document access

---

# Quickstart Guide

## Prerequisites

Before getting started, make sure you have:

* [[Docker Desktop](https://www.docker.com/products/docker-desktop/)](https://www.docker.com/products/docker-desktop/) installed
* Git installed
* Access to the repository

---

## 1. Clone & Setup Environment

Clone the repository and create your local environment configuration:

```bash
git clone https://github.com/Kreability/rag-starter.git
cd rag-starter
cp .env.example .env
```

Update the `.env` file with the required configuration and API credentials.

---

## 2. Launch Services with Docker

Run the complete stack with a single command:

```bash
docker compose up -d --build
```

This starts the required services, including:

* Next.js frontend
* Django API
* Celery workers
* PostgreSQL
* Redis
* Qdrant
* MinIO

---

## 3. Access Services

Once the containers are running, the services are available at:

| Service          | URL                             |
| ---------------- | ------------------------------- |
| Web UI           | http://localhost:3000/           |
| Django API       | http://localhost:8000/api/      |
| Qdrant Dashboard | http://localhost:6333/dashboard |

---

# Architectural Deep Dive

## Data Ingestion Flow

The ingestion pipeline processes documents asynchronously before making them available for retrieval.

### 1. Document Upload

Users upload documents through the **Next.js frontend**.

Files are stored in **MinIO**, providing S3-compatible object storage.

### 2. Background Processing

After upload, a **Celery background task** processes the document.

The worker:

1. Extracts the document text.
2. Cleans and normalizes the content.
3. Splits the content into manageable chunks.
4. Generates dense embeddings.
5. Generates sparse BM25 representations.
6. Associates metadata with each chunk.

### 3. Vector Indexing

The generated dense and sparse vectors, along with their metadata, are indexed inside **Qdrant**.

This allows the system to perform hybrid retrieval against the processed knowledge base.

---

# Retrieval & Generation Flow

## 1. Query Rewriting

When a user submits a question, the system first analyzes the query.

The query can be contextually rewritten to improve retrieval quality and produce better search queries.

---

## 2. Hybrid Search

The rewritten query is used to perform hybrid retrieval inside **Qdrant**.

The retrieval pipeline combines:

* **Dense vector search** for semantic similarity
* **Sparse BM25 search** for keyword and exact-term matching

Combining both approaches helps retrieve relevant documents even when the user's wording differs from the source material.

---

## 3. Reranking

The initial retrieval results are passed through **FlashRank**.

The cross-encoder evaluates the relationship between the user query and retrieved chunks and assigns relevance scores.

Low-quality or irrelevant candidates can then be removed before generation.

---

## 4. Context Construction

The highest-ranking chunks are assembled into the context provided to the LLM.

The system uses the retrieved information as grounding context rather than relying exclusively on the model's internal knowledge.

---

## 5. LLM Generation

The final context and user query are sent to the configured LLM provider.

Depending on the deployment configuration, the request can be handled by:

* Ollama
* vLLM
* OpenAI
* Azure OpenAI
* OpenRouter

The LLM generates a response grounded in the retrieved knowledge.

---

# Complete RAG Pipeline

```text
                    USER QUERY
                         |
                         v
                 +---------------+
                 | Query Rewrite |
                 +-------+-------+
                         |
                         v
              +---------------------+
              |   Hybrid Retrieval  |
              |                     |
              | Dense + Sparse BM25 |
              +----------+----------+
                         |
                         v
                +----------------+
                |   FlashRank    |
                |   Reranking    |
                +-------+--------+
                        |
                        v
                +---------------+
                | Context Build |
                +-------+-------+
                        |
                        v
                 +-------------+
                 | LLM Provider |
                 | Ollama/vLLM  |
                 | OpenAI/etc.  |
                 +------+------+
                        |
                        v
                   FINAL ANSWER
```

---

# Observability

The architecture optionally supports **Langfuse** for tracing and observability.

Langfuse can be used to monitor and analyze:

* LLM requests
* Retrieval performance
* Prompt and response traces
* Latency
* Token usage
* Generation behavior

This makes it easier to debug and optimize the RAG pipeline in production.

---

# Project Goals

The goal of **Kreability RAG Starter** is to provide a strong foundation for teams building AI-powered knowledge systems without having to implement the entire RAG infrastructure from scratch.

The architecture is designed to be:

* **Production-oriented**
* **Self-hostable**
* **Extensible**
* **Multi-tenant**
* **LLM-provider agnostic**
* **Docker-first**
* **Open-source friendly**

From document ingestion to hybrid retrieval, reranking, and LLM generation, the starter provides the core building blocks required to build a modern RAG application.