## Button Holders

A **Button Holder** is a shared slot (a React context) into which any component can register buttons — used, for example, to add toolbar controls to a widget. It is a UI feature in `@workspace/ui`, not a plugin hook. There is no `BUTTON_HOLDERS_LIST` hook and no `ButtonDefinition` type.

### The API

`useButtonHolder()` (from `@workspace/ui/combined/ButtonHolder`) returns:

```typescript
{
	items: Map<string, ButtonItem>;
	setButtonItem: (key: string, component: JSX.Element, priority?: number) => void; // priority defaults to 5
	removeButtonItem: (key: string) => void;
}

interface ButtonItem {
	component: JSX.Element;
	priority: number;
}
```

A `ButtonHolderProvider` must wrap the subtree, and the `ButtonHolder` component renders the registered items in ascending `priority` order.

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

See [Button Holder API Reference](Button-Holder-API).
