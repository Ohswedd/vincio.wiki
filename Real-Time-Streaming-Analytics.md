> **Real-time and streaming analytics** &nbsp;·&nbsp; _Synced from [`docs/concepts/realtime-streaming-analytics.md`](https://github.com/Ohswedd/vincio/blob/main/docs/concepts/realtime-streaming-analytics.md). Edit the source in the repo — changes here are overwritten on the next sync._

The data plane's batch primitives — [profiling](Dataset-Profiling), governed
[text-to-query](Governed-Text-to-Query), the
[governed metric](Semantic-Layer-and-Governed-Metrics), and the
[data-quality rails](Dataset-Profiling) — all assume a *bounded*
[`Dataset`](Tabular-Evidence). A live event feed has no end. This rung
re-expresses those primitives over an **unbounded event stream**, computed one
**window** at a time so the working set stays invariant to the event volume, with
every per-window answer citing the exact events it rests on and re-deriving
offline against the captured window.

Everything here is deterministic, dependency-free, and offline. It rides the
[streaming primitives](Streaming-and-Out-of-Core) the out-of-core rung already
shipped (`RowStream` / `stream_aggregate`) and the governed, read-only-verified
query plane — never a hosted stream processor.

## StreamWindow — the windowing policy

A [`StreamWindow`](https://github.com/Ohswedd/vincio/blob/main/vincio/data/streaming_analytics.py) carries the streaming
analogues of the batch primitives. Build one with `tumbling`, `sliding`, or
`session`, then drive an unbounded [`RowStream`](Streaming-and-Out-of-Core)
through one of the operators — `profile`, `query`, `query_metric`, `screen`, or a
bounded-memory `aggregate`. Each returns a lazy iterator that emits one result per
**closed window**, holding only the open windows resident.

```python
from vincio.data import StreamWindow, ColumnSchema, DataType, RowStream

schema = [ColumnSchema(name="ts", dtype=DataType.INT),
          ColumnSchema(name="region", dtype=DataType.STR),
          ColumnSchema(name="amount", dtype=DataType.FLOAT)]
stream = RowStream.from_rows(event_log, schema, name="orders")

win = StreamWindow.tumbling(size=60, time_column="ts", table="orders")
for wq in win.query(stream, "SELECT region, sum(amount) AS total FROM orders GROUP BY region"):
    print(wq.window.label(), wq.value(0, "total"))
    wq.cite_events(0, "total")     # the exact source events the figure rests on
    assert wq.verify()             # re-derives offline against the captured window
```

- **Tumbling** — fixed-size, non-overlapping windows that partition time.
- **Sliding** — fixed-size windows that advance by a `slide` smaller than `size`,
  so they overlap and an event belongs to more than one.
- **Session** — dynamic windows that grow while events keep arriving within a
  `gap` and close once the feed (for a key) goes quiet longer than the gap.

Events are windowed by **event time** (the `time_column`, a number — epoch
seconds or a logical counter) or, when none is given, by **processing time** (the
arrival offset). `key_by` partitions the stream into independent per-key windows.
A window closes on a **watermark** (the latest event time seen) past its end plus
an allowed `lateness`; a late event for an already-closed window is **dropped and
counted**, never silently folded into a stale window.

### How a window opens, closes, and stays bounded

Under the operators sits a single-pass assigner. Each event is handed a monotonic
**offset** (its 0-based position — its stable identity), a **time** (the
`time_column` value, or the offset itself under processing time), and a **key**
(`key_by`, or the empty key), and a running **watermark** tracks the largest event
time seen so far:

- **Tumbling / sliding** windows are aligned to a fixed grid anchored at `origin`
  and stepped by `slide`; an event is added to every window whose
  `[start, start + size)` still covers its time — one for a tumbling window,
  `ceil(size / slide)` for a sliding one. A window is emitted the moment the
  watermark reaches `end + lateness`.
- **Session** windows grow per key while events keep arriving within `gap`, and
  close once the watermark moves past the last event plus the gap.
- An event that arrives for a window already past its close horizon is **dropped
  and counted** (`late_events`), never folded into a stale window; an event before
  `origin` is likewise counted late.
- At end of stream every still-open window is drained in deterministic order; the
  `closed_by` field records how each closed (`watermark` / `gap` / `drain`).

The resident set is exactly the *open* windows — one per key for a tumbling
window, roughly `size / slide` per key for a sliding one — so the footprint tracks
concurrency, not stream length. A stream so out of order (or with such unbounded
key cardinality) that more than `max_open_windows` (default 4,096) would be open
at once is **refused** with a `StreamError` rather than growing without bound.

## Event-level provenance

Each closed window is captured into a bounded
[`CapturedWindow`](https://github.com/Ohswedd/vincio/blob/main/vincio/data/streaming_analytics.py): the events it held
(as a schema-bearing [`Dataset`](Tabular-Evidence)), their stable stream
**offsets**, the window bounds, and a content hash binding them. A windowed answer
cites the exact source **events** it rests on through an
[`EventCitation`](https://github.com/Ohswedd/vincio/blob/main/vincio/data/streaming_analytics.py) — `stream@<offset>!<column>`,
the streaming analogue of a [cell citation](Governed-Text-to-Query)'s
`table#r<row>!<column>`.

The re-keying is mechanical: a windowed query runs the ordinary governed query
plane over the captured window as a single-table catalog, so it comes back with
window-local **cell** citations (`orders#r0!amount`); the window's `offsets` list
maps each captured row to its global stream position, and each cell is re-keyed to
an **event** citation (`orders@<offset>!amount`), de-duplicated in order.

`verify()` re-executes the operation against the captured window and confirms the
answer — and every cited event — re-derives from the bytes, fully offline, against
that bounded snapshot; it *also* confirms every cited offset actually belongs to
the window, so a citation pointing outside the snapshot fails. A tampered captured
event (its `content_hash` no longer recomputes) is caught.

```python
wq.window.event_count        # the bounded number of events the window held
wq.cite_events(0, "total")   # ['orders@0!amount', 'orders@2!amount']
wq.verify()                  # True; re-derives against the captured window
```

The windowed `profile`, `query_metric`, `screen`, and `aggregate` carry the same
discipline: `WindowedProfile`, `WindowedMetricResult`, `WindowedQualityReport`,
and `WindowedAggregation` each hold their captured window and `verify()` against
it. The quality screen additionally maps each violation to the **offsets of the
offending events** (`offending_events(column, rule)`).

## Bounded memory

The resident working set holds only the *open* windows — one per key for a
tumbling window — never the whole stream. A 200,000-event feed is processed inside
the same footprint as a 2,000-event one, as long as the window size is fixed. A
stream more out of order than the allowed lateness (or with unbounded key
cardinality) is **refused** by `max_open_windows` rather than growing without
bound.

## The governed driver and live feeds

`app.stream_analytics(window)` returns a
[`StreamingAnalytics`](https://github.com/Ohswedd/vincio/blob/main/vincio/data/streaming_analytics.py) — the app-aware
front that audits every emitted window on the hash-chained audit log
(`stream_window`), screens any natural-language question on the same deterministic
injection rail, and drives a **live** async source (a queue, a websocket, a
[realtime session](https://github.com/Ohswedd/vincio/blob/main/vincio/realtime/session.py)'s events) exactly as it
replays a log.

```python
analytics = app.stream_analytics(win, table="orders")

# Replayed log (sync):
for wq in analytics.query(stream, "SELECT region, sum(amount) AS total FROM orders GROUP BY region"):
    dashboard.update(wq)

# Live feed (async) with an alerting callback:
await analytics.drive(live_source, schema, apply="query", request=QUERY,
                      on_window=alert, max_windows=None)
```

So a live dashboard tile or an alerting rule is just a governed, cited,
budget-bounded query over a window — never a hosted stream processor.

## Gotchas

- An event-time column must be a **number** (epoch seconds or a logical counter);
  a non-numeric `time_column` value raises `StreamError`. With no `time_column`
  the arrival offset is the clock.
- A **sliding** window makes an event belong to several windows at once —
  per-window totals overlap and must not be summed across windows as if disjoint.
- `lateness` trades latency for completeness: a larger allowance holds windows
  open longer but folds in more out-of-order events before closing.
- `WindowedAggregation` lineage is **window-level** (each group row rests on the
  whole window's events); for cell-level event citations use `StreamWindow.query`,
  which carries the governed query plane's per-cell provenance.
- The live `drive(...)` path needs `apply=` plus that operator's inputs
  (`request=` for `query` / `metric`, `layer=` for `metric`, `rails=` for
  `screen`, `group_by=` for `aggregate`) — a missing input raises `StreamError`.

## Guarantees

DataPlaneBench holds the rung under CI-gated budgets and published SLOs: a
**windowed-correctness** check (the windowed group-by over a replayed log equals
the brute-force ground truth of bucketing every event), a **bounded-memory**
invariant (the per-window pipeline's peak resident set for a 100×-longer stream
stays within a small factor of the shorter one), and an **incremental-provenance**
check (every window verifies offline against its capture, every cited offset is
in-window, and a tampered captured event is caught).

## See also

- [Streaming and out-of-core bulk processing](Streaming-and-Out-of-Core) — the `RowStream` / `stream_aggregate` primitives this rung rides.
- [Governed text-to-query and cell-level provenance](Governed-Text-to-Query) — the read-only-verified query plane each window runs through.
- [Semantic layer and governed metrics](Semantic-Layer-and-Governed-Metrics) — the governed metric a window computes.
- [Dataset profiling, sampling, and quality rails](Dataset-Profiling) — the bounded-pass profile and the rails applied per window.
- [Cross-org federated analytics](Federated-Data-Engagement) — the same governed-metric primitives run across organizations, only aggregated results crossing the trust boundary.

<!-- BEGIN GENERATED: related (vincio._docmap) -->

## Related

- [Guide: Analyze data](Analyze-Data)
- [Example: 13_data_and_analytics.py](https://github.com/Ohswedd/vincio/blob/main/examples/13_data_and_analytics.py)
- [Concept: Context packets & long-horizon governance](Context-Packets)
- [Reference: capability map](Capability-Map)
- [Reference: API](API-Reference#knowledge)
- [Documentation index](Documentation-Index)
- [Learning path](Learning-Path)

<!-- END GENERATED: related -->
