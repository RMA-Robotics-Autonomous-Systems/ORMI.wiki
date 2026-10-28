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

**`subscribe`/`advertise` must be idempotent under re-flush.** The subscription registry re-issues `-subscribe`/`-advertise` whenever a datasource reconnects, so keep a per-topic **refcount**: a repeat subscribe for an already-subscribed topic increments the count and returns (it must not open a second subscription), and `unsubscribe` must tolerate a topic that isn't subscribed (or is still in flight) as a no-op. Open/close the real subscription only on the 0↔1 transition. The bundled foxglove worker follows this pattern.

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

The effect restarts the worker only when `props.id` changes, so settings that change without a restart (a rename) reach the running host through `host.updateSettings(...)` from a ref-sync effect: `useEffect(() => { hostRef.current?.updateSettings(props); });`.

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

### Reusing a configuration from another dashboard

The add-datasource picker offers, below the catalogue of integrations, the
datasource configurations the operator already set up in their **other**
workspaces. Clicking one seeds a new instance with those settings, so a robot
is configured once and reused.

**One row per configuration, not per name.** Two instances are the same
configuration when their `datasource_id` matches and their settings match
with the `DatasourceProviderSettings` base fields (`id`, `title`, `enable`)
removed — identity is what the plugin declared, never what core provides, so a
base field added later drops out of the key automatically. The canonical form
sorts object keys recursively and **never** sorts arrays, which are
order-significant. The same endpoint titled differently in two dashboards is
therefore one row: the primary title is the one from the most recently updated
workspace and the others are listed as `also: …`.

**A row shows the remote, and only because its definition named it.** Under the
title a row prints the values of the settings keys the definition lists in
`DatasourceDefinition.summaryProps` — the Foxglove and ROSBridge url, the
Tello ip, the C2 Mission Control url, the EMI recording name — joined with
` · `, truncated in CSS with the full value in a tooltip. That is how an
operator tells two similarly-titled configurations apart. Everything else on
the row is identity and usage: the alternates, the definition it belongs to,
how many dashboards carry it, when it was last used and which dashboards those
are.

Nothing else out of the settings blob reaches the screen. Datasource settings
carry credentials — `c2-control-source` persists a bearer token beside its
Mission Control url — so the allowlist is declared by the plugin that owns the
schema and **there is no fallback**: a definition that declares nothing shows
nothing. A denylist or a `/token|secret/i` heuristic would fail silently the
day a plugin names a field `pw`, and the failure is a leak rather than an
error. See
[`summaryProps`](Datasource-API#summaryprops--the-allowlist-of-displayable-settings).

**A configuration whose plugin this build lacks is silently omitted.** That is
the opposite of what a _restore_ does (see "Missing definitions are an expected
state" in the [Datasource API Reference](Datasource-API)): restoring names what
it cannot honour, because that is committed work. This surface only proposes,
and offering a row that can only resolve to an unsupported card manufactures a
broken panel out of a clean click. The filter is necessarily client-side — the
registry is a client-side plugin registry and dev-only plugins are gated out of
it at registry generation.

**A configuration this dashboard already carries is marked, not hidden** — a
disabled row with an "Already in this dashboard" badge, sorted after the
actionable ones. "It is already here" and "nothing like it exists" are
different answers; dropping the row reads as the configuration having been
lost. The comparison is against **live** dashboard state, not the saved copy.

The list is read on dialog open through `GET /api/datasources/known`, which is
scoped to the session's own user. A failed read never breaks the dialog: the
catalogue renders unchanged and a quiet retry appears. See
[Datasource API Reference](Datasource-API) for `KnownDatasourceConfig`, the
provider and the hook.

### Example datasources

- `plugins/ormi-randoms-datasources/` — minimal worker + provider + definition.
- `plugins/ormi-rosbridge-suite/` — ROS 2 via rosbridge.
- `plugins/ormi-foxglove/` — Foxglove WebSocket protocol.
- `plugins/ormi-rest-bags/` — REST-backed data.

See [Datasource API Reference](Datasource-API) for the full type reference.
