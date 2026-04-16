<div align="center">

```
██████╗ ██╗███████╗██╗    ██╗ █████╗ ██████╗ ██╗██████╗
██╔══██╗██║██╔════╝██║    ██║██╔══██╗██╔══██╗██║██╔══██╗
██████╔╝██║███████╗██║ █╗ ██║███████║██║  ██║██║██████╔╝
██╔══██╗██║╚════██║██║███╗██║██╔══██║██║  ██║██║██╔═══╝
██████╔╝██║███████║╚███╔███╔╝██║  ██║██████╔╝██║██║
╚═════╝ ╚═╝╚══════╝ ╚══╝╚══╝ ╚═╝  ╚═╝╚═════╝ ╚═╝╚═╝
```

**Backend Engineer · Agentic AI Builder · CS Undergrad @ RVITM, Bangalore · Backend Intern @ Genovation Solutions** 


[![](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)](https://langchain.com)
[![](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)](https://github.com/langchain-ai/langgraph)
[![](https://img.shields.io/badge/CrewAI-FF6B6B?style=flat-square&logo=crewai&logoColor=white)](https://crewai.com)
[![](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://mongodb.com)
[![](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io)
[![](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docker.com)
[![](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co)
[![](https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org)

</div>

---

## what I build

I work at the intersection of **LLM orchestration**, **backend systems**, and **multi-tenant SaaS** along with multi-modal RAG agents— building things that actually think, not just respond.

My stack lives in agentic territory: FastAPI services, LangGraph flows, Claude Sonnet/Haiku as the reasoning layer, Redis for low-latency memory, Qdrant for vector retrieval, Docker for everything else.

---

## active projects

### 🏨 Front Desk AI
> *Multi-tenant hospitality SaaS — AI concierge for hotels & properties*

An AI-native front desk that handles guest queries, in-property info, and conversational requests — with strict per-org memory isolation so no guest data ever leaks across tenants.

- LangGraph orchestration + Redis async conversation memory (org-scoped key isolation)
- ChromaDB / Qdrant for property knowledge retrieval
- Drop-in shadow DOM widget for hotel websites
- FastAPI backend · Next.js 14 frontend · MongoDB persistence · AWS S3 for docs


---

### 🤖 Genos
> *Natural language Linux control of Docker environments via WhatsApp & Telegram*


```
User → "deploy my app on port 3000"
AgentOS → [LangGraph] → [Claude Sonnet] → [Paramiko SSH] → [Docker SDK] → done
```

- BYOS (Bring Your Own Server) — Paramiko SSH into user's own VPS
- Claude Sonnet for planning, Claude Haiku for execution
- Celery + Redis Streams for async job queue
- HashiCorp Vault for secrets · Qdrant for context · Clerk + Stripe for multi-tenancy
- Full stack: FastAPI · LangGraph · Next.js 14 · MongoDB + Motor
- Langgraph for agent orchestration
- Docker for sandboxing

---

### ⚡ biswaisop/embedding-service
> *Standalone GPU-accelerated embedding microservice*

Replaced a Replicate dependency with a self-hosted embedding service stress-tested at **1038 texts/sec** on an RTX 3060 (6GB VRAM).

- Semaphore-controlled parallel batch processing
- GPU/CPU telemetry + automatic fallback
- Drop-in replacement — OpenAI-compatible API surface
- Published on Docker Hub: `biswaisop/embedding-service`

---

## co-founded

**[Nooriks](https://nooriks.com)** — dev agency specialising in RAG systems, agentic AI backends, and LangGraph orchestration. We build what "ChatGPT wrapper" devs can't.



---


## stack

| layer | tools |
|---|---|
| **API / orchestration** | FastAPI, LangGraph, LangChain, Celery |
| **LLMs** | Claude Sonnet/Haiku, Ollama, HuggingFace |
| **vector / memory** | Qdrant, ChromaDB |
| **persistence** | MongoDB + Motor (async), Beanie ODM |
| **infra** | Docker, Docker Compose, GitHub Actions, Railway, Fly.io |
| **frontend** | Next.js 14, Clerk, Tailwind |
| **payments** | Stripe, Razorpay |
| **secrets / SSH** | HashiCorp Vault, Paramiko |
| **observability** | Prometheus, Grafana, Sentry, structlog |

---

## currently learning

```python
roadmap = [
    "Go — for systems work alongside Python",
    "k3s / Kubernetes basics",
    "IIT/IISc research internship applications",
    "Microsoft Explore program",
]
```

---

## reach me

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/biswadip-mandal-76b65222b/)
[![Email](https://img.shields.io/badge/email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:biswadipmadnal99@gmail.com)

*Based in Bangalore · Open to research collabs, SaaS pilots, and agentic AI contracts*

</div>
