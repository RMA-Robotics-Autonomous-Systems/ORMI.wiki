## Transforms API Reference

Coordinate system transformation API.

### Transform Interface

```typescript
interface Transform {
  translation: [x: number, y: number, z: number];
  rotation: [qx: number, qy: number, qz: number, qw: number];
}

interface TransformMessage {
  header: {
    frameId: string;
    stamp: number;
  };
  childFrameId: string;
  transform: Transform;
}
```

### useTransforms Hook

```typescript
const { transform, getFrames } = useTransforms();

// Transform a point
const point = transform(
  originalPoint,
  sourceFrame,
  targetFrame
);

// Get available frames
const frames = getFrames();
```

See [Transforms & Coordinates](Transforms) documentation.
