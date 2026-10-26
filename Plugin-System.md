## Plugin System

Orchestrate extensions to ORMI without modifying core code. Plugins inject widgets, datasources, renderers, and layout engines through a standardized hook system.

### Extension Contract

You extend ORMI by:

1. Creating a Plugin class that declares filter hooks
2. Exporting definitions from `export.ts`
3. Marking the package `"ormi_plugin": true`, adding it as a dependency of `apps/web`, and running `bun run plugin-init` (generates `apps/web/ormi-plugins.ts`; do not edit it by hand)

### Available Hooks

| Hook                          | Purpose                             | Signature                                                                           |
| ----------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------- |
| `WIDGETS_LIST`                | Register widgets                    | `(widgets: WidgetDefinition[]) => WidgetDefinition[]`                               |
| `DATASOURCES_LIST`            | Register datasources                | `(datasources: DatasourceDefinition[]) => DatasourceDefinition[]`                   |
| `JSON_FORMS_RENDERER`         | Extend JSON Forms renderer registry | `(renderers: JsonFormsRendererRegistryEntry[]) => JsonFormsRendererRegistryEntry[]` |
| `DASHBOARD_LAYOUTS_LIST`      | Register dashboard layout engines   | `(engines: LayoutEngineDefinition[]) => LayoutEngineDefinition[]`                   |
| `WIDGET_LIST_WITH_DATASOURCE` | Filter widgets by active datasource | `(widgets: WidgetDefinition[], datasourceId: string) => WidgetDefinition[]`         |
| `TOPIC_ROUTING_CLAIMS`        | Claim a topic type for a widget slot | `(claims: TopicClaim[]) => TopicClaim[]`                                            |
| `TOPIC_PREVIEWS`              | Preview a topic type on hover       | `(previews: Map<string, TopicPreviewConfig>) => Map<string, TopicPreviewConfig>`     |
| `MAP_LAYER_PROVIDERS`         | Register map-server adapters        | `(providers: MapLayerProviderDefinition[]) => MapLayerProviderDefinition[]`         |

### Topic Previews

`TOPIC_PREVIEWS` supplies the live preview the topics panel shows when an
operator hovers a topic. The filter receives a map from a webapp type name to a
`TopicPreviewConfig` (`@workspace/ormi-core/dashboard/topic-list`):

```typescript
this.addFilter(PluginsHooks.TOPIC_PREVIEWS, {
	id: "my-plugin-topic-previews",
	priority: 10,
	filter: (previews: TopicPreviewRegistry) => {
		previews.set("Image", {
			component: (topic) => <ImagePreview topic={topic} />,
			minHeight: "200px",
		});
		return previews;
	},
});
```

A preview mounts a real widget and therefore subscribes to the topic, so the
panel does not mount one until the pointer has rested on the row. The
`TOPIC_PREVIEW_FALLBACK` key is used for every type with no preview of its own —
it is what keeps an unrecognised message inspectable rather than silent. Lookup
is on the webapp `type` only, never `rawType`.

It is a hook rather than a registry core hands out because a preview is built
from a plugin's own widgets: core is handed them, it never imports them.

### Topic Routing Claims

`TOPIC_ROUTING_CLAIMS` is the whole of what topic-first routing decides from.
Routing is **claimed, never inferred**: nothing reads a widget's
`dataRequirements` to work out where a topic goes, so a type nothing claims
resolves to an explicit "no widget claims this type" rather than to whichever
widget happened to declare the narrowest `accepts` list.

```typescript
this.addFilter(PluginsHooks.TOPIC_ROUTING_CLAIMS, {
	id: "my-plugin-topic-routing-claims",
	priority: 10,
	filter: (claims: TopicRoutingClaims) => {
		claims.push(
			{
				type: "PointsCloud",
				widgetId: "scene-3d-widget",
				slot: "pointCloudLayers[].topic",
				role: "default",
			},
			{
				type: "Movement",
				widgetId: "teleop-widget",
				slot: "topic",
				role: "command",
			},
		);
		return claims;
	},
});
```

