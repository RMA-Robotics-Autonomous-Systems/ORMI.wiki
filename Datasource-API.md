## Datasource API Reference

Complete datasource interfaces and patterns. All types are exported from `@workspace/ormi-core/datasources`; the worker factory is exported from `@workspace/ormi-core/datasources/worker`.

### DatasourceDefinition

```typescript
interface DatasourceDefinition<T = DatasourceProviderSettings> {
	id: string;
	name: string;
	description: string;
	titleProp?: string;
	summaryProps?: string[]; // settings keys a row may display (allowlist)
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

Core enforces `enable`: the provider of a disabled datasource is never mounted, so a provider never checks `enable`. Its status is `disabled` (`DatasourceStatus` is `"connecting" | "ready" | "error" | "disposed" | "disabled"`), which `deriveHealth` maps to `offline`. Widgets show it as offline by decision: a widget can bind many datasources, and a disabled one degrades like a topic that does not publish.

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
for one _building_ something out of the stream: a survey, a recorder, an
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
datasource that coalesces reads it. The EMI bag replay and the REST bag reader
deliver every message already, so ignoring the field is correct there.
Rosbridge coalesces to the latest message per tick, except TF, `DiagnosticArray`
and the configured transform-tree topics, which are lossless; it does not read
`topic.lossless`.

One limit worth knowing: `-subscribe` fires once per wire, so an intent that
raises the requirement on an **already-subscribed** wire takes effect at the next
reconnect. Subscribe with the flag from the start if you depend on it.

### Worker implementation

Define worker logic with `createDatasourceWorker((ctx) => impl)`. The implementation contract:

```typescript
interface DatasourceWorkerImplementation<
	Settings = DatasourceProviderSettings,
