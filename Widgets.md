## Widgets

Widgets are React components that visualize or interact with data. They're the primary UI elements in ORMI dashboards.

### What are Widgets?

Widgets display data from datasources and can:
- Render visualizations (charts, 3D views, maps)
- Accept user input (controls, parameters)
- Update configuration dynamically
- Interact with other widgets

### Widget Definition

Every widget defines:

```typescript
interface WidgetDefinition {
  id: string;                           // Unique identifier
  name: string;                         // Display name
  description?: string;                 // Help text
  schema: JSONSchema7;                  // Configuration schema
  uischema: UISchemaElement;           // Form layout
  Component: React.ComponentType<WidgetProps>;
  supportedTypes?: string[];           // Message types this widget handles
  defaultConfig?: Record<string, any>; // Default settings
}
```

### Widget Props

Widgets receive data and configuration:

```typescript
interface WidgetProps {
  config: Record<string, any>;    // User configuration
  data?: any;                     // Current data value
  topic?: string;                 // Subscribed topic
  onConfigChange: (config: any) => void;  // Update config
}
```

### Basic Widget Example

```typescript
import React from 'react';
import { WidgetDefinition, WidgetProps } from '@workspace/ormi-core';

function MyWidget({ config, data }: WidgetProps) {
  const value = data?.value ?? 'N/A';
  
  return (
    <div style={{ padding: '16px', textAlign: 'center' }}>
      <h2>{config.title || 'Value'}</h2>
      <p style={{ fontSize: '24px', fontWeight: 'bold' }}>
        {value}
      </p>
      {config.showUnits && (
        <p>{config.units || 'units'}</p>
      )}
    </div>
  );
}

export function MyWidgetDefinition(): WidgetDefinition {
  return {
    id: 'my-value-widget',
    name: 'Value Display',
    description: 'Displays a numeric value',
    schema: {
      type: 'object',
      properties: {
        title: { 
          type: 'string',
          default: 'Value'
        },
        showUnits: { 
          type: 'boolean',
          default: false
        },
        units: { 
          type: 'string',
          default: 'units'
        }
      }
    },
    uischema: {
      type: 'VerticalLayout',
      elements: [
        { scope: '#/properties/title' },
        { scope: '#/properties/showUnits' },
        { scope: '#/properties/units' }
      ]
    },
    Component: MyWidget,
    supportedTypes: ['std_msgs/Float64']
  };
}
```

### Data Subscription

Widgets are typically wrapped in a provider that handles data subscription:

```typescript
function MyWidgetProvider({ children, config }: any) {
  const [data, setData] = React.useState(null);

  // Subscribe to topic in effect
  React.useEffect(() => {
    const unsubscribe = datasource.subscribe(config.topic, (newData) => {
      setData(newData);
    });
    return unsubscribe;
  }, [config.topic]);

  return React.cloneElement(children, { data });
}
```

### Configuration Schema

Widget configuration uses JSON Schema for validation:

```typescript
schema: {
  type: 'object',
  required: ['title'],
  properties: {
    title: { 
      type: 'string',
      description: 'Widget title'
    },
    min: { 
      type: 'number',
      description: 'Minimum value'
    },
    max: { 
      type: 'number',
      description: 'Maximum value'
    },
    color: { 
      type: 'string',
      enum: ['red', 'blue', 'green']
    }
  }
}
```

### UI Schema

Define configuration form layout with JSON Forms UI Schema:

```typescript
uischema: {
  type: 'VerticalLayout',
  elements: [
    {
      type: 'Category',
      label: 'Appearance',
      elements: [
        { scope: '#/properties/title' },
        { scope: '#/properties/color' }
      ]
    },
    {
      type: 'Category',
      label: 'Range',
      elements: [
        { scope: '#/properties/min' },
        { scope: '#/properties/max' }
      ]
    }
  ]
}
```

### Performance Tips

1. **Use React.memo** for widgets that render large visualizations
2. **Debounce data updates** if receiving high-frequency data
3. **Lazy load large libraries** (3D viewers, charting)
4. **Unsubscribe on unmount** to prevent memory leaks

### Widget Lifecycle

```
1. Widget registered via plugin
2. User adds widget to dashboard
3. User selects data topic (if needed)
4. Widget provider subscribes to datasource
5. Widget receives data and renders
6. User modifies configuration
7. Widget re-renders with new config
8. User removes widget from dashboard
9. Widget provider unsubscribes
```

See [Widget API Reference](Widget-API) for detailed documentation.
