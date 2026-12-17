# Why AI App Server

## An AI demo takes a day. The production app takes months.

The model call is the easy part. Before an AI app can serve real users, a team has to choose, build, secure and run everything around it:

| | What teams usually build | Typical tools |
|---|---|---|
| 1 | Search over documents, plus the ingestion pipeline | A vector database, chunking and embedding jobs |
| 2 | Conversation memory and a cache | Redis |
| 3 | Background jobs and events | Celery, Kafka |
| 4 | Access to several model providers | An AI gateway |
| 5 | Safety checks | Custom filters |
| 6 | Sign-in, roles, secrets and audit | Identity provider integration, a vault, log shipping |
| 7 | Deploys, rollback, monitoring and backups | CI scripts, dashboards |
| 8 | The glue that holds it together | Custom code, rewritten for every app |

That's eight systems to pay for and keep running, for every app.

## One server that already has all of it

| You need | With AI App Server |
|---|---|
| Search over documents | ✅ Hybrid vector and keyword search over PDF, Office and web documents; connectors for SharePoint, OneDrive, Git, websites, S3, Azure Blob and SQL |
| Memory and cache | ✅ Built in, and Redis clients still work |
| Jobs and events | ✅ Built in, with retries, dead letters and Kafka bridges |
| Many model providers | ✅ OpenAI, Azure OpenAI, Anthropic, Gemini, Bedrock, local models, with fallbacks, and budgets by app, key, person and team |
| Safety | ✅ PII redaction, prompt-injection and topic checks; answers the documents don't support are withheld |
| Security sign-off | ✅ Encrypted storage, API keys with roles, Entra ID and OIDC sign-in, audit export to your SIEM |
| Shipping changes | ✅ `aiapp deploy`, immutable versions, one-command rollback, evaluations |
| Running it day to day | ✅ Admin, in a browser: settings, models, keys, budgets, backups, with *Undo* |

**You write only what makes your app different:** settings in `ai-app.yaml`, plus Python or JavaScript handlers when you need them.

## What that means for your team

- **Faster:** start from a working blueprint, not an empty repository.
- **Cheaper:** one server instead of a stack of services. Reports and budgets by person, team and app, and routing to the cheapest model that meets a latency target.
- **Safer:** security, audit and guardrails work the same way for every app, so they are reviewed once.
- **Your data stays yours:** run on your laptop, your servers, Kubernetes, Azure, or a fully offline network, with local models if you need them.

## Numbers

| | |
|---|---|
| Download | about 20 MB |
| Idle server | about 40 MB of memory |
| Throughput | 94 streamed chat answers per second on 8 CPUs, zero errors |
| Clusters | no acknowledged write lost when the leader was killed mid-load |

The load test uses a stand-in model with fixed latency, to measure the server itself. Details: [Performance and sizing](https://sandaal.github.io/ai-app-server/operate/sizing/).

**Next:** [Quick start](Quick-start)
