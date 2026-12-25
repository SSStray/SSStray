<div align="center">

# Hi, I'm Songbo Zhou 👋

M.S. candidate in Computer Technology at **Guangdong University of Technology (GDUT)** · Guangzhou, China  
Building **controlled, auditable AI Agent systems** and researching **Deep Reinforcement Learning for combinatorial scheduling**.

<p>
  <a href="mailto:zhousongbo@mails.gdut.edu.cn"><img alt="Email" src="https://img.shields.io/badge/Email-zhousongbo%40mails.gdut.edu.cn-1f2937?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://pypi.org/project/gpt-researcher-deepseek/"><img alt="PyPI" src="https://img.shields.io/pypi/v/gpt-researcher-deepseek?style=flat-square&label=PyPI%20%C2%B7%20gpt--researcher--deepseek&color=165A9E&logo=pypi&logoColor=white"></a>
  <img alt="Open to AI Agent Internships" src="https://img.shields.io/badge/Open%20to-AI%20Agent%20Internships-11675E?style=flat-square">
</p>

</div>

---

<h2 align="center">Tech Stack</h2>

<div align="center">

![Python](https://img.shields.io/badge/Python-165A9E?style=flat-square&logo=python&logoColor=white)
![Java 17](https://img.shields.io/badge/Java_17-165A9E?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-165A9E?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-165A9E?style=flat-square&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-165A9E?style=flat-square&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-165A9E?style=flat-square&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-165A9E?style=flat-square&logo=nextdotjs&logoColor=white)

![LangGraph](https://img.shields.io/badge/LangGraph-633DB8?style=flat-square&logo=langchain&logoColor=white)
![FastMCP](https://img.shields.io/badge/FastMCP-633DB8?style=flat-square)
![LiteLLM](https://img.shields.io/badge/LiteLLM-633DB8?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-633DB8?style=flat-square&logo=pytorch&logoColor=white)
![JAX](https://img.shields.io/badge/JAX-633DB8?style=flat-square)

![PostgreSQL + pgvector](https://img.shields.io/badge/PostgreSQL_%2B_pgvector-11675E?style=flat-square&logo=postgresql&logoColor=white)
![Milvus](https://img.shields.io/badge/Milvus-11675E?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-11675E?style=flat-square&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-11675E?style=flat-square&logo=rabbitmq&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-11675E?style=flat-square&logo=minio&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-11675E?style=flat-square&logo=opentelemetry&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-11675E?style=flat-square)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-11675E?style=flat-square&logo=docker&logoColor=white)

</div>

---

<h2 align="center">Selected Projects</h2>

| Project | Focus | Architecture & Verified Evidence |
| :--- | :--- | :--- |
| [**MergeGuardAgent**](https://github.com/SSStray/MergeGuardAgent)<br><sub>[Architecture SVG](https://github.com/SSStray/MergeGuardAgent/blob/main/docs/assets/architecture.svg) · [Eval Index](https://github.com/SSStray/MergeGuardAgent/blob/main/docs/eval_reports/README.md)</sub> | PR Code Review & Merge-Risk Governance Agent | Dual-plane read/write isolation: read-only **Python** execution plane (`LangGraph`, `FastMCP`, lossless SQLite WAL evidence offload, `LiteLLM`, sanitized `OpenTelemetry`/`Langfuse`) paired with a **Spring Boot** control plane (4-tier repo RBAC, separation of duties, PostgreSQL transactional outbox, fenced `RabbitMQ`/`Redis` workers, sole GitHub write path).<br>**Evidence:** [Long-Diff/CI ablation F1 `21.7% → 96.3%`](https://github.com/SSStray/MergeGuardAgent/blob/main/docs/eval_reports/code_review_v4_llm_gpt-6.2-sol_audited118.md) (`118` live cases, `Pass^3 = 100%`) · [SWRBench-100 PR F1 `0.4103` / Long PR `0.6000`](https://github.com/SSStray/MergeGuardAgent/blob/main/docs/eval_reports/mergeguard_swrbench_100_skill_v2_live.md) · [PG 16.16 queue stress `8/8`](https://github.com/SSStray/MergeGuardAgent/blob/main/docs/eval_reports/devagent_queue_reliability.md) · [20 red-team probes `0` leaks / `0` unauthorized writes](https://github.com/SSStray/MergeGuardAgent/blob/main/docs/eval_reports/devagent_security_redteam_live.md). |
| [**ArbitraFlow**](https://github.com/SSStray/ArbitraFlow)<br><sub>[Architecture SVG](https://github.com/SSStray/ArbitraFlow/blob/main/docs/assets/architecture.svg) · [Architecture Guide](https://github.com/SSStray/ArbitraFlow/blob/main/docs/architecture.md)</sub> | Privacy-Isolated Multi-Party Dispute Adjudication Agent | Dual-room audience isolation (`ContextLens`, separate raw/redacted `MinIO` buckets), 3-branch parallel verification sealed with **RFC 8785** digests, temporal hybrid policy RAG (`pgvector`/`Milvus` + RRF), **LinUCB** contextual bandit critic routing, resumable `LangGraph` `interrupt` + `FastMCP`, and fencing-token human approval with `900s` expiry & idempotent simulated settlement.<br>**Evidence:** [60-case benchmark](https://github.com/SSStray/ArbitraFlow/blob/main/docs/eval_reports/disputeflow_eval_offline.md): `100%` policy Recall@4, `0` deprecated hits, `110/110` blocked verifier probes, `0` privacy leaks, `Pass^3` `58.33% → 98.33%` with Critic. |
| [**gpt-researcher-deepseek**](https://github.com/SSStray/gpt-researcher-deepseek) | Open-Source PyPI Retriever Plugin | DeepSeek Web Search retriever plugin for `GPT Researcher` preserving original source URLs for citation-backed research reports. [![CI](https://img.shields.io/github/actions/workflow/status/SSStray/gpt-researcher-deepseek/test.yml?branch=main&style=flat-square&label=CI)](https://github.com/SSStray/gpt-researcher-deepseek/actions) |

---

### Research & Engineering Focus

- **Governed AI Agent Harnesses** — Physical read/write control-plane isolation, audience-scoped context lenses, lossless evidence offloading, official MCP servers, fencing-token state machines, transactional outbox delivery, and reproducible evaluation gates.
- **Deep RL for Combinatorial Optimization** — Learning constructive and improvement policies with Deep Reinforcement Learning for large-scale Job Shop Scheduling Problems (JSSP).
