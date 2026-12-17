# FAQ

**Does my data leave my server?**
Only what you send to a model provider. Remove personal data first with the built-in guardrails, or use a local model to keep everything inside.

**Do I need a database, a vector store or Redis?**
No. Storage, vector search, memory, jobs and events are built in, on the server's disk, encrypted.

**Python or JavaScript?**
Both. Many apps need no code at all: a blueprint plus settings.

**Which model providers?**
OpenAI, Azure OpenAI, Anthropic, Google Gemini, AWS Bedrock, Ollama, llama.cpp and other OpenAI-compatible servers. Change models in `ai-app.yaml` without touching code.

**Can it run without internet access?**
Yes, with offline installs and local models.

**Can I manage it in a browser?**
Yes. [Admin](https://sandaal.github.io/ai-app-server/operate/console/) shows your server and apps, and changes guardrails, models, keys, budgets, secrets and backups.

**High availability?**
Form a cluster of three or more servers: every node serves, and data is replicated across nodes.

**Is it free?**
Yes. The server is free to download and use. The SDKs, example apps and templates are open source under Apache 2.0. You pay your model provider for what you use, and budgets per app, person and team keep that in check.

**Where do I ask questions or report bugs?**
[GitHub issues](https://github.com/Sandaal/ai-app-server/issues). For security issues, see [SECURITY.md](https://github.com/Sandaal/ai-app-server/blob/main/SECURITY.md).

More answers: [FAQ](https://sandaal.github.io/ai-app-server/reference/faq/) on the documentation site.
