## Creating a Datasource

Step-by-step guide for building custom datasources.

See [Creating a Plugin](Creating-a-Plugin) for complete datasource example with worker and provider setup.

### Quick Start

1. **Create worker** with RPC context:

```typescript
// src/datasources/worker.ts
import { createDatasourceWorker } from '@workspace/ormi-core';

createDatasourceWorker((ctx) => ({
  async init(settings) { /* setup */ },
  async listTopics() { return []; },
  async subscribe(topic) { 
    ctx.publish(topic.topic, data, Date.now(), 'frame');
    return () => {};
  },
  async unsubscribe(topic) { },
  async shutdown() { }
}));
```

2. **Create provider**:

```typescript
// src/datasources/index.tsx
function MyDatasourceProvider({ children, props }) {
  const { datasource } = useWorkerDatasource({
    datasourceId: props.id,
    workerScript: new URL('./worker.ts', import.meta.url)
  });
  return <>{children}</>;
}
```

3. **Register in plugin**:

```typescript
this.addFilter(PluginsHooks.DATASOURCES_LIST, {
  id: "my-datasources",
  filter: (datasources) => {
    datasources.push(MyDatasourceDefinition);
    return datasources;
  }
});
```

See [Datasource API](Datasource-API) for complete reference.
