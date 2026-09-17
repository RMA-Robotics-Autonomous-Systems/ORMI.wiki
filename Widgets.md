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

#### Auto-selection

Both pickers bind themselves when there is only one possible answer, so a widget
with six topic slots does not cost six modal trips to configure.

- `TopicSelect` binds a topic when **exactly one** available topic is a **direct
  type match** for the slot's `dataRequirements` — its `topic.type` is in
  `accepts`, or its `topic.rawType` is in `acceptsRaw`. A _property_ match never
  auto-binds: an `Odometry` counts as compatible with a `number` slot through
  `pose.pose.position.x`, and binding that unattended would plot a number that
  is plausible and wrong. Property matches stay available in the picker.
- `FrameSelect` binds a frame when the settled transform tree offers exactly one.

The decision is taken **once per control**: `TopicSelect` decides on the first
non-empty available-topics list it sees, `FrameSelect` once the frame list has
stopped changing. It is never revisited — a second compatible topic appearing
later (a robot coming online) leaves the binding alone rather than re-binding
under the operator. A slot that already has a stored value, or that declares no
`dataRequirements`, is never auto-bound. An auto-bound value is marked
_Auto-selected_ and the operator can change it from the same control.

#### Buffer size is derived, never asked

Widgets declare how much history they need by passing `buffersSize` to
`LocalDataSourcesProvider` — a gauge passes `1`, a timeseries chart passes
`2000`. The topic picker does **not** ask the operator for a buffer size: the
widget knows whether it needs history and the operator has no basis to answer.

`LocalDataSourcesProvider` resolves the limit as
`topic.bufferSize || buffersSize`, so a value stored on the topic **overrides**
the widget. The picker therefore leaves `bufferSize` unset unless the widget
author asked for a per-slot override via `options.buffer` on the `TopicSelect`
element, which is honoured verbatim when it is a positive integer and ignored
otherwise. Leave `options.buffer` unset in almost every case.

### Unsupported Stored Configurations

A workspace is persisted as `{ widget_id, title, settings }` and outlives the build that created it. Two things can therefore be true of a saved widget that were not true when it was saved: the plugin providing its type can be gone, and the type can still be there with a schema that has moved on. Neither is an error — both are expected — and the project carries **no legacy shims**, so `WidgetHost` resolves each to an explicit **unsupported-configuration** state instead of crashing or degrading quietly.

The rule the state implements:

1. **Never crash.** A stale config is an expected state, not an exception.
2. **Never silently degrade.** A widget that drops an unreadable setting teaches the operator to distrust the dashboard.
3. **Name itself unsupported and require an action.** The tile says what is no longer supported and offers the way out.

The card names the widget and its stored `widget_id`, states that the settings are **kept as saved**, and offers **Remove**. It deliberately reuses the vocabulary of the unsupported-datasource card in the datasource dialog — dashed border, muted `PuzzleIcon`, named id — so an operator recognises the same state whether it is a widget or a datasource. It is not error vocabulary: no warning triangle, no stack trace.

**Failure mode 1 — definition missing.** No loaded plugin provides the stored `widget_id` (a dev-only plugin gated out of production, a retired widget, a workspace imported from another build). The dashboard resolver returns a reserved placeholder definition rather than `null`, and `isWidgetDefinitionMissing()` tests for it. Recoverable by enabling the plugin; otherwise remove the widget.

**Failure mode 2 — settings no longer satisfy the definition.** The widget type is registered, but the saved settings no longer match its `schema`. This is what a widget retirement or a schema change produces, and without the check the stale settings flow straight into the body, which then throws or — worse — renders a plausible wrong value. `findSettingsMismatches(schema, settings)` detects it and names each offending property, so the card can say _which_ setting no longer fits rather than just that something does.

The check is deliberately **shallow and conservative**, because a false positive hides a working panel from an operator. It runs three tests on top-level properties only:

| Check     | Reported when                                                                                       |
| --------- | --------------------------------------------------------------------------------------------------- |
| `missing` | A property in `schema.required` has no saved value **and** no schema `default` to stand in for one. |
| `type`    | A saved value contradicts every type the property declares (`integer` accepts only whole numbers).  |
| `enum`    | A saved primitive is outside the property's `enum` — the shape a retired option leaves behind.      |

Properties carrying `oneOf` / `anyOf` / `allOf` / `not` / `$ref` are skipped wholesale, as are nested objects and array items: their contracts are too subtle to judge without a full validator. Settings the schema no longer declares are **not** a mismatch — the widget simply stops reading them. A `null` value is exempt from the `type` and `enum` checks: it is how a control reports a cleared field, not a value the schema has outgrown.

**What this means for widget authors:** widening a schema (adding an optional property, adding an `enum` value) is invisible to saved configs. Narrowing it (adding a `required` property with no `default`, changing a property's `type`, dropping an `enum` value) makes every saved widget carrying the old shape render as unsupported until the operator reconfigures it. That is the intended, visible cost of a breaking schema change — pair it with a `default` when the change can be made non-breaking.

### Per-Widget Error Boundary

Every widget body is wrapped in its own error boundary by the dashboard host. A widget that throws (render or lifecycle) shows a localized fallback with a manual **Retry** — it does not crash the rest of the dashboard. The boundary resets automatically when the widget id changes, so a transient throw (e.g. data briefly absent before a datasource is ready) clears once inputs change. You don't add the boundary yourself; just be aware a throw is contained, not fatal.

The fallback leads with the **widget's identity and what the operator can do** ("_<title>_ stopped rendering. Its settings are unchanged. Retry…"), not with the raw JavaScript message — an operator can act on the first and not on a `TypeError`. The message stays available behind a **Technical details** disclosure for whoever is writing the bug report, and the full error plus component stack still goes to the console. This is the one widget state that keeps error vocabulary (warning icon, destructive accent): unlike an unsupported configuration, it is a failure of the widget itself, not a judgement about the stored settings.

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

### Widget Picker

The floating "+" widget picker groups widgets by the plugin that contributed them. Plugin attribution is automatic (provenance-based): each plugin's `WIDGETS_LIST` filters are run in isolation and the resulting widgets are attributed to that plugin — no field is added to `WidgetDefinition`. Each group shows a header with the plugin name, and widgets are natural-sorted alphabetically within the group (so "Camera 2" precedes "Camera 10"). A search box pinned to the bottom-right filters widgets by name and description (case-insensitive), hiding groups that become empty.

### Constraints

- `Component` must be a stable, module-level reference — never an inline arrow created inside the definition factory (the factory re-runs every dashboard render, so an inline arrow would remount the widget each time).
- `Component` props must match schema-backed settings shape.
- `titleProp` must point to an existing schema property.
- `data` should include sensible defaults for required fields.
- Definitions should remain serializable except for `Component` and optional `icon`.

See [Widget API Reference](Widget-API) for exact type signatures.
