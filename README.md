### Hi, I'm Songbo Zhou 👋

M.S. candidate in Computer Technology at **Guangdong University of Technology (GDUT)**, based in Guangzhou, China.  
I focus on building **controlled, production-oriented AI Agent systems** and researching **Deep Reinforcement Learning for large-scale scheduling**.

[![Email](https://img.shields.io/badge/Email-zhousongbo%40mails.gdut.edu.cn-1f2937?style=flat-square)](mailto:zhousongbo@mails.gdut.edu.cn)
[![PyPI](https://img.shields.io/pypi/v/gpt-researcher-deepseek?style=flat-square&label=PyPI%20%C2%B7%20gpt--researcher--deepseek&color=2563eb)](https://pypi.org/project/gpt-researcher-deepseek/)
[![Status](https://img.shields.io/badge/Open%20to-AI%20Agent%20Internships-0f766e?style=flat-square)](#)

---

### Selected Projects

| Project | Focus | Architecture & Highlights |
| :--- | :--- | :--- |
| [**MergeGuardAgent**](https://github.com/SSStray/MergeGuardAgent) | PR Review & Merge Governance Agent | Dual-plane isolation: **Python** execution plane (`LangGraph`, `FastMCP`, `LiteLLM`, offloaded diff/CI evidence store, `OpenTelemetry`/`Langfuse`) paired with a **Spring Boot** control plane (repo RBAC + separation of duties, PostgreSQL transactional outbox, fenced `RabbitMQ`/`Redis` workers, sole GitHub write authority). |
| [**ArbitraFlow**](https://github.com/SSStray/ArbitraFlow) | Multi-Party Dispute Adjudication Agent | Controlled adjudication workflow with isolated private intake rooms, immutable evidence dossiers, hybrid policy RAG (`pgvector`/`Milvus` + RRF), resumable `LangGraph` + `FastMCP` scoped tools, `Redis` locks, `RabbitMQ` outbox/DLQ, `MinIO`, and mandatory human approval before execution. |
| [**gpt-researcher-deepseek**](https://github.com/SSStray/gpt-researcher-deepseek) | Open-Source PyPI Retriever Plugin | DeepSeek Web Search retriever plugin for `GPT Researcher` preserving original source URLs for citation-backed research reports. [![CI](https://img.shields.io/github/actions/workflow/status/SSStray/gpt-researcher-deepseek/test.yml?branch=main&style=flat-square&label=CI)](https://github.com/SSStray/gpt-researcher-deepseek/actions) |

---

### Engineering & Research Interests

- **Controlled AI Agent Systems** — Read/write control-plane isolation, human-in-the-loop approval gates, lossless evidence offloading, MCP servers, transactional outbox & fenced execution, and reproducible Agent evaluation.
- **Reinforcement Learning for Combinatorial Optimization** — Learning constructive and improvement policies with Deep RL for large-scale Job Shop Scheduling Problems (JSSP).

---

### Tech Stack

- **AI Agent & LLM:** `Python` · `LangGraph` · `FastMCP` · `LiteLLM` · `OpenTelemetry` · `Langfuse` · `pgvector` · `Milvus` · `BM25 / RRF`
- **Backend & Control Plane:** `Java 17` · `Spring Boot` · `Spring Security` · `FastAPI` · `SQLAlchemy` · `PostgreSQL` · `Redis` · `RabbitMQ` · `MinIO`
- **ML / RL & Tooling:** `PyTorch` · `JAX` · `Docker Compose` · `pytest` · `Maven` · `GitHub Actions`
