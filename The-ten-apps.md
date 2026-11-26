# The ten apps

Each blueprint is a complete, working app. Create one with `aiapp new BLUEPRINT NAME`, deploy it, then change only what you need.

| | Blueprint | What it does |
|---|---|---|
| 📚 | `knowledge-chat` | Answers from your documents with citations, and remembers the conversation |
| 🎧 | `customer-support` | Answers from documents, calls your tools (order lookup…), asks a person before sensitive actions such as refunds, hands off to a person |
| 🧾 | `document-extraction` | Fields from PDFs, scans, photos and Office files, as JSON with the page and quote they came from |
| 📝 | `summarization` | Summaries and key points of long documents |
| 🏷️ | `classification` | Sorts tickets, emails and other texts into your labels |
| 🎙️ | `meeting-notes` | Recordings or transcripts to decisions, action items with owners, and open questions |
| ✍️ | `content` | A brief to an outline and a draft, then human review with revisions |
| 📊 | `insights` | Questions about data in PostgreSQL, SQL Server or CSV: the model writes read-only SQL, and you see the queries |
| 💻 | `code-assistant` | Questions about a codebase, citing files and lines |
| 🤖 | `workflow-agent` | An agent with your tools and MCP servers; chosen tools wait for a person's approval |

Every app gets a web page, an API, quotas and budgets, and can be published to AI agents over MCP.

**Complete example apps** for each use case, with tests, are in the repository's [`apps/`](https://github.com/Sandaal/ai-app-server/tree/main/apps) folder. Copy one, change it and deploy it.

More: [The ten blueprints](https://sandaal.github.io/ai-app-server/build/blueprints/) and [Example apps](https://sandaal.github.io/ai-app-server/build/examples/).
