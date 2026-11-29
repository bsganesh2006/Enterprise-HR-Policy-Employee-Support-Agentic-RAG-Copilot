# Enterprise HR Policy & Employee Support Agentic RAG Copilot

An end-to-end Forward Deployed Engineer (FDE) project that converts an Agentic RAG workflow into a deployable internal HR product using LangGraph, FastAPI, Pinecone, OpenAI, Tavily, HTML, CSS, and JavaScript.

## 1. Business Problem

### Customer
NovaCore Technologies, a fictional software services company
headquartered in Hyderabad, India.

### Problem
The HR team maintains many internal documents: leave policies, remote-work rules, payroll guidance, benefits information, onboarding procedures, conduct policies, and HR operations runbooks.

Employees still send repetitive HR questions because they do not know where the correct policy lives, keyword search returns too many documents, generic chatbots may invent policy details, internal documents may not cover current public regulations, and some questions require fresh external information.

### Example
An employee asks:

> “How many annual leave days do employees receive?”

The answer exists in the private company HR knowledge base, so the system should answer from internal policy without searching the public internet.

Another employee asks:

> “What are the latest public holiday rules in Bangladesh?”

The internal KB may not contain current public information. The system should recognize weak private evidence, use external search, grade the evidence, and clearly identify the answer as external information requiring HR validation.

### Business Goal
Build a secure HR Policy Copilot that:

1. Searches trusted private HR knowledge first.
2. Checks whether retrieved evidence is sufficient.
3. Uses web search only when private knowledge is insufficient.
4. Rewrites weak queries and retries.
5. Generates grounded answers.
6. Shows the LangGraph decision path for transparency and debugging.
7. Lets authorized HR staff add new company documents.

## 2. Why This Is an FDE Project

A Forward Deployed Engineer does more than build an LLM notebook. The FDE translates a customer problem into a usable product:

```text
Customer Problem
      ↓
Discovery & Requirements
      ↓
Solution Architecture
      ↓
Data / Knowledge Integration
      ↓
Agentic RAG Development
      ↓
API Development
      ↓
User Interface
      ↓
Security + Audit + Testing
      ↓
Deployment
      ↓
Observe + Improve
```

## 3. Simple Architecture

![System architecture](docs/architecture.png)

```text
Employee / HR User
        ↓
HTML / CSS / JavaScript Web UI
        ↓ POST /api/chat
FastAPI Backend
        ↓
LangGraph Agentic RAG Controller
        ↓
  ┌───────────────┬─────────────────┐
  ↓               ↓
Private HR KB     Tavily Web Search
Pinecone          (Fallback Only)
  ↓
Hugging Face Sentence Transformers
Embeddings
  ↓
Relevant Document Chunks
  ↓
Groq LLM
(openai/gpt-oss-120b)
  ↓
Grounded HR Answer
  ↓
Agent Trace + Audit Logging
```

## 4. Agentic RAG Workflow

```text
Question
   ↓
[1] Route Question
   ├── Greeting / simple chat ─────────→ Direct Answer
   │
   └── HR / policy question
                ↓
[2] Retrieve from Private Pinecone KB
                ↓
[3] Grade Private Evidence
       ┌────────┴────────┐
       │                 │
     GOOD               WEAK
       │                 │
       ▼                 ▼
Generate from KB   [4] Tavily Web Search
                         ↓
                  [5] Grade Web Evidence
                    ┌────┴─────┐
                    │          │
                  GOOD        WEAK
                    │          │
                    ▼          ▼
              Generate Web  [6] Rewrite Query
                               ↓
                         Retry Private KB
                               ↓
                        Max retry reached?
                               ↓
                    Insufficient Evidence
```

## 5. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Agent workflow | LangGraph | Stateful routing and conditional decisions |
| LLM | Groq API-GPT-OSS 120B | Routing, grading, rewriting, answer generation |
| Embeddings | Hugging Face Sentence Transformers | Convert HR documents into numerical vectors |
| Embedding model | all-MiniLM-L6-v2 | Generate document and query embeddings |
| Vector DB | Pinecone | Store and Retrieve Private enterprise HR knowledge base |
| External search | Tavily | Fallback when company HR KB is insufficient |
| API | FastAPI | Backend and REST endpoints |
| Frontend | HTML/CSS/JavaScript | Employee-facing interface |
| Audit | SQLite | Decision-path logging |
| Packaging | Docker | Reproducible deployment |
| Document Processing | PDF, TXT, Markdown(md), DOCX loaders | Extract and process HR documents |
| Development | Python, VS Code | Application development |

## 6. Project Structure

