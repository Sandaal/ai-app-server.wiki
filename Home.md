<div align="center">

# AI App Server

### Ship AI apps, not infrastructure.

Chat over your documents, document extraction, agents and approval workflows, from **one small config file**.<br>
Vector search, memory, jobs, a model gateway, guardrails, sign-in and audit are already inside.

**[Get started in 10 minutes](https://sandaal.github.io/ai-app-server/get-started/quickstart/)** · **[Download v4.0](https://github.com/Sandaal/ai-app-server/releases/latest)** · **[Executive briefing](https://sandaal.github.io/ai-app-server/executive/)** · **[Full documentation](https://sandaal.github.io/ai-app-server/)**

</div>

---

<p align="center"><img src="https://raw.githubusercontent.com/Sandaal/ai-app-server/main/docs/assets/slides/features.gif" alt="Six slides: architecture, enterprise security, hardware support, time to market, agent mesh, benchmark" width="880"><br><sub>Architecture · Enterprise security · Hardware support · Time to market · Agent mesh · Benchmark. Preview items: emulated hardware so far, and the agent mesh is new in v4.0.0; see <a href="Project-status-and-help-wanted">Project status</a>.<br><a href="https://sandaal.github.io/ai-app-server/videos/">Watch the six walkthrough videos</a> (3 to 7 minutes each, with captions).</sub></p>

## The AI-run company

<a href="https://sandaal.github.io/ai-app-server/executive/"><img src="https://raw.githubusercontent.com/Sandaal/ai-app-server/main/docs/assets/videos/executive-briefing-thumbnail.png" alt="Executive briefing: the AI-run company is closer than you think" width="560" align="right"></a>

Nobody can say exactly how AI will reshape the way companies work. One shape is emerging: **departments run by AI agents**, working with each other and with partners' agents, while **people decide the exceptions**.

**[Prime Health](https://github.com/Sandaal/ai-app-server/tree/main/apps/prime-health)** is that company, with nine department agents. It runs on AI App Server's **agent mesh**, with the controls enforced on every call between agents:
- permissions on both sides of each call;
- authority limits;
- untrusted-input tracking;
- a kill switch;
- mission control;
- A2A for partners' agents.

Measured against the same company on the usual stack, on one Azure VM:
- **1 service instead of 14**;
- **762 lines instead of 1,153**, with no safety code to write;
- **an eighth of the memory**;
- **1.4 to 3.5 times the orders per second** at equal durability;
- **every attack stopped**, where the stack out of the box stopped none.

**[Watch the executive briefing](https://sandaal.github.io/ai-app-server/executive/)** (9 minutes, for CEOs and CTOs) · [Read the benchmark](https://sandaal.github.io/ai-app-server/build/mesh-benchmark/) · [Deploy Prime Health to your Azure](https://github.com/Sandaal/ai-app-server/tree/main/apps/prime-health#deploy-to-azure)

<sub>The agent mesh is a preview, new in v4.0. Prime Health is a fictional company.</sub>
<br clear="right">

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

## What's new in v4.0

- **The agent mesh (preview):** one agent per department, working together through the server.
  - **Calls between agents** are checked on both sides.
  - **Authority limits** send anything above an agent's authority to a named role.
  - **Untrusted input is tracked**, so a fooled agent can't act alone.
  - **A kill switch** freezes any agent, or all of them.
  - **Events between agents.**
  - **Mission control** in the console.
  - **A2A** for partners' agents, inbound and outbound.
- **Prime Health:** a production-grade sample company run by nine agents, with resilience tests and an `azd up` template for Azure.
- **The agent mesh benchmark:** the same company on the usual stack, measured on Azure, and open source.
- **Faster durable storage:** group commit for the key-value store, and `--kv-sync` to choose durability.

v3.0 added JavaScript handlers, local models, Redis and Kafka compatibility, clusters, model routing, and previews for GPUs, data-plane offload, CXL memory and confidential apps.

> This wiki is a short tour. The [documentation site](https://sandaal.github.io/ai-app-server/) is the complete, up-to-date reference.
