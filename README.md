<div align="center">

# Hi, I'm Dharani Punniyamoorthi 👋

### Software Engineer | Full Stack & Applied AI
### LLMs · Agentic Systems · RAG · Evaluation

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/punniyamoorthidharani)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dharanimoorthi2002@gmail.com)

</div>

---

## About Me

I build software systems at the intersection of full-stack 
engineering and applied AI.

I'm particularly interested in what happens beyond model 
integration: how we retrieve the right information, evaluate 
AI behavior, orchestrate reliable workflows, and build 
applications that people can actually use.

My background spans backend engineering, microservices, 
cloud-based applications, full-stack development, and 
LLM-powered systems.

- Building EvalHub, an experimental framework for LLM 
  and agent evaluation.
- Working on hybrid retrieval, document processing, 
  citation validation, and AI system reliability.
- MS in Computer Engineering, Syracuse University.
- Based in Florida,New York United States.

---

## Featured Projects

### 🧪 [EvalHub — LLM & Agent Evaluation](https://github.com/dpunniya/multi-agent-llm-evaluation)

An experimental framework for comparing LLM architectures 
across accuracy, token consumption, statistical confidence, 
and question-level failures.

- Implements six evaluation configurations, ranging from 
  single-call inference to multi-agent recovery workflows.
- Addresses known answer-key leakage paths through 
  independent verification and automated regression tests.
- Includes paired statistical comparisons, confidence 
  intervals, failure classification, and experiment reporting.

**Initial experiment — 100 GSM8K questions:**

| Architecture | Accuracy | Tokens/Question |
|---|---:|---:|
| Single LLM call | 98% | 302 |
| Retrieved examples | 95% | 872 |
| 4-agent pipeline | 97% | 1,403 |

The multi-agent pipeline consumed 4.65× more tokens 
without a statistically significant accuracy improvement 
over the baseline in this experiment.

**Status:** Active development

`Python` `Gemini API` `LLM Evaluation` `SciPy` `pytest`

---

### 🔍 [CVE Intelligence Dashboard](https://github.com/dpunniya/cve-intelligence-dashboard)

An AI-powered vulnerability intelligence platform designed 
to make cybersecurity data accessible through natural-language 
search and evidence-grounded responses.

- Semantic retrieval and retrieval-augmented generation.
- Citation validation against retrieved vulnerability records.
- REST APIs, database persistence, background processing, 
  rate limiting, and automated testing.

`Python` `FastAPI` `PostgreSQL` `pgvector` `Redis` `RAG`

---

### 🛡️ [Red Team AI](https://github.com/dpunniya/redteam-ai)

An AI security testing application for identifying potentially 
adversarial inputs, including prompt injection, jailbreaks, 
role hijacking, and data extraction attempts.

Supports document-based batch scanning and downloadable 
security reports.

`Python` `FastAPI` `LangChain` `Gemini` `Streamlit`

---

### 🏥 [Healthcare Insurance Cost Prediction](https://github.com/dpunniya/healthcare-insurance-cost-prediction)

A comparative machine learning experiment exploring regression 
models, feature interactions, and the factors influencing 
healthcare insurance costs.

`Python` `scikit-learn` `Pandas` `Feature Engineering`

---

## Technical Toolkit

**Languages**
Python · Java · TypeScript · JavaScript · SQL

**Applied AI**
LangChain · LangGraph · RAG · LLM Evaluation · MCP ·
Agentic Workflows · Semantic Kernel

**Backend Engineering**
FastAPI · Spring Boot · REST APIs · Microservices

**Frontend Engineering**
React · Redux · TypeScript · Streamlit

**Data & Infrastructure**
PostgreSQL · pgvector · Redis · AWS · Docker · Kafka

**Engineering Practices**
Git · CI/CD · pytest · Automated Testing

---

<div align="center">

*Building intelligent systems. Understanding their failures.
Making them more reliable.*

</div>
