## Transforms & Coordinates

Coordinate system transformations are essential for multi-sensor robotic applications.

### What are Transforms?

Transforms (TF) maintain the spatial relationships between reference frames:
- Sensor to robot body
- Robot body to world
- Camera to point cloud
- GPS to local coordinates

### Using Transforms

```typescript
import { useTransforms } from '@workspace/ormi-core';

function MyWidget({ data }: WidgetProps) {
  const { transform } = useTransforms();
  
  // Transform a point from one frame to another
  const worldPoint = transform(
    sensorPoint,
    'camera_frame',
    'world'
  );
  
  return <div>{JSON.stringify(worldPoint)}</div>;
}
```

### TF Message Format

```typescript
interface TransformMessage {
  header: {
    frame_id: string;     // Parent frame
    stamp: number;        // Timestamp
  };
  child_frame_id: string; // Child frame
  transform: {
    translation: [x, y, z];
    rotation: [qx, qy, qz, qw];
  };
}
```

### Creating a Transform Provider

Implement transforms as a plugin:

```typescript
class TransformPlugin extends Plugin {
  constructor() {
    super();
    this.name = "Transforms";
    
    this.addFilter(PluginsHooks.DATASOURCES_LIST, {
      id: "transform-datasource",
      filter: (datasources) => {
        datasources.push(TransformBridgeDatasource());
        return datasources;
      },
    });
  }
}
```

### Common Transformations

- **6DOF Pose** — 3D position + rotation
- **2D Translation** — X, Y in plane
- **Rotation** — Quaternion or Euler angles
- **Scale** — Uniform or non-uniform

See [Transforms API Reference](Transforms-API) for complete documentation.
