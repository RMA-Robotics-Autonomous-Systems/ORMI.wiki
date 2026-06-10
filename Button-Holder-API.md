## Button Holder API Reference

The Button Holder is a single reactive registry in `@workspace/ui/combined/ButtonHolder`, keyed by widget id. There is no `BUTTON_HOLDERS_LIST` plugin hook and no `ButtonDefinition` interface — components register live JSX elements at runtime.

### Types

```typescript
interface ButtonItem {
	component: JSX.Element;
	priority: number;
}
```

### `useButtonHolder()`

```typescript
function useButtonHolder(): {
	items: Map<string, ButtonItem>;
	setButtonItem: (key: string, component: JSX.Element, priority?: number) => void;
	removeButtonItem: (key: string) => void;
};
```

- `setButtonItem(key, component, priority = 5)` — add or replace the button stored under `key` **in the current widget's bucket**.
- `removeButtonItem(key)` — remove it (call this in effect cleanup).
- `items` — the current widget's (nearest scope's) bucket, rendered by `<ButtonHolderHost>` in ascending `priority` order.

The signature is unchanged; the scope (which widget bucket the calls touch) is resolved from the nearest `WidgetScopeProvider` ancestor. Core's `WidgetHost` sets that scope per widget, so plugin authors never set it themselves.

### Exports

```typescript
import {
	ButtonHolderProvider, // single registry; mounted once by core's DashboardShell
	WidgetScopeProvider, // carries the current widgetId to widget bodies (set by WidgetHost)
	useWidgetScope, // reads the current widgetId
	ButtonHolderHost, // renders one widget's bucket where the buttons belong
	useButtonHolder, // the widget-scoped hook above
	type ButtonItem,
} from "@workspace/ui/combined/ButtonHolder";
```

### Provider and renderer (wiring — owned by core)

```typescript
// Once, above both layout engines (core DashboardShell):
<ButtonHolderProvider>
	{/* … dashboard engine … */}
</ButtonHolderProvider>;

// Per widget body (core WidgetHost):
<WidgetScopeProvider value={widgetId}>
	<WidgetComponent {...settings} />
</WidgetScopeProvider>;

// Where the buttons belong — grid tile header / flex tab strip (layout engine):
<ButtonHolderHost widgetId={widgetId} />;
```

`ButtonHolderHost` reads `registry.get(widgetId)` and renders the buttons in ascending `priority` order, or `null` when the bucket is empty. It reads reactive state in place, so it survives FlexLayout tab remounts (no portals).

### Example (plugin author — unchanged)

```typescript
const { setButtonItem, removeButtonItem } = useButtonHolder();

useEffect(() => {
	setButtonItem("zoom-in", <Button onClick={zoomIn}>+</Button>, 10);
	return () => removeButtonItem("zoom-in");
}, [setButtonItem, removeButtonItem]);
```

### Intra-widget keyed bus

A widget can nest its own `WidgetScopeProvider value={localScopeId}` to obtain a private bucket isolated from the tile-header bucket, then read `items` by key (`items.has(key)` / `items.get(key)?.component`) instead of rendering a host. See [Button Holders](Button-Holders) for the Maps example.
