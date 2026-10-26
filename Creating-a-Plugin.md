## Creating a Plugin

### Quick Start

The fastest way to start is to **copy an existing plugin** under `plugins/` (e.g. `plugins/ormi-randoms-datasources` or `plugins/ormi-std-widgets`), rename the package, and adjust its `export.ts`/`index.ts`.

> The `bun run create` scaffolder is currently non-functional (it points at a `scripts/create-package.js` that is not in the repo), so copy-and-rename is the supported path for now.

### Required Structure

```
plugins/ormi-my-plugin/
├── package.json
├── tsconfig.json
└── src/
    ├── index.ts      # Plugin class (hook registration)
    ├── export.ts     # Definitions export surface
    ├── widgets/
    ├── datasources/
    └── types.ts
```

### Minimal Contract

**1. Export definitions (`src/export.ts`)**

```typescript
import { MyWidgetDefinition } from "./widgets/my-widget";

export const widgetDefinitions = [MyWidgetDefinition()];
```

**2. Register hooks (`src/index.ts`)**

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

**3. Register the plugin**

The registry `apps/web/ormi-plugins.ts` is generated. Set `"ormi_plugin": true` in the plugin's `package.json`, add the plugin as a dependency of `apps/web`, then run `bun run plugin-init` (in `apps/web`).

### Local Development

```bash
bun install
bun dev
bun typecheck
bun test
```

### Constraints

**Naming**

- Package and runtime name must follow `ormi-*`.
- Filter IDs should be namespaced: `{plugin-name}-{feature}`.

**Structure**

- Keep plugin class in `index.ts`.
- Keep public definitions in `export.ts`.

**Hooks**

- Always return the mutated/updated array from filters.
- Prefer priorities `10-50` for standard plugin behavior (a convention, not enforced). `Number.MAX_SAFE_INTEGER` and `Infinity` run after everything else.
- Hook IDs must be unique.

**Datasources**

- Worker-backed datasources must implement lifecycle methods.
- Cleanup must happen in `shutdown()`.
- Worker shutdown is expected within 5 seconds.

### Production Checklist

- [ ] Definitions exported from `export.ts`
- [ ] `ormi_plugin: true` set, dependency added, `plugin-init` run
- [ ] Unique filter/action IDs
- [ ] Typecheck and tests passing
- [ ] Datasource cleanup verified

See [Plugin System](Plugin-System) for hook reference.
