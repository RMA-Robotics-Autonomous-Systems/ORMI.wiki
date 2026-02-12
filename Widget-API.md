## Widget API Reference

Complete widget interface and patterns.

### WidgetDefinition

```typescript
interface WidgetDefinition {
  // Unique identifier
  id: string;
  
  // Display name
  name: string;
  
  // Optional description
  description?: string;
  
  // JSON Schema for configuration
  schema: JSONSchema7;
  
  // UI form layout
  uischema: UISchemaElement;
  
  // React component
  Component: React.ComponentType<WidgetProps>;
  
  // Message types supported
  supportedTypes?: string[];
  
  // Default configuration
  defaultConfig?: Record<string, any>;
}
```

### WidgetProps

```typescript
interface WidgetProps {
  // User configuration values
  config: Record<string, any>;
  
  // Current data value
  data?: any;
  
  // Subscribed topic
  topic?: string;
  
  // Update config callback
  onConfigChange: (config: any) => void;
  
  // Access button holders (optional)
  buttonHolder?: any;
}
```

### Hooks

#### useWidgetSubscription

```typescript
const { data, loading, error } = useWidgetSubscription(
  topic: string,
  datasource: Datasource
);
```

#### useWidgetConfig

```typescript
const [config, setConfig] = useWidgetConfig(
  defaultConfig: Record<string, any>
);
```

### Widget Patterns

#### Basic Visualization

```typescript
function ChartWidget({ config, data }: WidgetProps) {
  const chartData = transformData(data, config);
  return <Chart data={chartData} options={config} />;
}
```

#### Interactive Control

```typescript
function JoystickWidget({ config, onConfigChange }: WidgetProps) {
  return (
    <Joystick
      size={config.size}
      onChange={(value) => onConfigChange({ ...config, value })}
    />
  );
}
```

#### Multiple Topic Support

```typescript
function FusionWidget({ config, data }: WidgetProps) {
  const topic1 = data?.topic1;
  const topic2 = data?.topic2;
  
  return (
    <div>
      <Sensor1 data={topic1} />
      <Sensor2 data={topic2} />
    </div>
  );
}
```

### Configuration Schema

Define JSON Schema for widget settings:

```typescript
schema: {
  type: 'object',
  required: ['title'],
  properties: {
    title: {
      type: 'string',
      description: 'Widget title'
    },
    topic: {
      type: 'string',
      description: 'ROS topic to visualize'
    },
    refreshRate: {
      type: 'number',
      minimum: 1,
      maximum: 100,
      default: 30,
      description: 'Update frequency (Hz)'
    },
    scale: {
      type: 'number',
      default: 1.0,
      description: 'Display scale'
    }
  }
}
```

### UI Schema

Define form layout for configuration:

```typescript
uischema: {
  type: 'VerticalLayout',
  elements: [
    {
      type: 'Category',
      label: 'Basic',
      elements: [
        { scope: '#/properties/title' },
        { scope: '#/properties/topic' }
      ]
    },
    {
      type: 'Category',
      label: 'Advanced',
      elements: [
        { scope: '#/properties/refreshRate' },
        { scope: '#/properties/scale' }
      ]
    }
  ]
}
```

### Performance

- Use `React.memo` for expensive renders
- Implement `shouldComponentUpdate` for data checks
- Lazy load large libraries
- Unsubscribe in cleanup

### Styling

Widgets support Tailwind CSS:

```typescript
<div className="p-4 bg-white rounded-lg shadow">
  <h2 className="text-lg font-bold mb-2">{config.title}</h2>
  <p>{data?.value}</p>
</div>
```

### Error Boundaries

Wrap widgets in error boundaries:

```typescript
<ErrorBoundary fallback={<div>Widget error</div>}>
  <MyWidget {...props} />
</ErrorBoundary>
```

See example widgets in `plugins/ormi-std-widgets/`.
