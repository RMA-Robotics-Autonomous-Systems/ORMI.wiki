## Map Layers API Reference

Reference for the map-server registry. The concepts, the operator flow and the rules are in [Map Layers](Map-Layers).

### Subpaths

| Import                                  | Contents                                                                                                                                       | Safe in                                     |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `@workspace/ormi-core/map-layers/model` | types, `serverKey`, auth, `MapLayerProviderDefinition`, `resolveLayerRefs`                                                                     | API routes, workers, plugins                |
| `@workspace/ormi-core/map-layers`       | the model, plus `mapServersAtom`, `MapServersProvider`, `mapLayersProperty`, selection edits, `MapLayersSelectControl`, `useMapLayerProviders` | client components                           |
| `@workspace/ormi-core/map-layers/map`   | `useMapRasterLayers`, `RasterOverlayLayers`, `MapLayersOverlay`, `composeTransformRequest`, overlay planning                                   | client components inside a react-map-gl map |

The `map` subpath imports `react-map-gl/maplibre` at runtime and is deliberately not re-exported from the barrel. `react-map-gl` and `maplibre-gl` are peer dependencies of `@workspace/ormi-core`.

### Model (`map-layers/model`)

```typescript
interface MapLayerRef {
	serverKey: string;
	layerId: string;
	enabled: boolean;
	opacity: number; // 0..1
}

interface MapLayerEntry {
	id: string;
	title: string;
	bounds?: [w: number, s: number, e: number, n: number]; // WGS84
	minzoom?: number;
	maxzoom?: number; // clamped to the map's ceiling by core
	tileSize: 256 | 512;
	webMercator: boolean; // false: listed, never selectable
	params: Record<string, string>; // adapter-private, never credentials
}

interface MapServerSettings {
	url: string; // http(s), no userinfo
	auth?: MapServerAuth;
}

interface MapServerRecord {
	id: string;
	serverKey: string;
	adapterId: string;
	title: string;
	settings: MapServerSettings;
	catalog: MapLayerEntry[] | null;
	catalogFetchedAt: string | null; // ISO
}

interface MapServerPreset {
	id: string;
	title: string;
	settings: MapServerSettings;
}

interface DiscoveryContext {
	signal: AbortSignal;
	fetch: (url: string) => Promise<Response>; // auth applied
}

type DiscoveryFailureReason =
	| "unreachable"
	| "blocked-insecure"
	| "cors"
	| "unauthorized"
	| "not-a-server";

type DiscoveryResult =
	| { status: "ok"; layers: MapLayerEntry[] }
	| { status: "error"; reason: DiscoveryFailureReason; detail?: string };
```

### Identity

| Function                                  | Returns                                                                                               |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `parseServerUrl(raw)`                     | `{ ok: true, url }` or `{ ok: false, problem: "invalid" \| "protocol" \| "userinfo" }`. Never throws. |
| `hasUserinfo(raw)`                        | whether the URL carries a username or password                                                        |
| `serverUrlPrefix(raw)`                    | `origin + pathname`, no trailing slash, query or fragment. Throws `MapServerUrlError`.                |
| `serverKey(adapterId, url)`               | `${adapterId}:${serverUrlPrefix(url)}`. Throws `MapServerUrlError`.                                   |
| `isUnderServerPrefix(requestUrl, prefix)` | path-segment match of a request against a prefix; `false` for an unparseable URL                      |

### Auth

```typescript
type MapServerAuthKind = "none" | "basic" | "bearer" | "query-token" | "header";

type MapServerAuth =
	| { kind: "none" }
	| { kind: "basic"; username: string; password: string }
	| { kind: "bearer"; token: string }
	| { kind: "query-token"; token: string; param?: string } // param only when the adapter fixes none
	| { kind: "header"; name: string; value: string };

interface MapServerAuthCapability {
	kinds: readonly MapServerAuthKind[];
	queryParam?: string; // e.g. "authkey", "access_token"
}
```

| Export                                                 | Purpose                                                                                                        |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| `mapServerAuthProperty(cap)`                           | schema fragment for `auth`: a `oneOf` over the declared kinds, secrets `writeOnly`, default `{ kind: "none" }` |
| `resolveMapServerAuth(auth, cap)`                      | `{ query?, headers? }`; `{}` for none, an undeclared kind, or an empty secret                                  |
| `applyQueryParams(url, query)`                         | appends params to a URL or a tile template without encoding `{z}`/`{bbox-epsg-3857}`                           |
| `createAuthedFetch(resolved, serverUrl, signal)`       | builds a `DiscoveryContext.fetch`; auth applied only under `serverUrl`'s prefix (`authForUrl`)                 |
| `mergeMapServerAuthSecrets(incoming, stored)`          | keeps stored secrets an edit omitted or sent blank, when the kind is unchanged                                 |
| `redactMapServerAuth(auth)`                            | a copy with every secret leaf removed                                                                          |
| `MAP_SERVER_SECRET_FIELDS` / `MAP_SERVER_SECRET_PATHS` | `password`, `token`, `value` / `auth.password`, `auth.token`, `auth.value`                                     |
| `isMapServerSecretField(field)`                        | whether a key under `auth` is a secret                                                                         |