> {
	init: (settings: Settings) => void | Promise<void>;
	listTopics: () => DatasourceTopic[] | Promise<DatasourceTopic[]>;
	subscribe: (topic: SelectedTopic) => void | Promise<void>;
	unsubscribe: (
		topic: SelectedTopic,
		ignoreCount?: boolean,
	) => void | Promise<void>;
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

**Idempotency under re-flush.** The subscription registry (see [Data Flow](Data-Flow)) re-issues `-subscribe`/`-advertise` on every datasource reconnect. A worker's `subscribe`/`advertise` must therefore be idempotent: re-subscribing an already-subscribed topic must dedupe via a refcount (increment and return, not open a second subscription), and `unsubscribe` must tolerate a topic that is not subscribed (or is still subscribing) with a no-op. The bundled `ormi-foxglove` worker keeps a per-topic refcount and only open/close the underlying subscription on the 0↔1 transition.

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
import { PluginsHooks, usePluginsManager } from "@workspace/ormi-plugins";
import { WorkerDatasourceHost } from "@workspace/ormi-core/datasources";
import { getDatasourceSubscriptionRegistry } from "@workspace/utils";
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
```

The effect restarts the worker only when `props.id` changes, so settings that change without a restart (a rename) reach the running host through `host.updateSettings(...)` from a ref-sync effect: `useEffect(() => { hostRef.current?.updateSettings(props); });`.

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
ctx.publish("/points", { points: buffer }, Date.now(), undefined, [
	buffer.buffer,
]);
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
	| {
			kind: "supported";
			datasource: Datasource;
			definition: DatasourceDefinition;
	  }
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

### Known configurations (other workspaces)

The add-datasource picker offers configurations the operator already has
elsewhere. Three pieces: a React-free identity module, a provider that reads
them, and a list component. See
[Datasources](Datasources#reusing-a-configuration-from-another-dashboard) for
the product rules.

#### Identity — `@workspace/ormi-core/datasources/identity`

Its **own subpath**, deliberately React-, icon- and barrel-free, because a
server route imports it: going through the datasources barrel would drag the
dashboard barrel (and `react-grid-layout/css/styles.css`) into a server
bundle.

```typescript
import {
	DATASOURCE_IDENTITY_IGNORED_KEYS,
	canonicalSettingsJson,
	datasourceConfigKey,
	groupKnownDatasources,
	type KnownDatasourceConfig,
} from "@workspace/ormi-core/datasources/identity";

interface KnownDatasourceConfig {
	key: string; // datasource_id + canonical settings
	datasource_id: string;
	settings: DatasourceProviderSettings; // seed-ready: id "", enable true
	title: string; // from the most recently updated workspace
	alternateTitles: string[]; // newest first, deduped, primary excluded
	workspaceCount: number;
	workspaceNames: string[]; // newest first
	lastUsedAt: string; // max updatedAT, ISO 8601
}
```

- `datasourceConfigKey(datasource)` — identity of a configuration:
  `datasource_id` plus the canonical JSON of its settings with
  `DATASOURCE_IDENTITY_IGNORED_KEYS` removed. That set is derived from the
  `DatasourceProviderSettings` interface through an exhaustive mapped type, so
  a base field added later is excluded without anyone remembering to.
- `canonicalSettingsJson(settings)` — object keys sorted **recursively**,
  arrays never sorted, `undefined` equivalent to an absent key.
- `groupKnownDatasources(rows)` — collapses workspace rows
  (`{ id, name, updatedAT, content }`) into one entry per configuration. It is
  **total over garbage**: `content` outlives the build that wrote it, so a
  null, an array, a missing `datasources` map or an entry without `settings`
  contributes nothing and never throws.

Not to be confused with `datasource-configured.ts`, which answers "has anybody
touched this instance yet?" and keeps its own comparison and ignored-key set.

#### Provider and hook

```typescript
import {
	KnownDatasourcesProvider,
	useKnownDatasources,
} from "@workspace/ormi-core/datasources";

<KnownDatasourcesProvider onLoad={loadKnownDatasources}>…</KnownDatasourcesProvider>;

const { state, refresh } = useKnownDatasources();
```

Persistence is injected as a prop, exactly as `TemplatesProvider` takes its
own. `state` is a **discriminated union, never a nullable array** —
`idle | loading | ready(configs) | error` — so a consumer cannot reach
`configs` without narrowing: "still loading" rendered as "you have none" is a
lie the operator acts on. `refresh()` is deduplicated against an in-flight
read and against a successful one inside a short freshness window, so the
picker can call it on every open.

`useKnownDatasources` **tolerates an absent provider**, answering `idle` and a
no-op refresh. That is what keeps plugin pages that assemble their own shell
(C2, EMI) rendering the picker exactly as they do today, and it is why
`GlobalDataSourcesProvider` needed no change. It reads the context through the
third, optional hook `createSafeContext` returns
(`[Provider, useCtx, useCtxOptional]`); the required hook, which throws
outside its provider, remains the default.

### `summaryProps` — the allowlist of displayable settings

A settings blob carries credentials (`c2-control-source` persists a bearer
token), so **nothing out of it is ever rendered unless the definition asked for
it by name**. `summaryProps` is that allowlist, declared by the plugin that
owns the schema, because only it knows which of its fields are safe to show:

```typescript
export const datasourceDefinition = {
	id: "foxglove-source",
	name: "ROS2 Foxglove",
	description: "Connecting to Foxglove WebSocket servers",
	summaryProps: ["url"],
	// …
};
```

**There is no fallback.** Omit the field and nothing from the blob is
displayed, which is the correct default for a datasource with no remote to name
(a generator, a fixture). A fallback — any denylist, or a
`/token|secret|password/i` heuristic over the keys — **fails open**:
`missionControlUrl` and `missionControlToken` share a prefix, so it works by
luck today and leaks silently the day a plugin names a field `pw` or `c2Auth`.
The same heuristic survives only as a repo-wide **test**
(`apps/web/__tests__/datasource-summary-props.test.tsx`), where it fails
*closed* — it cannot leak anything, it only refuses a declaration an author
should not have written. Never move it into the renderer.

List only fields that say *which remote this is* — a url, a host, a recording
name. Never a token, password or key.

The values are resolved by a pure helper beside the list component:

```typescript
function resolveDatasourceSummary(
	settings: DatasourceProviderSettings,
	definition: DatasourceDefinition,
): string[];
```

It reads only the declared keys, in declaration order, and skips anything it
cannot honestly show: a key the stored settings do not carry (a configuration
older than the field), a value that is not a `string` or a finite `number` (a
declared key of the wrong shape is a plugin mistake, and `[object Object]`
tells an operator nothing), and a string that is empty or only whitespace (an
unset url must render nothing, never a blank line). Values come back verbatim
— shortening one is the view's job, because only the view knows how much room
it has; the known-datasource row truncates in CSS and keeps the full value in a
`title` attribute.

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
