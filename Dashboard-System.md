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
| Flex   | `FLEX` | `flex`     | flexlayout-react with popouts |
| Grid   | `GRID` | `grid`     | react-grid-layout             |

#### Default Engine

`FLEX` is the default: a workspace created without an explicit choice gets the
flex engine. The default lives in exactly one place,
`DEFAULT_DASHBOARD_TYPE` in `packages/ormi-core/src/dashboard/types.ts`, and
every fallback resolves through it (`resolveDashboardType(value)` keeps a
persisted id and substitutes the default only for a missing or empty one).

That module is deliberately free of React, icon and CSS imports so server
routes can import it (`@workspace/ormi-core/dashboard/types`) without pulling
the dashboard barrel into a server bundle.

Existing workspaces are unaffected: they persist their own `dashboardType` and
`resolveDashboardType` returns it verbatim — including an id registered by a
plugin engine, which is never clamped to a built-in.

`DASHBOARD_TYPES` (the creation/editing picker metadata) is ordered so the
default comes first, and `getDashboardTypeMeta(id)` resolves display metadata
for a persisted id with the default engine's entry as fallback.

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
- `updateLayouts(updater)`, where `updater(prev)` returns the next layouts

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

### Toolbar Contract

Every toolbar control a layout engine contributes through `NavbarItem` must
carry an accessible name and a tooltip:

- Icon-only buttons set `aria-label` and are wrapped in
  `Tooltip`/`TooltipTrigger`/`TooltipContent` (`@workspace/ui/components/tooltip`).
  Decorative icons inside a labelled control are marked `aria-hidden`.
- The label describes the **action**, not the state (`Lock dashboard` while the
  dashboard is unlocked), and follows the state when the action flips.
- Menus open on **left click** with a labelled trigger. The grid engine's layout
  presets (Grid / Columns / Rows / Focus) live in the `Arrange`
  `DropdownMenu`; a right-click-only `ContextMenu` hides the choice behind a
  non-discoverable gesture and must not be used for primary actions.

#### Grid Arrange Presets

The presets are pure functions in
`packages/ormi-core/src/dashboard/components/react-grid-layout/grid-arrange.ts`;
`dashboard.tsx` only measures its container and calls `arrangeGrid`. The same
module exports the grid geometry (`GRID_ROW_HEIGHT`, `GRID_MARGIN_XY`,
`GRID_BREAKPOINTS`, `GRID_COLS`) that `<ResponsiveGridLayout>` receives as
props, so the preset maths and the rendered grid share one definition.

| Preset    | Result                                                                                                                                           |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Grid`    | Column count chosen from the widget count and the container's pixel aspect ratio (tiles near 3:2). A short last row stretches to the full width. |
| `Columns` | Tiles side by side at full height. Wraps into balanced bands when the tiles would be narrower than the minimum width.                            |
| `Rows`    | Tiles stacked at full width, sharing the available height.                                                                                       |
| `Focus`   | The first tile takes about two thirds of the width at full height, the others stack beside it. At 4 columns or fewer it sits on top instead.     |

- **Budget.** The row budget is `rowsForHeight(height)` over the measured
  height of the grid container (the visible area below the navbar), using the
  true row pitch and react-grid-layout's container padding, which falls back to
  `margin` when `containerPadding` is not passed: `N` rows occupy
  `N * rowHeight + (N - 1) * margin + 2 * margin` pixels.
- **Breakpoint.** A preset rewrites only the breakpoint the grid is showing,
  resolved from the container width with react-grid-layout's own
  `getBreakpointFromWidth` (a breakpoint applies strictly above its minimum
  width).
- **Order.** Tiles keep the reading order of the current layout (top to bottom,
  then left to right). Widgets with no layout item are appended; items of
  removed widgets are dropped; other item properties are kept.
- **Minimum size.** A tile is never below 6 rows or 2 columns. When the budget
  cannot give every tile the minimum, tiles keep it and the layout extends
  below the visible area; the grid container scrolls vertically.

Both built-in engines follow this contract; a new engine is expected to match it
so the toolbar reads the same whichever engine a workspace uses.

### Cold Start

An engine renders an explicit empty state while `widgetsAtom` is empty rather
than an empty canvas under a toolbar. The message names the single next step and
depends on `datasourcesAtom`:

| Condition                          | Next step                                      |
| ---------------------------------- | ---------------------------------------------- |
| `datasources.size === 0`           | Add a datasource from the `Datasources` dialog |
| `datasources.size > 0`, no widgets | Add a widget from the widget picker            |

Both built-in engines render the same component, `DashboardEmptyState`
(`packages/ormi-core/src/dashboard/components/dashboard-empty-state.tsx`), so
the operator reads the same instruction in the same words whichever engine the
workspace uses. A new engine is expected to render it too.

### Pulse Discipline

The pulsing highlight (`ATTENTION_CLASS`, `packages/ormi-core/src/dashboard/components/attention.ts`, over the `pulse-bg`/`pulse-scale`
animations) means "this is the next required step". At most one control pulses
at a time, following the setup order **datasource → widget → save**:

- The `Datasources` navbar button pulses only while no datasource is configured
  (owned by `GlobalDataSourcesProvider`).
- A datasource card pulses only while that instance is still unconfigured. The
  signal is structural — `isDatasourceConfigured(settings, definition)`
  (`packages/ormi-core/src/datasources/datasource-configured.ts`) reports
  whether the instance's settings still equal the definition's `data` defaults.
  The per-instance `id` is excluded from that comparison, and `title` is
  compared against the `NEW_DATASOURCE_TITLE` placeholder the add path seeds.
  Never pulse on a display string: a card that compares its title against a
  literal keeps nagging an operator who set the URL without renaming, and stops
  working entirely the day that literal changes.
- The save button pulses only when there are unsaved changes **and** at least one
  datasource **and** at least one widget — i.e. once saving really is the next
  step.

A new affordance that wants to pulse must first establish that nothing earlier in
that chain is already pulsing.

See [Dashboard API](Dashboard-API) for atoms and actions reference.
