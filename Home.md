# ORMI Developer Documentation

Extension documentation for the ORMI dashboard framework.

## Extension Points

ORMI is extended through plugins that register:

- **Widgets** — Visualizations and controls
- **Datasources** — Data connectors (ROS2, WebSocket, REST)
- **Renderers** — JSON Forms renderer extensions
- **Layout Engines** — Dashboard layout systems
- **Map-server adapters** — Raster map-server types for the map-layer registry ([Map Layers](Map-Layers))

## Quick Start

For full installation and environment setup, follow the repository [README](../../../../README.md).

### Run ORMI

```bash
# Install dependencies
bun install

# Run dev server
bun run dev
```

Visit `http://localhost:3000` to test your extensions.

### Create a Plugin

Copy an existing plugin under `plugins/` (e.g. `ormi-std-widgets`) and rename it — see [Creating a Plugin](Creating-a-Plugin). (The `bun run create` scaffolder is currently non-functional.)

## Core Concepts

### Plugin System

Plugins register extensions via hooks:

```typescript
this.addFilter(PluginsHooks.WIDGETS_LIST, {
	id: "my-widgets",
	filter: (widgets) => [...widgets, MyWidgetDefinition()],
});
```

**Available Hooks:**

- `WIDGETS_LIST` — Register widgets
- `DATASOURCES_LIST` — Register datasources
- `JSON_FORMS_RENDERER` — Extend JSON Forms renderers
- `DASHBOARD_LAYOUTS_LIST` — Register layout engines

[→ Plugin System](Plugin-System)

### Widgets

React components with JSON Schema configuration:

```typescript
// Define the component at module scope and reference it (stable identity).
const MyWidget = ({ title }) => <div>{title}</div>;

export function MyWidgetDefinition() {
	return {
		id: "my-widget",
		name: "My Widget",
		schema: { /* JSON Schema */ },
		uischema: { /* UI Schema */ },
		Component: MyWidget,
	};
}
```

[→ Creating a Widget](Creating-a-Widget)

### Datasources

Web Worker-based data connectors:

```typescript
createDatasourceWorker((ctx) => ({
	async init(settings) {
		/* connect */
	},
	async listTopics() {
		return [
			/* topics */
		];
	},
	async subscribe(topic) {
		/* publish via ctx.publish() */
	},
	async shutdown() {
		/* cleanup */
	},
}));
```

[→ Datasources](Datasources)

### Dashboard System

Pluggable layout engines with Jotai state:

```typescript
// Read state
const widgets = useAtomValue(widgetsAtom);

// Mutate state
const { addWidget, updateWidget } = useDashboardActions();
```

[→ Dashboard System](Dashboard-System)

## Documentation Index

### Extension Guides

1. [Plugin System](Plugin-System) — Hook catalog and contracts
2. [Creating a Plugin](Creating-a-Plugin) — Scaffold and boilerplate
3. [Creating a Widget](Creating-a-Widget) — Widget definition contract
4. [Creating a Datasource](Creating-a-Datasource) — Worker-based datasources

### System Reference

5. [Dashboard System](Dashboard-System) — Layout engine contract
6. [Data Flow](Data-Flow) — Worker RPC protocol
7. [Widgets](Widgets) — Widget extension points
8. [Datasources](Datasources) — Datasource lifecycle
9. [Renderers](Renderers) — JSON Forms renderers
10. [Transforms](Transforms) — Coordinate systems
11. [Type System](Type-System) — Data type contracts

### API Reference

- [Plugin API](Plugin-API) — Plugin interface
- [Widget API](Widget-API) — Widget interface
- [Datasource API](Datasource-API) — Datasource interface
- [Dashboard API](Dashboard-API) — State atoms and actions
- [Renderers API](Renderers-API) — Renderer interface

## Technology Stack

- **Turborepo** — Monorepo orchestration
- **TypeScript** — Type safety
- **React** — UI framework
- **Jotai** — State management
- **JSON Forms** — Configuration UIs
- **Bun** — Runtime and package manager

## Repository Structure

```
apps/web/          Next.js application
packages/
  ormi-core/       Core framework
  ormi-plugins/    Plugin infrastructure
  ui/              Shared UI components
  utils/           Shared utilities
plugins/
  ormi-*/          Plugin implementations
```

## Help

- [Quick Reference](Quick-Reference) — Common patterns
- Example plugins in `plugins/` directory
- [Plugin System](Plugin-System) — Detailed hooks documentation
