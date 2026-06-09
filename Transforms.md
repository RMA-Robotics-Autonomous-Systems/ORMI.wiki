## Transforms & Coordinates

ORMI maintains a TF-style tree of coordinate frames so multi-sensor data can be related spatially (sensor → body → world, GPS → local, etc.). Datasources feed transforms into a shared store; widgets read from it through hooks. There is no single `useTransforms()` hook.

### Reading the transform tree

The transform hooks are exported from `@workspace/ormi-core/transforms`:

```typescript
import {
	useTransformSource,
	useTransformFrameCount,
} from "@workspace/ormi-core/transforms";

function FrameStatus() {
	// transformsTrees: Map<string, TransformTree>
	const { transformsTrees } = useTransformSource();
	const frameCount = useTransformFrameCount(); // number of frames across all trees

	return (
		<div>
			{transformsTrees.size} trees · {frameCount} frames
		</div>
	);
}
```

### Converting to GPS

`useTransformToGPS` builds the transform chain from a source frame to a GPS frame and returns helpers to project local points to GPS coordinates. `useGPSOrigin` resolves the latest GPS origin from a topic.

```typescript
import { useTransformToGPS, useGPSOrigin } from "@workspace/ormi-core/transforms";

const gpsOrigin = useGPSOrigin(gpsTopic, getSource); // GeolocationPosition | null
const { transformPointToGPS, hasTransform, transformError } = useTransformToGPS(
	"base_link",
	"gps",
	gpsOrigin,
);
```

### Frame and transform types

The shapes come from `@workspace/ormi-core/types`:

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

### How transforms get populated

Transforms are not registered through a "transform datasource". A datasource that carries TF data feeds the shared transform store, and plugins can participate via the `TRANSFORM_TREE` hook. The store is exposed to the UI through the hooks above (it is a shared Jotai store, not a plugin filter that returns points).

See [Transforms API Reference](Transforms-API).
