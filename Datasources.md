## Datasources

Datasources connect ORMI to external data providers. They run in Web Workers for non-blocking I/O and publish data to the main thread.

### What are Datasources?

A datasource provides:

- connection management to an external system,
- topic discovery (`listTopics`) and per-topic subscription,
- real-time data streaming via `ctx.publish`, and
- resource cleanup on `shutdown`/dispose.

### Architecture

Each datasource has three pieces (see [Creating a Datasource](Creating-a-Datasource) for the full walkthrough):

1. **Worker** — created with `createDatasourceWorker`, runs off the main thread.
2. **Provider** — a plain lifecycle component that creates a `WorkerDatasourceHost`, registers its plugin hooks, and disposes it on unmount. It renders `null`.
3. **Definition** — a `DatasourceDefinition` registered on the `DATASOURCES_LIST` hook.

**Why workers?**

- Non-blocking network I/O keeps the main thread responsive.
- Typed RPC communication between the main thread and the worker.
- Zero-copy transfers for large arrays (via the `transfer` argument of `ctx.publish`).
- Isolated execution: a worker crash does not take down the app.

### Datasource Definition

```typescript
interface DatasourceDefinition<T = DatasourceProviderSettings> {
	id: string;
	name: string;
	description: string;
	titleProp?: string;
	schema: JsonSchema; // provider settings schema
	uischema?: UISchemaElement;
	data: T; // default provider settings (required)
	Provider: FC<T>; // lifecycle component, no children
}
```

### The worker

```typescript
import { createDatasourceWorker } from "@workspace/ormi-core/datasources/worker";
import type {
	DatasourceTopic,
	SelectedTopic,
} from "@workspace/ormi-core/datasources";

createDatasourceWorker((ctx) => {
	const handles = new Map<string, () => void>();

	return {
		async init(settings) {
			// open the connection using `settings`
		},
		listTopics(): DatasourceTopic[] {
			return [
				{
					topic: "/sensor/temperature",
					datasource_id: "my-datasource",
					source: {
						id: "my-datasource",
						title: "My Datasource",
						enable: true,
					},
					type: "number",
					rawType: "sensor_msgs/Temperature",
				},
			];
		},
		async subscribe(topic: SelectedTopic) {
			const stop = startStreaming(topic.topic, (value) =>
				ctx.publish(topic.topic, value, Date.now()),
			);
			handles.set(topic.topic, stop);
		},
		async unsubscribe(topic: SelectedTopic) {
			handles.get(topic.topic)?.();
			handles.delete(topic.topic);
		},
		async executeRemoteCall() {
			return { callId: "noop", status: "failed" as const };
		},
		cancelRemoteCall: async () => false,
		async shutdown() {
			handles.forEach((stop) => stop());
			handles.clear();
		},
	};
});
```

`ctx.publish(topic, data, time?, referenceFrameId?, transfer?)` is the only way to push data out. `subscribe`/`unsubscribe` return `void`, so keep your own handle map. There is no `ctx.publishError` or `ctx.onAction`.

**`subscribe`/`advertise` must be idempotent under re-flush.** The subscription registry re-issues `-subscribe`/`-advertise` whenever a datasource reconnects, so keep a per-topic **refcount**: a repeat subscribe for an already-subscribed topic increments the count and returns (it must not open a second subscription), and `unsubscribe` must tolerate a topic that isn't subscribed (or is still in flight) as a no-op. Open/close the real subscription only on the 0↔1 transition. The bundled rosbridge, foxglove, and tello workers all follow this pattern.

### The provider

```typescript
"use client";
import { useEffect, useRef } from "react";
import { usePluginsManager, PluginsHooks } from "@workspace/ormi-plugins";
import { WorkerDatasourceHost } from "@workspace/ormi-core/datasources";
import type { DatasourceProviderSettings } from "@workspace/ormi-core/datasources";

function MyDatasourceProvider(props: DatasourceProviderSettings) {
	const pluginsManager = usePluginsManager();
	const hostRef = useRef<WorkerDatasourceHost | null>(null);

	useEffect(() => {
		const worker = new Worker(
			new URL("./my-datasource.worker", import.meta.url),
			{
				type: "module",
				name: `datasource:${props.id}`,
			},
		);
		const host = new WorkerDatasourceHost({
			worker,
			datasourceId: props.id,
			settings: props,
			pluginsManager,
		});
		hostRef.current = host;
		host.registerHooks();
		void host
			.init()
			.then(() =>
				pluginsManager.doAction(
					PluginsHooks.DATASOURCE_READY,
					props.id,
				),
			);
		return () => {
			pluginsManager.doAction(PluginsHooks.DATASOURCE_DISPOSED, props.id);
			host.dispose();
			hostRef.current = null;
		};
	}, [pluginsManager, props.id]);

	return null;
}
```

### Registering the definition

```typescript
this.addFilter(PluginsHooks.DATASOURCES_LIST, {
	id: "my-datasources",
	priority: 10,
	filter: (datasources) => {
		datasources.push(myDatasourceDefinition);
		return datasources;
	},
});
```

### Consuming data in a widget

Widgets read buffered data with `useLocalDataSource()` inside a `LocalDataSourcesProvider` — they never hold a datasource object directly:

```typescript
import {
	LocalDataSourcesProvider,
	useLocalDataSource,
} from "@workspace/ormi-core/datasources";

function Body({ topic }) {
	const { getSource } = useLocalDataSource();
	const source = getSource(topic); // { data, times, referenceFrameId } | undefined
	return <span>{String(source?.data.at(-1) ?? "—")}</span>;
}
```

`SelectedTopics` is deliberately an inline array literal here. **Do not
memoize it** — the provider identifies its subscription by the topics' content
(datasource id, topic name, `property`), not by the array's object identity, so
a re-render that passes an equal-but-new array changes nothing: no wire
traffic, no buffer reset, no consumer re-render. See
[Data Flow → Subscription Lifecycle](Data-Flow) for the rule and why keying on
array identity was a data-loss bug rather than only a performance one.

#### Buffer depth

`LocalDataSourcesProvider` keeps the last N messages per topic, where N is
`Math.max(topic.bufferSize ?? 0, buffersSize)`. **`buffersSize` — the widget's
own declaration — is the normal answer**; the operator is never asked for a
buffer size, because the widget knows whether it needs history and the operator
does not.

A value persisted on the topic is a **floor**, never a cap — it may ask for
more history than the widget declared, never less. (Dashboards saved by earlier
builds carry `bufferSize: 1` stamped on every picked topic; resolving that with
`||` capped every chart at a single sample.)

`DatasourceTopic.bufferSize` remains on the persisted shape for two reasons: a datasource may declare a per-topic
depth in its own topic list (as `ormi-tello` does), and configurations saved
before the depth became derived keep their stored value. The topic picker no
longer writes it, except when a widget's `TopicSelect` element declares an
explicit `options.buffer` override.

Depth is **not** part of the subscription's identity: changing `buffersSize` or
a topic's `bufferSize` re-trims from the next flush tick onward and never
re-subscribes or discards history already collected. Likewise, adding or
removing one topic leaves every other topic's buffer untouched — the provider
reconciles its buffer map rather than rebuilding it, so appending a series to a
live chart does not restart the existing ones.

### Example datasources

- `plugins/ormi-randoms-datasources/` — minimal worker + provider + definition.
- `plugins/ormi-rosbridge-suite/` — ROS 2 via rosbridge.
- `plugins/ormi-foxglove/` — Foxglove WebSocket protocol.
- `plugins/ormi-rest-bags/` — REST-backed data.

See [Datasource API Reference](Datasource-API) for the full type reference.
