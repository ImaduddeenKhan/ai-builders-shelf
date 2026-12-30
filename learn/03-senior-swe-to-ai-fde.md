# 03 · Senior SWE → AI Engineer / FDE (5–12+ Yrs Experience)

> **← [All Learning Tracks](./README.md)** · Skip `print("hello world")` and basic Python. This lane is for **experienced software engineers** pivoting into **AI Engineering** or **Forward Deployed Engineer (FDE)** roles.

Your systems intuition — latency budgets, retries, schemas, observability, database design, and debugging ugly edge cases — is already **80% of the job**. You only need to swap in how probabilistic components behave inside deterministic systems.

---

## Mental Model Reset (Start Here)

| Resource | One-line idea | Link |
| :--- | :--- | :--- |
| **Anthropic — Building Effective Agents** | Why simple composable workflows beat giant autonomous loops in prod | [Read ↗](https://www.anthropic.com/engineering/building-effective-agents) |
| **Hamel Husain — Evals Field Guide** | Replace unit-test blind spots with repeatable LLM evaluation pipelines | [Read ↗](https://hamel.dev/blog/posts/evals/) |
| **Chip Huyen's Engineering Blog** | Pragmatic essays on AI engineering, RAG, latency, and real system tradeoffs | [Blog ↗](https://huyenchip.com/blog/) |
| **Lilian Weng's Technical Blog** | Deep literature syntheses on agents, memory, tool use, and reasoning | [Blog ↗](https://lilianweng.github.io/) |
| **Latent Space** | Signal-heavy podcast & writing from engineers actually shipping AI in prod | [Site ↗](https://www.latent.space/) |

## Core Stack Repos (Fast Ramp-Up)

| Repo | One-line idea | Link |
| :--- | :--- | :--- |
| **LangGraph** | Explicit state machines, persistence, retries, and human-in-the-loop control | [Repo ↗](https://github.com/langchain-ai/langgraph) |
| **DSPy** | Treat prompts as typed, optimizable programs instead of fragile strings | [Repo ↗](https://github.com/stanfordnlp/dspy) |
| **MCP Servers** | Standard interface for exposing internal APIs & data safely to agents | [Repo ↗](https://github.com/modelcontextprotocol/servers) |
| **LiveKit Agents** | Real-time voice/multimodal architecture (VAD, turn detection, streaming) | [Repo ↗](https://github.com/livekit/agents) |
| **Ollama** | Run and benchmark open-weights models locally in minutes | [Repo ↗](https://github.com/ollama/ollama) |

## What actually matters for FDE interviews & day-1 shipping

1. **Deterministic around probabilistic:** Keep math, permissions, state transitions, and DB writes in regular code — use LLMs only where ambiguity lives.
2. **Eval-driven iteration:** Log inputs, outputs, latency, token cost, and failure modes from day one.
3. **Human-in-the-loop gates:** Pause cleanly on low confidence instead of silently corrupting customer data.
4. **Customer problem > model hype:** Sit close to the messy workflow (emails, PDFs, legacy DBs, phone calls) and ship the smallest reliable fix first.

Have a battle-tested engineering blog post or transition guide? [Open a PR →](../CONTRIBUTING.md)
