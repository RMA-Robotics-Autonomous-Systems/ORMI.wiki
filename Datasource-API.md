## Datasource API Reference

Complete datasource interfaces and patterns. All types are exported from `@workspace/ormi-core/datasources`; the worker factory is exported from `@workspace/ormi-core/datasources/worker`.

### DatasourceDefinition

```typescript
interface DatasourceDefinition<T = DatasourceProviderSettings> {
	id: string;
	name: string;
	description: string;
	titleProp?: string;
	schema: JsonSchema; // JSON Schema for provider settings
	uischema?: UISchemaElement; // optional JSON Forms layout
	data: T; // default provider settings (required)
	Provider: FC<T>; // lifecycle component, no children
}
```

### DatasourceProviderSettings

Every provider receives its settings as props. The base shape is:

```typescript
interface DatasourceProviderSettings {
	id: string;
	title: string;
	enable: boolean;
}
```

Extend it with your own fields (declared in the definition `schema`) and pass that extended type as the generic `T`.

### Datasource (instance)

The configured instance stored in a dashboard:

```typescript
interface Datasource {
	datasource_id: string; // points to the DatasourceDefinition id
	title: string;
	settings: DatasourceProviderSettings;
}
```

### DatasourceTopic / SelectedTopic

```typescript
interface DatasourceTopic {
	topic: string;
	datasource_id: string;
	source: DatasourceProviderSettings;
	type: string; // the data's type inside the webapp
	rawType: string; // the data's native type in the datasource
	bufferSize?: number;
}

// A topic chosen in a widget's configuration; adds the property path.
interface SelectedTopic extends DatasourceTopic {
	property: string;
}
```

### Worker implementation

Define worker logic with `createDatasourceWorker((ctx) => impl)`. The implementation contract:

```typescript
interface DatasourceWorkerImplementation<Settings = DatasourceProviderSettings> {
	init: (settings: Settings) => void | Promise<void>;
	listTopics: () => DatasourceTopic[] | Promise<DatasourceTopic[]>;
	subscribe: (topic: SelectedTopic) => void | Promise<void>;
	unsubscribe: (topic: SelectedTopic, ignoreCount?: boolean) => void | Promise<void>;
	executeRemoteCall: (
		definition: RemoteCallDefinition,
		request: unknown,
		options?: RemoteCallOptions,
	) => RemoteCallHandleWire | Promise<RemoteCallHandleWire>;
	cancelRemoteCall: (callId: string) => boolean | Promise<boolean>;
	shutdown: () => void | Promise<void>;
}
```

Note: `subscribe` and `unsubscribe` return `void` — they do **not** return an unsubscribe function. Track your own handles and clean them up in `unsubscribe`/`shutdown`.

**Idempotency under re-flush.** The subscription registry (see [Data Flow](Data-Flow)) re-issues `-subscribe`/`-advertise` on every datasource reconnect. A worker's `subscribe`/`advertise` must therefore be idempotent: re-subscribing an already-subscribed topic must dedupe via a refcount (increment and return, not open a second subscription), and `unsubscribe` must tolerate a topic that is not subscribed (or is still subscribing) with a no-op. The bundled `ormi-rosbridge-suite`, `ormi-foxglove`, and `ormi-tello` workers all keep a per-topic refcount and only open/close the underlying subscription on the 0↔1 transition.

### Worker context (`ctx`)

The context passed to your factory exposes exactly these methods:

```typescript
interface DatasourceWorkerContext {
	publish: (
		topic: string,
		data: unknown,
		time?: number, // defaults to Date.now()
		referenceFrameId?: string,
		transfer?: Transferable[],
	) => void;
	setRemoteCalls: (calls: RemoteCallDefinition[]) => void;
	emitRemoteCallStatus: (callId: string, status: RemoteCallStatus) => void;
	emitRemoteCallFeedback: (callId: string, feedback: unknown) => void;
	emitRemoteCallResult: (callId: string, result: RemoteCallResult) => void;
}
```

There is no `ctx.publishError` and no `ctx.onAction`.

### Provider implementation

The provider boots the worker with a `WorkerDatasourceHost` and renders nothing:

```typescript
"use client";
import { useEffect, useRef } from "react";
import { usePluginsManager } from "@workspace/ormi-plugins";
import { WorkerDatasourceHost } from "@workspace/ormi-core/datasources";
import type { DatasourceProviderSettings } from "@workspace/ormi-core/datasources";

function MyProvider(props: DatasourceProviderSettings) {
	const pluginsManager = usePluginsManager();
	const hostRef = useRef<WorkerDatasourceHost | null>(null);

	useEffect(() => {
		const worker = new Worker(new URL("./worker", import.meta.url), {
			type: "module",
			name: `datasource:${props.id}`,
		});
		const host = new WorkerDatasourceHost({
			worker,
			datasourceId: props.id,
			settings: props,
			pluginsManager,
		});
		hostRef.current = host;
		host.registerHooks();
		void host.init();
		return () => {
			host.dispose();
			hostRef.current = null;
		};
	}, [pluginsManager, props.id]);

	return null;
}
```

### Consuming data (widget side)

Widgets do not call any `datasource.subscribe`/`.on(...)` API. Inside a `LocalDataSourcesProvider`, read buffered data with `useLocalDataSource()`:

```typescript
import {
	LocalDataSourcesProvider,
	useLocalDataSource,
} from "@workspace/ormi-core/datasources";

// returns { sources, getSource, getSourceId, version }
const { getSource } = useLocalDataSource();
const source = getSource(selectedTopic);
// source: { data: unknown[]; times: number[]; referenceFrameId: string }
```

### Zero-copy transfers

Pass a `transfer` array (the 5th argument) to move large buffers without copying:

```typescript
const buffer = new Float32Array(1_000_000);
ctx.publish("/points", { points: buffer }, Date.now(), undefined, [buffer.buffer]);
```

### Filtering topics

`DatasourceTopicFilter` (also from `@workspace/ormi-core/datasources`) matches topics with optional regexes on `name`, `type`, `rawType`, and `source_id`:

```typescript
import { DatasourceTopicFilter } from "@workspace/ormi-core/datasources";

const filter = new DatasourceTopicFilter({ type: /^number$/ });
const matches = topics.filter((t) => filter.filter(t));
```

See real datasources under `plugins/ormi-randoms-datasources/`, `plugins/ormi-rosbridge-suite/`, and `plugins/ormi-rest-bags/`.
