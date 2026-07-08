# Vincio Wiki

**Vincio** is the context engineering platform for AI applications. It compiles prompts, memory, retrieval, tools, schemas, and policies into optimized, validated, observable, provider-neutral **context packets** — then evaluates every output.

> This wiki is an always-current mirror of the repository's [`docs/`](https://github.com/Ohswedd/vincio/tree/main/docs). It is generated on every change to the docs, so it never drifts from the shipped library. To edit a page, edit its source in the repo.

## Start here

```bash
pip install vincio          # core — runs fully offline on a deterministic mock provider
pip install "vincio[all]"   # every optional integration
```

- New to Vincio? Read **[Getting Started](Getting-Started)**.
- Want the big picture? See the **[Concepts](#concepts)** below.
- Building something specific? Jump to a **[Guide](#guides)**.
- Looking up an API or CLI command? Go to the **[Reference](#reference)**.

## Concepts

- **[Context Packets](Context-Packets)**
- **[Prompt Compiler](Prompt-Compiler)**
- **[Retrieval](Retrieval)**
- **[Memory](Memory)**
- **[Agents and Workflows](Agents-and-Workflows)**
- **[Evaluation](Evaluation)**
- **[Observability](Observability)**
- **[Ergonomic Surface](Ergonomic-Surface)**
- **[Tabular Evidence](Tabular-Evidence)**
- **[Dataset Profiling](Dataset-Profiling)**
- **[Governed Text-to-Query](Governed-Text-to-Query)**
- **[Data Analysis Agent](Data-Analysis-Agent)**
- **[Charts and Cited Artifacts](Charts-and-Cited-Artifacts)**
- **[Streaming and Out-of-Core](Streaming-and-Out-of-Core)**
- **[Semantic Layer and Governed Metrics](Semantic-Layer-and-Governed-Metrics)**
- **[Real-Time Streaming Analytics](Real-Time-Streaming-Analytics)**
- **[Data Engagement](Data-Engagement)**
- **[Federated Data Engagement](Federated-Data-Engagement)**
- **[Big Brain](Big-Brain)**
- **[Compile Receipt](Compile-Receipt)**
- **[Context Anchors](Context-Anchors)**
- **[Lager](Lager)**
- **[Open Evaluation Plane](Open-Evaluation-Plane)**
- **[Universal Reasoning](Universal-Reasoning)**
- **[Web Browsing](Web-Browsing)**

## Guides

- **[Build a RAG App](Build-a-RAG-App)**
- **[Build an Assistant](Build-an-Assistant)**
- **[Connect Data Sources](Connect-Data-Sources)**
- **[Structured Output](Structured-Output)**
- **[Reliability and Guardrails](Reliability-and-Guardrails)**
- **[Add Tools](Add-Tools)**
- **[Orchestrate Agents](Orchestrate-Agents)**
- **[Run Evals](Run-Evals)**
- **[Test LLM Apps](Test-LLM-Apps)**
- **[Agentic Evaluation](Agentic-Evaluation)**
- **[Optimize Context](Optimize-Context)**
- **[Close the Loop](Close-the-Loop)**
- **[Reasoning Control](Reasoning-Control)**
- **[Verified Reasoning](Verified-Reasoning)**
- **[Analyze Data](Analyze-Data)**
- **[Generate Documents and Media](Generate-Documents-and-Media)**
- **[Realtime Voice and Streaming](Realtime-Voice-and-Streaming)**
- **[Performance and Streaming](Performance-and-Streaming)**
- **[Cost and Reliability](Cost-and-Reliability)**
- **[Edge and WASM Runtime](Edge-and-WASM-Runtime)**
- **[Computer Use](Computer-Use)**
- **[Video Understanding and Generation](Video-Understanding-and-Generation)**
- **[MCP Client and Server](MCP-Client-and-Server)**
- **[A2A Agent-to-Agent](A2A-Agent-to-Agent)**
- **[Agent Fabric](Agent-Fabric)**
- **[Agent Skills](Agent-Skills)**
- **[Agent Identity and Delegation](Agent-Identity-and-Delegation)**
- **[Agent Negotiation and Contracting](Agent-Negotiation-and-Contracting)**
- **[Cross-Org Choreography](Cross-Org-Choreography)**
- **[Settlement and Metering](Settlement-and-Metering)**
- **[Governance](Governance)**
- **[Governance Verification](Governance-Verification)**
- **[Differential Privacy](Differential-Privacy)**
- **[Assurance and Certification](Assurance-and-Certification)**
- **[Skill Acquisition](Skill-Acquisition)**
- **[Vertical Packs](Vertical-Packs)**
- **[Plugins](Plugins)**
- **[Integrations](Integrations)**
- **[Cookbook](Cookbook)**
- **[Migrate from LangChain](Migrate-from-LangChain)**
- **[Migrate from LlamaIndex](Migrate-from-LlamaIndex)**
- **[Migrate from Ragas](Migrate-from-Ragas)**
- **[Migrate from Mem0](Migrate-from-Mem0)**
- **[Compile Receipt](Guides-Compile-Receipt)**
- **[Run Benchmark Suite](Run-Benchmark-Suite)**
- **[Web Search](Web-Search)**

## Reference

- **[API Reference](API-Reference)**
- **[API Reference (Generated)](API-Reference-Generated)**
- **[Capability Map](Capability-Map)**
- **[CLI Reference](CLI-Reference)**
- **[Configuration](Configuration)**
- **[Error Reference](Error-Reference)**
- **[Typing](Typing)**
- **[API Stability and Deprecation](API-Stability-and-Deprecation)**
- **[Performance and Quality SLOs](Performance-and-Quality-SLOs)**

## Comparisons

- **[Vincio vs CrewAI](Vincio-vs-CrewAI)**
- **[Vincio vs DeepEval](Vincio-vs-DeepEval)**
- **[Vincio vs DSPy](Vincio-vs-DSPy)**
- **[Vincio vs Guardrails AI](Vincio-vs-Guardrails-AI)**
- **[Vincio vs LangChain](Vincio-vs-LangChain)**
- **[Vincio vs LangSmith and Langfuse](Vincio-vs-LangSmith-and-Langfuse)**
- **[Vincio vs LiteLLM](Vincio-vs-LiteLLM)**
- **[Vincio vs LlamaIndex](Vincio-vs-LlamaIndex)**
- **[Vincio vs Mem0](Vincio-vs-Mem0)**
- **[Vincio vs NeMo Guardrails](Vincio-vs-NeMo-Guardrails)**
- **[Vincio vs OpenAI Agents SDK](Vincio-vs-OpenAI-Agents-SDK)**
- **[Vincio vs Pydantic AI](Vincio-vs-Pydantic-AI)**
- **[Vincio vs Ragas](Vincio-vs-Ragas)**
- **[Vincio vs RAGatouille](Vincio-vs-RAGatouille)**

## Security

- **[Threat Model](Threat-Model)**

## Beyond the docs
- [Changelog](https://github.com/Ohswedd/vincio/blob/main/CHANGELOG.md) — what changed in each release
- [Roadmap](https://github.com/Ohswedd/vincio/blob/main/ROADMAP.md) — shipped and planned
- [Examples](https://github.com/Ohswedd/vincio/tree/main/examples) — 16 runnable, offline examples
- [Discussions](https://github.com/Ohswedd/vincio/discussions) — questions, ideas, and show-and-tell
- [Security policy](https://github.com/Ohswedd/vincio/blob/main/SECURITY.md)

