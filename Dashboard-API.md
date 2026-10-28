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
| `addWidget`        | `(def, settings) => string`      | Add widget instance, returns its box id |
| `removeWidget`     | `(boxId) => void`                | Remove widget              |
| `updateWidget`     | `(boxId, settings) => void`      | Update widget settings     |
| `updateLayouts`    | `(updater) => void`              | Update layouts via `updater(prev) => next` |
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

The registry is resolved during the shell's render, and it is re-resolved
whenever a filter is added to or removed from one of the hooks it reads
(`WIDGETS_LIST`, `WIDGET_LIST_WITH_DATASOURCE`, `AVAILABLE_DATASOURCES`,
`DATASOURCES_LIST`, `DASHBOARD_LAYOUTS_LIST`). That is what applies the
datasource gate `GlobalDataSourcesProvider` registers from inside the shell:
the first render offers the ungated list, and the gate's registration
re-renders the shell into the gated one before the operator can open the
picker. A plugin page still holds the shell's `loading` until its own
`WIDGETS_LIST` filter is in place, because the FLEX engine caches each panel's
element from the first render that resolves it. A plugin page that starts with
no datasource must also keep its panels past the gate, which returns `[]`
while no datasource is configured: a filter at `Infinity` priority appends the
panels the gate removed (`plugins/ormi-c2-control/src/page/page-panels.ts`),
and a page that places another plugin's widget captures its definition just
before the gate and restores it after
(`plugins/teodor-emi-extension/src/page/cockpit-panels.ts`).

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
