## Observability

Session-local metrics for the data pipeline, plus a diagnostics overlay to read them. Everything described here lives in the browser (and its workers) — nothing is sent to a server or persisted.

### Two-tier design

The metrics layer (`@workspace/utils`, `packages/utils/src/metrics/`) is built around one rule: instrumentation must never slow down the pipeline it measures.

| Tier              | Cost                              | When it runs                                  |
| ----------------- | --------------------------------- | --------------------------------------------- |
| **Counter tier**  | One typed-array add per event     | Always on                                     |
| **Heavy tier**    | `Date.now()` calls, ring writes, observers (long tasks, rAF, heap) | Only while `metrics.heavy === true` — i.e. while the diagnostics overlay is open |

- `metrics.counter(name)` / `metrics.ring(name)` register a slot and return a numeric id. Registration is the **cold path**: it is idempotent (same name → same id, so mount/unmount cycles never grow storage) and happens at module scope or construction time.
- `metrics.add(id, delta?)` / `metrics.set(id, value)` are the **hot path**: a single `Float64Array` write, no Map lookup, no string handling, no allocation. `set` marks the slot as a gauge (the reporter shows the last value instead of a rate).
- `metrics.observe(ringId, value)` writes into a fixed-capacity `Float32Array` ring (overwrite-oldest, default 256 entries). By convention only heavy-tier code observes, and it gates on `metrics.heavy` *before* doing the work that produces the value (typically a `Date.now()` pair).
- One `metrics` singleton exists per JS runtime. Workers have their own instance with no reporter attached — counter writes there are harmless and unreported.

### The 1 Hz reporter

`subscribeMetricsReport(cb)` / `getLastMetricsReport()` (also `@workspace/utils`) derive everything readable — rates (counter delta ÷ interval), ring percentiles (p50/p95/p99/max) — on a 1 Hz tick that runs **only while it has subscribers**. No overlay open → zero timers. The report reference is identity-stable between ticks, so it is safe as a `useSyncExternalStore` snapshot under the React Compiler.

### Naming scheme

Names are opaque strings to the registry; the overlay parses them by prefix:

| Pattern                                  | Kind    | Meaning                                                                 |
| ---------------------------------------- | ------- | ----------------------------------------------------------------------- |
| `wire.<dsId>::<topic>[::<property>].delivered` | counter | Messages delivered by the subscription registry on this wire            |
| `wire.<key>.fanout`                      | gauge   | Number of subscriber intents currently attached to the wire             |
| `wire.<key>.latencyMs`                   | ring    | Per-topic publisher `time` → registry fanout latency, sampled 1-in-32 (heavy tier) |
| `ds.<dsId>.published`                    | counter | `topic-published` events received by the worker host for a datasource   |
| `ds.<dsId>.topic.<topic>.produced`       | counter | Messages the datasource **worker** published on a topic (see below)     |
| `flush.ticks` / `flush.updates`          | counter | Widget flush-pump ticks that drained a batch / entries drained          |
| `flush.overwrites`                       | counter | Pending entries replaced before being drained — **last-wins drops**     |
| `flush.tickMs`                           | ring    | Flush tick duration (heavy tier)                                        |
| `rpc.calls`                              | counter | Worker RPC requests sent                                                |
| `rpc.inflight`                           | gauge   | RPC requests currently awaiting a response                              |
| `rpc.rttMs`                              | ring    | RPC round-trip time (heavy tier)                                        |
| `app.longtasks` / `app.frames`           | counter | Long-task count / rAF frames (collectors run only while overlay is open)|
| `app.heapBytes`                          | gauge   | `performance.memory.usedJSHeapSize` (Chrome only)                       |
| `decode.pointcloud2.clouds`              | counter | PointCloud2 clouds fully decoded on the main thread (`readMessage` + convert) |
| `decode.pointcloud2.ms`                  | ring    | Per-cloud PointCloud2 main-thread decode time, `performance.now()` ms (heavy tier) |

### Instrumented call sites

