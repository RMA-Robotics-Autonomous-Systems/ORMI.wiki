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

Because each topic degrades independently, **one offline datasource never blocks the others**. The dashboard mounts immediately — there is no longer an "all datasources connected" gate that hides the dashboard until everything is up. Widgets degrade per-datasource (see [Widgets](Widgets)).

### Worker RPC Protocol

**From Worker:**

```typescript
ctx.publish(topic, data, timestamp, frameId, [transferables]);
```

**From Main Thread:**

```typescript
// Sent via WorkerDatasourceHost
{ type: 'subscribe', topic: { topic, type, size } }
{ type: 'unsubscribe', topic }
{ type: 'shutdown' }
```

### Performance Contract

- **30Hz Buffering**: LocalDataSourceProvider batches updates
- **Zero-copy**: Use transferables for Float32Array/ArrayBuffer
- **Worker Isolation**: I/O doesn't block main thread
- **5s Timeout**: Workers must respond to shutdown in 5 seconds

### Data Types

Topics declare types for filtering:

```typescript
interface DatasourceTopic {
	topic: string; // "/sensor/temperature"
	type: string; // "sensor_msgs/Temperature"
	size: number; // Estimated message size
}
```

Widgets filter topics via `dataRequirements.accepts`.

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
