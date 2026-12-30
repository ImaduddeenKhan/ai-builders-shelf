<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="ai-builders-shelf" src="./assets/banner-light.svg" width="100%" />
</picture>

<br /><br />

[![MIT License](https://img.shields.io/badge/license-MIT-11151C?style=flat-square)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-059669?style=flat-square)](./CONTRIBUTING.md)
[![Stage](https://img.shields.io/badge/path-Year_1_to_FDE-FF5500?style=flat-square)](./learn/README.md)
[![GitHub Stars](https://img.shields.io/github/stars/ImaduddeenKhan/ai-builders-shelf?style=flat-square&color=11151C)](https://github.com/ImaduddeenKhan/ai-builders-shelf/stargazers)

**No dead playlists. No 40-hour fluff. Just the links, starter ideas, and real open-source builds that help you ship.**

[Start Learning](./learn/README.md) · [Project Ideas](./projects/starter-ideas.md) · [My Open-Source](./projects/my-builds.md) · [Tools I Use](./projects/tools-i-use.md) · [Communities](./communities/README.md) · [Add Yours ↗](./CONTRIBUTING.md)

</div>

---

## Pick your lane

Jump straight to the track that matches where you are right now. Every link inside is organized by **Videos**, **Blogs & Docs**, and **GitHub Repos**.

| Stage | Who this is for | Start here |
| :--- | :--- | :--- |
| **01 · Day Zero** | Year 1–2 students, non-CS starters, first Python & LLM call | [`learn/01-total-beginner.md`](./learn/01-total-beginner.md) |
| **02 · Builder → Hired** | Year 3–4 students, fresh grads building RAG, MCP & real portfolios | [`learn/02-builder-to-hired.md`](./learn/02-builder-to-hired.md) |
| **03 · Senior SWE → AI / FDE** | 5–12+ yr engineers switching into AI Engineering or Forward Deployed roles | [`learn/03-senior-swe-to-ai-fde.md`](./learn/03-senior-swe-to-ai-fde.md) |
| **04 · Production & Systems** | Evals, voice agents, hybrid search, local inference, agent reliability | [`learn/04-production-ai-and-fde.md`](./learn/04-production-ai-and-fde.md) |

---

## Featured open-source builds on the shelf

A mix of my own public builds and open-source tools I actually reach for when shipping. Full shelves live in [`projects/`](./projects/README.md).

| Project | One-line idea | Stack / Type | Link |
| :--- | :--- | :--- | :--- |
| **MURMUR-FLOW** | Self-hosted, open-source voice dictation alternative to Wispr Flow | JavaScript · Local AI | [Repo ↗](https://github.com/ImaduddeenKhan/MURMUR-FLOW) |
| **Solo-Mem** | One local SQLite memory shared across Claude Code, Cursor, Codex & Gemini CLI | Python · MCP | [Repo ↗](https://github.com/ImaduddeenKhan/Solo-Mem) |
| **DiScribe** | Real-time voice transcription rebuilt from Python to Node.js for clean audio streaming | JavaScript · Audio | [Repo ↗](https://github.com/ImaduddeenKhan/DiScribe) |
| **RivalWatch** | Autonomous competitor monitor that tracks changes and alerts your team | Python · Agents | [Repo ↗](https://github.com/ImaduddeenKhan/RivalWatch) |
| **RAG-MCP Support** | Product support assistant pairing retrieval (RAG) with MCP tool access | Python · RAG + MCP | [Repo ↗](https://github.com/ImaduddeenKhan/RAG-MCP-product-support-assistant) |
| **Career-Compass** | AI career guidance app (Google Solution Challenge 2025 Top 100 Global Finalist) | TypeScript · Live | [Repo ↗](https://github.com/ImaduddeenKhan/Career-Compass) · [App ↗](https://careercompass.imadkhan.me/) |
| **Crawl4AI** | LLM-friendly open-source web crawler that actually handles modern pages | External · Scraping | [Repo ↗](https://github.com/unclecode/crawl4ai) |
| **LiveKit Agents** | Real-time voice and multimodal agent framework built for low latency | External · Voice AI | [Repo ↗](https://github.com/livekit/agents) |
| **MCP Servers** | Official reference servers for connecting agents to real tools and data | External · Protocol | [Repo ↗](https://github.com/modelcontextprotocol/servers) |

<details>
<summary><b>Peek at beginner → production project ideas</b> (expand)</summary>

<br />

| Level | Project | One-line idea | Link |
| :--- | :--- | :--- | :--- |
| Basic | **Notes Q&A CLI** | Ask questions over your own PDF/Markdown lecture notes using embeddings | [Starter ref ↗](https://github.com/ImaduddeenKhan/RAG-CHATBOT) |
| Basic | **Text-to-SQL Helper** | Turn plain English questions into safe read-only SQL queries | [Starter ref ↗](https://github.com/ImaduddeenKhan/Text-to-SQL-AI) |
| Medium | **Discord Study Bot** | Summarize long threads and answer repo questions right inside Discord | [Starter ref ↗](https://github.com/ImaduddeenKhan/discord-bot) |
| Medium | **Competitor Change Watcher** | Watch pricing/changelog pages and ping Slack only when something changes | [Repo ↗](https://github.com/ImaduddeenKhan/RivalWatch) |
| Prod | **Shared Agent Memory** | Keep one local memory layer so switching coding agents never loses context | [Repo ↗](https://github.com/ImaduddeenKhan/Solo-Mem) |

👉 See the full list (with space for your PR): [`projects/starter-ideas.md`](./projects/starter-ideas.md)

</details>

---

## Communities worth joining

Stop learning in a silent tab. Join active rooms where people debug real code.

- **OpenAI Discord** → [Join ↗](https://discord.com/invite/openai)
- **Anthropic Discord** → [Join ↗](https://discord.gg/anthropic)
- **Hugging Face Discord** → [Join ↗](https://huggingface.co/join/discord)
- **LangChain Discord** → [Join ↗](https://discord.gg/langchain)
- **Ollama Discord** → [Join ↗](https://discord.gg/ollama)
- **Cursor Discord** → [Join ↗](https://discord.gg/cursor)

👉 Full directory (plus space to drop your favorite community): [`communities/README.md`](./communities/README.md)

---

## Map of the shelf

```text
ai-builders-shelf/
├── learn/                 # 4 progressive tracks (Day 0 → Senior SWE → FDE)
│   ├── 01-total-beginner.md
│   ├── 02-builder-to-hired.md
│   ├── 03-senior-swe-to-ai-fde.md
│   └── 04-production-ai-and-fde.md
├── projects/              # Name + one-line idea + direct repo/video link
│   ├── starter-ideas.md   # Basic, small, medium & real-world project ideas
│   ├── my-builds.md       # All of Imad's public open-source repos & live apps
│   └── tools-i-use.md     # External open-source repos worth starring
├── communities/           # Verified Discords & rooms (more added over time)
├── CONTRIBUTING.md        # 3-step guide to list your own project via PR
└── .github/               # PR & Issue forms (submit even without Git!)
```

---

## Put your project on the shelf

Built an open-source AI project, wrote a solid blog post, or found a repo that actually helped you learn?

1. **Fork** this repo
2. Add **1 row** to the matching table in `projects/`, `learn/`, or `communities/`
3. Open a **Pull Request** *(or open a [quick issue](./.github/ISSUE_TEMPLATE/submit-resource.yml) if it's your first time)*

Full 3-step guide: [`CONTRIBUTING.md`](./CONTRIBUTING.md)

---

<div align="center">

Curated by [**Imad Khan**](https://www.imadkhan.me/) · AI Engineer · [GitHub](https://github.com/ImaduddeenKhan) · [LinkedIn](https://www.linkedin.com/in/imadkhan-ai-ml/) · [YouTube](https://www.youtube.com/@aiwithhimad)

<sub>If this saved you a few hours of random searching, drop a star so other builders can find it.</sub>

</div>
