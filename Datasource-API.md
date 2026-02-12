## Datasource API Reference

Complete datasource interface and patterns.

### DatasourceDefinition

```typescript
interface DatasourceDefinition {
  // Unique identifier
  id: string;
  
  // Display name
  name: string;
  
  // Optional description
  description?: string;
  
  // JSON Schema for settings
  schema: JSONSchema7;
  
  // UI form layout
  uischema: UISchemaElement;
  
  // React provider component
  Provider: React.ComponentType<DatasourceProviderProps>;
}
```

### DatasourceProviderProps

```typescript
interface DatasourceProviderProps {
  // Datasource configuration
  props: {
    id: string;
    [key: string]: any;
  };
  
  // Child components
  children: React.ReactNode;
}
```

### Worker API

Inside the worker, use the RPC context:

```typescript
createDatasourceWorker((ctx) => ({
  // Initialize connection
  async init(settings: T): Promise<void>;
  
  // List available topics
  async listTopics(): Promise<Topic[]>;
  
  // Subscribe to topic
  async subscribe(topic: Topic): Promise<() => void>;
  
  // Unsubscribe from topic
  async unsubscribe(topic: Topic): Promise<void>;
  
  // Shutdown and cleanup
  async shutdown(): Promise<void>;
}))
```

### RPC Context

Available in worker via `ctx` parameter:

```typescript
// Publish data to main thread
ctx.publish(
  topic: string,
  data: any,
  timestamp: number,
  frameId: string,
  transferables?: ArrayBuffer[]
): void;

// Publish error
ctx.publishError(topic: string, error: Error): void;

// Handle action from main thread
ctx.onAction(
  actionId: string,
  handler: (params: any) => any
): void;
```

### Topic Interface

```typescript
interface Topic {
  // Full topic name (e.g., '/sensor/temperature')
  topic: string;
  
  // Message type (e.g., 'sensor_msgs/Temperature')
  type: string;
  
  // Approximate message size in bytes
  size: number;
}
```

### Provider Implementation

```typescript
function MyDatasourceProvider({ props, children }: ProviderProps) {
  const { datasource, loading, error } = useWorkerDatasource({
    datasourceId: props.id,
    workerScript: new URL('./worker.ts', import.meta.url),
    settings: props
  });

  if (loading) return <div>Initializing...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <DatasourceContext.Provider value={datasource}>
      {children}
    </DatasourceContext.Provider>
  );
}
```

### Subscription Management

```typescript
// Subscribe to all topics
datasource.subscribeToAll((data, timestamp) => {
  // Handle any data
});

// Subscribe to specific topic
const unsubscribe = datasource.subscribe(
  '/sensor/temp',
  (data, timestamp) => {
    // Handle topic data
  }
);

// Unsubscribe
unsubscribe();
```

### Error Handling

```typescript
datasource.on('error', (error, topic) => {
  console.error(`Error on ${topic}:`, error);
});

datasource.on('warning', (message, topic) => {
  console.warn(`Warning on ${topic}:`, message);
});
```

### Transferable Objects

For zero-copy transfers of large buffers:

```typescript
const buffer = new Float32Array(1000000);
ctx.publish(
  '/points',
  buffer,
  Date.now(),
  'frame',
  [buffer.buffer]  // Transfer ownership
);
```

### Shutdown & Cleanup

Workers automatically clean up after 5 seconds:

```typescript
async shutdown() {
  // Clean up connections
  await this.client?.close();
  
  // Cancel timers
  clearInterval(this.updateTimer);
  
  // Release resources
  this.buffer = null;
}
```

### Performance

- Batch publish calls for efficiency
- Use transferables for large data
- Implement proper error handling
- Clean up subscriptions on error

See example datasources in `plugins/ormi-rosbridge-suite/`.
