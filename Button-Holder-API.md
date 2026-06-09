## Button Holder API Reference

The Button Holder is a React context in `@workspace/ui/combined/ButtonHolder`. There is no `BUTTON_HOLDERS_LIST` plugin hook and no `ButtonDefinition` interface — components register live JSX elements at runtime.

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

- `setButtonItem(key, component, priority = 5)` — add or replace the button stored under `key`.
- `removeButtonItem(key)` — remove it (call this in effect cleanup).
- `items` — the current map, rendered by `ButtonHolder` in ascending `priority` order.

Must be used inside a `ButtonHolderProvider`.

### Provider and renderer

```typescript
import {
	ButtonHolderProvider,
	ButtonHolder,
	useButtonHolder,
} from "@workspace/ui/combined/ButtonHolder";

// Wrap the area that owns the slot:
<ButtonHolderProvider>
	<ButtonHolder /> {/* renders registered items by priority */}
	{children}
</ButtonHolderProvider>;
```

### Example

```typescript
const { setButtonItem, removeButtonItem } = useButtonHolder();

useEffect(() => {
	setButtonItem("zoom-in", <Button onClick={zoomIn}>+</Button>, 10);
	return () => removeButtonItem("zoom-in");
}, [setButtonItem, removeButtonItem]);
```

See [Button Holders](Button-Holders) for the overview.
