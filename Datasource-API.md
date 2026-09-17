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
	lossless?: boolean; // consumer needs every message, not the latest
}

// A topic chosen in a widget's configuration; adds the property path.
interface SelectedTopic extends DatasourceTopic {
	property: string;
}
```

#### `lossless` — every message, not the latest

A transport hint declared by whoever subscribes, like `bufferSize` beside it.
Datasources that coalesce (foxglove stashes raw frames at wire rate and emits
latest-per-topic on a ~30 Hz drain tick) deliver the newest message per tick
unless told otherwise. That is right for a widget showing a live value and wrong
for one *building* something out of the stream: a survey, a recorder, an
analyser is wrong by exactly the messages it never saw, and nothing on screen
says so — the result is short, not visibly coarse.

The datasource cannot make this call. A stream of samples and a state to be
observed look identical from the wire; only the subscriber knows which it is.
So declare it on the topic you subscribe with, and only for the streams you are
actually accumulating:

```typescript
registry.subscribe({
	topic: { ...gnssTopic, lossless: true }, // every sample is a row
	onData: (value) => builder.append(value),
});
registry.subscribe({
	topic: headingTopic, // read once per sample and overwritten — leave it lossy
	onData: (value) => (latestHeading = value),
});
```

Three rules follow from a topic being **one wire shared by N subscribers**:

- **It is the OR across them.** One consumer needing every sample makes the topic
  lossless for everyone on that wire.
- **It only ever rises.** A datasource must never lower the flag when a lossy
  subscriber joins — that would start dropping samples underneath the consumer
  that asked for them.
- **It is not part of the wire key.** Two subscribers that disagree still share
  one subscription rather than opening two.

Honouring it is a datasource's choice, and most have nothing to do: only a
datasource that coalesces reads it. Rosbridge, the EMI bag replay and the REST
bag reader deliver every message already, so ignoring the field is correct
there, not a gap.

One limit worth knowing: `-subscribe` fires once per wire, so an intent that
raises the requirement on an **already-subscribed** wire takes effect at the next
reconnect. Subscribe with the flag from the start if you depend on it.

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

### Missing definitions are an expected state

A saved workspace stores a `datasource_id`, not the definition itself, and
dev-only plugins are gated out of production builds. A configured datasource
whose definition no plugin provides is therefore **normal**, not exceptional.

`GlobalDataSourcesProvider` resolves every configured datasource once, through
the pure `resolveDatasourceEntries(datasources, definitions)`:

```typescript
type ResolvedDatasourceEntry =
	| { kind: "supported"; datasource: Datasource; definition: DatasourceDefinition }
	| { kind: "unsupported"; datasource: Datasource };
```

That single pass feeds both the mounted providers and the cards in the
datasources dialog, so the two can never disagree. An `unsupported` entry:

- mounts **no** provider;
- renders an unsupported-configuration card naming the missing
  `datasource_id`, keeping the saved settings, and offering **Remove** so the
  operator decides;
- never throws. Resolution must not `throw`: the dialog's card list is built
  during the provider's own render, so a throw there takes down the whole
  dashboard tree — `WidgetErrorBoundary` only wraps widget hosts.

The rule is never crash, never silently drop, always name what is unsupported
and require an operator action.

### `description` is operator-facing

`DatasourceDefinition.description` is rendered in the datasource picker inside
the datasources dialog, next to `name`. Write it so an operator can tell two
similarly named integrations apart; it is not a developer comment.

### Getting back to the configuration

A widget whose datasource is not `online` renders `DatasourceOffline`
(`@workspace/ui/components/datasource-offline`), which offers a **Check
configuration** action. Because `@workspace/ui` must not depend on
`@workspace/ormi-core`, the action announces intent on `window`:

```typescript
import {
	DATASOURCE_CONFIGURE_EVENT,
	requestDatasourceConfiguration,
} from "@workspace/ui/components/datasource-offline";
```

`GlobalDataSourcesProvider` listens for `DATASOURCE_CONFIGURE_EVENT` and opens
the datasources dialog, so the symptom and its cause are one click apart. Pass
`onConfigure` to `DatasourceOffline` to route somewhere more specific instead.

See real datasources under `plugins/ormi-randoms-datasources/`, `plugins/ormi-rosbridge-suite/`, and `plugins/ormi-rest-bags/`.
