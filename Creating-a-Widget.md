## Creating a Widget

A widget is a `WidgetDefinition` registered on the `WIDGETS_LIST` plugin hook. Its `Component` is a `React.FC<TSettings>` that receives the **resolved settings object directly** as props — there is no `WidgetProps` type and no `{ config, data }` wrapper.

Clone an existing widget under `plugins/ormi-std-widgets/src/widgets/` to get started, and see [Widget API](Widget-API) for the full interface.

### 1. Write the component

The component is typed by its settings. Each property in the definition `schema` becomes a prop.

```typescript
import { WidgetDefinition } from "@workspace/ormi-core/widgets";

interface MyWidgetSettings extends Record<string, unknown> {
	title: string;
	unit: string;
}

function MyWidget(props: MyWidgetSettings) {
	return (
		<div className="p-4">
			<h3 className="text-lg font-bold">{props.title}</h3>
			<p className="text-gray-600">— {props.unit}</p>
		</div>
	);
}
```

### 2. Describe the settings (schema + uischema)

```typescript
const schema = {
	type: "object",
	required: ["title"],
	properties: {
		title: { type: "string", title: "Title", default: "My Widget" },
		unit: { type: "string", title: "Unit", default: "units" },
	},
};

const uischema = {
	type: "VerticalLayout",
	elements: [
		{ type: "Control", scope: "#/properties/title" },
		{ type: "Control", scope: "#/properties/unit" },
	],
};
```

### 3. Gate on a datasource type with `TopicSelect`

A widget declares the data types it accepts via a `TopicSelect` element with `options.dataRequirements.accepts`. There is no `supportedTypes` field. This both renders a topic picker and lets the dashboard gate the widget to compatible datasources.

```typescript
const uischema = {
	type: "VerticalLayout",
	elements: [
		{ type: "Control", scope: "#/properties/title" },
		{
			type: "TopicSelect",
			scope: "#/properties/topic",
			options: { dataRequirements: { accepts: ["number", "Movement"] } },
		},
	],
};
```

#### Accepting topics by raw type (`acceptsRaw`)

`accepts` matches the **webapp** type (`topic.type`). For topics that have **no** webapp type — custom datasource/ROS messages the widget consumes raw — declare the raw type names in `acceptsRaw`, matched directly against `topic.rawType`. A topic is compatible when its webapp type is in `accepts` **OR** its raw type is in `acceptsRaw`, so a widget may set `accepts: []` and rely solely on `acceptsRaw`.

```typescript
{
	type: "TopicSelect",
	scope: "#/properties/topic",
	options: {
		dataRequirements: {
			accepts: [],
			acceptsRaw: ["c2_msgs/msg/SwarmLog", "c2_msgs/msg/MissionFeedback"],
		},
	},
}
```

#### The picker sizes itself to the choice

A `TopicSelect` control renders one of three things, decided by how many
available topics are a **direct** type match for the slot — `topic.type` in
`accepts`, or `topic.rawType` in `acceptsRaw`:

| Direct matches | What the operator gets                                         |
| -------------- | -------------------------------------------------------------- |
| exactly 1      | bound automatically, shown as a settled value — no interaction |
| 2 to 6         | an inline radio list in the form, one click to bind            |
| 0, or 7+       | the settled-value button that opens the full selection dialog  |

The inline list is capped at six rows because that is about what fits under a
field label without pushing its siblings off screen. Past six the operator is
scanning rather than choosing, and scanning wants the dialog's search box,
compatibility filter and property tree. Every inline list carries a
**Browse all topics** link to that dialog, so nothing is ever only reachable
inline.

**Property matches never appear inline.** An `Odometry` reaching a `number` slot
through `pose.pose.position.x` is compatible, but it is a different question —
_which field?_ — and answering it needs the asynchronously-built property tree
that only the dialog has. A one-click inline row would bind the whole message
into a scalar slot: plausible, wrong, and silent. Those topics are counted, the
inline control says how many are waiting behind the dialog, and the dialog is
where they are chosen.

Both the auto-select decision and the inline candidate list are taken **once**,
from the first non-empty topic list the control sees, and are never revisited.
Topics come and go as datasources connect, and a list that grows or reorders
while the operator is reaching for a row is worse than a modal: the row under
the pointer stops being the row that gets clicked. Within that frozen list,
candidates are ordered by datasource title then topic name, never by wire order.
Anything that arrived late is reached through the dialog, which re-reads on open.

The inline list also steps aside whenever it could not honestly represent the
slot — when the stored binding names a property, or names a topic that is not
among the candidates. Those render as the settled-value button, because an
unselected radio group next to a live binding is one stray click from erasing it.

This is worth designing for: a widget with several narrowly-typed slots
(`accepts: ["Image"]`, `acceptsRaw: ["sensor_msgs/msg/LaserScan"]`) configures
itself on a single-robot workspace and picks itself on a small fleet, while a
slot with a broad `accepts` list, or none at all, always costs a modal trip.
Narrow your `dataRequirements` and your widget configures itself.

