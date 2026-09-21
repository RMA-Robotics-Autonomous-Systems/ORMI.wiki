## Dashboard API

### State Atoms

```typescript
import {
	widgetsAtom,
	layoutsAtom,
	lockedAtom,
	datasourcesAtom,
} from "@workspace/ormi-core/dashboard";

// Read in components
const widgets = useAtomValue(widgetsAtom);
const locked = useAtomValue(lockedAtom);
```

| Atom              | Type                      | Purpose                     |
| ----------------- | ------------------------- | --------------------------- |
| `widgetsAtom`     | `Map<string, Widget>`     | Widget instances by box_id  |
| `layoutsAtom`     | `Record<string, unknown>` | Layout data keyed by engine |
| `lockedAtom`      | `boolean`                 | Dashboard lock state        |
| `datasourcesAtom` | `Map<string, Datasource>` | Datasource instances        |
| `hasChangedAtom`  | `boolean`                 | Unsaved changes indicator   |

### Actions Hook

```typescript
import { useDashboardActions } from "@workspace/ormi-core/dashboard";

const { addWidget, updateWidget, removeWidget, updateLayouts } =
	useDashboardActions();
```

| Action             | Signature                        | Purpose                    |
| ------------------ | -------------------------------- | -------------------------- |
| `getDefinition`    | `(widgetId) => WidgetDefinition` | Resolve widget definition  |
| `addWidget`        | `(def, settings) => void`        | Add widget instance        |
| `removeWidget`     | `(boxId) => void`                | Remove widget              |
| `updateWidget`     | `(boxId, settings) => void`      | Update widget settings     |
| `updateLayouts`    | `(layouts) => void`              | Update layout data         |
| `addDatasource`    | `(id, settings?) => void`        | Add datasource             |
| `removeDatasource` | `(id) => void`                   | Remove datasource          |
| `updateDatasource` | `(settings) => void`             | Update datasource settings |
| `toggleLock`       | `() => void`                     | Toggle lock state          |

### Shell Context

```typescript
const { dashboardType, hasChanged, save } = useDashboardShell();
const { widgetDefinitions, datasourceDefinitions, engineDefinitions } =
	useDashboardRegistry();
```

### Persistence Contract

```typescript
<DashboardShell
	dashboardType="FLEX"
	onLoad={async (setState) => {
		const state = await fetchState();
		setState({
			widgets: new Map(state.widgets),
			layouts: state.layouts,
			datasources: new Map(state.datasources),
			locked: false,
		});
	}}
	onSave={async (state) => {
		await persistState(state);
		return true;
	}}
>
	<DashboardEngine />
</DashboardShell>
```

### Provider stack

The workspace page wraps the engine in the providers that inject persistence
into core, outermost first:

```tsx
<DashboardShell dashboardType={…} loading={…} onLoad={…} onSave={…}>
	<TemplatesProvider onLoad={…} addTemplate={…} removeTemplate={…} updateTemplate={…}>
		<KnownDatasourcesProvider onLoad={loadKnownDatasources}>
			<GlobalDataSourcesProvider>
				<DashboardEngine />
			</GlobalDataSourcesProvider>
		</KnownDatasourcesProvider>
	</TemplatesProvider>
</DashboardShell>
```

`KnownDatasourcesProvider` supplies the add-datasource picker with the
configurations the operator already has in their other workspaces
(see [Datasource API Reference](Datasource-API#known-configurations-other-workspaces)).
It is **optional**: a plugin page that assembles its own shell simply omits
it, and the picker renders exactly as it does today.

See [Dashboard System](Dashboard-System) for engine registration.
