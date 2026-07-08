> **Vincio documentation** &nbsp;·&nbsp; _Synced from [`docs/README.md`](https://github.com/Ohswedd/vincio/blob/main/docs/README.md). Edit the source in the repo — changes here are overwritten on the next sync._

Vincio governs the **boundary between your application and the model** — what evidence is selected, how
it is scored and budgeted, how the output is validated, and what it cost. It compiles prompts, memory,
retrieval, tools, schemas, and policies into optimized, validated, observable **context packets**, then
checks, measures, and traces every output. The single entry point is `from vincio import ContextApp`.

**This page is the map.** It lists every guide, concept, and reference page in a reading order, from your
first app through the full platform:

- **New to Vincio?** Read [Getting started](Getting-Started), then the
  [core concepts](#core-concepts) in order — they build the mental model.
- **Building something specific?** Jump to the matching [task guide](#build-an-application).
- **Prefer a staged route?** Follow the [learning path](Learning-Path).
- **Looking up an API?** The [capability map](Capability-Map) binds every `app.*` verb to
  the page that documents it.

For the product overview and live benchmarks, see the [root README](https://github.com/Ohswedd/vincio/blob/main/README.md); for the source-tree
map and contributor conventions, [`AGENTS.md`](https://github.com/Ohswedd/vincio/blob/main/AGENTS.md).

## Contents

- [Start here](#start-here)
- [Core concepts](#core-concepts)
- [Build an application](#build-an-application)
- [Evaluate and improve](#evaluate-and-improve)
- [Orchestrate and interoperate](#orchestrate-and-interoperate)
- [The cross-organization agent economy](#the-cross-organization-agent-economy)
- [Govern, secure, and assure](#govern-secure-and-assure)
- [Advanced runtimes](#advanced-runtimes)
- [Reference](#reference)
- [Migrating from another library](#migrating-from-another-library)
- [How Vincio compares](#how-vincio-compares)

## Start here

- **[Getting started](Getting-Started)**: install, scaffold a project, write
  your first app, run it offline with the deterministic mock provider, and run a
  first eval.
- **[Learning path](Learning-Path)**: a staged route from your first grounded
  app to the full platform — follow it top to bottom, or jump to the stage that
  matches what you are building.
- **[Cookbook](Cookbook)**: short, runnable, tested recipes for common
  tasks, each one a small end-to-end example you can copy.

## Core concepts

The model of how Vincio works. Read these in order to understand what happens
between your input and the model's validated output.

- **[Context packets and the context compiler](Context-Packets)**:
  the central unit. How candidate evidence is scored, deduplicated, budgeted,
  and packed into a provider-neutral packet.
- **[The ergonomic surface](Ergonomic-Surface)**: the one-line
  `vincio.tasks` front door (`rag` / `extractor` / `tool_agent` / `evaluation` /
  `chat`) and the fluent `Flow`, each lowering to the same governed `ContextApp` run.
- **[Tabular evidence and the compact data encoder](Tabular-Evidence)**:
  a typed, columnar `Dataset`, a lossless `DataEncoder` that renders it
  header-once, and `TableEvidence` that scores and budgets a table token-cheap.
- **[Dataset profiling, sampling, and quality rails](Dataset-Profiling)**:
  `profile_dataset` for a fixed-size column profile, reservoir/stratified
  sampling, `fit_to_window` to fit a table far larger than the window under a
  fixed token budget, and `DataQualityRails` for deterministic screening.
- **[Governed text-to-query and cell-level provenance](Governed-Text-to-Query)**:
  `app.query_data` grounds a question to a read-only-verified, cost-bounded query
  executed by the standard-library SQL engine where the data lives, and a
  `QueryResult` that cites the exact source cells and `verify()`s offline.
- **[Data-analysis agent and multi-step EDA](Data-Analysis-Agent)**:
  `app.analyze_data` plans, queries, inspects, and refines over a dataset through
  the governed query plane, producing a cited analytical narrative whose every
  finding points at the exact source cells and that `verify(catalog)`s offline.
- **[Charts and cited analytical artifacts](Charts-and-Cited-Artifacts)**:
  `generate_chart` turns a cited query result into a spec-driven chart that is
  content-bound (a C2PA credential bound to its bytes) and data-bound (a
  back-reference to the exact source cells), and the cited-report builder extends
  to figures so a deliverable is per-claim entailed and per-figure data-bound.
- **[Streaming and out-of-core bulk processing](Streaming-and-Out-of-Core)**:
  a lazy, re-iterable `RowStream` over a source larger than memory, a
  bounded-memory `stream_aggregate` group-by, a streaming compact encoder,
  the context compiler's streaming candidate pre-filter, and `app.map_stream`
  to run a transform over a stream at scale on the `BatchRunner`.
- **[The semantic layer and governed metrics](Semantic-Layer-and-Governed-Metrics)**:
  a `SemanticLayer` of measures, dimensions, and derived columns defined once so a
  question maps to a governed metric (`app.query_metric`) compiled one way
  everywhere through the read-only query plane, `MetricResult.verify` proving the
  number is the governed one, and column-level `app.metric_lineage` reaching the
  lineage and right-to-erasure machinery.
- **[Real-time and streaming analytics](Real-Time-Streaming-Analytics)**:
  the profiling, query, governed-metric, and quality primitives re-expressed over
  an unbounded event stream with `StreamWindow` (tumbling / sliding / session),
  each closed window emitting a result that cites the exact source events
  (`stream@<offset>`) and verifies offline against its bounded captured window;
  `app.stream_analytics` audits every window and drives a live feed as readily as
  a replayed log, inside a footprint invariant to the event volume.
- **[The data engagement (the analytics capstone)](Data-Engagement)**:
  `app.data_engagement` threads the whole plane (register → profile → … → cite) into
  a hash-chained, signed `DataNarrative` that verifies offline and is data-bound —
  every captured finding re-executes against the content-hashed source — the
  analytics analogue of the cross-org engagement.
- **[Cross-org federated analytics](Federated-Data-Engagement)**:
  `app.federated_data_engagement` runs one governed metric across organizations over
  the cross-org fabric so only aggregated, cited results cross the trust boundary —
  never the raw rows — the cross-org extension of the data engagement.
- **[Prompt compiler](Prompt-Compiler)**: how a typed `PromptSpec`
  becomes a cache-aware, lint-checked prompt with a stable prefix and a volatile
  suffix.
- **[Retrieval](Retrieval)**: BM25, dense, sparse, late-interaction,
  and graph indexes behind one interface, hybrid fusion, query understanding,
  reranking, and GraphRAG.
- **[Context anchors](Context-Anchors)**: keep a PRD / spec / brand
  frame present across a whole multi-call task via a compact, constraint-first,
  cached brief pinned into every call — cheaper than stuffing, more reliable than
  pure per-query RAG.
- **[LAGER (reasoning-driven retrieval)](Lager)**: the corpus becomes
  byte-exact, offline-verifiable Evidence Objects in a typed knowledge graph, and
  retrieval runs as a lazy, needs-driven loop — multi-hop bridges without lexical
  overlap, ~23× fewer evidence tokens, honest abstention.
- **[Memory](Memory)**: the layered, scoped, scored, decaying memory
  engine, with provenance, consent, and history-preserving correction.
- **[Agents and workflows](Agents-and-Workflows)**: bounded DAG agents, crews,
  durable state graphs, planners, in-place plan repair, and deterministic
  workflows.
- **[The Big Brain](Big-Brain)**: the orchestration core every
  boosted run flows through — assessment, internal plan mode, governed evidence,
  bounded passes, offline verification with fabricated-source refusal, and one
  honest typed receipt for any model.
- **[Universal web browsing & search](Web-Browsing)**: governed
  `web_search` / `web_read` tools every model can call — token-budgeted page
  reading, a built-in when-to-search skill, the text protocol for models
  without native tool calling, and offline-verifiable evidence.
- **[Evaluation](Evaluation)**: datasets, metrics, judges, the runner and
  gates, online and drift evaluation, and the rule that every metric is also a
  guardrail and an optimizer term.
- **[The open evaluation plane](Open-Evaluation-Plane)**: one
  pluggable harness for the standard public model benchmarks, grouped by niche,
  with an enforced provenance tier (Static / Recorded / Live) on every number.
- **[Observability](Observability)**: one trace, one cost, and one
  hash-chained audit entry per run, with OpenTelemetry export and an offline
  viewer.

## Build an application

Task-oriented guides, roughly in the order you would reach for them while
building.

- **[Build a RAG app](Build-a-RAG-App)**: a grounded document-QA app in
  under 30 lines.
- **[Add tools](Add-Tools)**: register functions as permissioned,
  idempotent tools with approval gates.
- **[Give any model the open web](Web-Search)**: enable governed web
  search and token-efficient page reading for every model, native tool calling
  or not, with pre-egress policy and offline-verifiable citations.
- **[Structured output](Structured-Output)**: define a Pydantic
  contract, validate, repair structure (never facts), and route multiple
  schemas per run.
- **[Reliability and guardrails](Reliability-and-Guardrails)**:
  deterministic rails before and after the model, injection defense, PII
  redaction, and metric-backed guardrails.
- **[Optimize prompts, context, and routing](Optimize-Context)**: turn
  eval results into better configurations through gated optimization.
- **[Cost, reliability, and scale](Cost-and-Reliability)**: the
  in-process FinOps and resilience layer, half-cost batch, caching, circuit
  breakers, and budget SLOs.
- **[Performance and streaming](Performance-and-Streaming)**: concurrent hot paths,
  content-addressed caches, slim packets, partial-JSON streaming, and the server
  SSE endpoint.
- **[Connect external data sources](Connect-Data-Sources)**: feed the document
  engine from web, GitHub, SQL, object stores, and SaaS systems with provenance.
- **[Generate documents and media](Generate-Documents-and-Media)**: documents
  and media flowing out, cited reports, DOCX/PDF/PPTX render, images, and speech.
- **[Build a chat product: the Assistant](Build-an-Assistant)**: a
  conversational, session-aware layer with multi-turn state and tool approval.
- **[Voice and realtime](Realtime-Voice-and-Streaming)**: the optional realtime module,
  sessions, voice activity detection, interruption, and in-session tools.
- **[Plugins](Plugins)**: extend Vincio from a separate package through
  the versioned entry-point contract.
- **[Vertical packs](Vertical-Packs)**: apply a regulated domain
  (healthcare, e-discovery, KYC, support, code review) in one line.
- **[Integrations](Integrations)**: providers, vector stores, and
  frameworks behind interfaces that already exist.

## Evaluate and improve

- **[Run evals](Run-Evals)**: build a golden dataset, run metrics, and
  gate CI on the results.
- **[Test LLM apps with pytest](Test-LLM-Apps)**: the pytest plugin and
  the `assert_eval` / `assert_grounded` / `assert_metric` / `assert_safe`
  assertions.
- **[Agentic evaluation and continuous quality](Agentic-Evaluation)**: score
  trajectories and tool use, run online evaluation, and watch for drift.
- **[Run a benchmark suite](Run-Benchmark-Suite)**: the three-track
  benchmark platform (`vincio bench model | uplift | feature`) — a model on the
  public benchmarks, the uplift Vincio adds, and a feature vs a competitor library;
  offline or Live, tier-honest — with the
  [benchmark provenance map](https://github.com/Ohswedd/vincio/blob/main/benchmarks/PROVENANCE.md).
- **[Close the loop](Close-the-Loop)**: one continuous improvement loop
  from production traces to a gated, promoted configuration.

## Orchestrate and interoperate

Multi-agent execution and the protocols that connect agents across processes and
vendors.

- **[Orchestrate multi-agent systems](Orchestrate-Agents)**: the same
  support-triage system built three ways, as a crew, a durable graph, and a
  workflow.
- **[The governed agent fabric](Agent-Fabric)**: registry, discovery,
  and allow-list-gated delegation across a fleet of agents.
- **[Model Context Protocol (MCP)](MCP-Client-and-Server)**: consume and serve tools,
  resources, prompts, sampling, and elicitation over MCP.
- **[Agent-to-Agent (A2A)](A2A-Agent-to-Agent)**: the cross-vendor agent
  interoperability protocol, Agent Cards, and the JSON-RPC task lifecycle.
- **[Agent Skills](Agent-Skills)**: `SKILL.md` packages with
  progressive disclosure and bundled scripts as sandboxed tools.
- **[Agent identity, delegation, and accountability](Agent-Identity-and-Delegation)**:
  DID-based identity, attenuating delegation chains, and signed, verifiable
  artifacts.
- **[Reasoning control](Reasoning-Control)**: one portable knob for thinking
  and reasoning effort across providers, with honest cost accounting.

## The cross-organization agent economy

A layered stack for agents that transact across organizational boundaries. Read
in order; each layer builds on the one before.

- **[Negotiation and contracting](Agent-Negotiation-and-Contracting)**: a bounded
  offer/counter-offer that mints a typed, signed, offline-verifiable `Contract`.
- **[Cross-org workflow choreography](Cross-Org-Choreography)**: durable,
  compensating sagas across organizations over A2A and the negotiated contract.
- **[Settlement and metering](Settlement-and-Metering)**: metered, auditable
  settlement of delivered work, multilateral netting, dispute arbitration, and
  portable reputation.

## Govern, secure, and assure

Compliance evidence, formal guarantees, and safety, all produced from the live
system rather than asserted.

- **[Enterprise governance and compliance](Governance)**: model and
  system cards, framework mapping, AI-BOM, lineage, residency, and EU AI Act
  artifacts.
- **[Formal verification of governance invariants](Governance-Verification)**:
  bounded model checking of the invariants the runtime enforces.
- **[Differential-privacy memory and training](Differential-Privacy)**:
  per-subject privacy accounting and bounded per-member influence in federated
  rounds.
- **[Verified reasoning and certificates](Verified-Reasoning)**:
  proof-carrying answers checked by deterministic kernels, with refuse-or-repair
  self-correction.
- **[Continuous assurance and certification](Assurance-and-Certification)**: an assurance
  argument tree bound to the platform's own verdicts, with freshness horizons and
  a certification report.
- **[Threat model](Threat-Model)**: the trust boundaries, assets, and
  mitigations for a library you run on your own infrastructure.

## Advanced runtimes

Capabilities that extend Vincio beyond the default server path.

- **[Edge / WASM in-process runtime](Edge-and-WASM-Runtime)**: the dependency-free
  context-engineering core packaged for constrained and browser targets.
- **[Computer-use action plane](Computer-Use)**: a grounded
  perceive, gate, act, verify, undo loop over a pluggable screen backend.
- **[Native video understanding and generation](Video-Understanding-and-Generation)**: video as a
  first-class evidence modality, with temporal grounding and C2PA-marked output.
- **[Autonomous skill acquisition](Skill-Acquisition)**: an open-ended
  curriculum that proposes, attempts, verifies, distills, and promotes new
  skills under the no-regression gate.

## Reference

- **[API](API-Reference)**: the curated, grouped narrative of `ContextApp` and
  every subsystem entry point.
- **[Capability map](Capability-Map)**: every public `app.*` verb
  bound to the concept, guide, example, and reference that document it, grouped
  by the six capability facades (generated).
- **[Public API index](API-Reference-Generated)**: the exhaustive,
  docstring-driven index of every name in `vincio.__all__` (generated).
- **[CLI](CLI-Reference)**: every `vincio` command, from `init` to `serve`.
- **[Configuration](Configuration)**: the layered configuration model and
  every `vincio.yaml` / `VINCIO_*` setting.
- **[Error catalog](Error-Reference)**: every error code, its meaning, and
  its remediation (generated).
- **[Performance and quality SLOs](Performance-and-Quality-SLOs)**: the published Service
  Level Objectives, each held by a CI budget at least as strict.
- **[API stability and deprecation policy](API-Stability-and-Deprecation)**: the
  SemVer contract, the deprecation lifecycle, and the `@experimental` marker.
- **[Typing](Typing)**: the inline, PEP 561 type contract Vincio
  ships for downstream type-checkers.
- **[Frozen public surface](https://github.com/Ohswedd/vincio/blob/main/docs/reference/public-surface.txt)**: the exact set of
  names SemVer is applied against.

## Migrating from another library

Concept-by-concept maps from a library you already use.

- **[From LangChain / LangGraph](Migrate-from-LangChain)**
- **[From LlamaIndex](Migrate-from-LlamaIndex)**
- **[From Ragas](Migrate-from-Ragas)**
- **[From Mem0](Migrate-from-Mem0)**

## How Vincio compares

Honest, side-by-side comparisons that name what each tool does well and where
Vincio differs.

- **Frameworks and agents**: [LangChain / LangGraph](Vincio-vs-LangChain),
  [LlamaIndex](Vincio-vs-LlamaIndex), [DSPy](Vincio-vs-DSPy),
  [CrewAI](Vincio-vs-CrewAI),
  [OpenAI Agents SDK](Vincio-vs-OpenAI-Agents-SDK),
  [Pydantic AI](Vincio-vs-Pydantic-AI)
- **Retrieval**: [RAGatouille / ColBERT](Vincio-vs-RAGatouille)
- **Memory**: [Mem0](Vincio-vs-Mem0)
- **Evaluation**: [Ragas](Vincio-vs-Ragas),
  [DeepEval](Vincio-vs-DeepEval)
- **Guardrails**: [Guardrails AI](Vincio-vs-Guardrails-AI),
  [NeMo Guardrails](Vincio-vs-NeMo-Guardrails)
- **Observability**: [LangSmith / Langfuse](Vincio-vs-LangSmith-and-Langfuse)
- **Gateways**: [LiteLLM, Bifrost, Portkey](Vincio-vs-LiteLLM)
