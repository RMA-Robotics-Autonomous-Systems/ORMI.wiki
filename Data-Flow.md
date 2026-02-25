## Data Flow

Datasource → Worker → Host → PluginManager → Widget

### Architecture

Data flows through isolated Web Workers using a typed RPC protocol:

1. **Worker**: Runs datasource, publishes data via `ctx.publish()`
2. **Host**: RPC client in main thread, forwards to PluginManager
3. **PluginManager**: Pub/sub broker, dispatches to subscribers
4. **LocalDataSourceProvider**: Buffers updates at 30Hz per widget
5. **Widget**: Receives data via props/hooks

### Worker RPC Protocol

**From Worker:**

```typescript
ctx.publish(topic, data, timestamp, frameId, [transferables]);
```

**From Main Thread:**

```typescript
// Sent via WorkerDatasourceHost
{ type: 'subscribe', topic: { topic, type, size } }
{ type: 'unsubscribe', topic }
{ type: 'shutdown' }
```

### Performance Contract

- **30Hz Buffering**: LocalDataSourceProvider batches updates
- **Zero-copy**: Use transferables for Float32Array/ArrayBuffer
- **Worker Isolation**: I/O doesn't block main thread
- **5s Timeout**: Workers must respond to shutdown in 5 seconds

### Data Types

Topics declare types for filtering:

```typescript
interface DatasourceTopic {
	topic: string; // "/sensor/temperature"
	type: string; // "sensor_msgs/Temperature"
	size: number; // Estimated message size
}
```

Widgets filter topics via `dataRequirements.accepts`.

See [Datasources](Datasources) for worker implementation.