| Export                                          | Purpose                                                                                 |
| ----------------------------------------------- | --------------------------------------------------------------------------------------- |
| `authForUrl(url, serverUrl, resolved)`          | `resolved` when `url` lies under the server's prefix, else `{}`                         |
| `sanitizeAttribution(html)`                     | escaped text plus rebuilt `http(s)` links, applied before MapLibre's `innerHTML`        |
| `isAbortError(e)` / `classifyFetchFailure(url)` | abort test / `"cors"` or `"unreachable"` after a rejected fetch (pass the pre-auth URL) |
| `formatCatalogueAge(fetchedAt, now?)`           | "Updated 3 days ago", "Not discovered yet"                                              |

### Adapter definition

```typescript
interface MapLayerProviderDefinition<
	S extends MapServerSettings = MapServerSettings,
> {
	id: string; // part of serverKey
	name: string;
	schema: JsonSchema;
	uischema?: UISchemaElement;
	data: S; // satisfies schema.required
	summaryProps?: readonly string[]; // allowlist, never "auth"
	auth: MapServerAuthCapability;
	discover(settings: S, ctx: DiscoveryContext): Promise<DiscoveryResult>;
	toSource(layer: MapLayerEntry, settings: S): RasterSourceSpec; // pure, no credentials
	presets?: readonly MapServerPreset[];
}
```

Registered on `PluginsHooks.MAP_LAYER_PROVIDERS` (`"plugins-map-layer-providers"`), a filter over `MapLayerProviderDefinition[]`. Read with `useMapLayerProviders()`, which subscribes to late registrations and keeps the first definition of each id.

### Resolution

```typescript
type ResolvedLayer =
	| { kind: "ok"; ref; server; entry; source: RasterSourceSpec; id: string }
	| { kind: "missing-server"; ref }
	| { kind: "missing-layer"; ref; server }
	| { kind: "adapter-unavailable"; ref; adapterId: string }
	| { kind: "not-web-mercator"; ref; server; entry };

resolveLayerRefs(refs, servers, providers, { maxZoom }): ResolvedLayer[];
rasterLayerId(serverKey, layerId): string; // "ormi-raster-<hash>-<safe id>"
```

One result per ref, in registry order (server position, then catalogue position, then input order for refs that cannot be placed). An `ok` source is the adapter's source plus query auth on every tile template, the entry's `bounds`, `minzoom`, and `maxzoom` clamped to `maxZoom`.

### Registry state (`map-layers`)

```typescript
type MapServersState =
	| { status: "unavailable" } // no provider mounted
	| { status: "waiting" }
	| { status: "settled"; servers: MapServerRecord[] }
	| { status: "failed" };
```

| Export                                                                          | Purpose                                                                                                                 |
| ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `mapServersAtom`                                                                | the state; read with `useAtomValue(mapServersAtom, { store: appStore })`                                                |
| `setMapServersState(state)` / `setMapServers(servers)` / `getMapServersState()` | write or read on `appStore` outside React (the settings page settles the list after an edit)                            |
| `mapLayerHealthAtom`, `mapLayerHealthKey`, `setMapLayerHealth`                  | per-layer session health (`"not-responding"`)                                                                           |
| `MapServersProvider`                                                            | props `onLoad: () => Promise<MapServerRecord[] \| null>`, `settingsHref?`; loads once, back to `unavailable` on unmount |
| `useMapServersRegistry()` / `useMapServersRegistryOptional()`                   | `{ refresh(): Promise<boolean>, settingsHref? }`; a failed refresh keeps a settled list                                 |

### Widget setting (`map-layers`)

| Export                                                               | Purpose                                                                                 |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `mapLayersProperty({ title, description? })`                         | array-of-`MapLayerRef` schema carrying the `mapLayersSelect` keyword                    |
| `MAP_LAYERS_SELECT_KEYWORD`                                          | `"mapLayersSelect"`                                                                     |
| `hasMapLayersSelectMarker(schema)`                                   | tester predicate                                                                        |
| `readMapLayerRefs(value)` / `isMapLayerRef(value)`                   | read a stored value as well-formed refs (view only)                                     |
| `buildMapLayerSelectView(servers, value, providers, health?)`        | groups per server plus stale refs                                                       |
| `setMapLayerEnabled`, `setMapLayerOpacity`, `removeMapLayerRef`      | pure edits on the raw stored array; unknown items are carried through                   |
| `describeStaleMapLayerRef(item)`                                     | the dialog's wording for a stale ref                                                    |
| `filterMapLayerRows(rows, query)`, `MAP_LAYER_FILTER_THRESHOLD` (12) | the long-catalogue filter                                                               |
| `MapLayersSelectControl`                                             | props `value`, `onChange(next)`, `label?`, `description?`, `enabled?`, `errors?`, `id?` |
| `mapLayersSelectTester`                                              | rank 20, above the array-list renderer                                                  |

