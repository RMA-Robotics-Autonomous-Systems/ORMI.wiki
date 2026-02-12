## Quick Reference

Common code patterns and solutions for ORMI development.

### Creating a Widget

```typescript
import { WidgetDefinition, WidgetProps } from '@workspace/ormi-core';

function MyWidget({ config, data }: WidgetProps) {
  return <div>{data?.value}</div>;
}

export function MyWidgetDefinition(): WidgetDefinition {
  return {
    id: 'my-widget',
    name: 'My Widget',
    schema: { type: 'object', properties: {} },
    uischema: { type: 'VerticalLayout', elements: [] },
    Component: MyWidget
  };
}
```

### Creating a Datasource

```typescript
import { createDatasourceWorker } from '@workspace/ormi-core';

createDatasourceWorker((ctx) => ({
  async init(settings) { /* setup */ },
  async listTopics() { return []; },
  async subscribe(topic) { 
    ctx.publish(topic.topic, data, Date.now(), 'frame');
    return () => { /* cleanup */ };
  },
  async unsubscribe(topic) { /* cleanup */ },
  async shutdown() { /* cleanup */ }
}));
```

### Subscribing to Data in a Widget

```typescript
React.useEffect(() => {
  const unsubscribe = datasource.subscribe(topic, (data, timestamp) => {
    setData(data);
  });
  return unsubscribe;
}, [topic, datasource]);
```

### Creating a Plugin

```typescript
import { Plugin, PluginsHooks } from '@workspace/ormi-plugins';

class MyPlugin extends Plugin {
  constructor() {
    super();
    this.name = "My Plugin";
    
    this.addFilter(PluginsHooks.WIDGETS_LIST, {
      id: "my-widgets",
      filter: (widgets) => {
        widgets.push(MyWidgetDefinition());
        return widgets;
      },
    });
  }
}
```

### JSON Schema with UI Schema

```typescript
schema: {
  type: 'object',
  properties: {
    title: { type: 'string' },
    count: { type: 'number' }
  }
},
uischema: {
  type: 'VerticalLayout',
  elements: [
    { scope: '#/properties/title' },
    { scope: '#/properties/count' }
  ]
}
```

### Using Transforms

```typescript
import { useTransforms } from '@workspace/ormi-core';

function MyComponent() {
  const { transform } = useTransforms();
  
  const transformed = transform(
    point,
    'source_frame',
    'target_frame'
  );
  
  return <div>{JSON.stringify(transformed)}</div>;
}
```

### Zero-Copy Data Transfer

```typescript
// Publish large array without copying
const points = new Float32Array([...]);
ctx.publish(
  '/points',
  points,
  Date.now(),
  'frame',
  [points.buffer]  // Transfer buffer
);
```

### Error Handling

```typescript
// In worker
try {
  // operation
} catch (error) {
  ctx.publishError(topic.topic, error);
}

// In provider
const { datasource, error } = useWorkerDatasource();
if (error) {
  return <p>Error: {error.message}</p>;
}
```

### Dashboard Configuration

```typescript
interface DashboardConfig {
  id: string;
  name: string;
  layout: LayoutModel;
  widgets: WidgetInstance[];
  datasources: DatasourceInstance[];
}

interface WidgetInstance {
  id: string;
  definition: string;  // widget id
  config: Record<string, any>;
  topic?: string;
}
```

### TypeScript Types

```typescript
// Widget
interface WidgetDefinition {
  id: string;
  name: string;
  schema: JSONSchema7;
  uischema: UISchemaElement;
  Component: React.ComponentType<WidgetProps>;
}

// Datasource
interface DatasourceDefinition {
  id: string;
  name: string;
  schema: JSONSchema7;
  uischema: UISchemaElement;
  Provider: React.ComponentType;
}

// Topic
interface Topic {
  topic: string;
  type: string;
  size: number;
}
```

### Debugging

```typescript
// Enable debug logging in worker
console.log('Worker: subscribing to', topic);

// Check RPC communication
console.log('RPC message:', method, args);

// Verify data flow
ctx.publish(topic, data, Date.now(), frameId);
```

### Performance Tips

1. Use `React.memo` for expensive widgets
2. Debounce high-frequency updates
3. Lazy load 3D libraries
4. Transfer large buffers with zero-copy
5. Unsubscribe in cleanup

### Common Patterns

**Conditional topic subscription:**
```typescript
useEffect(() => {
  if (!config.topic) return;
  const unsubscribe = datasource.subscribe(config.topic, onData);
  return unsubscribe;
}, [config.topic]);
```

**Config with defaults:**
```typescript
const config = {
  title: 'Default Title',
  ...userConfig
};
```

**Loading state:**
```typescript
const [loading, setLoading] = useState(true);
useEffect(() => {
  setLoading(true);
  // operation
  setLoading(false);
}, []);
```

See full documentation in [Documentation](Home).
