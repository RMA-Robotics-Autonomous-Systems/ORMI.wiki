## Quick Reference

Common code patterns and solutions for ORMI application development.

> Imports use the `@workspace/ormi-core` **subpaths**: `/datasources`, `/datasources/identity`, `/datasources/worker`, `/widgets`, `/dashboard`, `/dashboard/types`, `/dashboard/topic-list`, `/templates`, `/types`, `/renderers`, `/transforms`, `/transforms/coordinate-systems`, `/map-layers`, `/map-layers/model`, `/map-layers/map`, plus the stylesheet `/flex-layout-theme.css`. The root barrel exports only `appStore`; import everything else from a subpath.

### Creating a Widget

A widget `Component` is a `React.FC<TSettings>` that receives the **resolved settings object directly** as its props. There is no `WidgetProps` type and no `{ config, data }` wrapper.

```typescript
import { ControlElement, VerticalLayout } from "@jsonforms/core";
import { WidgetDefinition } from "@workspace/ormi-core/widgets";

interface MyWidgetSettings extends Record<string, unknown> {
	title: string;
	count: number;
}

function MyWidget(props: MyWidgetSettings) {
	return (
		<div>
			{props.title}: {props.count}
		</div>
	);
}

export function MyWidgetDefinition(): WidgetDefinition<MyWidgetSettings> {
	return {
		id: "my-widget",
		name: "My Widget",
		description: "A minimal example widget",
		titleProp: "title",
		schema: {
			type: "object",
			properties: {
				title: { type: "string", title: "Title" },
				count: { type: "number", title: "Count" },
			},
			required: ["title"],
		},
		uischema: {
			type: "VerticalLayout",
			elements: [
				{ type: "Control", scope: "#/properties/title" } as ControlElement,
				{ type: "Control", scope: "#/properties/count" } as ControlElement,
			],
		} as VerticalLayout,
		// Default/initial settings (Partial<TSettings>)
		data: { title: "My Widget", count: 0 },
		Component: MyWidget,
	};
}
```

### Consuming Data in a Widget

Widgets do not subscribe to a datasource directly. Wrap the body in a `LocalDataSourcesProvider` (passing the `SelectedTopic`s) and read buffered data with `useLocalDataSource()`, which returns `{ sources, getSource, getSourceId, version }`.

```typescript
import {
	SelectedTopic,
	useLocalDataSource,
	LocalDataSourcesProvider,
} from "@workspace/ormi-core/datasources";
import { WidgetDefinition } from "@workspace/ormi-core/widgets";

interface ValueWidgetSettings extends Record<string, unknown> {
	title: string;
	topic: SelectedTopic;
}

function ValueWidget(props: ValueWidgetSettings) {
	const { getSource } = useLocalDataSource();

	// Look up the buffered source for the selected topic.
	const source = getSource(props.topic);
	// Source shape: { data: unknown[]; times: number[]; referenceFrameId: string }
	const latest = source?.data[source.data.length - 1];

	return <div>{String(latest ?? "no data")}</div>;
}

// Module-level wrapper that provides the datasource context (stable identity).
function ValueWidgetView(data: ValueWidgetSettings) {
	return (
		<LocalDataSourcesProvider SelectedTopics={[data.topic]} buffersSize={1}>
			<ValueWidget {...data} />
		</LocalDataSourcesProvider>
	);
}

export function ValueWidgetDefinition(): WidgetDefinition<ValueWidgetSettings> {
	return {
		id: "value-widget",
		name: "Value Widget",
		description: "Displays the latest value of a topic",
		titleProp: "title",
		schema: { type: "object", properties: { title: { type: "string" } } },
		uischema: { type: "VerticalLayout", elements: [] },
		data: { title: "Value" },
		Component: ValueWidgetView, // stable reference, not an inline arrow
	};
}
```

### Gating a Widget on Datasource Health

Widgets mount before their datasources connect. `useLocalDataSource()` also returns `health` (aggregate, `connecting | online | offline`) and `getTopicHealth(topic)`. Gate a single-topic display widget with `DatasourceGate` so an offline datasource shows a clear card instead of an empty/zero value.

```typescript
import { useLocalDataSource } from "@workspace/ormi-core/datasources";
import { DatasourceGate } from "@workspace/ui/components/datasource-gate";

function ValueBody(props: { topic: SelectedTopic }) {
	const { getSource, health } = useLocalDataSource();
	const latest = getSource(props.topic)?.data.at(-1);

	return (
		<DatasourceGate health={health} title={props.topic.source.title}>
			<div>{String(latest ?? "no data")}</div>
		</DatasourceGate>
	);
}
```

Multi-topic widgets degrade per series via `getTopicHealth(topic)`; control/publisher and last-known-value widgets don't gate. A throw in a widget body is caught by a per-widget error boundary (localized fallback, won't crash the dashboard).

### Creating a Datasource Worker