```text
Enterprise-HR-Policy-Employee-Support-Agentic-RAG-Copilot/
│
├── .vscode/
│
├── app/
│   ├── api/
│   │   └── routes.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   └── logging.py
│   │
│   ├── rag/
│   │   ├── __init__.py
│   │   ├── state.py
│   │   ├── vectorstore.py
│   │   └── workflow.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── audit.py
│   │   └── ingestion.py
│   │
│   └── main.py
│
├── data/
│   ├── sample_kb/
│   │   ├── company_hr_handbook.md
│   │   └── hr_operations_runbook.md
│   │
│   └── audit.db
│
├── docs/
│   ├── architecture.png
│   └── Enterprise_HR_Agentic_RAG_Problem_Statement.pdf
│
├── static/
│   ├── css/
│   │   └── style.css
│   │
│   └── js/
│       └── app.js
│
├── templates/
│   └── index.html
│
├── uploads/
│
├── .env
├── .gitignore
├── Agentic_RAG.ipynb
├── create_project.py
├── ingest_sample_kb.py
├── LICENSE
├── README.md
├── requirements.txt
├── run.py
├── steps.md
└── test.py
```

## 7. Setup

### Step 1 — Create and activate a virtual environment

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

### Step 2 — Install dependencies

```bash
pip install -r requirements.txt
```

### Step 3 — Configure environment

Copy `.env.example` to `.env` and add your keys.

```env
# Groq LLM
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b

# OpenAI (only if used elsewhere in your application)
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4o-mini

# Tavily Search
TAVILY_API_KEY=your_tavily_api_key

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=fde-hr-policy-rag-384
PINECONE_NAMESPACE=company-hr-kb

# Hugging Face Embeddings
EMBEDDING_MODEL=all-MiniLM-L6-v2

# Application
ADMIN_API_KEY=your_admin_api_key
```

### Step 4 — Load sample HR knowledge

```bash
python ingest_sample_kb.py
```

### Step 5 — Run the application

```bash
python run.py
```

Open `http://127.0.0.1:8080` and FastAPI docs at `http://127.0.0.1:8080/docs`.

## 8. Classroom Demo Scenarios

### Demo A — Private KB Success
Ask: **How many annual leave days do employees receive?**

Expected result: Full-time employees receive 20 days of paid
annual leave per calendar year.

Expected path:

```text
Router → KB
Private KB Retrieval → 4 chunks (if configured)
KB Evidence Grade → GOOD
Answer Generation → PRIVATE KB
Final Source → private_kb
```

### Demo B — Company Policy Question
Ask: **What is our remote work policy?**

Expected result: Eligible employees may work remotely for up to
2 days per week, subject to team requirements
and manager approval.
```text
Expected source: private_kb
```

### Demo C — External / Current Information
Ask: **What are the latest public holiday rules in India?**

Expected path when internal HR documents are insufficient:

```text
Router → KB
Private KB Retrieval
KB Grade → WEAK (if evidence is insufficient)
Tavily Web Search
Web Evidence Grading
Generate External Answer
```

### Demo D — Weak Query Rewrite
Ask an ambiguous HR question such as: **What happens if mine is wrong?**

If neither private nor web evidence is sufficient, the workflow can rewrite the query, retry the KB, and eventually stop with insufficient evidence rather than hallucinating.
```text
Router → KB
Private KB Retrieval
Evidence Grade → WEAK
Web Search → If appropriate
Rewrite Query
Retry Retrieval
Insufficient Evidence → If still unsupported
```

## 9. What Changed From the IT Support Reference

This project adapts the original Agentic RAG architecture
into an Enterprise HR Policy and Employee Support Copilot.

The following domain-specific modifications were made:

1. Business domain changed from IT Support to HR Policy
   and Employee Support.

2. Knowledge base updated with company HR documents,
   including leave policies, remote-work guidelines,
   attendance rules, and employee benefits.

3. Embedding technology configured using Hugging Face
   Sentence Transformers with all-MiniLM-L6-v2.

4. Private document storage and retrieval implemented
   using Pinecone.

5. LLM integration configured using Groq API and
   GPT-OSS 120B.

6. External information retrieval integrated using
   Tavily Search as a fallback mechanism.

7. HR-specific prompts, routing rules, evidence grading,
   and answer generation implemented using LangGraph.

8. Frontend updated with an Employee Knowledge Copilot
   interface and Agent Trace panel.

9. Audit logging implemented to monitor user questions,
   retrieved sources, and agent execution paths.

10. Sample company HR documentation added for testing
    private knowledge-base retrieval.

The application structure, graph topology, API shape, retrieval logic, ingestion layer, audit layer, Docker setup, and frontend behavior remain the same. Only domain-specific elements were changed: HR prompts, HR configuration names, UI wording, example questions, sample documents, and documentation.    


## 10. Additional improvements I recommend
## Key Features

- Agentic RAG using LangGraph.
- Private HR knowledge-base retrieval.
- Semantic search using Sentence Transformers.
- Pinecone vector database integration.
- Groq LLM integration.
- Tavily web search fallback.
- Automatic evidence grading.
- Query rewriting and retry mechanism.
- PDF document ingestion.
- Employee-facing chatbot interface.
- Agent execution trace.
- Audit logging.