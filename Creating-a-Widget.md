## Creating a Widget

### Boilerplate

Clone from existing widgets in `plugins/ormi-std-widgets/src/widgets/`.

### Definition Structure

```typescript
// widgets/my-widget.tsx
export function MyWidgetDefinition() {
	return {
		id: "unique-id",
		name: "Display Name",
		description: "What it does",
		titleProp: "title",  // Which property becomes widget title
		schema: { /* JSON Schema */ },
		uischema: { /* JSON Forms UI Schema */ },
		data: { /* Defaults */ },
		Component: MyWidget,
	};
}

const MyWidget = ({ title, topic }) => {
	// Component receives settings as props (typed)
	return <div>{title}</div>;
};
```

### Schema Contract

```typescript
schema: {
	type: "object",
	required: ["title"],
	properties: {
		title: { type: "string", default: "Widget" },
		topic: { type: "string" },
	},
}
```

### Topic Selection

Use `TopicSelect` with type filtering:

```typescript
uischema: {
	type: "VerticalLayout",
	elements: [
		{ type: "TopicSelect", scope: "#/properties/topic",
		  options: { dataRequirements: { accepts: ["Vector3", "Pose"] } } },
	],
}
```

### Data Subscription

Subscribe in useEffect:

```typescript
const [data, setData] = useState(null);

useEffect(() => {
	const unsub = datasource.subscribe(topic, setData);
	return unsub;
}, [topic]);
```

### Constraints

- Component receives settings as props (not `config` object)
- No side effects in render
- Unsubscribe in cleanup
- Use `titleProp` for dynamic titles

### Register

Add to `export.ts`, then hook in plugin:

```typescript
this.addFilter(PluginsHooks.WIDGETS_LIST, {
	id: "my-widgets",
	filter: (w) => [...w, MyWidgetDefinition()],
});
```

See [Widget API](Widget-API) for complete interface.

### Project Setup

1. Create component file:

```typescript
// src/widgets/my-widget.tsx
import React from "react";
import { WidgetDefinition, WidgetProps } from "@workspace/ormi-core";
```

2. Create widget component:

```typescript
function MyWidget({ config, data }: WidgetProps) {
  return (
    <div className="p-4">
      <h3 className="text-lg font-bold">{config.title}</h3>
      <p className="text-gray-600">{data?.value ?? 'No data'}</p>
    </div>
  );
}
```

### Define Configuration

Create schema and UI:

```typescript
const schema = {
	type: "object",
	required: ["title"],
	properties: {
		title: {
			type: "string",
			description: "Widget title",
		},
		unit: {
			type: "string",
			default: "units",
		},
	},
};

const uischema = {
	type: "VerticalLayout",
	elements: [{ scope: "#/properties/title" }, { scope: "#/properties/unit" }],
};
```

### Export Definition

```typescript
export function MyWidgetDefinition(): WidgetDefinition {
	return {
		id: "my-widget",
		name: "My Widget",
		description: "A custom widget",
		schema,
		uischema,
		Component: MyWidget,
		supportedTypes: ["std_msgs/Float64"],
	};
}
```

### Register in Plugin

```typescript
class MyPlugin extends Plugin {
	constructor() {
		super();
		this.name = "My Widgets";

		this.addFilter(PluginsHooks.WIDGETS_LIST, {
			id: "my-widgets",
			filter: (widgets) => {
				widgets.push(MyWidgetDefinition());
				return widgets;
			},
		});
	}
}
```

### Advanced: Add Styling

Use Tailwind CSS:

```typescript
function MyWidget({ config, data }: WidgetProps) {
  return (
    <div className={`
      p-4
      bg-white
      rounded-lg
      shadow-md
      border-l-4
      ${config.borderColor || 'border-blue-500'}
    `}>
      <h3 className="text-lg font-bold mb-2">{config.title}</h3>
      <p className="text-2xl font-mono">{data?.value}</p>
    </div>
  );
}
```

### Advanced: Handle Errors

```typescript
function MyWidget({ config, data }: WidgetProps) {
  if (!data) {
    return <div className="p-4 text-gray-500">No data available</div>;
  }

  if (data.error) {
    return <div className="p-4 text-red-500">Error: {data.error}</div>;
  }

  return <div>{data.value}</div>;
}
```

See [Widget API](Widget-API) for full reference.
