## Creating a Datasource

Step-by-step guide for building a custom datasource.

A datasource has three parts:

1. a **worker** that talks to the external system and publishes data,
2. a **provider** — a plain lifecycle component that boots the worker via a `WorkerDatasourceHost`, and
3. a **definition** registered on the `DATASOURCES_LIST` plugin hook.

See [Creating a Plugin](Creating-a-Plugin) for the surrounding plugin wiring and [Datasource API](Datasource-API) for the full reference. The `plugins/ormi-randoms-datasources` plugin is a minimal end-to-end example.

### 1. Create the worker

The worker runs in a dedicated Web Worker. Define it with `createDatasourceWorker((ctx) => impl)`. `subscribe`/`unsubscribe` return `void` (not an unsubscribe function) — keep your own handle map. Publish with `ctx.publish(topic, data, time?, referenceFrameId?, transfer?)`.

`subscribe`/`advertise` must be **idempotent under re-flush**: the subscription registry re-issues `-subscribe`/`-advertise` on every datasource reconnect, so keep a per-topic refcount, dedupe a repeat subscribe (increment and return — don't open a second subscription), and make `unsubscribe` a no-op for a topic that isn't subscribed. Open/close the real subscription only on the 0↔1 transition. The example below omits refcounting for brevity; see the foxglove worker and the rosbridge and tello main-thread sources for the full pattern.

```typescript
// my-data-source.worker.ts
import { createDatasourceWorker } from "@workspace/ormi-core/datasources/worker";
import type {
	DatasourceTopic,
	SelectedTopic,
} from "@workspace/ormi-core/datasources";

createDatasourceWorker((ctx) => {
	const handles = new Map<string, ReturnType<typeof setInterval>>();

	return {
		async init(settings) {
			// one-time setup (open a connection, etc.)
		},
		listTopics(): DatasourceTopic[] {
			return [];
		},
		async subscribe(topic: SelectedTopic) {
			const id = setInterval(() => {
				ctx.publish(topic.topic, Math.random(), Date.now());
			}, 100);
			handles.set(topic.topic, id);
		},
		async unsubscribe(topic: SelectedTopic) {
			const id = handles.get(topic.topic);
			if (id) clearInterval(id);
			handles.delete(topic.topic);
		},
		async executeRemoteCall() {
			return { callId: "noop", status: "failed" as const };
		},
		cancelRemoteCall: async () => false,
		async shutdown() {
			handles.forEach((id) => clearInterval(id));
			handles.clear();
		},
	};
});
```

### 2. Create the provider

The provider is a **plain lifecycle component** that returns `null`. It instantiates a `WorkerDatasourceHost` in a `useEffect`, registers its hooks, initializes it, and disposes it on unmount. There is no `useWorkerDatasource` hook.

```typescript
// my-data-source.tsx
"use client";
import { useEffect, useRef } from "react";
import { usePluginsManager, PluginsHooks } from "@workspace/ormi-plugins";
import { WorkerDatasourceHost } from "@workspace/ormi-core/datasources";
import { getDatasourceSubscriptionRegistry } from "@workspace/utils";
import type { DatasourceProviderSettings } from "@workspace/ormi-core/datasources";

function MyDataSourceProvider(props: DatasourceProviderSettings) {
	const pluginsManager = usePluginsManager();
	const hostRef = useRef<WorkerDatasourceHost | null>(null);

	useEffect(() => {
		const worker = new Worker(
			new URL("./my-data-source.worker", import.meta.url),
			{ type: "module", name: `datasource:${props.id}` },
		);

		const host = new WorkerDatasourceHost({
			worker,
			datasourceId: props.id,
			settings: props,
			pluginsManager,
		});
		hostRef.current = host;
		host.registerHooks();
		// Build the registry before READY fires, or it never hears it.
		getDatasourceSubscriptionRegistry(pluginsManager);
		void host.init().then(() => {
			pluginsManager.doAction(PluginsHooks.DATASOURCE_READY, props.id);
		});

		return () => {
			pluginsManager.doAction(PluginsHooks.DATASOURCE_DISPOSED, props.id);
			host.dispose();
			hostRef.current = null;
		};
	}, [pluginsManager, props.id]);

	return null;
}

export { MyDataSourceProvider };
```

The effect restarts the worker only when `props.id` changes, so settings that change without a restart (a rename) reach the running host through `host.updateSettings(...)` from a ref-sync effect: `useEffect(() => { hostRef.current?.updateSettings(props); });`.

### 3. Define and register the datasource

`DatasourceDefinition` requires `id`, `name`, `description`, `schema`, a `data` field (the default provider settings), and a `Provider`. Core mounts the `Provider` only while `enable` is on (status `disabled` otherwise), so a provider never checks `enable`. Register it on `DATASOURCES_LIST` (note the required `priority`).

```typescript
// export.ts
import type { DatasourceDefinition } from "@workspace/ormi-core/datasources";
import { MyDataSourceProvider } from "./my-data-source";

export const datasourceDefinition: DatasourceDefinition = {
	id: "my-datasource",
	name: "My Datasource",
	description: "Connects to a custom system",
	// Declare your remote, never your token — see below.
	summaryProps: ["url"],
	schema: {
		type: "object",
		properties: {
			title: { type: "string", title: "Title" },
			enable: { type: "boolean", title: "Enable" },
			url: { type: "string", title: "URL" },
			apiToken: { type: "string", title: "API token" },
		},
	},
	data: {
		id: "",
		title: "My Datasource",
		enable: true,
		url: "ws://localhost:9090",
		apiToken: "",
	},
	Provider: MyDataSourceProvider,
};
```

#### Declare your remote, never your token

The add-datasource picker offers configurations the operator already set up in
their other dashboards, and a row needs to say *which remote this is* — two
rovers on two endpoints are otherwise indistinguishable. `summaryProps` is the
allowlist of settings keys a row may display. **You** declare it, because only
you know which of your fields are safe to show.

- List the field that names the remote: a url, a host, a recording name.
- **Never** list a field holding a token, password, key or any other
  credential. Above, `apiToken` is in the schema and deliberately not in
  `summaryProps`.
- Omit the field entirely if your datasource has no remote to name (a
  generator, a fixture). There is **no fallback**: declaring nothing displays
  nothing, which is always the safe answer.

A repo-wide test refuses any `summaryProps` entry whose name reads like a
credential, and any entry that is absent from your own `data`. The same
heuristic is deliberately **not** in the renderer: as a runtime filter it fails
open (it works by luck until someone names a field `pw`), while as a test it
fails closed.

Values are shown as-is, joined with ` · `, truncated in CSS. A key your stored
settings do not carry, a value that is not a string or a finite number, and an
empty string are all skipped, so an unconfigured instance renders no summary
line rather than a blank one.

```typescript
// index.ts (inside the Plugin constructor)
this.addFilter(PluginsHooks.DATASOURCES_LIST, {
	id: "my-datasources",
	priority: 10,
	filter: (datasources) => {
		datasources.push(datasourceDefinition);
		return datasources;
	},
});
```

See [Datasource API](Datasource-API) for the complete reference.
