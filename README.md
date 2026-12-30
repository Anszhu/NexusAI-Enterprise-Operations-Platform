# NexusAI — Enterprise Agentic AI & Operations Platform

NexusAI is an enterprise-focused Agentic AI platform designed to coordinate intelligent agents, retrieve organizational knowledge, and automate operational workflows.

It combines **LangGraph-based multi-agent orchestration**, **Retrieval-Augmented Generation (RAG)**, **LLM-powered decision-making**, and **FastAPI services** to demonstrate how AI systems can support real-world enterprise operations.

The project focuses on connecting AI reasoning with business workflows through modular agents, contextual knowledge retrieval, policy checks, and tool execution.

---

## Overview

Enterprise teams often work across disconnected systems, internal documentation, support workflows, and operational processes. NexusAI explores how agentic AI can bring these components together through an orchestrated workflow.

A user submits a request, and the system routes it through specialized stages that can retrieve relevant information, evaluate policies, execute supported actions, and generate a response.

### Key Capabilities

- **Multi-Agent Orchestration:** Graph-based workflow involving routing, retrieval, policy evaluation, action execution, review, and response generation.
- **Enterprise RAG:** Document chunking, embedding generation, and semantic retrieval using PostgreSQL and pgvector.
- **LLM Integration:** Azure OpenAI-powered language model and embedding integration.
- **Workflow Automation:** Tool-based execution for demonstrating operational actions.
- **REST APIs:** FastAPI endpoints for chat, health checks, metrics, and WebSocket communication.
- **Containerization:** Docker and Docker Compose configuration for local infrastructure.
- **Testing:** Initial automated tests for workflow routing and document chunking.
- **CI/CD Foundation:** Jenkins pipeline configuration with linting, testing, and build stages.

---

## Architecture

```text
                 ┌────────────────────────┐
                 │      User Request      │
                 └────────────┬───────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │       FastAPI          │
                 │     API Gateway        │
                 └────────────┬───────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │   LangGraph Workflow   │
                 └────────────┬───────────┘
                              │
             ┌────────────────┼────────────────┐
             ▼                ▼                ▼
       ┌──────────┐    ┌────────────┐    ┌────────────┐
       │  Router  │    │ Retrieval   │    │   Policy   │
       │   Agent  │    │   Agent     │    │   Agent    │
       └──────────┘    └────────────┘    └────────────┘
                              │
                              ▼
                     ┌────────────────┐
                     │ Action Handler │
                     └───────┬────────┘
                             │
                             ▼
                     ┌────────────────┐
                     │ Review Agent   │
                     └───────┬────────┘
                             │
                             ▼
                     ┌────────────────┐
                     │ Final Response │
                     └────────────────┘

             ┌─────────────────────────────┐
             │ PostgreSQL + pgvector       │
             │ Knowledge Retrieval         │
             └─────────────────────────────┘
```

---

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| AI Orchestration | LangGraph, LangChain |
| LLM Integration | Azure OpenAI |
| Backend | FastAPI, Pydantic |
| Retrieval | RAG, Embeddings, Semantic Search |
| Database | PostgreSQL, pgvector |
| Infrastructure | Docker, Docker Compose |
| CI/CD | Jenkins |
| Monitoring | Prometheus Client, Python Logging |
| Testing | Pytest |
| Communication | REST API, WebSockets |

---

## Project Structure

```text
NexusAI-Enterprise-Operations-Platform/
│
├── action.py
├── api.py
├── chunking.py
├── cli.py
├── config.py
├── embeddings.py
├── final.py
├── graph.py
├── llm.py
├── observability.py
├── policy.py
├── retrieval.py
├── reviewer.py
├── router.py
├── schemas.py
├── server.py
├── store.py
├── tools.py
│
├── test_graph.py
├── test_rag.py
│
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── ci.yml
├── deployment.yaml
├── service.yaml
├── requirements.txt
├── .env.example
│
├── architecture.md
└── README.md
```

---

## How the Workflow Operates

1. **Request Intake:** The API receives a user request.
2. **Intent Routing:** The router determines the appropriate workflow path.
3. **Knowledge Retrieval:** Relevant information is retrieved from the vector database when required.
4. **Policy Evaluation:** The policy stage evaluates the request against configured rules.
5. **Action Execution:** Supported tools demonstrate operational task execution.
6. **Response Review:** The review stage evaluates generated content against retrieved context.
7. **Response Generation:** The system prepares the final response.

---

## Enterprise Use Cases

NexusAI explores agentic workflows for:

- **IT Operations:** Support request handling and incident workflow automation.
- **Knowledge Management:** Retrieving information from internal documentation.
- **Business Operations:** Automating structured, repeatable operational tasks.
- **Enterprise Support:** Routing requests and generating context-aware responses.
- **Policy-Aware Workflows:** Applying configured business rules before supported actions.

---

## Current Implementation & Roadmap

The repository is an evolving engineering project. The following roadmap distinguishes existing foundations from planned enhancements.

| Capability | Status |
|---|---|
| LangGraph workflow orchestration | Implemented |
| Azure OpenAI integration | Implemented |
| PostgreSQL + pgvector retrieval | Implemented |
| FastAPI REST endpoints | Implemented |
| WebSocket endpoint | Initial implementation |
| Policy and review stages | Initial implementation |
| Demo tool execution | Implemented |
| Prometheus metrics and logging | Basic implementation |
| Docker infrastructure configuration | Configured; build validation pending |
| Persistent agent memory and checkpointing | Planned |
| MCP-based enterprise integrations | Planned |
| Human-in-the-loop approvals | Planned |
| OAuth2/OIDC and enterprise RBAC | Planned |
| LLM tracing and evaluation | Planned |
| Production CI/CD deployment | Planned |
| Multi-cloud LLM provider support | Planned |

---

## Getting Started

### Prerequisites

- Python 3.10+
- PostgreSQL with pgvector
- Azure OpenAI deployment and API credentials
- Docker and Docker Compose (optional)

### Environment Configuration

Create a local `.env` file using `.env.example` as a reference.

Configure the required Azure OpenAI and PostgreSQL environment variables before starting the application.

**Never commit API keys, credentials, or production secrets to the repository.**

### Installation

```bash
git clone https://github.com/Anszhu/NexusAI-Enterprise-Operations-Platform.git

cd NexusAI-Enterprise-Operations-Platform

python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

> Application startup and Docker commands should be documented after the repository structure, imports, and container build have been validated.

---

## Engineering Priorities

The next development milestones focus on moving NexusAI toward a more complete enterprise implementation:

- Stateful agent workflows with persistent checkpointing.
- MCP servers and integrations with external enterprise systems.
- Secure tool execution with approval workflows.
- Authentication, authorization, and tenant-aware access controls.
- Advanced retrieval with hybrid search and reranking.
- LLM observability, tracing, latency, and token-cost tracking.
- Automated agent and RAG evaluation.
- Validated container builds and functional CI/CD deployment.
- Cloud infrastructure provisioning and deployment automation.

---

## Acknowledgements

This repository builds upon an existing open-source project. Refer to the original upstream repository and its license for attribution and licensing information:

https://github.com/sarodeshital/Enterprise-Agentic-AI-Operations-Platform

NexusAI development should preserve applicable upstream license notices and clearly document original modifications.

---

## Project

**NexusAI — Enterprise Agentic AI & Operations Platform**

Developed as an evolving engineering project exploring enterprise AI orchestration, intelligent automation, and production-oriented AI infrastructure.
