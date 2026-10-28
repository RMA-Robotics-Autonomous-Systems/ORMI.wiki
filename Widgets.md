## Widgets

Extension contract for custom visualizations and controls.

### Widget Contract

A widget definition combines:

- `Component`: typed React component receiving resolved settings props
- `schema`: JSON Schema for settings validation
- `uischema`: JSON Forms layout for settings UI
- `data`: default/initial settings (partial)
- `titleProp` (optional): property used as widget title

### Minimal Definition

```typescript
// Stable, module-level component — referenced by the definition below.
const MyWidget = ({ title }: { title: string }) => <div>{title}</div>;

export function MyWidgetDefinition(): WidgetDefinition<{ title: string }> {
	return {
		id: "my-widget",
		name: "My Widget",
		description: "Example widget",
		titleProp: "title",
		schema: { type: "object", properties: { title: { type: "string" } } },
		uischema: { type: "VerticalLayout", elements: [{ scope: "#/properties/title" }] },
		data: { title: "Default" },
		Component: MyWidget,
	};
}
```

### Special UI Elements

| Element       | Purpose                          | Usage                                                                                                          |
| ------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `TopicSelect` | Select topic with type filtering | `{ type: "TopicSelect", scope: "#/properties/topic", options: { dataRequirements: { accepts: ["number"] } } }` |
| `FrameSelect` | Select coordinate frame          | `{ type: "FrameSelect", scope: "#/properties/frameId" }`                                                       |

#### Datasource pick-list

A setting that pins the widget to one configured datasource stores that
datasource's **instance id** (`datasource_<uuid>`). Declare it with
`datasourceSelectProperty` (`@workspace/utils`) instead of a bare string:

```typescript
import { datasourceSelectProperty } from "@workspace/utils";

properties: {
	datasource_id: datasourceSelectProperty({
		title: "C2 datasource",
		definitionIds: "c2-control-source", // omit to offer every datasource
		autoLabel: "Automatic (any C2 datasource)", // omit when a concrete datasource is required
	}),
}
```

The property stays a plain `type: "string"` carrying a `datasourceSelect`
marker; core's datasource-select control (`coreRenderer`) renders every marked
control as a pick-list of datasource titles with their type, at any depth
(array item details included). Behaviour an author can rely on:

- **The list is read when the dialog renders**, from the dashboard's
  configured datasources, so it is always the live one.
- **The stored value is unchanged**: the instance id, or `""` for the
  automatic option.
- **A stored id that no longer resolves is kept and named**, never cleared:
  "Missing datasource (<id>)" when nothing configured carries it,
  "Incompatible datasource (<title>)" when it names a datasource of a type the
  field does not accept. It stays selected until the operator picks another.
- **Validation never depends on what is configured**: there is no `oneOf` or
  `enum`, so a stale id never fails the dialog.

Never build a datasource list into the schema (from an `extensibilityHook` or
anywhere else at registry time): `DashboardShell` first resolves the registry
before `GlobalDataSourcesProvider`, its child, has registered
`AVAILABLE_DATASOURCES`, so such a list starts as a snapshot of an empty
dashboard (that is why every such pick-list used to open as a free-text box),
and a list in the schema makes validation depend on what happens to be
configured.

A `TopicSelect` shows its label and the picker only. What the slot accepts
(`dataRequirements.accepts` + `acceptsRaw`) is not drawn under the control; it
is the label's `title` ("Accepts: number"), one hover away.

#### Map layers

A map widget never declares its own raster sources. Raster overlays
(GeoServer, TiTiler, WMS, XYZ layers) come from the operator's map-server
registry, registered once on **Settings > Map servers**. The widget declares a
`mapLayers` setting with `mapLayersProperty` (`@workspace/ormi-core/map-layers`),
`[]` in `data` and never `required`:

```typescript
import { mapLayersProperty } from "@workspace/ormi-core/map-layers";

properties: {
	mapLayers: mapLayersProperty({ title: "Map layers" }),
}
```

Core's `mapLayersSelect` control (`coreRenderer`) renders it as the list of
registered servers and their layers, read from the live registry when the
dialog renders, with a switch and an opacity per layer. Each stored item is a
`MapLayerRef` (`{ serverKey, layerId, enabled, opacity }`); a ref to a removed
server or layer is kept and named, never cleared. On the map,
`useMapRasterLayers` resolves the refs, `RasterOverlayLayers` draws them as
declarative react-map-gl children under the first of
`beforeIds={[ORMI_STYLE_ANCHORS.overlay, <fallback>]}` the live map contains, and `MapLayersOverlay` lists them
with a centre-on-layer button (all from `@workspace/ormi-core/map-layers/map`).
The standard map and the C2 mission map both work this way; the old
per-widget `customLayers` (standard map) and `overlays` (C2) settings are gone
and are not read. See [Map Layers](Map-Layers).

#### Array fields