Worker logic is defined with `createDatasourceWorker((ctx) => ({ ... }))`. The implementation returns lifecycle methods. `subscribe`/`unsubscribe` return `void` (or a `Promise<void>`) — they do **not** return an unsubscribe function. Publish data with `ctx.publish(topic, data, time?, referenceFrameId?, transfer?)`.

```typescript
import { createDatasourceWorker } from "@workspace/ormi-core/datasources/worker";
import type {
	DatasourceTopic,
	SelectedTopic,
} from "@workspace/ormi-core/datasources";

createDatasourceWorker((ctx) => {
	const intervals = new Map<string, ReturnType<typeof setInterval>>();

	return {
		async init(settings) {
			// one-time setup using the provider settings
			ctx.setRemoteCalls([]);
		},
		listTopics(): DatasourceTopic[] {
			return [];
		},
		async subscribe(topic: SelectedTopic) {
			const id = setInterval(() => {
				ctx.publish(topic.topic, Math.random(), Date.now());
			}, 100);
			intervals.set(topic.topic, id);
		},
		async unsubscribe(topic: SelectedTopic) {
			const id = intervals.get(topic.topic);
			if (id) clearInterval(id);
			intervals.delete(topic.topic);
		},
		async executeRemoteCall() {
			return { callId: "noop", status: "failed" as const };
		},
		cancelRemoteCall: async () => false,
		async shutdown() {
			intervals.forEach((id) => clearInterval(id));
			intervals.clear();
		},
	};
});
```

### Creating a Datasource Provider

The provider is a **plain lifecycle component** (it renders `null`). It uses `usePluginsManager()` and instantiates a `WorkerDatasourceHost` inside a `useEffect`, wiring it to the worker module. There is no `useWorkerDatasource` hook.

```typescript
"use client";
import { useEffect, useRef } from "react";
import { usePluginsManager } from "@workspace/ormi-plugins";
import { WorkerDatasourceHost } from "@workspace/ormi-core/datasources";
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
		void host.init();

		return () => {
			host.dispose();
			hostRef.current = null;
		};
	}, [pluginsManager, props.id]);

	return null;
}

export { MyDataSourceProvider };
```

The effect restarts the worker only when `props.id` changes, so settings that change without a restart (a rename) reach the running host through `host.updateSettings(...)` from a ref-sync effect: `useEffect(() => { hostRef.current?.updateSettings(props); });`.

### Creating a Plugin

Register definitions through hooks in the constructor. `addFilter` requires `{ id, priority, filter }` — `priority` is **required**. Hook names come from the `PluginsHooks` enum (e.g. `WIDGETS_LIST`, `DATASOURCES_LIST`, `JSON_FORMS_RENDERER`, `TRANSFORM_TREE`, `MAP_LOCAL_VISUALIZERS`).

```typescript
import { Plugin, PluginsHooks } from "@workspace/ormi-plugins";
import { MyWidgetDefinition } from "./export";

export default class MyPlugin extends Plugin {
	constructor() {
		super();
		this.name = "My Plugin";
		this.description = "Adds a widget";
		this.version = "1.0.0";

		this.addFilter(PluginsHooks.WIDGETS_LIST, {
			id: "my-plugin-widgets",
			priority: 10,
			filter: (widgets) => {
				widgets.push(MyWidgetDefinition());
				return widgets;
			},
		});
	}
}
```

### Registering a Datasource Definition

A `DatasourceDefinition` requires a `data` field (the default provider settings). Register it on `DATASOURCES_LIST`. Declare `summaryProps` with the settings key that names your remote (a url, a host, a recording) so the reuse rows can tell two configurations apart — **never** a token, password or key; omit it and nothing from the settings blob is displayed.

```typescript
import type { DatasourceDefinition } from "@workspace/ormi-core/datasources";
import { MyDataSourceProvider } from "./my-data-source";

export const datasourceDefinition: DatasourceDefinition = {
	id: "my-datasource",
	name: "My Datasource",
	description: "Example datasource",
	summaryProps: ["url"], // allowlist: never a token, password or key
	schema: { type: "object", properties: { url: { type: "string" } } },
	data: {
		id: "my-datasource",
		title: "My Datasource",
		enable: true,
		url: "ws://localhost:9090",
	},
	Provider: MyDataSourceProvider,
};
```

### Registering a JSON Forms Renderer

Renderers are registered on the `JSON_FORMS_RENDERER` hook as `{ tester, renderer }` entries (`JsonFormsRendererRegistryEntry`). There is no `RENDERERS_LIST` hook.

```typescript
import { Plugin, PluginsHooks } from "@workspace/ormi-plugins";
import type { JsonFormsRendererRegistryEntry } from "@jsonforms/core";
import MyRenderer, { myTester } from "./my-renderer";

export default class MyRendererPlugin extends Plugin {
	constructor() {
		super();
		this.name = "My Renderer Plugin";

		this.addFilter(PluginsHooks.JSON_FORMS_RENDERER, {
			id: "my-renderer",
			priority: 10,
			filter: (renderers: JsonFormsRendererRegistryEntry[]) => {
				renderers.push({ tester: myTester, renderer: MyRenderer });
				return renderers;
			},
		});
	}
}
```

