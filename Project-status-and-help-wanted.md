# Project status and help wanted

**Current release: v4.5.0.** We say exactly what has been tested, and how.

## Tested for real
- **Platform:** the single-server platform and all ten blueprints, run with real local models.
- **Platforms and deployment:** Linux, macOS, Windows, Docker and Kubernetes.
- **Operations:** restarts, backups and rollback; app isolation.
- **App code and models:** Python and JavaScript handlers; local models on CPU.
- **Integrations:** Redis clients, PostgreSQL with pgvector, HashiCorp Vault and MCP.
- **Clusters:** three nodes, including a leader killed under load.
- **The agent mesh (preview, new in v4.0):**
  - end to end with real workers;
  - the Prime Health showcase with Azure OpenAI;
  - A2A with the official a2a-sdk;
  - resilience tests (concurrency, crashes, a soak);
  - a benchmark against the usual stack on Azure.
- **Azure:** Prime Health deployed with `azd up` to Container Apps, with Azure OpenAI and Key Vault (read with a managed identity).
- **Azure services, live on 2026-12-07:** Blob Storage, AI Search, Document Intelligence, AI Content Safety, Key Vault and Entra ID sign-in.
- **Admin and the home page (v4.3):** in a browser, with real apps.
- **v4.5:** live checks on Azure OpenAI for the Responses API, memory by meaning and summaries, choosing skills for free-text requests, live voice, prompt tuning with a live trial, and provenance; the rest with end-to-end tests. Most v4.5 features haven't been used by an outside company yet: [tell us](https://github.com/Sandaal/ai-app-server/discussions) if you'd like to be first.

## Tested against fakes of the service
Hosted model providers (OpenAI, Anthropic, Gemini, Bedrock; Azure OpenAI chat is also tested live), speech-to-text, Kafka and Azure Event Hubs, Entra ID's Conditional Access, SharePoint, OneDrive, S3 and key brokers.

## Preview: tested on emulated hardware only
GPU serving with vLLM; hardware detection on multi-socket, CXL and Grace-class machines; vector tiering onto CXL memory; data-plane drivers for BlueField DPUs; and confidential apps on AMD SEV-SNP and Intel TDX.

## Not built yet
The BlueField DPU driver itself, and published benchmarks on GPU and next-generation hardware.

The complete list: [Project status](https://sandaal.github.io/ai-app-server/status/).

## How you can help

| What | What it unlocks |
|---|---|
| NVIDIA GPU server | vLLM, GPU sharing, KV-cache offload, GPU benchmarks |
| AMD SEV-SNP or Intel TDX confidential VM | Real attestation and key release |
| Server with an NVIDIA BlueField-2/3 DPU and DOCA | Building the DPU driver |
| Server with CXL memory | Verifying memory tiering |
| Azure subscription or model API credits | Live checks of every cloud and provider integration |

👉 **[Open a hardware offer](https://github.com/Sandaal/ai-app-server/issues/new?template=hardware-offer.yml).** Remote access for a few days is often enough. Don't post credentials in the issue; we'll arrange access privately.

You can also help in two other ways:
- **Try a real service you already use** with the server, and report what works.
- **Improve the example apps and SDKs** with a pull request.
