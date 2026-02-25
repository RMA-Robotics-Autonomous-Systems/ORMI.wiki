## Plugin System

Orchestrate extensions to ORMI without modifying core code. Plugins inject widgets, datasources, renderers, and layout engines through a standardized hook system.

### Extension Contract

You extend ORMI by:

1. Creating a Plugin class that declares filter hooks
2. Exporting definitions from `export.ts`
3. Registering your plugin in `apps/web/ormi-plugins.ts`

### Available Hooks

| Hook                          | Purpose                             | Signature                                                                           |
| ----------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------- |
| `WIDGETS_LIST`                | Register widgets                    | `(widgets: WidgetDefinition[]) => WidgetDefinition[]`                               |
| `DATASOURCES_LIST`            | Register datasources                | `(datasources: DatasourceDefinition[]) => DatasourceDefinition[]`                   |
| `JSON_FORMS_RENDERER`         | Extend JSON Forms renderer registry | `(renderers: JsonFormsRendererRegistryEntry[]) => JsonFormsRendererRegistryEntry[]` |
| `DASHBOARD_LAYOUTS_LIST`      | Register dashboard layout engines   | `(engines: LayoutEngineDefinition[]) => LayoutEngineDefinition[]`                   |
| `WIDGET_LIST_WITH_DATASOURCE` | Filter widgets by active datasource | `(widgets: WidgetDefinition[], datasourceId: string) => WidgetDefinition[]`         |

### Datasource Runtime Hooks

| Hook                     | Purpose                                       | Signature                                                                                                            |
| ------------------------ | --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `AVAILABLE_TOPICS`       | Aggregate all topics from active datasources  | `(topics: DatasourceTopic[], filter?: DatasourceTopicFilter) => DatasourceTopic[] \| Promise<DatasourceTopic[]>`     |
| `AVAILABLE_DATASOURCES`  | List currently available datasource instances | `(ids: string[]) => string[]`                                                                                        |
| `DATASOURCE_READY`       | Notify datasource provider is ready           | Action: `(datasourceId: string) => void`                                                                             |
| `DATASOURCE_DISPOSED`    | Notify datasource provider is disposed        | Action: `(datasourceId: string) => void`                                                                             |
| `AVAILABLE_REMOTE_CALLS` | Aggregate remote calls                        | `(calls: RemoteCallDefinition[], filter?: RemoteCallFilter) => RemoteCallDefinition[]`                               |
| `REMOTE_CALL_DEFINITION` | Resolve one remote call definition            | `(definition: RemoteCallDefinition \| null, datasourceId: string, callName: string) => RemoteCallDefinition \| null` |

### Priority System

Filters execute in priority order (lower = earlier):

- **1-10**: Core system hooks
- **10-50**: Standard plugin hooks
- **50-100**: Extension/override hooks

### Plugin Structure

```
plugins/ormi-my-plugin/
├── src/
│   ├── index.ts        # Plugin class (filter registration)
│   ├── export.ts       # Definition exports
│   ├── widgets/        # Widget components
│   └── datasources/    # Datasource providers
└── package.json
```

### Minimal Plugin

```typescript
import { Plugin, PluginsHooks } from "@workspace/ormi-plugins";
import { widgetDefinitions } from "./export";

export default class MyPlugin extends Plugin {
	constructor() {
		super();
		this.name = "ormi-my-plugin";

		this.addFilter(PluginsHooks.WIDGETS_LIST, {
			id: "ormi-my-plugin-widgets",
			priority: 10,
			filter: (widgets) => {
				widgets.push(...widgetDefinitions);
				return widgets;
			},
		});
	}
}
```

### Constraints

**DO NOT:**

- Mutate core package code
- Register duplicate hook IDs
- Block the main thread (use workers for I/O)
- Access private APIs (use exported interfaces only)

**MUST:**

- Use `export.ts` for definitions
- Follow `ormi-*` naming convention
- Return modified arrays from filters
- Handle cleanup in datasource `shutdown()`

See [Plugin API Reference](Plugin-API) for complete hook documentation.

### Next Steps

- [Creating a Plugin](Creating-a-Plugin) — Step-by-step guide
- [Plugin API Reference](Plugin-API) — API documentation
