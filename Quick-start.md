# Quick start

From nothing to a chat over your own documents, in about ten minutes.

## 1. Install

**Windows** (PowerShell):

```powershell
irm https://github.com/Sandaal/ai-app-server/releases/latest/download/install.ps1 -OutFile install.ps1
powershell -ExecutionPolicy Bypass -File install.ps1
```

**macOS / Linux:**

```bash
curl -fsSLO https://github.com/Sandaal/ai-app-server/releases/latest/download/install.sh
sh install.sh
```

Docker, Kubernetes, Azure and offline installs: [Install and run](https://sandaal.github.io/ai-app-server/install/).

## 2. Start the server and connect a model

```bash
aiapp serve                       # in one terminal
aiapp secret set OPENAI_API_KEY   # in another; or Azure OpenAI, Anthropic, Gemini, Bedrock, or a local Ollama
```

## 3. Create, feed and deploy an app

```bash
aiapp new knowledge-chat hr-bot --provider openai
cd hr-bot
aiapp source add ./policies/      # a folder of PDF, Word, PowerPoint, Excel, HTML or Markdown files
aiapp deploy
```

## 4. Use it

- **Web page:** open `http://127.0.0.1:8080/apps/hr-bot/` and ask a question. Answers cite their sources.
- **API:** `POST /apps/hr-bot/chat`, from any language.
- **Admin:** open `http://127.0.0.1:8080/` and select **Open Admin** to see and manage the server and your apps: guardrails, models, keys, budgets, requests, costs and the audit log. [Guide](https://sandaal.github.io/ai-app-server/operate/console/).

## 5. Make it yours

- Change the model, prompts and guardrails in `ai-app.yaml`, then run `aiapp deploy` again. Every deploy is a version you can roll back.
- Add Python or JavaScript handlers and tools when you need custom logic.
- Try another of [the ten apps](The-ten-apps).

The full walkthrough: [Quickstart](https://sandaal.github.io/ai-app-server/get-started/quickstart/) on the documentation site.
