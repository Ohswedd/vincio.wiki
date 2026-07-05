> **Guide: build a RAG app** &nbsp;·&nbsp; _Synced from [`docs/guides/build-rag-app.md`](https://github.com/Ohswedd/vincio/blob/main/docs/guides/build-rag-app.md). Edit the source in the repo — changes here are overwritten on the next sync._

A grounded document-QA app in under 30 lines. In a hurry? The whole grounded path
below is one expression with `rag(...)` — see the
[ergonomic front door](Ergonomic-Surface):
`rag("./docs").ask("What is the refund window?")` lowers to the exact same governed
run. This guide shows the verbose path it composes, so you can tune any step.

```python
from vincio import ContextApp

app = ContextApp(name="docs_qa")

# 1. Sources: load → chunk (adaptive) → index (BM25 + dense, RRF-merged).
app.add_source("docs", path="./docs", chunking="adaptive", retrieval="hybrid")

# 2. Grounding policy: adds citation rules, requires citations in output,
#    and sets insufficient-evidence behavior.
app.set_policy("answer_only_from_sources", True)

# 3. Built-in evaluators score every run.
app.add_evaluator("groundedness")
app.add_evaluator("citation_accuracy")

result = app.run("How do I configure SSO?")
print(result.output)            # answer with [citation] refs
print(result.citations)         # verified citation refs
print(result.eval_scores)       # {"groundedness": 1.0, "citation_accuracy": 1.0}
print(result.excluded_context)  # why items were excluded
```

## Tuning

```yaml
# vincio.yaml
retrieval:
  top_k: 8
  chunk_size_tokens: 400
  chunk_overlap_tokens: 50
  chunking: adaptive          # fixed | recursive | semantic | heading_aware | table_aware | code_aware | sentence_window | hierarchical | contextual
  reranker: heuristic         # heuristic | recency | authority | llm | null
  embedder: local             # local | jina | voyage | cohere | voyage-context | voyage-multimodal | cohere-multimodal | openai | google | mistral
  embedding_dimensions: null  # Matryoshka output-dimension truncation; null keeps the native dimension
  query_strategies: []        # hyde | multi_query | decompose | step_back
```

## Pushing retrieval quality

When hybrid BM25+dense isn't enough, escalate the index mix and the query
side, see [retrieval concepts](Retrieval) for each technique:

```python
# Fuse BM25 + dense + learned sparse + late interaction in one RRF.
app.add_source("docs", path="./docs", retrieval="hybrid_full")
```

To pull from live systems instead of local files, use the
[connector hub](Connect-Data-Sources): `app.add_source("kb", connector=connect("github", repo="acme/handbook"))`.

## Per-run files

```python
result = app.run("Which termination clauses are risky?",
                 files=["msa.pdf", "order_form.pdf"], tenant_id="acme")
```

Files are loaded (`pip install "vincio[pdf]"` for PDF), chunked, indexed,
and offered to the context compiler alongside source evidence.

## Multi-tenancy

Pass `tenant_id=` on every run. With `security.tenant_isolation: true`
(default), retrieval filters chunks by tenant, memory scopes are enforced,
and cross-tenant access raises `TenantIsolationError`.

## Hallucination defense in depth

1. Retrieval only surfaces real chunks with provenance.
2. The context compiler excludes low-relevance evidence (reported).
3. The prompt carries the citation policy in the stable prefix.
4. The output validator rejects citations that don't match real evidence ids.
5. The `groundedness` evaluator measures supported-claim ratio per run.

## Keep a task frame across many calls (context anchors)

Some documents are not "look it up when asked" evidence — they are the *frame*
of the whole task (a PRD, coding standards, a brand guide). Mark them
`anchor=True` and Vincio keeps that frame present on **every** call at a flat,
tiny cost, instead of re-pasting the corpus or losing it to a lexical miss:

```python
app.add_source("spec", documents=[prd, brand, standards], anchor=True, brief_tokens=300)
print(app.task_brief())            # the compact, constraint-first frame

# The frame is present here even though the query never mentions the brand rule:
report = app.run("add a settings panel")
```

The anchor docs are still chunked and indexed, so a call that needs a specific
section retrieves it normally — the frame just guarantees the global context is
always there. See [context anchors](Context-Anchors) for how it
is distilled, budget-reserved, and guaranteed.

## Beyond top-k: reasoning-driven retrieval (LAGER)

When queries are multi-hop ("why did X happen?" where the cause lives in a
document that shares no words with the question) or token budgets are tight,
swap fixed top-k for the lazy evidence loop:

```python
app.add_source("kb", documents=docs)
app.use_lager()                                   # attach the evidence engine
report = app.run("why did the checkout outage happen?")   # lazy pack, not top-k
pack = app.retrieve_evidence("who owns certificate management?")
print(pack.exit_reason, pack.gain_trace)          # every decision, explainable
```

The corpus becomes byte-exact, offline-verifiable Evidence Objects in a typed
knowledge graph; retrieval acquires the minimum evidence the query's
information needs require and stops when marginal gain is insignificant — and
an unanswerable query abstains with its uncovered needs named. See
[LAGER](Lager).

## Which retrieval path to reach for

- **`retrieval="hybrid"`** (BM25 + dense, RRF-merged) is the default and the
  right first move — lexical recall for exact terms, dense recall for paraphrase.
- **`retrieval="hybrid_full"`** adds learned-sparse and late-interaction to the
  fuse; reach for it when recall is the bottleneck and you can afford the extra
  indexes, not before.
- **`anchor=True`** for documents that *frame* the whole task (a spec, a style
  guide) rather than answer a lookup — a flat, tiny cost on every call.
- **`use_lager()`** for multi-hop questions whose answer shares no words with the
  query, or when the token budget is too tight for a fixed top-k.

## Gotchas

- **Evaluators score, they don't block.** `groundedness` and `citation_accuracy`
  land on `result.eval_scores` every run but do not fail it. Enforce quality with
  a `safety`/`format` rail or a gate in the [close-the-loop](Close-the-Loop)
  pipeline, not the evaluator alone.
- **Grounding is a policy, not a default.** Without
  `set_policy("answer_only_from_sources", True)` the model may answer from its
  own weights; the citation validator only checks the citations that *are* there.
- **Tenant isolation needs `tenant_id` on every run.** Omit it and retrieval has
  no tenant to filter by — pass it (and keep `security.tenant_isolation: true`).
- **PDFs need the extra.** File loading raises a helpful install error until you
  `pip install "vincio[pdf]"`; Markdown/HTML/CSV load with no extra.

<!-- BEGIN GENERATED: related (vincio._docmap) -->

## Related

- [Concept: Retrieval (RAG)](Retrieval)
- [Concept: Context anchors (task frame)](Context-Anchors)
- [Concept: LAGER (reasoning-driven retrieval)](Lager)
- [Guide: Connect external data sources](Connect-Data-Sources)
- [Example: 02_retrieval_rag.py](https://github.com/Ohswedd/vincio/blob/main/examples/02_retrieval_rag.py)
- [Example: 20_context_anchors.py](https://github.com/Ohswedd/vincio/blob/main/examples/20_context_anchors.py)
- [Example: 21_lager_reasoning_retrieval.py](https://github.com/Ohswedd/vincio/blob/main/examples/21_lager_reasoning_retrieval.py)
- [Concept: Context packets & long-horizon governance](Context-Packets)
- [Reference: capability map](Capability-Map)
- [Reference: API](API-Reference#knowledge)
- [Documentation index](Documentation-Index)
- [Learning path](Learning-Path)

<!-- END GENERATED: related -->
