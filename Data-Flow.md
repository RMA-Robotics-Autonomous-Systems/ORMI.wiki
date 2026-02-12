## Data Flow

Understanding how data moves through ORMI-CORE is essential for building widgets and datasources.

### High-Level Architecture

```
Datasource (Worker) 
    ↓ (RPC Protocol)
WorkerDatasourceHost
    ↓ (Publish)
PluginManager (Pub/Sub)
    ↓ (Register Callbacks)
LocalDataSourceProvider
    ↓ (Buffer @ 30Hz)
Widget Component
```

### Step-by-Step Data Flow

1. **Datasource Initialize** — Web Worker establishes connection
2. **Topic Discovery** — Datasource lists available topics
3. **Widget Subscribe** — Component requests data for a specific topic
4. **RPC Message** — Main thread sends subscription request to worker
5. **Data Publishing** — Worker publishes data via `ctx.publish()`
6. **Buffer Management** — LocalDataSourceProvider batches updates at 30Hz
7. **Component Update** — React component receives data and renders

### Datasource to Widget Connection

```mermaid
graph LR
    DS["Datasource<br/>Worker"] -->|RPC| HOST["WorkerHost<br/>Main Thread"]
    HOST -->|publish| PM["PluginManager<br/>Pub/Sub"]
    PM -->|callback| BUFFER["LocalDataSourceProvider<br/>Per-Widget Buffer"]
    BUFFER -->|data| WIDGET["Widget<br/>Component"]
```

### Performance Optimization

- **Buffered Updates**: Updates batched at 30Hz (configurable)
- **Zero-Copy Transfers**: Large data transferred directly (Float32Array)
- **Worker Isolation**: I/O doesn't block main thread
- **Per-Widget Buffers**: Each widget manages its own data subscription

### Data Types

Topics use standardized message types:
- Point clouds (Float32Array)
- Transforms (6DOF poses)
- Sensor data (temperature, pressure, etc.)
- Complex types (custom serializable objects)

See [Type System](Type-System) for details.

### Worker Communication

Communication uses a **typed RPC protocol**:

```typescript
// In worker
ctx.publish(topic, data, timestamp, frameId, [transferableObjects]);

// In main thread
datasource.subscribe(topic, (data, timestamp) => {
  // Handle data update
});
```

### Error Handling

- Worker crashes are isolated from main thread
- Errors in datasources emit error events
- Widget subscription errors are caught and logged
- 5-second worker shutdown timeout prevents hangs

See [Data Flow API](Data-Flow-API) for detailed documentation.