Switching a never-touched layer on appends `{ enabled: true, opacity: 1 }`; switching off keeps the ref and its opacity.

### Map runtime (`map-layers/map`)

```typescript
useMapRasterLayers(refs: unknown, { maxZoom }): {
	layers: RasterOverlayLayer[]; // enabled ok refs, bottom first
	resolved: ResolvedLayer[]; // every ref
	transformRequest: RequestTransformFunction; // identity-stable
};

<RasterOverlayLayers layers={raster.layers} beforeIds={[ORMI_STYLE_ANCHORS.overlay, fallback]} /> // resolved against the live map
handleMapError(event): void; // <Map onError>: logs without query strings
<MapLayersOverlay layers={raster.layers} mapRef?={ref} className?={...} />

composeTransformRequest(a, b): RequestTransformFunction; // a first, b sees a's URL, headers merged
```

Lower-level, for hosts that build their own: `toRasterOverlayLayers(resolved)`, `planRasterOverlay(layers, beforeId)` (topmost first, each `beforeId` the layer above), `buildMapServerHeaderRules(resolved, providers)`, `createScopedTransformRequest(rules)`, `createTileHealthTracker(getLayers)`, `TILE_ERROR_THRESHOLD` (3), `stripQueryStrings(text)`.

### HTTP API (`apps/web`)

All routes use `withAuth`, Zod and `apiResponse`. The owner is always the session user; another user's id answers 404, like an id that does not exist. The client wrapper is `mapServerApi` (`apps/web/lib/api/map-server-api.ts`), returning `ApiResult<T>`.

| Method and path                    | Body                                       | Success                                             | Errors                                                                                                |
| ---------------------------------- | ------------------------------------------ | --------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `GET /api/map-servers`             | none                                       | `MapServerRecord[]`, stored order, secrets included | 401, 500                                                                                              |
| `POST /api/map-servers`            | `{ adapterId, title, settings, catalog? }` | 201 `MapServerRecord`, appended last                | 400, 401, 409 already registered or 100 servers reached, 413, 500                                     |
| `PUT /api/map-servers/:id`         | `{ title?, settings? }` (at least one)     | `MapServerRecord`                                   | 400 (incl. a missing secret on a new kind or a new server, as a field error), 401, 404, 409, 413, 500 |
| `DELETE /api/map-servers/:id`      | none (any body refused)                    | `{ success: true }`                                 | 400, 401, 404, 500                                                                                    |
| `PUT /api/map-servers/:id/catalog` | `{ catalog: MapLayerEntry[] }`             | `MapServerRecord`, `catalogFetchedAt` stamped       | 400, 401, 404, 413, 500                                                                               |

`serverKey` is computed on the server from `adapterId` and `settings.url`. A changed URL re-keys the record, clears its catalogue and keeps no stored secret: the `PUT` must carry it again. Every body is read through `readJsonBody` (`apps/web/lib/api-utils.ts`): a declared `Content-Length`, or a streamed body, over `MAP_SERVER_LIMITS.bodyBytes` (about 1 MB) is a 413 before parsing. A user has at most 100 servers (`MAP_SERVER_LIMITS.serversPerUser`; a create beyond it is a 409 with `code: "map-server-limit"`). Every response, the 401 included, carries `Cache-Control: no-store` (`withNoStore`, outside `withAuth`). Zod covers only the envelope (an `http(s)` URL without userinfo, no settings URL whose query has a credential-like key, a known `auth.kind` shape asserted equal to `MAP_SERVER_AUTH_FIELDS` by a test, bounded settings, at most 2000 catalogue entries and 1 MB serialized, at most 16 `params` of 512 characters, no credential-like `params` keys or param URLs, no `<` in `params.attribution`); adapter-specific validation is AJV in the client form, because the server has no plugin registry. The server never fetches a registered URL.

The `MapServer` model (`apps/web/prisma/schema.prisma`): `id`, `userId` (cascade on user delete), `serverKey`, `adapterId`, `title`, `settings Json`, `catalog Json?`, `catalogFetchedAt`, `position`, timestamps, unique on `(userId, serverKey)`. Only `apps/web/lib/data/prisma-map-servers.ts` touches it.
