# 04 · Production AI, Agents & Systems

> **← [All Learning Tracks](./README.md)** · Deep shelf for builders shipping systems that real users (and real bills) touch every day.

---

## Core Architecture & Engineering Reads

| Resource | One-line idea | Link |
| :--- | :--- | :--- |
| **Building Effective Agents (Anthropic)** | Practical patterns: routing, parallelization, orchestrator-workers, evaluator loops | [Read ↗](https://www.anthropic.com/engineering/building-effective-agents) |
| **Evals That Catch Regressions (Hamel)** | How to build domain-specific evals people on your team actually look at | [Read ↗](https://hamel.dev/blog/posts/evals/) |
| **Chip Huyen — Blog** | Production ML/LLM tradeoffs without vendor fluff | [Blog ↗](https://huyenchip.com/blog/) |
| **Lilian Weng — Blog** | Reference-level deep dives on agent memory, planning, and safety | [Blog ↗](https://lilianweng.github.io/) |
| **Latent Space** | High-signal field notes across infra, agents, and voice AI | [Site ↗](https://www.latent.space/) |

## Production Frameworks & Infrastructure

| Repo / Docs | One-line idea | Link |
| :--- | :--- | :--- |
| **LiveKit + Agents** | Low-latency voice & multimodal pipeline infrastructure | [Repo ↗](https://github.com/livekit/agents) |
| **LangGraph** | Durable agent workflows with checkpointing and human approvals | [Repo ↗](https://github.com/langchain-ai/langgraph) |
| **Crawl4AI** | Clean markdown/structured extraction built for AI pipelines | [Repo ↗](https://github.com/unclecode/crawl4ai) |
| **DSPy** | Systematic prompt & pipeline optimization driven by eval metrics | [Repo ↗](https://github.com/stanfordnlp/dspy) |
| **n8n Docs** | Visual automation glue when speed beats writing boilerplate webhooks | [Docs ↗](https://docs.n8n.io/) |
| **MCP Spec & Docs** | Standard protocol for tool & context integrations | [Docs ↗](https://modelcontextprotocol.io/) |

## Real Open-Source Examples on This Shelf

- **Local cross-agent memory:** [`Solo-Mem`](https://github.com/ImaduddeenKhan/Solo-Mem) (SQLite shared across coding agents)
- **Self-hosted voice dictation:** [`MURMUR-FLOW`](https://github.com/ImaduddeenKhan/MURMUR-FLOW)
- **Python → Node.js audio streaming rewrite:** [`DiScribe`](https://github.com/ImaduddeenKhan/DiScribe)
- **Autonomous competitor tracker:** [`RivalWatch`](https://github.com/ImaduddeenKhan/RivalWatch)
