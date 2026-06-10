## Widgets

Extension contract for custom visualizations and controls.

### Widget Contract

A widget definition combines:

- `Component`: typed React component receiving resolved settings props
- `schema`: JSON Schema for settings validation
- `uischema`: JSON Forms layout for settings UI
- `data`: default/initial settings (partial)
- `titleProp` (optional): property used as widget title

### Minimal Definition

```typescript
// Stable, module-level component — referenced by the definition below.
const MyWidget = ({ title }: { title: string }) => <div>{title}</div>;

export function MyWidgetDefinition(): WidgetDefinition<{ title: string }> {
	return {
		id: "my-widget",
		name: "My Widget",
		description: "Example widget",
		titleProp: "title",
		schema: { type: "object", properties: { title: { type: "string" } } },
		uischema: { type: "VerticalLayout", elements: [{ scope: "#/properties/title" }] },
		data: { title: "Default" },
		Component: MyWidget,
	};
}
```

### Special UI Elements

| Element       | Purpose                          | Usage                                                                                                          |
| ------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `TopicSelect` | Select topic with type filtering | `{ type: "TopicSelect", scope: "#/properties/topic", options: { dataRequirements: { accepts: ["number"] } } }` |
| `FrameSelect` | Select coordinate frame          | `{ type: "FrameSelect", scope: "#/properties/frameId" }`                                                       |

### Per-Widget Error Boundary

Every widget body is wrapped in its own error boundary by the dashboard host. A widget that throws (render or lifecycle) shows a localized fallback with a manual **Retry** — it does not crash the rest of the dashboard. The boundary resets automatically when the widget id changes, so a transient throw (e.g. data briefly absent before a datasource is ready) clears once inputs change. You don't add the boundary yourself; just be aware a throw is contained, not fatal.

### Datasource Health and Offline Gating

Widgets mount immediately, before their datasources connect, so a data-display widget must say something useful when its datasource is `connecting` or `offline` instead of rendering a misleading empty/zero value.

`useLocalDataSource()` exposes datasource health alongside the buffered sources:

- `health` — aggregate worst-case across the provider's topics (`offline` if any topic is offline, else `connecting` if any is connecting, else `online`).
- `getTopicHealth(topic)` — health of a single topic's datasource.

Health is one of `connecting | online | offline`.

**The standard pattern:** single-topic value/status display widgets wrap their body in `<DatasourceGate>` (from `@workspace/ui/components/datasource-gate`), which renders the body only while `online` and otherwise shows a clear offline/connecting card:

```typescript
import { useLocalDataSource } from "@workspace/ormi-core/datasources";
import { DatasourceGate } from "@workspace/ui/components/datasource-gate";

function StatusBody(props: { topic: SelectedTopic }) {
	const { sources, health } = useLocalDataSource();
	const value = /* read latest from sources */;

	return (
		<DatasourceGate health={health} title={props.topic.source.title}>
			{/* widget body — only rendered while online */}
		</DatasourceGate>
	);
}
```

**When NOT to blank the whole widget:**

- **Multi-topic** widgets degrade **per series** via `getTopicHealth(topic)` (mark that one series offline) rather than gating the entire widget on the aggregate `health`.
- **Control / publisher** widgets and **history / last-known-value** widgets should **not** blank on offline — they keep showing their buffered data or stay interactive.

### Extensibility Hook

`extensibilityHook` allows post-registration mutation of the definition using `pluginsManager`.

```typescript
extensibilityHook: (definition, pluginsManager) => {
	return definition;
};
```

### Constraints

- `Component` must be a stable, module-level reference — never an inline arrow created inside the definition factory (the factory re-runs every dashboard render, so an inline arrow would remount the widget each time).
- `Component` props must match schema-backed settings shape.
- `titleProp` must point to an existing schema property.
- `data` should include sensible defaults for required fields.
- Definitions should remain serializable except for `Component` and optional `icon`.

See [Widget API Reference](Widget-API) for exact type signatures.
