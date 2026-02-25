## Dashboard System

Pluggable layout engines for widget arrangement.

### Layout Engine Contract

Register custom layout engines via `DASHBOARD_LAYOUTS_LIST` hook:

```typescript
interface LayoutEngineDefinition {
	id: string; // "GRID", "FLEX", etc.
	name: string; // Display name
	layoutKey: string; // Key in layoutsAtom
	Component: React.FC; // Self-contained engine
}
```

### Built-in Engines

| Engine | ID     | Layout Key | Description                   |
| ------ | ------ | ---------- | ----------------------------- |
| Grid   | `GRID` | `grid`     | react-grid-layout             |
| Flex   | `FLEX` | `flex`     | flexlayout-react with popouts |

### State Contract

Engines read/write via atoms:

- `widgetsAtom`: Map<string, Widget>
- `layoutsAtom`: Record<string, unknown> (keyed by layoutKey)
- `lockedAtom`: boolean
- `datasourcesAtom`: Map<string, Datasource>

Engines use `useDashboardActions()` to mutate state:

- `addWidget(def, settings)`
- `removeWidget(boxId)`
- `updateWidget(boxId, settings)`
- `updateLayouts(layouts)`

### Register Custom Engine

```typescript
this.addFilter(PluginsHooks.DASHBOARD_LAYOUTS_LIST, {
	id: "my-engine",
	filter: (engines) => {
		engines.push(myEngineDefinition);
		return engines;
	},
});
```

See [Dashboard API](Dashboard-API) for atoms and actions reference.