Every array property renders through one renderer, the array list
(`@workspace/ormi-jsonforms`, `layouts/array-list/`), whatever its items: a
card per row for object items, a compact input per row for scalar items. The
only exception is an enum array with `uniqueItems`, which is a multi-select and
renders as checkboxes. See [Renderers](Renderers#array-fields) for the options.
Two things to get right in a definition:

- **Name the array for its rows.** The array's `title` is the list heading and
  its singular is the row noun: `"Series"` gives "Add series", "No series." and
  "Series 2"; `"Point Cloud Layers"` gives "Add point cloud layer".
- **Give rows a name or a topic.** A row heading is the row's `name` / `label` /
  `title` (unless it still equals the schema `default`), else its bound topic,
  else "Series 2". A row with neither is told apart only by position. Where a
  different property identifies a row (a teleop axis), declare it with
  `options.elementLabelProp`.

#### Auto-selection

Both pickers bind themselves when there is only one possible answer, so a widget
with six topic slots does not cost six modal trips to configure.

- `TopicSelect` binds a topic when **exactly one** available topic is a **direct
  type match** for the slot's `dataRequirements` — its `topic.type` is in
  `accepts`, or its `topic.rawType` is in `acceptsRaw`. A _property_ match never
  auto-binds: an `Odometry` counts as compatible with a `number` slot through
  `pose.pose.position.x`, and binding that unattended would plot a number that
  is plausible and wrong. Property matches stay available in the picker. A slot declaring
  `direction: "publish"` never auto-binds either: the one matching topic would be
  wired into something that commands a robot, so the operator picks it.
- `FrameSelect` binds a frame when the settled transform tree offers exactly one.

The decision is taken **once per control**: `TopicSelect` decides on the first
non-empty available-topics list it sees, `FrameSelect` once the frame list has
stopped changing. It is never revisited — a second compatible topic appearing
later (a robot coming online) leaves the binding alone rather than re-binding
under the operator. A slot that already has a stored value, or that declares no
`dataRequirements`, is never auto-bound. An auto-bound value is marked
_Auto-selected_ and the operator can change it from the same control.

#### Buffer size is derived, never asked

Widgets declare how much history they need by passing `buffersSize` to
`LocalDataSourcesProvider` — a gauge passes `1`, a timeseries chart passes
`2000`. The topic picker does **not** ask the operator for a buffer size: the
widget knows whether it needs history and the operator has no basis to answer.

`LocalDataSourcesProvider` resolves the limit as
`topic.bufferSize || buffersSize`, so a value stored on the topic **overrides**
the widget. The picker therefore leaves `bufferSize` unset unless the widget
author asked for a per-slot override via `options.buffer` on the `TopicSelect`
element, which is honoured verbatim when it is a positive integer and ignored
otherwise. Leave `options.buffer` unset in almost every case.

### Unsupported Stored Configurations

A workspace is persisted as `{ widget_id, title, settings }` and outlives the build that created it. Two things can therefore be true of a saved widget that were not true when it was saved: the plugin providing its type can be gone, and the type can still be there with a schema that has moved on. Neither is an error — both are expected — and the project carries **no legacy shims**, so `WidgetHost` resolves each to an explicit **unsupported-configuration** state instead of crashing or degrading quietly.

The rule the state implements:

1. **Never crash.** A stale config is an expected state, not an exception.
2. **Never silently degrade.** A widget that drops an unreadable setting teaches the operator to distrust the dashboard.
3. **Name itself unsupported and require an action.** The tile says what is no longer supported and offers the way out.

The card names the widget and its stored `widget_id`, states that the settings are **kept as saved**, and offers **Remove**. It deliberately reuses the vocabulary of the unsupported-datasource card in the datasource dialog — dashed border, muted `PuzzleIcon`, named id — so an operator recognises the same state whether it is a widget or a datasource. It is not error vocabulary: no warning triangle, no stack trace.

**Failure mode 1 — definition missing.** No loaded plugin provides the stored `widget_id` (a dev-only plugin gated out of production, a retired widget, a workspace imported from another build). The dashboard resolver returns a reserved placeholder definition rather than `null`, and `isWidgetDefinitionMissing()` tests for it. Recoverable by enabling the plugin; otherwise remove the widget.

**Failure mode 2 — settings no longer satisfy the definition.** The widget type is registered, but the saved settings no longer match its `schema`. This is what a widget retirement or a schema change produces, and without the check the stale settings flow straight into the body, which then throws or — worse — renders a plausible wrong value. `findSettingsMismatches(schema, settings)` detects it and names each offending property, so the card can say _which_ setting no longer fits rather than just that something does.

The check is deliberately **shallow and conservative**, because a false positive hides a working panel from an operator. It runs three tests on top-level properties only:

| Check     | Reported when                                                                                       |
| --------- | --------------------------------------------------------------------------------------------------- |
| `missing` | A property in `schema.required` has no saved value **and** no schema `default` to stand in for one. |
| `type`    | A saved value contradicts every type the property declares (`integer` accepts only whole numbers).  |
| `enum`    | A saved primitive is outside the property's `enum` — the shape a retired option leaves behind.      |

Properties carrying `oneOf` / `anyOf` / `allOf` / `not` / `$ref` are skipped wholesale, as are nested objects and array items: their contracts are too subtle to judge without a full validator. Settings the schema no longer declares are **not** a mismatch — the widget simply stops reading them. A `null` value is exempt from the `type` and `enum` checks: it is how a control reports a cleared field, not a value the schema has outgrown.

**What this means for widget authors:** widening a schema (adding an optional property, adding an `enum` value) is invisible to saved configs. Narrowing it (adding a `required` property with no `default`, changing a property's `type`, dropping an `enum` value) makes every saved widget carrying the old shape render as unsupported until the operator reconfigures it. That is the intended, visible cost of a breaking schema change — pair it with a `default` when the change can be made non-breaking.

### Per-Widget Error Boundary

Every widget body is wrapped in its own error boundary by the dashboard host. A widget that throws (render or lifecycle) shows a localized fallback with a manual **Retry** — it does not crash the rest of the dashboard. The boundary resets automatically when the widget id changes, so a transient throw (e.g. data briefly absent before a datasource is ready) clears once inputs change. You don't add the boundary yourself; just be aware a throw is contained, not fatal.

The fallback leads with the **widget's identity and what the operator can do** ("_<title>_ stopped rendering. Its settings are unchanged. Retry…"), not with the raw JavaScript message — an operator can act on the first and not on a `TypeError`. The message stays available behind a **Technical details** disclosure for whoever is writing the bug report, and the full error plus component stack still goes to the console. This is the one widget state that keeps error vocabulary (warning icon, destructive accent): unlike an unsupported configuration, it is a failure of the widget itself, not a judgement about the stored settings.

### Datasource Health and Offline Gating

Widgets mount immediately, before their datasources connect, so a data-display widget must say something useful when its datasource is `connecting` or `offline` instead of rendering a misleading empty/zero value.

`useLocalDataSource()` exposes datasource health alongside the buffered sources:

- `health` — aggregate worst-case across the provider's topics (`offline` if any topic is offline, else `connecting` if any is connecting, else `online`).
- `getTopicHealth(topic)` — health of a single topic's datasource.

Health is one of `connecting | online | offline`.

**The standard pattern:** single-topic value/status display widgets wrap their body in `<DatasourceGate>` (from `@workspace/ui/components/datasource-gate`), which renders the body only while `online` and otherwise shows a clear offline/connecting card:

```typescript
import { useLocalDataSource } from "@workspace/ormi-core/datasources";
import { DatasourceGate } from "@workspace/ui/components/datasource-gate";

function StatusBody(props: { topic: SelectedTopic }) {
	const { sources, health } = useLocalDataSource();
	const value = /* read latest from sources */;

	return (
		<DatasourceGate health={health} title={props.topic.source.title}>
			{/* widget body — only rendered while online */}
		</DatasourceGate>
	);
}
```

**When NOT to blank the whole widget:**

- **Multi-topic** widgets degrade **per series** via `getTopicHealth(topic)` (mark that one series offline: the timeseries chart appends `(offline)` to that series' legend label) rather than gating the entire widget on the aggregate `health`.
- **Control / publisher** widgets and **history / last-known-value** widgets should **not** blank on offline — they keep showing their buffered data or stay interactive.

### Colours and Theming

Widgets, datasources and core components colour themselves through the theme tokens in `packages/ui/src/styles/globals.css`, never through Tailwind palette classes (`text-green-600`, `bg-amber-500/10`, `dark:text-red-300`). A token follows light/dark and every runtime theme preset (`apps/web/themes/*.css`); a palette class follows neither, so it needs no `dark:` twin either.

| Role                   | Tokens                                                                     |
| ---------------------- | -------------------------------------------------------------------------- |
| Surfaces and text      | `background`, `foreground`, `card`, `popover`, `muted`, `muted-foreground` |
| Chrome                 | `border`, `ring`, `primary`, `secondary`, `accent`                         |
| Status                 | `success`, `info`, `warning`, `destructive` (each with a `-foreground`)    |
| Warning as text / icon | `warning-text`                                                             |
| Categorical            | `chart-1` … `chart-5`                                                      |

- **Soft status tint**: `bg-success/15 text-success`, `bg-info/15 text-info`. `warning` is a pale fill and unreadable as text on a light surface: warning-coloured text and icons use `text-warning-text`, never `text-warning`. Dark `destructive` is dim as text, so a destructive tint keeps `text-foreground` and lets an icon carry the colour.
- **Solid destructive fill**: `bg-destructive text-white` (`destructive-foreground` equals `destructive` in light mode).
- **Command affordance**: the "command a robot" (publish) marker uses the warning tokens by decision, so a preset recolours it together with every other warning. It stays visually distinct from the neutral display affordance.
- **Canvas, WebGL, Three.js, SVG attributes, chart libraries** cannot read a class. Read the tokens through `useThemeColors` from `@workspace/ui/hooks/use-theme-colors`, which resolves CSS variables to `#rrggbb` / `rgba(...)` and re-renders on both a light/dark toggle and a preset change:

```typescript
import { useThemeColors } from "@workspace/ui/hooks/use-theme-colors";

const colors = useThemeColors({
	bg: "--card",
	text: "--foreground",
	grid: "--border",
});
// Values are "" on the server and during hydration: apply a fallback where it matters.
ctx.fillStyle = colors.bg || "#ffffff";
```

Inline styles read the raw variable, `var(--destructive)`, never `var(--color-destructive)` (the `--color-*` aliases are not emitted at runtime).

**Exception: data-encoding colours stay fixed.** A colour that carries data meaning (axis colours, per-series colours, recorded vs replayed) is part of the data, not the chrome, and does not change with the theme.

#### Preset token contract

A preset is plain CSS injected at runtime into `<style id="dynamic-theme-preset">`, after the app stylesheet and outside any layer. It never passes through Tailwind, so beyond the colours above it can only change what is exposed as a runtime variable. These are those variables, declared with their defaults on `:root` in `globals.css` (the comment block there is the reference). A preset writes them on `:root` / `.dark`, never on a descendant: some tokens are derived from others where they are declared, and an override set lower in the tree does not reach the derived value.

| Token                    | Default                                       | Controls                                                                                                                |
| ------------------------ | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `--font-body`            | Inter (`--font-inter`), then the system stack | Body text, Tailwind `font-sans`, canvas chart labels                                                                    |
| `--font-display`         | unset: headings inherit                       | h1 to h4, card/dialog/sheet titles, Tailwind `font-heading` (falls back to `--font-body`)                               |
| `--font-code`            | Tailwind's monospace stack                    | Tailwind `font-mono`                                                                                                    |
| `--heading-weight`       | unset: inherits                               | `font-weight` of h1 to h4 (`--title-weight` wins on dialog, sheet and alert-dialog titles, which are h2s)                    |
| `--title-weight`         | `600`                                         | `font-weight` of card, dialog, sheet and alert-dialog titles. `400` for a single-weight display face, or bold is synthesised |
| `--heading-tracking`     | unset: inherits (`normal` at the root)        | `letter-spacing` of headings and title slots                                                                            |
| `--heading-transform`    | unset: inherits (`none` at the root)          | `text-transform` of headings and title slots                                                                            |
| `--font-label`           | unset: inherits (the body face)               | `font-family` of panel tab titles, table heads (and their sort buttons), badges                                             |
| `--label-weight`         | unset: each keeps its own `500`               | `font-weight` of panel tab titles, table heads, badges                                                                  |
| `--label-tracking`       | unset: inherits                               | `letter-spacing` of panel tab titles, table heads, badges                                                               |
| `--label-transform`      | unset: inherits                               | `text-transform` of panel tab titles, table heads, badges                                                               |
| `--tab-title-color`      | `var(--muted-foreground)`                     | Titles of inactive panel tabs                                                                                           |
| `--tab-title-active-color` | `var(--foreground)`                         | Title of the active tab, which is the panel's title. A dark cockpit mutes both                                          |
| `--display-text-shadow`  | unset: inherits (`none` at the root)          | `text-shadow` of display type only: h1 to h4, card/dialog/sheet/alert-dialog titles, panel tab titles. Never body text, fields or a panel body. Still, never animated |
| `--radius`               | `0.5rem`                                      | Base radius. Every Tailwind step (bare `rounded`, `rounded-xs` to `4xl`) is a multiple of it, so `0` squares them all       |
| `--radius-pill`          | `rounded-full`'s value                        | Switch track and thumb, slider track and thumb, progress bar. `0` squares them; radios and avatars stay round               |
| `--corner-shape`         | `round`                                       | CSS `corner-shape` of every token radius (`rounded-*` utilities, panels, tabs, strip controls, navbar). `bevel` cuts chamfers; borders, elevation, focus rings and clipping follow. `rounded-full` / `rounded-[50%]` stay round. No support (Firefox): round |
| `--border-width`         | `1px`                                         | Bare `border`, `border-x/y/t/r/b/l`, `divide-*`, panel strip controls, splitter lines. `border-2` etc. keep their width |
| `--elevation-xs` … `2xl` | Tailwind's own shadow values                  | `shadow-xs` … `shadow-2xl` (bare `shadow` = `sm`)                                                                       |
| `--elevation-field`      | `var(--elevation-xs)`                         | Inputs, textareas, select triggers (`shadow-field`). An inset shadow presses fields in                                  |
| `--elevation-overlay`    | `var(--elevation-md)`                         | Popovers, menus, select lists, hover cards, dialogs, sheets (`shadow-overlay`)                                          |
| `--elevation-pressed`    | `var(--elevation-xs)`                         | A shadowed button while pressed, an outline toggle while on (`shadow-pressed`)                                          |
| `--pressed-offset`       | `0px`                                         | How far that pressed face moves right and down (`translate`), into its shadow                                               |
| `--elevation-well`       | `0 0 #0000`                                   | Tabs list, slider track, a flat toggle or toggle-group item while on (`shadow-well`)                                    |
| `--elevation-thumb`      | `0 0 #0000`                                   | Switch thumb (`shadow-thumb`). The slider thumb is `shadow-sm` and follows the scale                                    |
| `--surface-border-color` | `var(--border)`                               | Border colour of cards, popovers, menus, select lists, hover cards, dialogs, sheets (`border-surface-border`)           |
| `--field-border-color`   | `var(--input)`                                | Border colour of inputs, textareas, select triggers, checkboxes, radios, outline buttons and toggles                    |
| `--field-background`     | transparent; `--input` at 30% in dark         | Fill of inputs, textareas, select triggers, checkboxes, radios (`bg-field`)                                             |
| `--action-border-color`  | `transparent`                                 | Edge of filled buttons (default, secondary, destructive), `--border-width` wide. An inset outline: no size change           |
| `--motion-duration`      | `120ms`                                       | The motion knob: the fast step. Every other step derives from it. App-wide: no preset sets any motion row            |
| `--motion-fast`          | `var(--motion-duration)`                      | Presses, toggles, hovers, focus rings; bare `transition*` utilities and panel chrome transitions                        |
| `--motion-base`          | 1.5 × `--motion-duration` (180ms)             | Overlays entering (dialog, sheet, popover, menus, select list, hover card, tooltip), tab changes, accordions            |
| `--motion-layout`        | 1.8 × `--motion-duration` (216ms)             | Panel and layout motion                                                                                                 |
| `--motion-exit`          | derived: 0.75 × `--motion-base`               | Overlays leaving, so a close is quicker than an open. Set the base, not this                                            |
| `--motion-ease`          | `cubic-bezier(0.2, 0, 0, 1)`                  | Transitions and exits: a decisive ease-out. Tailwind's default timing function                                          |
| `--motion-ease-emphasis` | `cubic-bezier(0.16, 1.1, 0.3, 1)`             | Overlays entering. A second y control point above 1 overshoots; sheets never do                                         |
| `--motion-distance`      | `4px`                                         | How far an anchored overlay travels in from the side it opens on                                                        |
| `--motion-scale`         | `0.98`                                        | The scale an overlay enters from and leaves to. `1` turns the zoom off                                                  |
| `--press-scale`          | `0.98`                                        | The scale a button or toggle takes while held (`scale`, no layout change). `1` turns the give off; 1 under reduced motion |
| `--surface-texture`      | `none`                                        | A `background-image` behind the whole page, fixed. Shows in the gutters; panels keep a solid background                 |
| `--content-surface`      | `transparent`                                 | Fill of page-level content with no panel around it: the workspace list table, the plugins list (`bg-content-surface`)   |
| `--frame-gutter`         | `6px`                                         | Space between panels, the panel area's outer margin, and the navbar's horizontal inset                                  |
| `--frame-outline`        | `0px`                                         | A border around the whole panel area                                                                                    |
| `--panel-radius`         | `var(--radius)`                               | Panel corner radius                                                                                                     |
| `--panel-border-width`   | `1px`                                         | Panel border, tab strip baseline, navbar bottom edge                                                                    |
| `--panel-border-color`   | `var(--border)`                               | Colour of those, and of `--frame-outline`                                                                               |
| `--panel-elevation`      | `var(--elevation-sm)`                         | Panel shadow, and the navbar's unless `--navbar-elevation` is set. An inset part paints under the content               |
| `--panel-inner-shadow`   | `0 0 #0000`                                   | An inset shadow painted over the panel content (a layer that takes no pointer events): the moulded rim and shade        |
| `--panel-background`     | `var(--card)`                                 | Panel body and the active tab, which joins it                                                                           |
| `--tabstrip-background`  | `transparent` (the panel shows through)       | The strip behind inactive tabs                                                                                          |
| `--splitter-line`        | `transparent`                                 | A line in the middle of the gutter between two panels                                                                   |
| `--tabstrip-inset`       | `3px`                                         | Space between the tabs and the panel's inner edge (top and sides). `0` puts the active tab flush (tiled)                    |
| `--radius-inner`         | derived, not set by presets                   | Tab buttons and strip controls: panel radius minus border minus `--tabstrip-inset`, so the corners are concentric           |
| `--scene-grid-line`      | `--border` mixed into the panel background    | Minor lines of the 3D viewers' ground grid. Mixed against an opaque colour: Three.js drops alpha                         |
| `--scene-grid-section`   | `--muted-foreground` at 45% over the panel    | Major (section) lines of that grid                                                                                      |
| `--scene-background`     | `transparent` (the panel shows through)       | What the 3D viewers clear to. Translucent is mixed over `--panel-background`; fully transparent stays transparent       |
| `--navbar-background`    | `transparent` (the page shows through)        | The navbar's fill                                                                                                       |
| `--navbar-elevation`     | `var(--panel-elevation)`                      | The navbar's shadow. Its inset parts show: the bar's content does not cover them                                        |
| `--navbar-radius`        | `0px`                                         | The navbar's corner radius                                                                                              |
| `--navbar-inset`         | `0px`                                         | Space between the navbar and the viewport's top, left and right edges. Above 0 the bar is a panel of its own            |

**Bundled faces.** Robots run in the field without internet, so a preset never imports a web font: it names one of the faces the app ships (`apps/web/app/layout.tsx`, files in `apps/web/assets/fonts`, OFL licences beside them) in `--font-body`, `--font-display` or `--font-code`. Only Inter is preloaded; any other face is downloaded from the app itself the first time text is set in it, so a face no preset names costs nothing but its `@font-face` rule.

| Variable                | Face                             | For                                  |
| ----------------------- | -------------------------------- | ------------------------------------ |
| `--font-inter`          | Inter, variable                  | The default body face                |
| `--font-calsans`        | Cal Sans SemiBold                | Display                              |
| `--font-jetbrains-mono` | JetBrains Mono, variable 100-800 | Terminal, tactical, `--font-code`    |
| `--font-space-grotesk`  | Space Grotesk, variable 300-700  | Grotesk (brutalism)                  |
| `--font-chakra-petch`   | Chakra Petch 400, 500, 600, 700  | Squared techno (cyberpunk)           |
| `--font-nunito-sans`    | Nunito Sans, variable 200-1000   | Humanist sans (Nordic)               |
| `--font-righteous`      | Righteous 400                    | Geometric display (Memphis)          |

Each variable is the face followed by a fallback; end the stack with a generic family anyway, `--font-code: var(--font-jetbrains-mono), monospace`. Latin subset only.

Rules a preset author has to know:

- **Tokens only.** A preset has no selector besides `:root` and `.dark` (`apps/web/__tests__/theme-presets.test.ts` fails otherwise). Something a movement needs that no token reaches is a missing token: add it to `globals.css` with a default that reproduces the stock look.
- **Lengths** (`--border-width`, `--frame-gutter`, `--frame-outline`, `--panel-radius`, `--panel-border-width`, `--navbar-radius`, `--navbar-inset`, `--tabstrip-inset`, `--pressed-offset`) are registered as `<length>`, so `0` and `0px` both work. **Durations** are not: write `0ms`, never `0`.
- **A token that has a dark default** (`--field-background`) is overridden in both modes by a preset's `:root`: the preset comes later and ties on specificity. Restate it in `.dark` when the two modes need different values.
- **`--elevation-*` never takes `none`.** Tailwind composes them with the focus ring into one `box-shadow` list, and `none` inside a list invalidates the whole property, focus ring included. Use `0 0 #0000`. `--panel-elevation`, `--navbar-elevation` and `--panel-inner-shadow` are used on their own, so `none` is fine there. Shadow colour utilities (`shadow-red-500`) do not tint the routed scale.
- **Motion is not a preset's.** Every theme moves the same way, at the defaults: a preset declares none of the `--motion-*` tokens nor `--press-scale`, in either mode (`apps/web/__tests__/theme-motion.test.ts` fails otherwise). The one thing that changes them is `prefers-reduced-motion: reduce`, which forces every duration step (`--motion-duration`, `-fast`, `-base`, `-layout`, `-exit`) to `0ms` and `--press-scale` to `1`.
- **Motion is the UI's, never the data's.** The tokens time the UI's own state changes: presses, toggles, overlays, tabs, accordions. A reading, a value or a live badge changes instantly and is never tweened; nothing loops; every transition is CSS, so a second click interrupts it and never waits. Keep every step at or under 300ms (`apps/web/__tests__/theme-motion.test.ts`). Overlays get their shape from the `motion-pop` utility and their timing from `animate-in` / `animate-out`, which read the tokens; an explicit `duration-*` / `ease-*` on an element opts it out of the shared rhythm and out of reduced motion, so use `duration-(--motion-base)` instead of a number. Built on the tokens: `motion-page-in` (a document page entering; never on anything that wraps live widgets), `motion-collapse` (`CollapsibleContent animated`, opt-in), `nav-current` (the navbar's active-page underline, on `aria-current`), and the sliding active indicator of `TabsList` and a single-select `ToggleGroup`. `Progress` does not animate unless the caller passes `animated`. Motion driven from JavaScript (dnd-kit) reads the tokens through `useMotionTiming` (`@workspace/ui/hooks/use-motion-timing`).
- **Corners and display type are tokens too.** `--corner-shape` changes how every token radius is drawn, never where: set the radii to something a chamfer can be seen at (Punk Runner: `--radius: 6px`, `--panel-radius: 8px`), and never cut corners with `clip-path`, which clips the shadows and the focus ring. `--display-text-shadow` dresses titles only; a chromatic aberration is two copies offset in `em` (so it scales with the title) in two hues at partial alpha, with the glyph itself unchanged, so the colour floor is still the text's own.
- **Order and default.** The picker lists presets in the key order of `apps/web/themes/themes.json` (unlisted presets follow, by file name). A fresh browser opens on Nortern (`defaultThemeId` in `apps/web/app/layout.tsx`).
- **Explicit utilities win over typography tokens.** The heading and label tokens are applied in `@layer base`, so a component that says `uppercase` or `tracking-tight` keeps it.

**Floating or tiled panels.** The two layouts fall out of the frame values; nothing branches on a mode. The gutter is split in two halves (one around the panel area, one around each panel) and the splitters lie over the seam between panels instead of taking room, so edges line up for any gutter, including zero.

```css
/* Floating (the default): gutter > 0, a border and a shadow per panel. */
:root {
	--frame-gutter: 6px;
}

/* Tiled: panels share single lines, like a table. */
:root {
	--frame-gutter: 0;
	--panel-radius: 0;
	--panel-border-width: 0;
	--panel-elevation: none;
	--splitter-line: var(--border);
	--frame-outline: 1px;
	/* With no borders, the strip colour is what separates tabs from content. */
	--tabstrip-background: var(--muted);
}
```

**Moulded panels and a floating navbar.** A panel's own inset shadow is painted under its tab strip and widget, which are opaque, so an inset part of `--panel-elevation` never shows. `--panel-inner-shadow` is drawn by a layer over the panel (`.flexlayout__tabset::after` in ormi-core's `flex-layout-theme.css`): above the widget, below FlexLayout's splitters, drag outlines, drawers and menus, and transparent to the pointer. Each widget is its own stacking context (`isolation: isolate` on `.flexlayout__tab`), so a widget's own `z-index` cannot rise above the layer or above a drawer. The navbar becomes a panel of its own when `--navbar-inset` is above 0: a margin on the top and sides, the panel border on every side, and inline padding reduced by the inset, so its content stays on the panel edge while the inset plus the border fits in the gutter. At `--navbar-inset: var(--frame-gutter)` the bar's edges are the panels' edges. Every page under the bar gives it the extra height: the workspace dashboard by itself (the body is a flex column), a plugin page's dashboard by subtracting `--navbar-inset` along with the bar's `3rem`. The body is `display: flow-root`, so the bar's top margin stays inside it instead of collapsing through and pushing a full-height page down by the inset.

```css
:root {
	/* The lifted part around the panel, the rim and shade over its content. */
	--panel-elevation: 2px 3px 7px -2px oklch(0.45 0.08 285 / 0.22);
	--panel-inner-shadow:
		inset -2px -3px 5px oklch(0.45 0.08 285 / 0.12),
		inset 2px 2px 3px oklch(1 0 0 / 0.4);
	/* A floating navbar, aligned with the panels. */
	--navbar-inset: var(--frame-gutter);
	--navbar-radius: var(--panel-radius);
	--navbar-background: var(--card);
}
```

#### Panel motion

When the FlexLayout dashboard's layout changes (a widget routed in from a topic click or added from the catalogue, a split, a panel closed, maximise and restore, a tab dragged to another tabset), every panel that moved or resized plays from where it was to where it is, over `--motion-layout` with `--motion-ease`. It applies to every FlexLayout surface: workspaces and the plugin pages (C2 mission control, EMI cockpit), which render the same engine. Code: `panel-motion.ts` (pure plan and geometry, unit-tested), `panel-motion-controller.ts` (the DOM half) and `hooks/usePanelMotion.tsx` in ormi-core's `dashboard/components/flex-layout/`.

- **FLIP on the real elements, never the View Transitions API.** A view transition snapshots the page and freezes every canvas and live value for its length. Here the panels themselves move, so a 3D scene, a map or a chart keeps rendering throughout.
- **Only `transform`, `opacity` and `clip-path` are animated, never `width` / `height`.** A widget is laid out once, at its final size. A panel that grows is revealed by a clip on its trailing edges; its top-left corner (where the title is) carries it, by a translate. A panel that shrinks takes its new size at once and starts inside its old rect, as close to its new place as that rect allows: a panel restored from maximise, or pushed aside by a split, snaps into its slot where it already is (the panels reappearing around it arrive), and only a panel that also moves away slides, from the nearest point of where it was. It never starts at its old top-left corner, which drew a restored panel small at the top-left of the dashboard and flew it across every other panel to its slot. Content is never scaled out of shape; the only scale is the arrival one (a new panel fades in from about 0.96, anchored on the edge it split from).
- **A splitter never animates.** Splitter drags commit `ADJUST_WEIGHTS`, which is not a motion action, so a panel always lands where it was dropped. A window resize ends any running motion and starts none, and so does any pointer press inside the dashboard.
- **Interruptible.** A change during a motion starts from where each panel is on screen at that instant.
- **Off means off.** At `0ms` (everyone under `prefers-reduced-motion: reduce`) nothing is measured or animated: the cost of a layout change is one computed-style read.
- **It never feeds FlexLayout a moving rect.** FlexLayout measures its tabsets with `getBoundingClientRect` in layout effects and positions every widget from the result, so any FlexLayout re-render during a motion detaches the animations for the length of that commit and reattaches them before paint. The first frame after the change is held at the start pose (that frame is the widgets' own reflow, 150 ms for a maximised 3D scene on a dev build), so the motion is seen in full.
- **Stacking.** While a panel moves, its container is lifted above its content with a see-through body (`.ormi-panel-motion` in `flex-layout-theme.css`), because a transform would otherwise trap the `--panel-inner-shadow` layer under the widget. Rows stop clipping for the same length of time, so a panel translated out of its row keeps its frame. FlexLayout raises a maximised panel's widget itself (an inline `z-index: 10`), so the maximised panel's lift and its inner-light layer at rest both clear it by one (`z-index: 11`); otherwise the frame's rim drops out for the whole maximise and pops back on the last frame.
- **Adding a widget never remounts the others.** A new widget is added to the FlexLayout model on screen with an action (`addTabsToModel`, `flex-layout/live-placement.ts`), and locking the dashboard updates the same model. The model is never rebuilt from JSON for either: FlexLayout renders a tab only once its node has a measured size, so a replaced model drops every panel for one render and every widget mounts again, which restarts a video stream each time an unrelated widget is added.

#### Tab strip indicator

When the selected tab of a FlexLayout tabset changes, the active-tab shape (the folder tab cut from the panel) slides from the old tab to the new one over `--motion-base` with `--motion-ease`, instead of one tab going dark and another lighting up. Code: `tab-indicator.ts` (pure plan and matrix read-back, unit-tested) and `tab-indicator-motion.ts` (the DOM half), wired through `hooks/usePanelMotion.tsx`.

- **At rest nothing is measured.** The selected button draws the folder shape itself (`.flexlayout__tab_button--selected`), so the join to the panel never depends on a measurement. Only while the selection changes does the tab container carry `data-ormi-tab-slide`: its `::before` draws the same shape (`--tab-active-background`, `--panel-border-color`, `--radius-inner`), parked on the new tab, and is played from the old one by `transform` alone (`translateX` + `scaleX`). The baseline gap under the active tab slides with it.
- **Only a click slides.** It starts from FlexLayout's `SELECT_TAB`. A tab drag is an HTML5 drag, which never selects by click; a `dragstart`, a press on a splitter or any layout change ends a running slide at once.
- **Interruptible.** A second click starts from where the shape is on screen.
- **Tab buttons fade colour and focus ring only**, never background or border: a fade on top of the slide would draw the shape twice. A selection changed without a click (a tab moved, a panel closed) swaps the shape instantly.
- **Off means off.** At `0ms` (reduced motion) nothing is measured or animated.

#### Next-step cue

The one sanctioned loop in the chrome: the control that is the operator's next step while a dashboard is being set up. The navbar `Datasources` button while none is configured, the launcher `+` while the dashboard is empty, and the save button while there are unsaved changes (only once a datasource and a widget exist; `shouldSaveCallAttention`). All three use one class, `ATTENTION_CLASS` (`packages/ormi-core/src/dashboard/components/attention.ts`): a static half (full opacity, a `ring-primary/60` ring) that is the signal, and a halo-and-swell over the shared `pulse-bg` / `pulse-scale` keyframes behind `motion-safe:`, so reduced motion keeps the ring and drops the movement. It runs only while that state holds and stops when the step is taken. Never spell it as an inline `style`: that cannot be themed or turned off.

### Extensibility Hook

`extensibilityHook` allows post-registration mutation of the definition using `pluginsManager`.

It runs while `DashboardShell` renders. The first run is before the
dashboard's own providers (datasources, topics) have registered anything; the
shell re-runs it when a registry filter registers, but never on topic or
datasource state as such. Use it for registry-level extension only (another plugin's map
types, for example), never to read dashboard state: a choice over a live list
belongs in a renderer that reads the list at render time (see
[Datasource pick-list](#datasource-pick-list)).

```typescript
extensibilityHook: (definition, pluginsManager) => {
	return definition;
};
```

### Widget Picker

The floating "+" widget picker groups widgets by the plugin that contributed them. Plugin attribution is automatic (provenance-based): each plugin's `WIDGETS_LIST` filters are run in isolation and the resulting widgets are attributed to that plugin — no field is added to `WidgetDefinition`. Each group shows a header with the plugin name, and widgets are natural-sorted alphabetically within the group (so "Camera 2" precedes "Camera 10"). A search box pinned to the bottom-right filters widgets by name and description (case-insensitive), hiding groups that become empty.

### Constraints

- `Component` must be a stable, module-level reference — never an inline arrow created inside the definition factory (the factory re-runs every dashboard render, so an inline arrow would remount the widget each time).
- `Component` props must match schema-backed settings shape.
- `titleProp` must point to an existing schema property.
- `data` should include sensible defaults for required fields.
- Definitions should remain serializable except for `Component` and optional `icon`.

See [Widget API Reference](Widget-API) for exact type signatures.
