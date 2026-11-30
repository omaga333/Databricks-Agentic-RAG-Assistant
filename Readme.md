# 🤖 Databricks End-to-End Customer Service AI Agent

[![Databricks](https://img.shields.io/badge/Databricks-Free%20Edition-FF3621?style=for-the-badge&logo=databricks&logoColor=white)](https://www.databricks.com/)
[![MLflow](https://img.shields.io/badge/MLflow-Tracing%20%26%20Registry-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)](https://mlflow.org/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Unity Catalog](https://img.shields.io/badge/Unity%20Catalog-Governance-00A972?style=for-the-badge)](https://www.databricks.com/product/unity-catalog)

An end-to-end **Agentic AI Customer Service Assistant** built entirely on **Databricks Free Edition**. This intelligent agent seamlessly combines **Unstructured Knowledge (RAG over PDFs)** and **Structured Knowledge (Delta Tables via Unity Catalog Functions)** to answer complex customer inquiries, verify return policies, and retrieve real-time customer service history through an interactive **Databricks App**.

---

## 🏗️ System Architecture

<img width="1376" height="768" alt="Gemini_Generated_Image_rqsjz2rqsjz2rqsj" src="https://github.com/user-attachments/assets/13aaf1d6-7289-4fe3-aeb0-085c308b73ca" />

### How It Works
1. **Unstructured Knowledge Base (RAG Pipeline):** Product manuals and brochures (PDFs) are ingested into Unity Catalog Volumes, parsed, chunked, and enriched with product metadata. Text is converted into dense vector embeddings and indexed using **Databricks Vector Search** (Hybrid Search).
2. **Structured Knowledge Base (SQL Tools):** Operational data (customer service logs, return policies, and product catalogs) are stored in **Delta Tables** and exposed to the LLM safely via governed **Unity Catalog (UC) SQL Functions**.
3. **DB Agent (Reasoning Engine):** Powered by **GPT OSS 120B**, the agent dynamically decides whether to query the Vector Search Endpoint, execute a UC Function, or combine both to formulate accurate, grounded responses.
4. **Deployment & Observability:** The agent is registered in Unity Catalog, deployed via a **Model Serving Endpoint** (with Scale-to-Zero enabled), served to end users through a **Databricks Chat App**, and monitored end-to-end using **MLflow Traces**.

---

## ✨ Key Features

- **Hybrid Knowledge Retrieval:** Simultaneously reasons over unstructured product specifications (PDFs) and structured transactional records (CSV/Delta Tables).
- **Governed Tool Calling:** Uses Unity Catalog Functions (`UDFs`) to ensure secure, deterministic SQL execution for sensitive customer lookups.
- **Full Observability with MLflow:** Every reasoning step, tool invocation, latency metric, and token count is traced and debuggable in real time.
- **Production-Ready UI:** Deployed as a standalone web application using **Databricks Apps** (`Chat UI`) with proper endpoint access scoping.
- **Cost-Optimized:** Engineered to run smoothly on Databricks Free Edition utilizing serverless compute and scale-to-zero endpoints.

---

## 🛠️ Tech Stack

- **Platform:** Databricks (Free Edition / Serverless)
- **Data Governance:** Unity Catalog (Catalogs, Schemas, Volumes, Delta Tables, UC Functions)
- **LLM:** `GPT OSS 120B` (via Databricks Foundation Model APIs)
- **Vector Database:** Databricks Vector Search (Hybrid Search & Auto-Sync Index)
- **LLMOps & Tracing:** MLflow Model Registry & MLflow Tracing
- **Frontend:** Databricks Apps (Chat UI)
- **Libraries:** `PyPDF2`, `PySpark`, `MLflow`, `Databricks SDK`

---

## 📂 Repository Structure

```text
├── 01_data_ingestion_and_parsing.ipynb   # Parse PDFs from UC Volumes & load CSVs into Delta Tables
├── 02_enrichment_and_vector_search.ipynb # Enrich product docs & create Vector Search Index
├── 03_uc_functions_setup.sql             # SQL scripts to create governed UC Functions (Tools)
├── 04_agent_creation_and_serving.ipynb   # Build, log, register, and deploy the DB Agent
├── architecture_diagram.png              # End-to-end system architecture diagram
└── README.md                             # Project documentation
```

---

## 🚀 Step-by-Step Implementation Guide

### 1. Environment & Unity Catalog Setup
Create a dedicated catalog, schema, and managed volume in Databricks:
```sql
CREATE CATALOG IF NOT EXISTS agentic;
CREATE SCHEMA IF NOT EXISTS agentic.customer_support;
CREATE VOLUME IF NOT EXISTS agentic.customer_support.raw_pdfs;
```
Upload your product PDF files into the `raw_pdfs` volume and load your structured CSV files (`products.csv`, `policies.csv`, `service_history.csv`) as **Delta Tables**.

### 2. Unstructured Data Pipeline (PDFs $\rightarrow$ Vector Search)
- Extract text from PDF files using `PyPDF2` and store the raw text in a Delta table.
- Enrich the extracted text by joining it with product metadata (`category`, `subcategory`, `product_name`) into a unified `indexed_doc` column.
- Enable Change Data Feed (`delta.enableChangeDataFeed = true`) on the target Delta table.
- Provision a **Vector Search Endpoint** and create a **Vector Search Index** on `indexed_doc`.

### 3. Structured Data Tools (Unity Catalog Functions)
Create SQL functions in Unity Catalog so the agent can query structured tables safely:
- **`get_policy_details(policy_name)`**: Retrieves official company policies (e.g., return windows, warranty terms) and their last updated dates.
- **`get_service_history(customer_email)`**: Aggregates a customer's support tickets and return count over the past 12 months.

### 4. Agent Prototyping & Deployment
- Open **Databricks AI Playground**, select `GPT OSS 120B`, and attach both the **Vector Search Index** and the **UC Functions** as tools.
- Export the configuration via **Create Agent Notebook**, log the agent with **MLflow**, and register it in Unity Catalog.
- Deploy the registered model to a **Model Serving Endpoint** (enable *Scale to Zero* to conserve resources).

### 5. Launch Databricks App
- Navigate to **Compute $\rightarrow$ Apps $\rightarrow$ Create App**.
- Select the **Chat UI for existing agent** template and link it to your Model Serving Endpoint.
- Grant the App's service principal `CAN QUERY` permissions on the Model Serving Endpoint.

---

## 💬 Example Agent Queries

Once deployed, users can ask multi-hop questions that require combining both knowledge bases:

> *"Hi, my email is `john.doe@example.com`. I bought the UltraClean Vacuum 3000 last month and the battery isn't holding a charge. Am I eligible for a return based on my history and your current policy?"*

**Agent Execution Flow:**
1. Calls `get_service_history('john.doe@example.com')` to check past returns/issues.
2. Calls `get_policy_details('Return Policy')` to verify return eligibility rules.
3. Queries the **Vector Search Index** for `UltraClean Vacuum 3000` warranty and battery troubleshooting details.
4. Synthesizes all three sources into a clear, helpful response.

---

## 🔍 Observability with MLflow Traces

All interactions are automatically logged to **MLflow Traces**, allowing developers to inspect:
- Exact prompts sent to `GPT OSS 120B`
- Arguments passed to each UC Function and Vector Search query
- Execution latency per step and total token consumption


