## Transforms API Reference

Transform hooks and types, exported from `@workspace/ormi-core/transforms` (hooks) and `@workspace/ormi-core/types` (shapes). There is no `useTransforms` hook and no `TransformMessage` type with tuple translation/rotation.

### Hooks

All hooks read through `useSyncExternalStore` against a **version-keyed table snapshot**: the returned `Map` is identity-stable while the table is unchanged and a fresh instance after each change, so hook results are safe `useMemo`/`useEffect` dependencies. Derived hooks key their memos on the snapshot **value**. Never reintroduce version-keyed memos (`void version; …, [version]`) — the React Compiler infers dependencies from the memo body, drops the no-op version read, and freezes the memo on its first result (this stranded every TF widget on stale data in production).

```typescript
// Read a live snapshot of the transform table (refreshed on change).
function useTransformTable(): TransformTable;

// Number of edges (child frames) in the table — roots are not counted.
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

// Raw edges, optionally filtered to one datasource.
function useTransformEdges(source?: string): TransformEdge[];

// Every frame resolved to world space (for 3D rendering). targetFrame restricts to the
// connected component containing that frame (a node id or the tree's unobserved root name).
// Each tree's unobserved root (e.g. a fixed `map`) is included as a frame at the tree origin
// with `inferred: true` (depth 0); real edges follow at depth ≥ 1 and are never inferred.
function useWorldFrames(targetFrame?: string, staleMs?: number): WorldFrame[];

// A single frame's world pose (plain Vector3/Quaternion), or null.
function useWorldPose(
	frameId: string | null | undefined,
): { position: Vector3; rotation: Quaternion } | null;

// Per-frame diagnostics (depth, source, staleness, inferred-root, age).
function useFrameDiagnostics(options?: {
	source?: string;
	staleMs?: number;
}): FrameDiagnostic[];
```

These hooks subscribe to the table version and recompute when transforms change. Staleness is computed against `receivedAt` (monotonic ms), with static (`/tf_static`) frames never stale; the default threshold is 1000 ms.

### Types

```typescript
type CoordinateConvention = "ROS" | "THREE" | "ENU" | "NED" | "NWU" | "CUSTOM";

type Transform = {
	position: Vector4;
	rotation: Quaternion;
	convention?: CoordinateConvention;
};

// Authoritative flat state; world poses / chains / diagnostics derive from this.
type TransformStamp = number; // header stamp in seconds

type TransformEdge = {
	frameId: string;
	rawFrameId: string;
	parentId: string;
	source: string;
	transform: Transform;
	stamp?: TransformStamp;
	receivedAt: number;
	isStatic: boolean;
	parentObserved: boolean;
};

type TransformTable = Map<string, TransformEdge>;
```

### Store access (outside React)

```typescript
function getTransformTable(): TransformTable; // live table — treat as read-only
function subscribeToTransforms(callback: () => void): () => void; // fires on change
// transformVersionAtom: a monotonic counter bumped on each change — synchronously on the first
// change after a quiet period (leading edge), trailing-coalesced (~60 Hz) for rapid follow-ups.
```

### Geometry helpers

`@workspace/ormi-core/transforms` also exports pure helpers used to walk and apply the tree, including `findTransformChain`, `applyTransform`, `applyTransformChain`, `invertTransform`, `multiplyQuaternions`, `rotateVectorByQuaternion`, `localToGPS`, and `gpsToLocal`. World-space accumulation lives in pure selectors — `resolveWorldPose(table, frameId)`, `selectWorldFrames(table, options)`, and `selectFrameDiagnostics(table, options)` — which return plain `Vector3`/`Quaternion` (core is THREE-free); consumers build THREE objects at the boundary. `findTransformChain` resolves an endpoint that appears only as a parent name (an unobserved root) via an identity virtual root, so root-frame endpoints still resolve once synthetic root nodes are no longer stored.

### Feeding transforms

```typescript
function processTFMessage(
	datasourceId: string,
	message: TFMessage,
	options?: { isStatic?: boolean },
): void;

// Drops this datasource's edges. By default keeps its static (/tf_static) edges;
// pass { includeStatic: true } for a full disconnect. Low-level primitive.
function clearTransformsFromDatasource(
	datasourceId: string,
	options?: { includeStatic?: boolean },
): void;

// Core-owned automatic cleanup: drop every transform source NOT in liveSourceIds (including
// its static edges). Called by the core datasource provider when the configured datasource set
// changes; datasource plugins do not clear their own transforms.
function reconcileTransformSources(liveSourceIds: Set<string>): void;
```

Datasources convert each transform to the THREE convention at their boundary before calling `processTFMessage`; updates are O(1) per transform (upsert by child frame), so re-parenting and idempotent static re-delivery are handled for free. Plugins can contribute through the `TRANSFORM_TREE` hook. Consumers always read via the hooks above.

See [Transforms & Coordinates](Transforms) for the overview.