- **Subscription registry** (`packages/utils/src/datasource-subscription-registry.ts`) — `wire.*.delivered` per fanout delivery, `wire.*.fanout` on subscribe/release, and `wire.*.latencyMs` per-topic latency sampling (each wire owns its own ring, so a high-rate topic no longer smears the others).
- **Foxglove subscription manager** (`plugins/ormi-foxglove/src/subscription-manager.tsx`) — `decode.pointcloud2.clouds` / `decode.pointcloud2.ms` around the main-thread PointCloud2 CDR decode + convert, the `ws://`-path bottleneck. Rate-independent (measured per decoded cloud) so it is comparable fix-over-fix.
- **Worker RPC client** (`packages/ormi-core/src/datasources/worker/rpc.ts`) — `rpc.calls`, `rpc.inflight`, `rpc.rttMs`. Shared by the main thread and workers; a worker's writes land in its own unreported registry.
- **Worker host** (`packages/ormi-core/src/datasources/worker/host.ts`) — `ds.<dsId>.published` per `topic-published` event, and the receiving end of worker produced counts.
- **Datasource worker runtime** (`packages/ormi-core/src/datasources/worker/datasource-worker.ts`) — keeps plain per-topic cumulative publish counts and emits a coalesced `metrics-snapshot` event at 1 Hz (lazily started on first publish, stopped on shutdown, emitted only when counts changed). The host diffs consecutive snapshots into `ds.<dsId>.topic.<topic>.produced`. Hosts that do not handle the event ignore it — RPC event dispatch is name-keyed.
- **Local datasource provider** (`packages/ormi-core/src/datasources/components/local-datasource-provider.tsx`) — the 30 Hz widget flush pump: `flush.ticks`, `flush.updates`, `flush.overwrites`, `flush.tickMs`.

`produced` vs `delivered` is the headline pair: the worker counts what it sent, the registry counts what reached subscribers, and the difference is loss between the worker boundary and widget fanout. `flush.overwrites` is the complementary signal *inside* a widget: the flush pump keeps only the newest value per source between ticks, so a nonzero overwrite rate means messages arrive faster than the widget drains them (intentional last-wins coalescing, but now visible).

### Diagnostics overlay

Press **Ctrl+Shift+D** to toggle. The host (`apps/web/components/diagnostics/diagnostics-host.tsx`) costs one keydown listener while closed; opening it dynamic-imports the panel, sets `metrics.heavy = true`, and starts the app collectors. Closing reverses all of it.

Panel rows (all derived from the 1 Hz report):

- **Pipeline** — one row per active wire: `delivered Hz / produced Hz × fanout · Lat p50 / p95 ms − drop%`. The Lat p50/p95 columns are that wire's own `wire.<key>.latencyMs` percentiles (publisher timestamp → fanout), populated only while the overlay is open (heavy tier) and sampling 1-in-32 messages; an em dash means no samples yet. The produced rate and drop% (`1 − delivered/produced`, clamped at 0) appear only for worker datasources that report produced counts; drop% above 5% renders in the destructive color.
- **Decode** — PointCloud2 clouds/s plus `decode.pointcloud2.ms` percentiles (p50/p95/p99/max ms per cloud). Shown only once at least one PointCloud2 has been decoded; the ms row needs heavy-tier samples. Directly meters the main-thread CDR-decode cost that saturates the event loop on `ws://` sources.
- **Flush** — flush-pump ticks/s, drained updates/s, and overwrite (drop) rate; plus `flush.tickMs` percentiles when heavy-tier samples exist.
- **RPC** — RPC calls/s and current in-flight count; plus `rpc.rttMs` percentiles when samples exist. Note the in-flight gauge is shared across all RPC clients (one per worker datasource), so it reflects the most recent writer.
- **App** — long tasks/min, FPS (rAF rate), and JS heap MB (Chrome only, `n/a` elsewhere).

### Generating load — the `ormi-loadgen` plugin

`plugins/ormi-loadgen` is a synthetic-load datasource for exercising the pipeline. Each generator entry expands to `<topicPrefix>/0 … <topicPrefix>/<topicCount-1>`:

| Knob           | Effect                                                                                  |
| -------------- | ---------------------------------------------------------------------------------------- |
| `topicPrefix` / `topicCount` | Topic fanout dimension (many robots / many topics)                          |
| `type`         | `scalar` (random walk), `object` (odom-like + padding), `pointcloud` (`{ points, colors }`), `malformed` (randomly omits nested fields ~every 10th message) |
| `rateHz`       | Publish rate per topic                                                                    |
| `payloadBytes` | Object padding size; for pointclouds, ~12 bytes per point                                 |
| `burst`        | Duty-cycle gating: publish only while `(now % periodMs) < periodMs · dutyPct/100`         |
| `transfer`     | Pointcloud only: transfer the positions buffer instead of structured-cloning it           |

Fault injection (`faults`): `crashAfterMs` silently terminates the worker (`self.close()`) to exercise dead-worker detection; `subscribeHangMs` stalls subscribe handling to exercise ack semantics. The worker also self-reports cumulative per-topic counts on the built-in `/loadgen/stats` topic (1 Hz, while subscribed).

A useful smoke test: add a loadgen datasource (e.g. 5 generators × 10 topics × 30 Hz), open the overlay, and check that delivered rates ≈ configured rates, drop% stays near 0, and FPS stays stable; then close the overlay and confirm the heavy tier is off (`metrics.heavy === false`, no reporter timer).
