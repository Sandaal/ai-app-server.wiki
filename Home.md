<div align="center">

# AI App Server

### Ship AI apps, not infrastructure.

Chat over your documents, document extraction, agents and approval workflows, from **one small config file**.<br>
Vector search, memory, jobs, a model gateway, guardrails, sign-in and audit are already inside.

**[Get started in 10 minutes](https://sandaal.github.io/ai-app-server/get-started/quickstart/)** · **[Download v4.5](https://github.com/Sandaal/ai-app-server/releases/latest)** · **[Executive briefing](https://sandaal.github.io/ai-app-server/executive/)** · **[Full documentation](https://sandaal.github.io/ai-app-server/)**

</div>

---

<p align="center"><img src="https://raw.githubusercontent.com/Sandaal/ai-app-server/main/docs/assets/slides/features.gif" alt="Seven slides: architecture, enterprise security, hardware support, time to market, agent mesh, benchmark, admin and costs" width="880"><br><sub>Architecture · Enterprise security · Hardware support · Time to market · Agent mesh · Benchmark · Admin and costs. Preview items: emulated hardware so far, and the agent mesh is new in v4.0.0; see <a href="Project-status-and-help-wanted">Project status</a>.<br><a href="https://sandaal.github.io/ai-app-server/videos/">Watch the nine walkthrough videos</a> (3 to 7 minutes each, with captions), also on our <a href="https://www.youtube.com/channel/UCP6IFZgucQqyAQYKiLsoYOQ">YouTube channel</a>.</sub></p>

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

## What's new in v4.5

Two more things in v4.5. **Promises that can't be forgotten**: a referral, a refund or a call back gets an owner, a deadline and the proof that closes it, is chased when nobody moves it, and survives restarts ([Loops](https://sandaal.github.io/ai-app-server/build/loops/)). And **[Nine Oaks](https://github.com/Sandaal/ai-app-server/tree/main/apps/nine-oaks)**, a complete example for a family practice with seven offices: an AI front desk by message, text or call whose bookings code checks, a fax inbox, claims in X12, a workspace for every role, and a simulated week against a plain agent with the results published.

Most AI apps answer the same way on day one hundred as on day one. In v4.5, apps get better at your work, and people approve new skills and prompts before they run:
- **Learn skills from solved work:** a task the model solved once becomes a tested routine that runs without a model, once a person approves it. A model picks the right skill for a free-text request, or none.
- **Remember each person:** memory found by meaning, and conversations summarized into lasting facts people can see and delete.
- **Propose better prompts:** when live quality drops, a tuning run writes a better prompt, checks it on cases kept apart, and can try it on real requests before anyone approves.
- **Show proof:** claims checked against their sources; signed records on streamed answers; C2PA in PDF and Office files; watermarks in photos.
- **Also new:** live voice and video, generated pages people change together, approved metrics and charts, safe rollouts, autoscaling workers, data that stays home with cloud bursting, fleets of sites, and a key per customer organization.

[Learned skills](https://sandaal.github.io/ai-app-server/build/skills/) · [Prompt tuning](https://sandaal.github.io/ai-app-server/build/tuning/) · [Content provenance](https://sandaal.github.io/ai-app-server/operate/provenance/) · [Walkthrough](https://sandaal.github.io/ai-app-server/videos/#9-agents-that-learn)

## What's new in v4.3

Manage the server and your apps in a browser:
- **A home page** at the server's address shows your apps and every feature with its state.
- **Admin** manages what you change most: guardrails, models, API keys, budgets, secrets, backups and more. Changing an app starts a new version without downtime, and *Undo* goes back.
- **Usage and cost** by person, team, model, app or customer, with budgets for each, in Admin and with `aiapp usage`.
- **Reasoning effort:** how much a model thinks, for a model or a single call.
- **Evaluations, customer organizations, caches, routing and Kafka bridges** have their own pages.
- **Agents that repeat themselves are stopped,** and newer Claude models work.
- **Only on the server machine:** the hosted Admin for your team shows the same pages without changing settings.

[Admin guide](https://sandaal.github.io/ai-app-server/operate/console/) · [Usage and cost](https://sandaal.github.io/ai-app-server/operate/usage/) · [5-minute walkthrough](https://sandaal.github.io/ai-app-server/videos/#8-admin)

## What's new in v4.2

v4.2 helps organizations run an AI management system, for example to **ISO/IEC 42001**:
- **Describe every AI system** in its `ai-app.yaml` (`ai_system:`): owner, purpose, risk, intended uses, people affected, oversight; governance can refuse apps that aren't described.
- **Impact assessments** in a format the server checks on deploy; high-risk systems need an approved one. `aiapp new` writes a draft.
- **The register and signed evidence:** `aiapp register` lists every AI system; `aiapp evidence` collects a period's evidence and signs it for auditors.
- **Concerns, content capture and live quality monitoring:** people report problems at `/_concerns`; apps can keep what the model saw; a sample of live answers is graded, with alerts.
- **For compliance teams:** a [coverage map](https://sandaal.github.io/ai-app-server/adopt/iso-42001/), a [supplier assurance](https://sandaal.github.io/ai-app-server/adopt/supplier-assurance/) page and an [AIMS starter kit](https://github.com/Sandaal/ai-app-server/tree/main/aims).

AI App Server helps you meet ISO/IEC 42001; certification is of your organization.

## What's new in v4.1

v4.1 closes the gaps found when the server was checked against what production workloads need. It is the first long-term-support line (proposed: fixes for 18 months).
- **Data:** queryable tables with indexes and transactions, migrations between app versions, retention rules and legal hold, erasure of one person's data, and field and row policies.
- **Files and documents:** app files on S3 or Azure Blob, resumable uploads up to 5 GB, OCR, grounded extraction, and redaction of scans.
- **Work:** long-running and async requests, job queues with priorities and fair shares, and full HTTP routes with signed links.
- **Security and compliance:** step-up sign-in, a hash-chained audit log, app audit events, signed releases with SBOMs, a hardened FIPS image, NIST 800-53 mappings, and model governance with eval gates.
- **Operations:** rolling cluster upgrades and `aiapp bench`.
- **Azure:** Blob, AI Search, Document Intelligence, Content Safety, Key Vault and Entra ID are tested against the real services.

## What's new in v4.0

- **The agent mesh (preview):** one agent per department, working together through the server.
  - **Calls between agents** are checked on both sides.
  - **Authority limits** send anything above an agent's authority to a named role.
  - **Untrusted input is tracked**, so a fooled agent can't act alone.
  - **A kill switch** freezes any agent, or all of them.
  - **Events between agents.**
  - **Mission control** in Admin.
  - **A2A** for partners' agents, inbound and outbound.
- **Prime Health:** a production-grade sample company run by nine agents, with resilience tests and an `azd up` template for Azure.
- **The agent mesh benchmark:** the same company on the usual stack, measured on Azure, and open source.
- **Faster durable storage:** group commit for the key-value store, and `--kv-sync` to choose durability.

v3.0 added JavaScript handlers, local models, Redis and Kafka compatibility, clusters, model routing, and previews for GPUs, data-plane offload, CXL memory and confidential apps.

> This wiki is a short tour. The [documentation site](https://sandaal.github.io/ai-app-server/) is the complete, up-to-date reference.
