## Type System API Reference

The webapp type definitions and helpers, exported from `@workspace/ormi-core/types`. There is no `TypeRegistry`, `RawTypeConverter`, `TypeDefinition`, or `TypeConverter` — those do not exist.

### `WebTypes`

The list of recognized webapp type names:

```typescript
const WebTypes: string[];
// ["Vector2","Vector3","Vector4","Quaternion","Transform","Color",
//  "PointsCloud","Movement","IMU","number","string","boolean","Image","Pose"]
```

### `getSchemaFromStringName`

Resolve a JSON Schema for a known type name:

```typescript
function getSchemaFromStringName(name: string): JSONSchema7;
```

### Exported type shapes

From `@workspace/ormi-core/types`:

```typescript
type Vector2 = { x: number; y: number };
type Vector3 = Vector2 & { z: number };
type Vector4 = Vector3 & { w: number };
type Quaternion = { x: number; y: number; z: number; w: number };

type CoordinateConvention = "ROS" | "THREE" | "ENU" | "NED" | "NWU" | "CUSTOM";

type Transform = { position: Vector4; rotation: Quaternion; convention?: CoordinateConvention };
type Pose = { position: Vector3; orientation: Quaternion };
type PoseStamped = Pose & { /* timestamped pose fields */ };
type Path = { /* sequence of poses */ };
type PointsCloud = { /* point buffer */ };
type MapGrid = { /* occupancy grid */ };
type Color = { /* r,g,b,a */ };
type Image = ImageBitmap;

interface Movement { /* linear/angular velocity */ }
interface IMU { /* orientation + acceleration + angular velocity */ }
```

(See `packages/ormi-core/src/types/` for the exact field lists.)

### Compatibility helpers

Topic/widget compatibility is computed by functions in `@workspace/ormi-core/widgets`, including `isTopicCompatible`, `analyzeTopicCompatibility`, `filterCompatibleTopics`, `getWidgetDataSources`, `buildPropertyTree`, and `analyzeSchemaProperties`. These compare a topic's `type` against a widget's `TopicSelect` `dataRequirements.accepts`.

See [Type System](Type-System) for the conceptual overview.
