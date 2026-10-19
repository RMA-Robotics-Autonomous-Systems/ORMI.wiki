## Renderers API Reference

Renderers are standard **JSON Forms** registry entries. There is no ORMI-specific `RendererDefinition`/`RendererProps` type — use the JSON Forms types directly.

### Registry entry

```typescript
import type { JsonFormsRendererRegistryEntry } from "@jsonforms/core";

interface JsonFormsRendererRegistryEntry {
	tester: RankedTester; // decides if/at what rank this renderer applies
	renderer: ComponentType; // the control component
}
```

### Control component props

Wrap your component with `withJsonFormsControlProps` (from `@jsonforms/react`); it receives `ControlProps`. The fields ORMI renderers use most:

```typescript
interface ControlProps {
	data: unknown; // current value of the control
	handleChange: (path: string, value: unknown) => void;
	path: string; // data path of this control
	label: string;
	id: string;
	enabled: boolean;
	schema: JsonSchema;
	uischema: ControlElement;
	// …plus the rest of the JSON Forms ControlProps
}
```

### Building a tester

```typescript
import {
	rankWith,
	and,
	or,
	scopeEndsWith,
	uiTypeIs,
	isControl,
} from "@jsonforms/core";

// rankWith(rank, predicate) — highest rank across all registered renderers wins
const tester = rankWith(100, and(isControl, scopeEndsWith("url")));
```

### The `JSON_FORMS_RENDERER` hook

Plugins contribute renderers by pushing entries onto the array passed to the `JSON_FORMS_RENDERER` filter:

```typescript
this.addFilter(PluginsHooks.JSON_FORMS_RENDERER, {
	id: "my-renderer",
	priority: 10,
	filter: (renderers: JsonFormsRendererRegistryEntry[]) => {
		renderers.push({ tester, renderer });
		return renderers;
	},
});
```

### Built-in core renderers

`@workspace/ormi-core/renderers` exports `coreRenderer`, the registry for ORMI's built-in controls:

```typescript
export const coreRenderer: JsonFormsRendererRegistryEntry[] = [
	{ tester: topicSelectTester, renderer: TopicSelectRenderer },
	{ tester: frameSelectTester, renderer: FrameSelectRenderer },
	{ tester: datasourceSelectTester, renderer: DatasourceSelectRenderer },
	{ tester: mapLayersSelectTester, renderer: MapLayersSelectRenderer },
];
```

`mapLayersSelectTester` (rank 20) matches any control whose schema carries the `mapLayersSelect` keyword (`mapLayersProperty`); see [Map Layers API](Map-Layers-API). A `writeOnly: true` string renders masked in the shadcn text control and cell.

The base material/shadcn renderers and cells come from `@workspace/ormi-jsonforms` (`shadcnRenderer`, `shadcnCells`).

See [Creating a Custom Renderer](Creating-a-Custom-Renderer) and [Renderers](Renderers).
