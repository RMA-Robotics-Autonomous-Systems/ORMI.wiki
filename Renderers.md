## Renderers

Renderers are **JSON Forms** components used to draw widget and datasource configuration controls. ORMI does not define its own renderer type — a renderer is a standard JSON Forms `JsonFormsRendererRegistryEntry`: a `{ tester, renderer }` pair where the `tester` decides (by rank) whether the `renderer` component handles a given control.

### How renderers are selected

Each form composes several renderer sets and lets JSON Forms pick the highest-ranked match per control. ORMI forms combine, in order:

1. `materialRenderers` / `shadcnRenderer` (the base controls, from `@workspace/ormi-jsonforms`),
2. `coreRenderer` (ORMI's built-in controls, from `@workspace/ormi-core/renderers`), and
3. anything plugins add through the `JSON_FORMS_RENDERER` hook.

The built-in core renderers are the topic, frame and datasource pickers and the map-layer selection:

```typescript
// @workspace/ormi-core/renderers
export const coreRenderer: JsonFormsRendererRegistryEntry[] = [
	{ tester: topicSelectTester, renderer: TopicSelectRenderer },
	{ tester: frameSelectTester, renderer: FrameSelectRenderer },
	{ tester: datasourceSelectTester, renderer: DatasourceSelectRenderer },
	{ tester: mapLayersSelectTester, renderer: MapLayersSelectRenderer },
];
```

### Map-layer selection (`mapLayersSelect`)

A property built with `mapLayersProperty({ title })`
(`@workspace/ormi-core/map-layers`) is an array of `MapLayerRef` carrying a
`mapLayersSelect` keyword (a keyword, never `format`, which AJV warns on).
`mapLayersSelectTester` matches the keyword at rank 20, above the array-list
renderer's 10, and draws the user's registered map servers as one group per
server, with a switch and an opacity slider per layer. The list is read from
`mapServersAtom` on `appStore` **when the dialog renders**, never baked into
the schema, so validation never depends on what is registered and a ref to a
removed server stays valid. Stale refs are kept and named in a "Not available"
group with a Remove; while the registry is loading, failed or absent, the
stored array is never written. The control is also exported as
`MapLayersSelectControl` for hosts without a JSON Forms dialog. See
[Map Layers](Map-Layers).

### Secret fields

A string property with `writeOnly: true` (standard JSON Schema) renders as a
masked input with a show/hide toggle and `autoComplete="new-password"`, in the
shadcn text control and text cell alike (`isSecretSchema` / `SecretInput`,
`packages/ormi-jsonforms/src/controls/secret-input.tsx`). Core marks the
secret leaves of map-server auth this way (`mapServerAuthProperty`); any other
credential field should do the same.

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

### Array fields

`shadcnRenderer` handles every array control with one renderer, the array list
(`arrayListTester`, rank 10, above material's array layout, array table and
enum array). Enum arrays with `uniqueItems` are excluded and keep material's
checkbox renderer.

- **Object items** render as cards. The card body is the item's full form
  (`options.detail`, or a generated layout) dispatched through
  `JsonFormsDispatch`, so a `TopicSelect`, a `Key` binding or a slider works in
  a row exactly as it does at the top level. An unlabelled `Group` detail is
  flattened, since the card already frames the row.
- **Scalar items** (`string`, `number`, `integer`, `boolean`) render as one
  full-width input per row.
- **Row heading**: `options.elementLabelProp` when declared, else the row's
  `name` / `label` / `title` unless it equals the schema `default`, else the
  bound topic (`/odom → pose.position.x`), else the singular of the array title
  plus the row number ("Series 2"). Never empty.
- **Errors** are attributed to rows. A row with errors states them in its
  heading by field title ("Topic missing", "Axis incomplete", "Line width
  invalid"), the heading of the list counts them ("2 incomplete"), and each
  control keeps its inline message. No aggregate AJV string is shown.

Inline messages under every shadcn control are short facts built from the
structured AJV error (`describeFieldError`, `@workspace/ormi-jsonforms`
`utils/field-errors.ts`), never AJV's own wording: "Required", "Must be at
least 0", "Must be a number", "Choose one of the options", "Must be a valid
URL". A keyword the mapper does not know reads "Invalid value". A control that
prints errors calls `useFieldErrorText({ path, schema, errors })`.
- **Remove** is immediate, with no confirmation: the configuration dialog's
  Cancel discards it. `options.disableRemove` hides it.
- **Reorder** (move up / move down) is on by default for object items, because
  list order is meaningful (a conditional status matches first to last, series
  and layers draw in order). `options.orderable: false` (or
  `showSortButtons: false`) turns it off; scalar items opt in with
  `orderable: true` or `showSortButtons: true`.
- **Add** is a labelled button under the list; the new row opens expanded, takes
  focus and is scrolled into view. `options.disableAdd` and `maxItems` hide it.

### Colour fields

A string control with `options.color: true` renders a swatch. An empty value is
a setting, not a gap: it renders as a dashed swatch labelled "Automatic" (never
as black) and stays empty until the operator picks a colour. A field with no
schema `default` that is not `required` offers a reset back to automatic. Use
this for colours the widget derives at runtime (chart series take one from the
topic); give the property a `default` instead when there is no automatic.

See [Creating a Custom Renderer](Creating-a-Custom-Renderer) for the component and tester, and [Renderers API](Renderers-API) for the reference. A real example lives in `plugins/ormi-foxglove/` (`url-with-button-renderer.tsx`).
