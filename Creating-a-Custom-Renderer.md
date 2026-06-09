## Creating a Custom Renderer

Build a specialized JSON Forms control for widget or datasource configuration. A custom renderer is two things: a **component** (wrapped with `withJsonFormsControlProps`) and a **tester** (built with `rankWith`). You register the `{ tester, renderer }` pair on the `JSON_FORMS_RENDERER` hook.

### 1. Write the control component

Wrap the component with `withJsonFormsControlProps`. It receives JSON Forms `ControlProps` — notably `data` (current value), `handleChange(path, value)`, `path`, `label`, `id`, and `enabled`.

```typescript
"use client";
import { withJsonFormsControlProps } from "@jsonforms/react";
import { ControlProps, rankWith, and, scopeEndsWith } from "@jsonforms/core";
import { Label } from "@workspace/ui/components/label";
import { Input } from "@workspace/ui/components/input";

const MyRenderer = (props: ControlProps) => {
	const { data, handleChange, path, label, id, enabled } = props;
	return (
		<div className="space-y-2">
			<Label htmlFor={id}>{label}</Label>
			<Input
				id={id}
				value={(data as string) ?? ""}
				disabled={!enabled}
				onChange={(ev) => handleChange(path, ev.target.value)}
			/>
		</div>
	);
};

export default withJsonFormsControlProps(MyRenderer);
```

### 2. Write the tester

A tester returns a numeric rank for a given control; the highest rank wins. Build it with `rankWith` and JSON Forms predicates such as `scopeEndsWith`, `uiTypeIs`, `isControl`, combined with `and`/`or`.

```typescript
// matches a control whose scope ends in "url", with rank 100
export const myTester = rankWith(100, and(scopeEndsWith("url")));
```

### 3. Export the definition and register it

```typescript
// export.ts
import MyRenderer, { myTester } from "./my-renderer";

export const rendererDefinition = {
	tester: myTester,
	renderer: MyRenderer,
};
```

```typescript
// index.ts (inside the Plugin constructor)
import { Plugin, PluginsHooks } from "@workspace/ormi-plugins";
import type { JsonFormsRendererRegistryEntry } from "@jsonforms/core";
import { rendererDefinition } from "./export";

this.addFilter(PluginsHooks.JSON_FORMS_RENDERER, {
	id: "my-renderer",
	priority: 10,
	filter: (renderers: JsonFormsRendererRegistryEntry[]) => {
		renderers.push(rendererDefinition);
		return renderers;
	},
});
```

That's it — there is no `RendererDefinition` type, no `options.renderer` id, and no `RENDERERS_LIST` hook. JSON Forms applies your renderer to any control your tester out-ranks.

See `plugins/ormi-foxglove/src/url-with-button-renderer.tsx` for a complete real example, and [Renderers API](Renderers-API) for the reference.
