> **Learning path** &nbsp;·&nbsp; _Synced from [`docs/learning-path.md`](https://github.com/Ohswedd/vincio/blob/main/docs/learning-path.md). Edit the source in the repo — changes here are overwritten on the next sync._

A staged route through Vincio, from your first grounded app to the full
platform. Each stage builds on the one before; follow it top to bottom, or
jump to the stage that matches what you are building. The
[documentation index](Documentation-Index) is the exhaustive map and the
[capability map](Capability-Map) binds every `app.*` verb to
the page that documents it.

## Stage 1 — Get running

Install, scaffold, and run your first grounded app offline on the deterministic
mock provider.

- [Getting started](Getting-Started) — install, scaffold, first run, first eval.
- [Example: the one-line front door](https://github.com/Ohswedd/vincio/blob/main/examples/00_one_liners.py) and [the ergonomic surface](Ergonomic-Surface).
- [Example: the five-minute tour](https://github.com/Ohswedd/vincio/blob/main/examples/01_quickstart.py).
- [Cookbook](Cookbook) — short, runnable recipes to copy.

## Stage 2 — The core model

Understand what happens between your input and the validated output.

- [Context packets & the context compiler](Context-Packets) — the central unit.
- [The prompt compiler](Prompt-Compiler) — prompts are compiled, not concatenated.
- [Retrieval](Retrieval) and [build a RAG app](Build-a-RAG-App).
- [Memory](Memory) — scoped, decaying, conflict-resolving recall.

## Stage 3 — Build a real application

Add tools, typed output, guardrails, and the structured-data plane.

- [Add tools](Add-Tools) and [structured output](Structured-Output).
- [Reliability & guardrails](Reliability-and-Guardrails).
- [Tabular evidence](Tabular-Evidence) → [analyze data](Analyze-Data) → [the data engagement](Data-Engagement).
- [Generate documents & media](Generate-Documents-and-Media).

## Stage 4 — Evaluate and improve

Turn quality into numbers, gate CI on them, and close the optimization loop.

- [Evaluation](Evaluation) → [run evals](Run-Evals) → [test with pytest](Test-LLM-Apps).
- [The open evaluation plane](Open-Evaluation-Plane) → [run the three-track benchmark platform](Run-Benchmark-Suite) ([example](https://github.com/Ohswedd/vincio/blob/main/examples/16_open_evaluation_plane.py)).
- [Agentic evaluation & continuous quality](Agentic-Evaluation).
- [Close the loop](Close-the-Loop) and [optimize context](Optimize-Context).
- [Cost, reliability & scale](Cost-and-Reliability) and [performance](Performance-and-Streaming).

## Stage 5 — Orchestrate and interoperate

Compose multi-agent systems and connect them across processes and vendors.

- [Agents & workflows](Agents-and-Workflows) → [orchestrate multi-agent systems](Orchestrate-Agents).
- [MCP](MCP-Client-and-Server), [A2A](A2A-Agent-to-Agent), [Agent Skills](Agent-Skills), and [the agent fabric](Agent-Fabric).
- [Reasoning control](Reasoning-Control) and [voice & realtime](Realtime-Voice-and-Streaming).

## Stage 6 — Govern, secure, and assure

Produce compliance evidence and formal guarantees from the live system.

- [Enterprise governance](Governance) and [formal verification](Governance-Verification).
- [Verified reasoning](Verified-Reasoning), [continuous assurance](Assurance-and-Certification), and [agent identity](Agent-Identity-and-Delegation).
- [Differential-privacy memory & training](Differential-Privacy).
- [The threat model](Threat-Model).

## Stage 7 — The cross-organization economy & advanced runtimes

Transact across organizations and run Vincio beyond the default server path.

- [Negotiation & contracting](Agent-Negotiation-and-Contracting) → [choreography](Cross-Org-Choreography) → [settlement](Settlement-and-Metering).
- [Example: the cross-org economy](https://github.com/Ohswedd/vincio/blob/main/examples/12_cross_org_economy.py).
- [Edge / WASM runtime](Edge-and-WASM-Runtime), [computer-use](Computer-Use), [video](Video-Understanding-and-Generation), and [skill acquisition](Skill-Acquisition).

## Keep going

- [Capability map](Capability-Map) — every `app.*` verb and where it is documented.
- [API reference](API-Reference) and [CLI reference](CLI-Reference).
- [Migrating from another library](Migrate-from-LangChain).

Run `vincio docs check` to prove this graph is intact, or `vincio docs map`
to regenerate the capability map.
