## Plugin API Reference

Plugins extend ORMI by registering **filters** and **actions** against named hooks. The `Plugin` base class and `PluginsHooks` enum are exported from `@workspace/ormi-plugins`.

### Plugin class

Subclass `Plugin` and register hooks in the constructor. Plugin metadata fields (`name`, `description`, `version`, `author`, `email`, `url`, `dependencies`) are assigned in the constructor.

```typescript
import { Plugin, PluginsHooks } from "@workspace/ormi-plugins";

export default class MyPlugin extends Plugin {
	constructor() {
		super();
		this.name = "My Plugin";
		this.description = "Adds widgets";
		this.version = "1.0.0";

		this.addFilter(PluginsHooks.WIDGETS_LIST, {
			id: "my-widgets",
			priority: 10,
			filter: (widgets) => {
				widgets.push(myWidgetDefinition);
				return widgets;
			},
		});
	}
}
```

The base class exposes only registration and getters:

```typescript
class Plugin {
	addFilter(hook: string | PluginsHooks, filter: PluginFilter): void;
	addAction(hook: string | PluginsHooks, action: PluginAction): void;
	protected initialize(): void; // override instead of constructor if preferred
	getName(): string;
	getDescription(): string;
	getVersion(): string;
	getAuthor(): string;
	getEmail(): string;
	getUrl(): string;
	getDependencies(): string[];
}
```

> `removeFilter`, `removeAction`, and `applyFilter` live on `PluginsManager`, not on `Plugin`.

### PluginFilter and PluginAction

Both require an `id` and a `priority` (lower priority runs first). Filters transform a value and return it; actions are fire-and-forget side effects.

```typescript
interface PluginFilter {
	id: string;
	priority: number; // required
	filter: (...args: any) => any;
}

interface PluginAction {
	id: string;
	priority: number; // required
	action: (...args: any) => void;
}
```

### PluginsHooks

The complete set of hooks (from `packages/ormi-plugins/src/plugins/plugins-types.ts`):

| Hook | Kind | Purpose |
| --- | --- | --- |
| `WIDGETS_LIST` | filter | Register widget definitions |
| `WIDGET_LIST_WITH_DATASOURCE` | filter | Widgets gated by an available datasource |
| `DATASOURCES_LIST` | filter | Register datasource definitions |
| `AVAILABLE_DATASOURCES` | filter | Currently available datasources |
| `AVAILABLE_TOPICS` | filter | All topics offered by datasources |
| `JSON_FORMS_RENDERER` | filter | Register JSON Forms `{ tester, renderer }` entries |
| `DASHBOARD_LAYOUTS_LIST` | filter | Register layout-engine definitions |
| `MAP_LOCAL_VISUALIZERS` | filter | Register local map visualizers |
| `MAP_LAYER_PROVIDERS` | filter | Register map-server adapters (`MapLayerProviderDefinition`); see [Map Layers](Map-Layers) |
| `TOPIC_PREVIEWS` | filter | Register live topic previews for the topics panel |
| `TOPIC_ROUTING_CLAIMS` | filter | Claim a topic type for one of a widget's `TopicSelect` slots |
| `TRANSFORM_TREE` | filter | Contribute to the TF transform tree |
| `AVAILABLE_REMOTE_CALLS` | filter | All remote calls across datasources |
| `REMOTE_CALL_DEFINITION` | filter | Schema for one remote call |
| `PAGES_LIST` | filter | Register full-page `PageDefinition`s |
| `PLUGIN_PROVIDER_BEFORE_CHILDREN` | filter | Inject providers before app children |
| `PLUGIN_PROVIDER_AFTER_CHILDREN` | filter | Inject providers after app children |
| `DATASOURCE_READY` | action | Emitted when a datasource finishes init |
| `DATASOURCE_DISPOSED` | action | Emitted when a datasource is disposed |

There is no `RENDERERS_LIST`, `TRANSFORMS_LIST`, or `MAP_VISUALIZERS_LIST` hook — use `JSON_FORMS_RENDERER`, `TRANSFORM_TREE`, and `MAP_LOCAL_VISUALIZERS` respectively.

### Registering an action

```typescript
this.addAction(PluginsHooks.DATASOURCE_READY, {
	id: "my-on-ready",
	priority: 10,
	action: (datasourceId: string) => {
		console.log("datasource ready:", datasourceId);
	},
});
```

### PluginsManager

The manager owns the merged hook registry across all plugins. Application/host code (not individual plugins) uses it. Its API:

```typescript
class PluginsManager {
	applyFilter<T>(hook: string | PluginsHooks, ...args: any): T;
	applyFilterAsync<T>(hook: string | PluginsHooks, ...args: any): Promise<T>;
	addFilter(hook: string | PluginsHooks, filter: PluginFilter): void;
	removeFilter(pluginFilterId: string): void;
	getFilterRevision(hook: string | PluginsHooks): number;
	subscribeFilters(listener: (hook: string | PluginsHooks) => void): () => void;
	doAction(hook: string | PluginsHooks, ...args: any): void;
	addAction(hook: string | PluginsHooks, action: PluginAction): void;
	removeAction(pluginActionId: string): void;
	WaitForActionToExist(actionName: string | PluginsHooks /* , … */): Promise<boolean>;
	WaitAndDoAction(/* … */): Promise<void>;
	getPlugins(): Map<string | PluginsHooks, Plugin>;
}
```

Access it from a component with `usePluginsManager()` (from `@workspace/ormi-plugins`):

```typescript
import { usePluginsManager, PluginsHooks } from "@workspace/ormi-plugins";

const pluginsManager = usePluginsManager();
const widgets = pluginsManager.applyFilter<WidgetDefinition[]>(
	PluginsHooks.WIDGETS_LIST,
	[],
);
```

`applyFilter` runs every registered filter for the hook in priority order, threading the value through each. There are no `getWidgets`/`getDatasources`/`loadPlugin` methods.

A filter is pulled, so a component that applies one **during render** does not
see a filter registered after that render (typically from an effect in one of
its children) until something re-renders it. Such a component reads through
`usePluginFilter`, naming the hooks its read depends on, including hooks
applied from inside those filters:

```typescript
import { usePluginFilter, PluginsHooks } from "@workspace/ormi-plugins";

// Module level, so the result keeps its identity between registrations.
const emptyWidgets = (): WidgetDefinition[] => [];
const WATCHED = [PluginsHooks.WIDGETS_LIST, PluginsHooks.AVAILABLE_DATASOURCES];

// Re-applied on add/remove on those hooks.
const widgets = usePluginFilter(PluginsHooks.WIDGETS_LIST, emptyWidgets, WATCHED);
```

`usePluginFiltersRevision(WATCHED)` alone re-renders the component, but under
the React Compiler a `pluginsManager.applyFilter` call in it is memoised on the
manager and keeps returning its first result; `usePluginFilter` reads through
`applyFilterAtRevision`, which is keyed on the revision
(`packages/ormi-plugins/src/plugins/__tests__/plugin-filter-compiled.test.ts`).

`getFilterRevision(hook)` grows on every post-construction `addFilter` /
`removeFilter` touching the hook (constructor registrations are revision 0),
and `subscribeFilters` calls its listener with the hook name after each such
change. A change on an unwatched hook does not re-render. `DashboardShell`
watches `DASHBOARD_REGISTRY_FILTER_HOOKS`
(`packages/ormi-core/src/dashboard/shell/registry-filter-hooks.ts`).

See the full source in `packages/ormi-plugins/` and a real registration in `plugins/ormi-std-widgets/src/index.ts`.
