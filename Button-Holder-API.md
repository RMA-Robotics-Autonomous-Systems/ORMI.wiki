## Button Holder API Reference

Button holder definition and registration.

### ButtonDefinition

```typescript
interface ButtonDefinition {
  id: string;
  label: string;
  icon?: string;
  tooltip?: string;
  onClick: (widgetId: string) => void;
  condition?: (widget: WidgetInstance) => boolean;
}
```

### Registering Buttons

```typescript
this.addFilter(PluginsHooks.BUTTON_HOLDERS_LIST, {
  id: "my-buttons",
  filter: (buttons) => {
    buttons.push(MyButton);
    return buttons;
  },
});
```

See [Button Holders](Button-Holders) documentation.
