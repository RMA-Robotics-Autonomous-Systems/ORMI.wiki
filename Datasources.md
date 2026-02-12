## Datasources

Datasources connect ORMI to external data providers. They run in Web Workers for non-blocking I/O.

### What are Datasources?

Datasources provide:
- Connection management to external systems
- Topic discovery and subscription
- Real-time data streaming
- Resource cleanup on shutdown

### Worker Architecture

Datasources operate in dedicated Web Workers:

**Benefits:**
- ✨ Non-blocking network I/O (main thread stays responsive)
- 🔄 Type-safe RPC communication
- 📡 Zero-copy data transfers (Float32Array)
- 🛡️ Isolation (worker crashes don't crash the app)
- ⏱️ Buffered updates at 30Hz

### Datasource Definition

```typescript
interface DatasourceDefinition {
  id: string;                        // Unique identifier
  name: string;                      // Display name
  description?: string;              // Help text
  schema: JSONSchema7;               // Configuration schema
  uischema: UISchemaElement;        // Form layout
  Provider: React.ComponentType;    // React provider component
}
```

### Creating a Datasource

**Step 1: Create the worker** (`my-datasource.worker.ts`):

```typescript
import { createDatasourceWorker } from '@workspace/ormi-core';

createDatasourceWorker((ctx) => ({
  async init(settings: MySettings) {
    // Initialize connection
    this.connection = await connect(settings.url);
  },

  async listTopics() {
    // Return available topics
    return [
      {
        topic: '/sensor/temperature',
        type: 'sensor_msgs/Temperature',
        size: 0
      },
      {
        topic: '/sensor/humidity',
        type: 'sensor_msgs/RelativeHumidity',
        size: 0
      }
    ];
  },

  async subscribe(topic) {
    // Start streaming data for this topic
    const subscription = this.connection.on(topic.topic, (data) => {
      ctx.publish(
        topic.topic,
        JSON.stringify(data),
        Date.now(),
        'base_frame'
      );
    });

    // Return unsubscribe function
    return () => subscription.unsubscribe();
  },

  async unsubscribe(topic) {
    // Cleanup handled by subscribe return
  },

  async shutdown() {
    // Clean up resources
    await this.connection?.close();
  }
}));
```

**Step 2: Create the provider** (`my-datasource.tsx`):

```typescript
import React from 'react';
import { DatasourceDefinition, useWorkerDatasource } from '@workspace/ormi-core';

function MyDatasourceProvider({ children, props }: any) {
  const { datasource, error } = useWorkerDatasource({
    datasourceId: props.id,
    workerScript: new URL('./my-datasource.worker.ts', import.meta.url),
  });

  if (error) {
    return <div>Datasource error: {error.message}</div>;
  }

  return <>{children}</>;
}

export const MyDatasourceDefinition: DatasourceDefinition = {
  id: 'my-datasource',
  name: 'My Data Source',
  description: 'Connects to custom API',
  schema: {
    type: 'object',
    required: ['url'],
    properties: {
      url: {
        type: 'string',
        description: 'API endpoint URL'
      },
      apiKey: {
        type: 'string',
        description: 'API key'
      }
    }
  },
  uischema: {
    type: 'VerticalLayout',
    elements: [
      { scope: '#/properties/url' },
      { scope: '#/properties/apiKey' }
    ]
  },
  Provider: MyDatasourceProvider
};
```

**Step 3: Register in plugin**:

```typescript
this.addFilter(PluginsHooks.DATASOURCES_LIST, {
  id: "my-datasources",
  filter: (datasources) => {
    datasources.push(MyDatasourceDefinition());
    return datasources;
  },
});
```

### RPC Context API

Inside the worker, `ctx` provides:

```typescript
// Publish data to subscribers
ctx.publish(
  topic: string,           // Topic name
  data: any,              // Message data
  timestamp: number,      // Unix timestamp (ms)
  frameId: string,       // Reference frame
  transferables?: [ArrayBuffer]  // Zero-copy data
);

// Handle action requests from main thread
ctx.onAction(actionId, (params) => {
  // Process action and return result
  return result;
});
```

### Example: ROS2 Bridge

```typescript
import { createDatasourceWorker } from '@workspace/ormi-core';
import { Ros, Topic } from 'roslib';

createDatasourceWorker((ctx) => {
  let ros: Ros;
  const subscriptions = new Map();

  return {
    async init(settings) {
      ros = new Ros({
        url: settings.rosUrl
      });
    },

    async listTopics() {
      return new Promise((resolve) => {
        ros.getTopics((topics: any) => {
          resolve(topics.map(topic => ({
            topic: topic.name,
            type: topic.type,
            size: 0
          })));
        });
      });
    },

    async subscribe(topic) {
      const subscription = new Topic({
        ros: ros,
        name: topic.topic,
        messageType: topic.type
      });

      subscription.subscribe((message: any) => {
        ctx.publish(
          topic.topic,
          JSON.stringify(message),
          Date.now(),
          'base_link'
        );
      });

      subscriptions.set(topic.topic, subscription);
      return () => subscription.unsubscribe();
    },

    async unsubscribe(topic) {
      const subscription = subscriptions.get(topic.topic);
      if (subscription) {
        subscription.unsubscribe();
        subscriptions.delete(topic.topic);
      }
    },

    async shutdown() {
      subscriptions.forEach(sub => sub.unsubscribe());
      ros?.close();
    }
  };
}));
```

### Error Handling

```typescript
// In worker
if (error) {
  ctx.publishError(topic.topic, new Error('Connection failed'));
}

// In provider
const { datasource, error } = useWorkerDatasource();
if (error) {
  return <ErrorBoundary error={error} />;
}
```

### Performance Optimization

1. **Batch Updates** — Publish at consistent intervals
2. **Zero-Copy Transfers** — Use transferables for large arrays
3. **Unsubscribe Unused Topics** — Datasource automatically cleans up
4. **5-Second Shutdown** — Worker forcefully terminates after timeout

See [Datasource API Reference](Datasource-API) for complete documentation.