#### Declare history depth, do not ask for it

The operator is never asked how many messages to buffer — the widget declares it
by passing `buffersSize` to `LocalDataSourcesProvider` (see the next step). The
provider resolves the limit as `topic.bufferSize || buffersSize`, and the picker
deliberately leaves `topic.bufferSize` unset so your declaration governs.

If one slot genuinely needs a different depth from the rest of the widget, set
`options.buffer` on that `TopicSelect` element; a positive integer is honoured
verbatim, anything else is ignored. This should be rare.

### 4. Consume data with `useLocalDataSource`

Widgets do not subscribe to a datasource object. Wrap the body in a `LocalDataSourcesProvider` (passing the selected topics) and read buffered data with `useLocalDataSource()`.

```typescript
import {
	SelectedTopic,
	LocalDataSourcesProvider,
	useLocalDataSource,
} from "@workspace/ormi-core/datasources";

interface ValueSettings extends Record<string, unknown> {
	title: string;
	topic: SelectedTopic;
}

function ValueBody(props: ValueSettings) {
	const { getSource } = useLocalDataSource();
	const source = getSource(props.topic);
	// source: { data: unknown[]; times: number[]; referenceFrameId: string }
	const latest = source?.data.at(-1);
	return <div>{String(latest ?? "No data")}</div>;
}
```

### 5. Handle an offline datasource

Widgets mount before their datasources connect, so a single-topic display widget should not render an empty/zero value while its datasource is `connecting` or `offline`. Read `health` from `useLocalDataSource()` and gate the body with `DatasourceGate`:

```typescript
import { DatasourceGate } from "@workspace/ui/components/datasource-gate";

function ValueBody(props: ValueSettings) {
	const { getSource, health } = useLocalDataSource();
	const source = getSource(props.topic);
	const latest = source?.data.at(-1);

	return (
		<DatasourceGate health={health} title={props.topic.source.title}>
			<div>{String(latest ?? "No data")}</div>
		</DatasourceGate>
	);
}
```

Multi-topic widgets degrade per series via `getTopicHealth(topic)` instead of blanking the whole widget; control/publisher and last-known-value widgets keep rendering their buffered data and should not gate.

A throw in your widget body is caught by a per-widget error boundary and shown as a localized fallback — it won't crash the dashboard.

### 6. Export the definition

`data` holds the default/initial settings (`Partial<TSettings>`); the resolved settings are passed to `Component` at runtime.

`Component` must be a **stable, module-level component reference** — never an inline arrow created inside the factory's `return`. The dashboard re-invokes the definition factory on every render, and the widget host uses `definition.Component` directly as the React component type; an inline arrow produces a new identity each render, so React remounts the widget (resetting state, re-running effects, dropping connections). Define the wrapper at module scope and reference it:

```typescript
function ValueWidget(settings: ValueSettings) {
	if (!settings.topic) {
		return <div className="p-4 text-gray-500">Select a topic.</div>;
	}
	return (
		<LocalDataSourcesProvider SelectedTopics={[settings.topic]} buffersSize={1}>
			<ValueBody {...settings} />
		</LocalDataSourcesProvider>
	);
}

export function ValueWidgetDefinition(): WidgetDefinition<ValueSettings> {
	return {
		id: "value-widget",
		name: "Value Widget",
		description: "Shows the latest value of a topic",
		titleProp: "title", // which property becomes the widget title
		schema,
		uischema,
		data: { title: "Value" },
		Component: ValueWidget, // stable reference, not an inline arrow
	};
}
```

### 7. Register in the plugin

Add the definition via the `WIDGETS_LIST` hook (note the required `priority`):

```typescript
this.addFilter(PluginsHooks.WIDGETS_LIST, {
	id: "my-widgets",
	priority: 10,
	filter: (widgets) => {
		widgets.push(ValueWidgetDefinition());
		return widgets;
	},
});
```

### Map widgets

A widget that renders a MapLibre map gets raster overlays from the user's
map-server registry instead of its own settings: add
`mapLayers: mapLayersProperty({ title: "Map layers" })` to the schema with
`mapLayers: []` in `data`, call
`useMapRasterLayers(settings.mapLayers, { maxZoom: MAP_MAX_ZOOM })`, pass its
`transformRequest` to `<Map>`, render
`<RasterOverlayLayers layers={raster.layers} beforeIds={[ORMI_STYLE_ANCHORS.overlay, fallback]} />`
inside it (bare candidates, resolved against the live map's layer order, never through `resolveAnchor`), and put `<MapLayersOverlay layers={raster.layers} />` in the map's
own chrome so an operator can centre on a small layer. Never add a raster URL,
COG or tile-template setting to a map widget. See [Map Layers](Map-Layers).

### Constraints

- `Component` receives the resolved settings as props — never a `config`/`data` wrapper.
- No side effects in render; read data through `useLocalDataSource()`.
- Use `titleProp` to drive the instance title from a settings field.

See [Widget API](Widget-API) for the complete interface.
