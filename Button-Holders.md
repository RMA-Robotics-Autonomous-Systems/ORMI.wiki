## Button Holders

A **Button Holder** is a shared slot into which any component can register buttons — used, for example, to add toolbar controls to a widget. It is a UI feature in `@workspace/ui`, not a plugin hook. There is no `BUTTON_HOLDERS_LIST` hook and no `ButtonDefinition` type.

### The model

There is a **single reactive registry** mounted once, above both dashboard layout engines, in the core `DashboardShell`. The registry is keyed by widget id:

```
Map<widgetId, Map<buttonId, ButtonItem>>
```

Each widget body is wrapped by core's `WidgetHost` in a `WidgetScopeProvider value={widgetId}`. The `useButtonHolder()` hook resolves the calling widget's bucket from the **nearest** `WidgetScopeProvider`, so a widget contributes to (and reads) its own bucket without knowing the registry exists.

The layout engine renders a `<ButtonHolderHost widgetId={id} />` exactly where the buttons belong — the grid tile header and the flex tab strip — which reads that widget's bucket from the registry and renders the buttons in ascending `priority` order. Because the host reads reactive state in place (no portals, no DOM-node identity coupling), buttons survive FlexLayout tab remounts (maximize/restore).

### The API

`useButtonHolder()` (from `@workspace/ui/combined/ButtonHolder`) returns:

```typescript
{
	items: Map<string, ButtonItem>; // the CURRENT widget's (nearest scope's) bucket
	setButtonItem: (key: string, component: JSX.Element, priority?: number) => void; // priority defaults to 5
	removeButtonItem: (key: string) => void;
}

interface ButtonItem {
	component: JSX.Element;
	priority: number;
}
```

The signature is unchanged from before; the only difference is that the scope (which bucket the calls operate on) is provided automatically by `WidgetScopeProvider`. Plugin authors keep calling `useButtonHolder()` exactly as they always have.

### Registering buttons

Register items in a `useEffect` and remove them on cleanup so they disappear when your component unmounts:

```typescript
"use client";
import { useEffect } from "react";
import { useButtonHolder } from "@workspace/ui/combined/ButtonHolder";
import { Button } from "@workspace/ui/components/button";
import { RotateCw } from "lucide-react";

function MyWidgetControls() {
	const { setButtonItem, removeButtonItem } = useButtonHolder();

	useEffect(() => {
		setButtonItem(
			"my-widget-refresh",
			<Button size="icon" variant="ghost" onClick={() => refresh()}>
				<RotateCw className="h-4 w-4" />
			</Button>,
			10,
		);
		return () => removeButtonItem("my-widget-refresh");
	}, [setButtonItem, removeButtonItem]);

	return null;
}
```

Real usages: `plugins/ormi-rosbridge-suite/src/ros2/images/webrtc.tsx` and `plugins/ormi-std-widgets/src/widgets/maps/components/MapToolbar.tsx`.

### Intra-widget keyed bus (advanced)

Because scope resolves to the **nearest** `WidgetScopeProvider`, a widget can nest its own `WidgetScopeProvider` with a synthetic, per-instance id (e.g. `` `maps-${useId()}` ``) to get a **private bucket**, isolated from the widget-level bucket that feeds the tile header. The Maps widget uses this: its markers `setButtonItem(topicKey, …)` into the private bucket, and its topic/layer overlays read `items` and do keyed lookups (`items.has(topicKey)`, `items.get(layerKey)?.component`) to render per-row toggles inline inside the map. Meanwhile `MapToolbar`, rendered outside that nested scope, resolves to the widget bucket so its buttons reach the tile header.

This is a keyed pub/sub bus, not a sorted toolbar — `items` is read by key rather than sorted and rendered by a host.

See [Button Holder API Reference](Button-Holder-API).
