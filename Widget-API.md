## Widget API

### WidgetDefinition

```typescript
interface WidgetDefinition<
	TSettings extends Record<string, unknown> = Record<string, unknown>,
> {
	id: string;
	name: string;
	description: string;
	icon?: JSX.Element;
	titleProp?: string;
	schema: JsonSchema;
	uischema: UISchemaElement;
	data: Partial<TSettings>;
	Component: React.FC<TSettings>;
	extensibilityHook?: (
		definition: WidgetDefinition<TSettings>,
		pluginsManager: PluginsManager,
	) => WidgetDefinition<TSettings>;
}
```

### Widget Instance Type

```typescript
interface Widget<
	TSettings extends Record<string, unknown> = Record<string, unknown>,
> {
	widget_id: string;
	box_id: string;
	title: string;
	settings: TSettings;
}
```

### Specialized JSON Forms Elements

```typescript
interface TopicSelectElement extends Omit<ControlElement, "type"> {
	type: "TopicSelect";
	options?: {
		dataRequirements?: {
			/** Webapp types this widget accepts (matched against topic.type). */
			accepts: string[];
			/**
			 * Raw datasource type names this widget accepts (matched directly
			 * against topic.rawType, e.g. "c2_msgs/msg/SwarmLog"). Use for
			 * topics that have no webapp type. A topic is compatible if its
			 * webapp type is in `accepts` OR its raw type is in `acceptsRaw`.
			 */
			acceptsRaw?: string[];
		};
	};
}

interface FrameSelectElement extends Omit<ControlElement, "type"> {
	type: "FrameSelect";
	options?: {
		placeholder?: string;
	};
}
```

### Contract Notes

- Widget `Component` receives resolved settings directly, not a `config` wrapper object.
- `data` is the initial/default settings object and may be partial.
- `extensibilityHook` should return the final definition object.

See [Creating a Widget](Creating-a-Widget) for implementation pattern.
