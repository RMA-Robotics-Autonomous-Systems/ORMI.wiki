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
export function MyWidgetDefinition(): WidgetDefinition<{ title: string }> {
	return {
		id: "my-widget",
		name: "My Widget",
		description: "Example widget",
		titleProp: "title",
		schema: { type: "object", properties: { title: { type: "string" } } },
		uischema: { type: "VerticalLayout", elements: [{ scope: "#/properties/title" }] },
		data: { title: "Default" },
		Component: ({ title }) => <div>{title}</div>,
	};
}
```

### Special UI Elements

| Element       | Purpose                          | Usage                                                                                                          |
| ------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `TopicSelect` | Select topic with type filtering | `{ type: "TopicSelect", scope: "#/properties/topic", options: { dataRequirements: { accepts: ["number"] } } }` |
| `FrameSelect` | Select coordinate frame          | `{ type: "FrameSelect", scope: "#/properties/frameId" }`                                                       |

### Extensibility Hook

`extensibilityHook` allows post-registration mutation of the definition using `pluginsManager`.

```typescript
extensibilityHook: (definition, pluginsManager) => {
	return definition;
};
```

### Constraints

- `Component` props must match schema-backed settings shape.
- `titleProp` must point to an existing schema property.
- `data` should include sensible defaults for required fields.
- Definitions should remain serializable except for `Component` and optional `icon`.

See [Widget API Reference](Widget-API) for exact type signatures.
