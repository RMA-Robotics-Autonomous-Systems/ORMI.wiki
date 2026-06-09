## Transforms API Reference

Transform hooks and types, exported from `@workspace/ormi-core/transforms` (hooks) and `@workspace/ormi-core/types` (shapes). There is no `useTransforms` hook and no `TransformMessage` type with tuple translation/rotation.

### Hooks

```typescript
// Read all transform trees.
function useTransformSource(): { transformsTrees: Map<string, TransformTree> };

// Total number of frames across all trees (handy for status displays).
function useTransformFrameCount(): number;

// Build the chain from sourceFrameId → gpsFrameId and return GPS projection helpers.
function useTransformToGPS(
	sourceFrameId: string,
	gpsFrameId: string,
	gpsOriginData: GeolocationPosition | null,
): {
	transformPointToGPS: (point: Vector3) => GPSCoords | null;
	transformPointsToGPS: (points: Vector3[]) => (GPSCoords | null)[];
	hasTransform: boolean;
	transformError: string | null;
	hasGPSOrigin: boolean;
	gpsOrigin: GPSCoords | null;
};

// Resolve the latest GPS origin from a topic.
function useGPSOrigin(
	gpsTopic: SelectedTopic | undefined,
	getSource: (topic: SelectedTopic) => Source | undefined,
): GeolocationPosition | null;
```

### Types

```typescript
type CoordinateConvention = "ROS" | "THREE" | "ENU" | "NED" | "NWU" | "CUSTOM";

type Transform = {
	position: Vector4;
	rotation: Quaternion;
	convention?: CoordinateConvention;
};

type TransformTree = {
	id: string;
	parentId: string;
	transform: Transform;
	children: Map<string, TransformTree>;
	convention?: CoordinateConvention;
};
```

### Geometry helpers

`@workspace/ormi-core/transforms` also exports pure helpers used to walk and apply the tree, including `findTransformChain`, `applyTransform`, `applyTransformChain`, `invertTransform`, `rotateVectorByQuaternion`, `localToGPS`, and `gpsToLocal`.

### Feeding transforms

Incoming TF messages are processed into the shared store (e.g. via `processTFMessage(datasourceId, message)`), and plugins can contribute through the `TRANSFORM_TREE` hook. Consumers always read via the hooks above.

See [Transforms & Coordinates](Transforms) for the overview.
