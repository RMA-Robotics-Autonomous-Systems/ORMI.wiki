## Type System

ORMI normalizes data into a small set of **webapp types**. A datasource declares, per topic, both the native type it received (`rawType`) and the webapp type the data was converted to (`type`); widgets then declare which webapp types they accept. There is no `TypeRegistry` or `RawTypeConverter` API — the system is a fixed set of types plus their JSON Schemas.

### Webapp types

The canonical list is `WebTypes`, exported from `@workspace/ormi-core/types`:

```
Vector2, Vector3, Vector4, Quaternion, Transform, Color,
PointsCloud, Movement, IMU, number, string, boolean, Image, Pose
```

The corresponding TypeScript shapes (e.g. `Vector3`, `Quaternion`, `Transform`, `Pose`, `PoseStamped`, `Path`, `PointsCloud`, `MapGrid`, `Color`, `Movement`, `IMU`, `CoordinateConvention`) are all exported from `@workspace/ormi-core/types`.

```typescript
import type { Vector3, Quaternion, Transform } from "@workspace/ormi-core/types";
```

### Topic typing

Each `DatasourceTopic` carries both type fields:

```typescript
interface DatasourceTopic {
	topic: string;
	type: string; // the webapp type (one of WebTypes)
	rawType: string; // the datasource-native type (e.g. "sensor_msgs/Imu")
	// …
}
```

A datasource is responsible for converting its native message into the declared webapp `type` before publishing.

### Resolving a JSON Schema for a type

`getSchemaFromStringName(name)` returns the JSON Schema for a known webapp type — used when building configuration forms and checking compatibility:

```typescript
import { getSchemaFromStringName } from "@workspace/ormi-core/types";

const poseSchema = getSchemaFromStringName("Pose");
```

### Widget compatibility

Widgets declare the types they accept via a `TopicSelect` element's `options.dataRequirements.accepts` (see [Creating a Widget](Creating-a-Widget)) — not a `supportedTypes` field. The compatibility utilities in `@workspace/ormi-core/widgets` (e.g. `isTopicCompatible`, `analyzeTopicCompatibility`, `filterCompatibleTopics`, `getWidgetDataSources`) use the topic `type` and these requirements to decide which topics a widget can bind to.

See [Type System API Reference](Type-System-API).
