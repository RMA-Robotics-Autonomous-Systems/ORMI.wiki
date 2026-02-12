## Type System

ORMI-CORE uses a standardized type system for data representation and conversion.

### Message Format

All data exchanged between workers and widgets follows a consistent format:

```typescript
interface Message {
  topic: string;           // ROS topic name
  type: string;            // Message type (e.g., geometry_msgs/Pose)
  data: any;              // Serialized message data
  timestamp: number;       // Unix timestamp (ms)
  frameId: string;        // Reference frame
  transferables?: ArrayBuffer[]; // Zero-copy data
}
```

### Standard Type Conversions

ORMI handles common ROS2 message types:

- **geometry_msgs/Pose** — 6DOF position and orientation
- **sensor_msgs/PointCloud2** — 3D point array (Float32Array)
- **std_msgs/Float64** — Scalar values
- **nav_msgs/Odometry** — Robot pose and velocity
- **tf2_msgs/TFMessage** — Transform frames

### Custom Types

Define custom message types for your datasources:

```typescript
interface MyCustomType {
  id: string;
  value: number;
  confidence: number;
}

// In datasource worker
ctx.publish(
  '/my-topic',
  JSON.stringify(myData as MyCustomType),
  Date.now(),
  'base_link'
);
```

### Type Registration

Register custom types with the type registry for validation:

```typescript
import { TypeRegistry } from '@workspace/ormi-core';

TypeRegistry.register({
  name: 'my.CustomType',
  schema: {
    type: 'object',
    properties: {
      id: { type: 'string' },
      value: { type: 'number' },
      confidence: { type: 'number' }
    }
  }
});
```

### Raw Type Conversion

Convert between raw buffer and typed objects:

```typescript
import { RawTypeConverter } from '@workspace/ormi-core';

const typed = RawTypeConverter.toTyped(rawBuffer);
const raw = RawTypeConverter.toRaw(typedObject);
```

### Point Cloud Data

Point clouds use zero-copy transfers for performance:

```typescript
const points = new Float32Array([
  x0, y0, z0,  // Point 1
  x1, y1, z1,  // Point 2
  // ...
]);

ctx.publish(
  '/points',
  points,
  Date.now(),
  'camera_frame',
  [points.buffer]  // Transfer buffer (zero-copy)
);
```

### Type Compatibility

Widgets declare which types they support:

```typescript
interface WidgetDefinition {
  supportedTypes?: string[];  // e.g., ['geometry_msgs/Pose', 'nav_msgs/Odometry']
}
```

See [Type System API Reference](Type-System-API) for detailed documentation.
