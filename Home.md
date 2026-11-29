<div align="center">

# AI App Server

### Ship AI apps, not infrastructure.

Chat over your documents, document extraction, agents and approval workflows, from **one small config file**.<br>
Vector search, memory, jobs, a model gateway, guardrails, sign-in and audit are already inside.

**[Get started in 10 minutes](https://sandaal.github.io/ai-app-server/get-started/quickstart/)** · **[Download v3.0](https://github.com/Sandaal/ai-app-server/releases/latest)** · **[Full documentation](https://sandaal.github.io/ai-app-server/)**

</div>

---

<p align="center"><img src="https://raw.githubusercontent.com/Sandaal/ai-app-server/main/docs/assets/slides/features.gif" alt="Six slides: architecture, enterprise security, hardware support, time to market, agent mesh, benchmark" width="880"><br><sub>Architecture · Enterprise security · Hardware support · Time to market · Agent mesh · Benchmark. Preview items: emulated hardware so far, and the agent mesh comes in the next release (v4.0.0); see <a href="Project-status-and-help-wanted">Project status</a>.<br><a href="https://sandaal.github.io/ai-app-server/videos/">Watch the six walkthrough videos</a> (3 to 7 minutes each, with captions).</sub></p>

## See it in action

<p align="center"><img src="https://raw.githubusercontent.com/Sandaal/ai-app-server/main/docs/assets/demo.gif" alt="From aiapp new to a chat that answers from your documents with sources" width="820"><br><sub>A real run: a local model on CPU via Ollama, with waits shortened.</sub></p>

## Start here

| If you want to… | Read |
|---|---|
| Understand what it is and why it helps | [Why AI App Server](Why-AI-App-Server) |
| Have a working app in ten minutes | [Quick start](Quick-start) |
| See what you can build | [The ten apps](The-ten-apps) |
| Know what's tested, and help us test more | [Project status and help wanted](Project-status-and-help-wanted) |
| Find a quick answer | [FAQ](FAQ) |

## In one minute

```bash
aiapp new knowledge-chat hr-bot --provider openai   # a complete app, ready to run
cd hr-bot && aiapp source add ./policies/            # your documents
aiapp deploy                                         # live: chat with citations at /apps/hr-bot/
```

Those three commands give you a production-ready chat over your documents: citations, conversation memory, a web page, an API, sign-in, quotas, audit and versioned deploys, with nothing else to install.

## What's new in v3.0

- **JavaScript handlers** next to Python
- **Local models** on CPU with llama.cpp, and Ollama
- **Redis and Kafka compatibility**, plus external stores (Redis, PostgreSQL with pgvector)
- **Clusters** where every node serves, with data replicated across nodes
- **Model routing** by request size, latency and cost
- **Preview, tested on emulated hardware:** GPU serving with vLLM, data-plane offload, CXL memory tiering and confidential apps

> This wiki is a short tour. The [documentation site](https://sandaal.github.io/ai-app-server/) is the complete, up-to-date reference.
