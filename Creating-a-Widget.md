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

### 5. Export the definition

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

### 6. Register in the plugin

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

### Constraints

- `Component` receives the resolved settings as props — never a `config`/`data` wrapper.
- No side effects in render; read data through `useLocalDataSource()`.
- Use `titleProp` to drive the instance title from a settings field.

See [Widget API](Widget-API) for the complete interface.
