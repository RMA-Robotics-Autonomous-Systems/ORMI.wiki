## Renderers

Renderers are **JSON Forms** components used to draw widget and datasource configuration controls. ORMI does not define its own renderer type — a renderer is a standard JSON Forms `JsonFormsRendererRegistryEntry`: a `{ tester, renderer }` pair where the `tester` decides (by rank) whether the `renderer` component handles a given control.

### How renderers are selected

Each form composes several renderer sets and lets JSON Forms pick the highest-ranked match per control. ORMI forms combine, in order:

1. `materialRenderers` / `shadcnRenderer` (the base controls, from `@workspace/ormi-jsonforms`),
2. `coreRenderer` (ORMI's built-in controls, from `@workspace/ormi-core/renderers`), and
3. anything plugins add through the `JSON_FORMS_RENDERER` hook.

The built-in core renderers are the topic and frame pickers:

```typescript
// @workspace/ormi-core/renderers
export const coreRenderer: JsonFormsRendererRegistryEntry[] = [
	{ tester: topicSelectTester, renderer: TopicSelectRenderer },
	{ tester: frameSelectTester, renderer: FrameSelectRenderer },
];
```

### Adding a custom renderer

A plugin registers extra `{ tester, renderer }` entries on the `JSON_FORMS_RENDERER` hook. Selection is by the tester's rank — there is no `options.renderer` string id and no `RENDERERS_LIST` hook.

```typescript
import { Plugin, PluginsHooks } from "@workspace/ormi-plugins";
import type { JsonFormsRendererRegistryEntry } from "@jsonforms/core";
import MyRenderer, { myTester } from "./my-renderer";

export default class MyPlugin extends Plugin {
	constructor() {
		super();
		this.name = "My Plugin";

		this.addFilter(PluginsHooks.JSON_FORMS_RENDERER, {
			id: "my-renderer",
			priority: 10,
			filter: (renderers: JsonFormsRendererRegistryEntry[]) => {
				renderers.push({ tester: myTester, renderer: MyRenderer });
				return renderers;
			},
		});
	}
}
```

See [Creating a Custom Renderer](Creating-a-Custom-Renderer) for the component and tester, and [Renderers API](Renderers-API) for the reference. A real example lives in `plugins/ormi-foxglove/` (`url-with-button-renderer.tsx`).
