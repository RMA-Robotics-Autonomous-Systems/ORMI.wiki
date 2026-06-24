## Transforms & Coordinates

ORMI maintains a TF-style tree of coordinate frames so multi-sensor data can be related spatially (sensor → body → world, GPS → local, etc.). Datasources feed transforms into a shared store; widgets read from it through hooks. There is no single `useTransforms()` hook.

The authoritative state is a **flat edge table** (`TransformTable` — a `Map` from a child frame id to a `TransformEdge`). Each incoming transform is an O(1) upsert keyed by child frame, so re-parenting (a frame's parent changing over time) just works and repeated static delivery is idempotent. World poses, chains, and diagnostics are **derived from the table at read time** — there is no stored tree. A monotonic version counter drives reactivity, so a high-rate TF stream doesn't force a React render per message. Bumps are **leading-edge synchronous + trailing-coalesced**: the first change after a quiet period commits immediately (no timer involved — a dropped or starved callback can never strand consumers on a stale snapshot), while rapid follow-up changes within ~16 ms coalesce into a single trailing `setTimeout` bump (~60 Hz cap). A watchdog in `processTFMessage` force-commits any trailing bump that has overstayed ~100 ms, so under live TF traffic a stuck timer costs at most a brief delay — never a permanent freeze. (A pure-deferred design — rAF or timer — hung every notification on one one-shot callback; one lost callback froze the whole TF UI, observed in production.)

Frames that are only ever referenced as a parent (e.g. a fixed `map` root that is never itself published as a child) are **not** materialised as phantom identity nodes in the table; chain resolution treats the unobserved parent as an identity virtual root at query time. For **display**, `selectWorldFrames` emits each such virtual root as a real `WorldFrame` at the tree origin, flagged `inferred: true` (rendered distinctly — e.g. wireframe — in the 3D tree), with its children parented to it; real edges are never `inferred`.

Table keys are **namespaced by source** as `${datasourceId}::${rawFrameId}`, so two datasources that publish the same bare frame names (e.g. two robots each with `map`/`odom`/`base_link`) stay in independent trees instead of colliding. The bare name is preserved on `rawFrameId` for display, and legacy **bare** frame references (a saved `targetFrame: "base_link"`, a layer's `referenceFrameId`) resolve automatically to the uniquely-matching namespaced frame — so single-source scenes need no change. A bare name that matches more than one source is ambiguous and must be qualified. Helpers: `namespaceFrame`, `frameRawName`, `frameSource`.

### Reading the transforms

The transform hooks are exported from `@workspace/ormi-core/transforms`:

```typescript
import {
	useTransformEdges,
	useTransformTable,
	useTransformFrameCount,
} from "@workspace/ormi-core/transforms";

function FrameStatus() {
	const edges = useTransformEdges(); // TransformEdge[]; optionally filter by source
	const frameCount = useTransformFrameCount(); // number of edges (child frames)

	return <div>{frameCount} frames</div>;
}
```

`useTransformEdges(source?)` returns the live edges; `useTransformTable()` returns a `Map` snapshot for chain/geometry resolution. Both refresh when transforms change. For non-React access, use `getTransformTable()` (treat as read-only) or `subscribeToTransforms(cb)`. Higher-level hooks — `useWorldFrames`, `useWorldPose`, `useFrameDiagnostics` — derive world-space geometry and per-frame diagnostics (see the API reference).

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

// Authoritative flat state:
type TransformEdge = {
	frameId: string; // table key (the child frame)
	rawFrameId: string; // frame id as published
	parentId: string;
	source: string; // datasource that published this edge
	transform: Transform; // child-in-parent, already in THREE convention
	stamp?: number; // header stamp in seconds, if provided
	receivedAt: number; // monotonic ms; drives staleness
	isStatic: boolean; // from /tf_static — never goes stale
	parentObserved: boolean; // was the parent itself seen as a child edge?
};

type TransformTable = Map<string, TransformEdge>;
```

### How transforms get populated

Transforms are not registered through a "transform datasource". A datasource that carries TF data subscribes to its transform topics through the shared datasource subscription registry (READY-waited, refcounted, reconnect-reflushed), converts each transform to the THREE convention at its boundary, and feeds the shared table via `processTFMessage(datasourceId, message, { isStatic })`; plugins can participate via the `TRANSFORM_TREE` hook. Each edge is tagged with its `source`. The store is the single app-wide Jotai store, `appStore` (`packages/ormi-core/src/store.ts`), exposed to the UI through the hooks above (not a plugin filter that returns points).

> **One shared store.** `appStore` is the only Jotai store in the app. The React tree is wrapped in `<Provider store={appStore}>` and every out-of-React atom writer (transforms via `processTFMessage`, remote calls via `setRemoteCalls`, …) targets it. Never use `getDefaultStore()` or an ad-hoc `createStore()`: a write that lands in a different store than the one the `<Provider>` binds is invisible to `useAtomValue`, which silently reports empty/stale state. Hooks that read these atoms pin the store explicitly (`useAtomValue(atom, { store: appStore })`) so a read can never resolve against the wrong store.

**Cleanup is automatic and core-owned.** Datasource plugins do **not** clear their own transforms on unmount (a component unmount can't tell a genuine removal from a transient remount). Instead, the core datasource provider calls `reconcileTransformSources(liveSourceIds)` whenever the configured datasource set changes: any source no longer in the dashboard is dropped **entirely, including its static (`/tf_static`) edges**, so a datasource that left (dashboard switch, deletion) takes its frames with it and can't leak or collide with a later datasource reusing the same frame names. A transiently disconnected but still-configured datasource keeps its frames — staleness, not removal, reflects a dropped connection. (`clearTransformsFromDatasource(id, { includeStatic })` remains the low-level primitive.)

See [Transforms API Reference](Transforms-API).