A claim has four fields plus an optional priority:

| Field      | Meaning                                                                                                                                                                 |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `type`     | A webapp type name (`DatasourceTopic.type`) **or** a raw schema name (`rawType`) — both are looked up, so a topic that only ever carries a `rawType` is routable. `"*"` for a fallback. |
| `widgetId` | The widget definition id. Register the claim from the plugin that ships the widget: it is the only one that can keep the id honest.                                       |
| `slot`     | Which `TopicSelect` the topic is written into: the settings dot path (`"topic"`, `"posePublisherConfig.goalTopic"`), or `"<arrayPath>[].<path>"` for an array-backed slot (`"topics[].topic"`). |
| `role`     | What the widget does with the type — see below.                                                                                                                          |
| `priority` | Ascending, default `0`. Orders claims of the same role for the same type.                                                                                                |

Roles:

- **`default`** — a topic click opens this widget without asking. The sole
  default for a type wins; several defaults tie unless one has a strictly lower
  `priority`, and a tie asks.
- **`alternative`** — a genuine destination that is never automatic. Use it when
  the `accepts` list is honest but does not mean the widget is what a topic of
  that type *wants*: the airspeed gauge really reads a `Movement`, but a
  `Movement` is usually a `/cmd_vel` and a dial shown for a command reads as a
  measurement. Being per type, the same slot can be the default for one type and
  an alternative for another.
- **`command`** — the widget publishes to the type. Offered on the topic row's
  own commanding affordance, never automatic, never mixed in with the viewers.
- **`fallback`** — a raw viewer. Claims `"*"`, is offered for every type, and is
  always listed last. Declare it: a slot with no `dataRequirements` is no longer
  treated as a universal raw viewer, because that inference quietly offered any
  widget whose author had simply not declared a type for every topic in the
  build.

A claim the registry cannot honour is **dropped with a console warning** rather
than honoured or thrown — plugins can be disabled, and a dashboard that crashes
because a claim outlived its widget is worse than one that asks. A claim is
dropped when it names a widget this build does not ship, a slot the widget does
not have, a publish slot without `role: "command"` (or a subscribing slot with
it), a `role: "secondary"` slot, or mismatches `"*"` against a non-fallback role.

Context outranks a claim in exactly one place: a topic that can join an already
open widget claiming its type joins it, whatever the defaults say. See
[Widget API](Widget-API) for the full precedence and for the `direction` / `role`
markers a slot must declare to be claimable.

### Map Layer Providers

`MAP_LAYER_PROVIDERS` registers **map-server adapters**: one server type each
(GeoServer, OGC WMS, TiTiler, XYZ ship in `plugins/ormi-map-servers`). An
adapter declares its settings schema, the auth kinds its server type supports,
how to discover a server's layers in the browser, and how to turn one layer
into a MapLibre raster source. Core owns the contract
(`MapLayerProviderDefinition`, `@workspace/ormi-core/map-layers/model`), the
user's server registry and every map's rendering; an adapter never sees a
credential and never renders anything.

```typescript
this.addFilter(PluginsHooks.MAP_LAYER_PROVIDERS, {
	id: "my-map-server-providers",
	priority: 10,
	filter: (providers) => {
		if (!providers.some((p) => p.id === myProvider.id)) providers.push(myProvider);
		return providers;
	},
});
```

The hook is not read during the dashboard shell's render. Its readers (the
`mapLayersSelect` dialog control, every map, the settings page) go through
`useMapLayerProviders`, which subscribes with `usePluginFiltersRevision`, so an
adapter registered late still appears. See [Map Layers](Map-Layers) for the
contract and [Map Layers API](Map-Layers-API) for the types.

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

Filters execute in priority order (lower = earlier). The bands below are a convention, not enforced:

- **1-10**: Core system hooks
- **10-50**: Standard plugin hooks
- **50-100**: Extension/override hooks

A filter that must run after everything else uses `Number.MAX_SAFE_INTEGER` (the dashboard's datasource gate does) or `Infinity` (a plugin page re-asserting its panels past that gate).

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
