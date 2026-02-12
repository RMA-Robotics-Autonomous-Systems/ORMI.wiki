## Button Holders

Button Holders allow you to add custom buttons to widget title bars for additional controls.

### What are Button Holders?

Button Holders provide a way to extend widget title bars with:
- Custom action buttons
- Settings controls
- Status indicators
- Quick actions

### Adding a Button Holder

```typescript
import { ButtonHolder } from '@workspace/ormi-core';

function MyWidget({ buttonHolder }: WidgetProps) {
  return (
    <div>
      <div className="widget-header">
        <h3>My Widget</h3>
        {buttonHolder && <buttonHolder.Component />}
      </div>
      {/* Widget content */}
    </div>
  );
}
```

### Creating Custom Buttons

```typescript
class MyPlugin extends Plugin {
  constructor() {
    super();
    this.addFilter(PluginsHooks.BUTTON_HOLDERS_LIST, {
      id: "my-buttons",
      filter: (buttons) => {
        buttons.push({
          id: 'refresh-button',
          label: 'Refresh',
          icon: 'rotate-right',
          onClick: (widgetId) => {
            // Handle button click
          }
        });
        return buttons;
      },
    });
  }
}
```

### Button Configuration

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

See [Button Holder API Reference](Button-Holder-API) for complete documentation.
