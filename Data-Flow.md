## Data Flow

Datasource → Worker → Host → PluginManager → Widget

### Architecture

Data flows through isolated Web Workers using a typed RPC protocol:

1. **Worker**: Runs datasource, publishes data via `ctx.publish()`
2. **Host**: RPC client in main thread, forwards to PluginManager
3. **PluginManager**: Pub/sub broker, dispatches to subscribers
4. **Subscription registry**: Owns subscribe/unsubscribe wiring; flushes intents on datasource readiness (see below)
5. **LocalDataSourceProvider**: Buffers updates at 30Hz per widget
6. **Widget**: Receives data via props/hooks

### Subscription Lifecycle

Widgets never issue `-subscribe`/`-unsubscribe` directly. A **subscription registry** (`getDatasourceSubscriptionRegistry(pluginsManager)` from `@workspace/utils`) owns all subscribe/unsubscribe and advertise/unadvertise wire traffic. There is one registry per `PluginsManager` instance.

1. A widget's `LocalDataSourcesProvider` declares a subscribe **intent** per selected topic (`registry.subscribe({ topic, onData })`).
2. The registry issues the real `-subscribe` only when the backing datasource is **ready** (`DATASOURCE_READY`). An intent declared before its datasource connects simply waits — no polling, no timeout.
3. On **every** `DATASOURCE_READY` the registry re-issues subscribe for its live intents, so subscriptions survive a datasource that connects after the widget mounts and survive reconnects (`DATASOURCE_DISPOSED` → `DATASOURCE_READY`).
4. Intents are refcounted per wire key (`createTopicKey`, from `@workspace/utils` → `dsId::topic[::property]`); the registry only fires `-unsubscribe` when the last intent for a key is released.

#### A subscription's identity is its content, not its array

Widgets build their `SelectedTopics` array inline — `SelectedTopics={[data.topic]}`, `SelectedTopics={data.series.map((s) => s.topic)}` — so the array is a **new object on every React render** while describing the exact same wires. `LocalDataSourcesProvider` therefore keys its lifecycle effect on a content-addressed string (`createSourcesKey`, the per-topic `createTopicKey`s joined), never on the array identity. `PublisherDataSourcesProvider` does the same for advertise intents.

This is a correctness rule, not only a performance one: keying on array identity made every unrelated re-render issue a full `-unsubscribe` → `-subscribe` cycle on the wire **and** reset the widget’s buffers, so a chart with `buffersSize={2000}` lost its whole history whenever anything above it rendered.

Consequences worth knowing when writing a widget:

- **Consumers do not need to memoize `SelectedTopics`.** An inline array literal is fine and is the house style; the provider is responsible for the identity rule, not each of its ~20 consumers.
- **Only fields that change the wire are part of the key** — datasource id, topic name, and `property`. `bufferSize` is not: it feeds the trim depth, which the flush pump reads live, so changing it never re-subscribes and never discards collected history. Neither is `lossless` ([Datasource API](Datasource-API)): it is a property of the *consumer*, and two subscribers that disagree about it must still share one subscription. The wire takes the OR across its live intents, which is why it can never be lowered by a lossy subscriber joining.
- **Adding or removing a topic leaves the other topics alone.** The provider _reconciles_ its buffer map (`reconcileSources`): surviving topics keep their buffer object by reference, new topics start empty, removed topics are dropped, and an unchanged set returns the same `Map` instance so no consumer re-renders. Appending a second series to a live chart no longer restarts the first.

Because each topic degrades independently, **one offline datasource never blocks the others**. The dashboard mounts immediately — there is no longer an "all datasources connected" gate that hides the dashboard until everything is up. Widgets degrade per-datasource (see [Widgets](Widgets)).

### Worker RPC Protocol

**From Worker:**

```typescript
ctx.publish(topic, data, timestamp, frameId, [transferables]);
```

**From Main Thread:**

```typescript
// Sent via WorkerDatasourceHost
// Generic RPC envelope (packages/ormi-core/src/datasources/worker/rpc.ts)
{ type: 'rpc/request', id, method, params }           // host -> worker
{ type: 'rpc/response', id, ok, result?, error? }      // worker -> host
{ type: 'rpc/event', event, payload }                  // worker -> host
```

`init`, `listTopics`, `subscribe`, `unsubscribe`, `executeRemoteCall`, `cancelRemoteCall` and `shutdown` travel as the `method` of an `rpc/request` (`DatasourceWorkerMethods`, `packages/ormi-core/src/datasources/worker/protocol.ts`). `advertise` is not an RPC method.

### Performance Contract

- **Subscribe once per topic set**: a re-render never re-subscribes (see the identity rule above)
- **30Hz Buffering**: LocalDataSourceProvider batches updates
- **Zero-copy**: Use transferables for Float32Array/ArrayBuffer
- **Worker Isolation**: I/O doesn't block main thread
- **5s Timeout**: Workers must respond to shutdown in 5 seconds

### Data Types

Topics declare types for filtering:

```typescript
interface DatasourceTopic {
	topic: string; // "/sensor/temperature"
	datasource_id: string; // owning datasource instance
	source: DatasourceProviderSettings;
	type: string; // webapp type, e.g. "Movement"
	rawType: string; // type inside the datasource, e.g. "sensor_msgs/Temperature"
	bufferSize?: number; // history depth (messages), when the widget declares one
	lossless?: boolean; // consumer needs every message, not the latest per tick
}
```

Widgets filter topics via `dataRequirements.accepts`.

At the datasource boundary, raw ROS message types are normalized into stable webapp types by `UnifiedConverter` (e.g. `Movement`, `IMU`, `PointsCloud`, `MapGrid`, `Pose`, `Path`, `BatteryState`, `DiagnosticArray`). Each topic is tagged with its resolved webapp `type`, and widgets discover/subscribe by that type. `BatteryState` (normalized from `sensor_msgs/msg/BatteryState`) **preserves `NaN`** for unmeasured float fields — consumers must treat `NaN` as "no reading", never as `0`.

`DiagnosticArray` (normalized from `diagnostic_msgs/msg/DiagnosticArray`) flattens `header.stamp` to seconds and carries a `status[]` of `DiagnosticStatus` entries. Each status has a `level` **enum** — `0 = OK`, `1 = WARN`, `2 = ERROR`, `3 = STALE` — normalized to a number at the boundary (a ROS `byte` may arrive as a number, or as a 1‑char string/byte under CBOR/rosbridge). Alongside `name`, `message`, and `hardwareId`, each status carries a **dynamic** `values` array of `{ key, value }` string pairs with no fixed schema; consumers render these generically.

### Transform (TF) Data Flow

TF data does not flow through a datasource's normal value pipeline; it has its own shared store:

```
TF topic (/tf, /tf_static)
  → datasource boundary: convert each transform ROS → THREE, tag isStatic
  → processTFMessage(datasourceId, msg, { isStatic })   // O(1) upsert per edge
  → TransformTable (flat Map<frameId, TransformEdge>, authoritative)
  → transformVersionAtom bump (leading-edge sync + trailing-coalesced ≤ ~60 Hz — see Transforms)
  → derived selectors: findTransformChain / selectWorldFrames / selectFrameDiagnostics
  → widgets via useTransformEdges / useWorldFrames / useTransformToGPS
```

Keeping the table flat makes per-message updates O(1) (no tree clone), makes re-parenting and idempotent `/tf_static` re-delivery free, and lets a 100 Hz stream coalesce to ~one React render per ~16 ms timer window. See [Transforms & Coordinates](Transforms).

See [Datasources](Datasources) for worker implementation.