### Using Transforms

There is no `useTransforms` hook. The transform hooks live in `@workspace/ormi-core/transforms`:

- `useTransformEdges(source?)` → `TransformEdge[]` (raw edges, optionally per-source)
- `useTransformTable()` → `TransformTable` snapshot (for chain/geometry resolution)
- `useTransformFrameCount()` → `number`
- `useWorldFrames(targetFrame?)` / `useWorldPose(frameId)` → world-space geometry
- `useTransformToGPS(sourceFrameId, gpsFrameId, gpsOriginData)` → GPS conversion helpers
- `useGPSOrigin(gpsTopic, getSource)` → latest `GeolocationPosition | null`

```typescript
import {
	useTransformEdges,
	useTransformFrameCount,
} from "@workspace/ormi-core/transforms";

function FrameStatus() {
	const edges = useTransformEdges();
	const frameCount = useTransformFrameCount();

	return <div>{frameCount} frames</div>;
}
```

### Zero-Copy Data Transfer

`ctx.publish` accepts a `transfer` array as its 5th argument to move buffers without copying. The `time` and `referenceFrameId` arguments come first.

```typescript
const positions = new Float32Array(/* ... */);
ctx.publish(
	"/points",
	{ points: positions },
	Date.now(),
	undefined, // referenceFrameId
	[positions.buffer], // transferred, not copied
);
```

### Instance Types

These are the runtime instance types stored in a dashboard. Definitions describe a widget/datasource type; instances are configured placements.

```typescript
// @workspace/ormi-core/widgets — a placed widget instance
interface Widget<TSettings = Record<string, unknown>> {
	widget_id: string; // points to the WidgetDefinition id
	box_id: string; // unique id for this instance
	title: string;
	settings: TSettings;
}

// @workspace/ormi-core/datasources — a configured datasource instance
interface Datasource {
	datasource_id: string; // points to the DatasourceDefinition id
	title: string;
	settings: DatasourceProviderSettings;
}

// Base provider settings every datasource extends
interface DatasourceProviderSettings {
	id: string;
	title: string;
	enable: boolean;
}
```

### Definition Types

```typescript
// @workspace/ormi-core/widgets
interface WidgetDefinition<TSettings = Record<string, unknown>> {
	id: string;
	name: string;
	description: string;
	icon?: JSX.Element;
	titleProp?: string;
	schema: JsonSchema;
	uischema: UISchemaElement;
	data: Partial<TSettings>; // default/initial settings
	Component: React.FC<TSettings>; // receives resolved settings as props
}

// @workspace/ormi-core/datasources
interface DatasourceDefinition<T = DatasourceProviderSettings> {
	id: string;
	name: string;
	description: string;
	titleProp?: string;
	summaryProps?: string[]; // settings keys a reuse row may display; no fallback
	schema: JsonSchema;
	uischema?: UISchemaElement;
	data: T; // required: default provider settings
	Provider: FC<T>; // lifecycle component, no children
}

// @workspace/ormi-core/datasources
interface DatasourceTopic {
	topic: string;
	datasource_id: string;
	source: DatasourceProviderSettings;
	type: string; // webapp data type
	rawType: string; // datasource-native data type
	bufferSize?: number;
	lossless?: boolean; // consumer needs every message, not the latest
}
```

### Performance Tips

1. Use `React.memo` for expensive widgets
2. Debounce or throttle high-frequency rendering
3. Lazy load heavy 3D libraries
4. Transfer large buffers with the `transfer` argument of `ctx.publish`
5. Set a small `buffersSize` on `LocalDataSourcesProvider` when only the latest value matters

### Common Patterns

**Render a placeholder until a topic is selected** (define the component at module scope, then `Component: MyWidgetView`):

```typescript
function MyWidgetView(data: MySettings) {
	if (!data.topic) {
		return <div>Please select a topic in the widget configuration.</div>;
	}
	return (
		<LocalDataSourcesProvider SelectedTopics={[data.topic]} buffersSize={1}>
			<MyWidget {...data} />
		</LocalDataSourcesProvider>
	);
}
```

**Always reference a stable `Component`** — the definition factory re-runs on every dashboard render, so an inline arrow (`Component: (data) => …`) gives the widget a new identity each render and remounts it. Point `Component` at a module-level component instead.

**Settings with defaults via the definition `data` field:**

```typescript
data: { title: "Default Title", count: 0 }
```

**Reuse a datasource configuration from another workspace** — `GET /api/datasources/known` returns `KnownDatasourceConfig[]` for the signed-in user; `useKnownDatasources()` (from `@workspace/ormi-core/datasources`, tolerates an absent provider) reads it in the add-datasource picker. Never render a value out of the settings blob.

See full documentation in [Documentation](Home).
