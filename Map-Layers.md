## Map Layers

Raster overlays on ORMI maps (GeoServer layers, TiTiler COGs, any OGC WMS, any XYZ template) come from **one place**: the operator's own map-server registry. A server is registered once, as a user setting, and its layers can then be switched on in **every** map widget from that widget's configuration dialog. No map widget keeps its own list of raster sources.

The contract lives in core (`packages/ormi-core/src/map-layers/`). The server types are adapters registered on `PluginsHooks.MAP_LAYER_PROVIDERS`; ORMI ships four of them in `plugins/ormi-map-servers`. Persistence is the `MapServer` table behind `/api/map-servers` in `apps/web`.

For type signatures see [Map Layers API](Map-Layers-API).

### Operator flow

1. **Register a server** on **Settings > Map servers** (`/dashboard/settings/map-servers`). Pick a type (every adapter on `MAP_LAYER_PROVIDERS`), fill the adapter's form (URL, type-specific options, authentication), and run discovery ("Test connection"). Discovery runs in the browser, straight against the server, and its result is stored with the record as a **catalogue snapshot**. A type may offer **presets**: the `xyz` adapter offers "Public overlays" (OpenSeaMap, OpenRailwayMap, Waymarked Trails hiking, CyclOSM). Once added, a preset is an ordinary stored server that can be edited, refreshed and removed.
2. **Enable layers in a map.** Open a map widget's configuration dialog. The **Map layers** field lists every registered server, in registry order, with its type and catalogue age, and one row per layer: a switch, the title, and an opacity slider (enabled while the layer is on). A catalogue with more than 12 layers gets a filter box. Edits go through the dialog's normal commit: Cancel discards them.
3. **Find a layer on the map.** Each map shows a small **Layers** overlay listing the layers it currently draws, each with a centre button that fits the map to that layer's bounds. Layers published by a GeoServer are often 100 to 200 m across and invisible below about z15, so this is how an operator finds them. The overlay selects nothing; switching and opacity stay in the dialog.
4. **Refresh** on the settings page is the only re-discovery. Maps never fetch capabilities on open; they draw from the snapshot. A failed refresh keeps the previous snapshot.

Removing a server is allowed for every server, presets included. Maps that used its layers keep their settings and name the layers as missing (see [Stale states](#stale-states)). Changing a server's URL **re-keys** it and drops its catalogue (a snapshot of another address describes another server), so maps that referenced the old address also see "Server not registered" until they are re-pointed.

### What is stored where

| What                         | Where                                       | Notes                                                                    |
| ---------------------------- | ------------------------------------------- | ------------------------------------------------------------------------ |
| A server (`MapServerRecord`) | `MapServer` row, per user                   | `serverKey`, `adapterId`, `title`, `settings` (auth included), `catalog` |
| Which layers a map shows     | the widget's settings, `mapLayers`          | `MapLayerRef[]`, identity only, never a credential                       |
| Layer health                 | `mapLayerHealthAtom` on `appStore`, session | "Not responding" after 3 consecutive tile errors, cleared on next tile   |
| The live registry            | `mapServersAtom` on `appStore`              | written by `MapServersProvider`, read by the dialog and every map        |

A map server is **not a datasource**. Datasources are per-workspace instances with topics, readiness and subscriptions; a tile server has none of that, and registering it per workspace is the repetition this feature removes. The adapter definition reuses the datasource definition's _shape_ (`schema`, `data`, `summaryProps`), not its lifecycle.

A `MapLayerRef` is:

```typescript
interface MapLayerRef {
	serverKey: string; // canonical server identity
	layerId: string; // adapter-scoped, e.g. "spain:atlas_road_aidedex_v1"
	enabled: boolean; // a switched-off ref is kept
	opacity: number; // 0..1, kept while disabled
}
```

`serverKey` is `${adapterId}:${origin}${pathname}`: lower-case host, default port dropped, no trailing slash, no query, no fragment. It is identity in the way datasource configuration identity is: a copied workspace or a template resolves its refs against **another user's** registration of the same server. A URL that carries userinfo (`https://user:pass@host`) is **refused**, not stripped, both by `parseServerUrl` and by the API: a key with a credential in it would be persisted into every widget that references the server.

### Browser-direct, no proxy

Discovery and tiles are fetched by the **operator's browser**, directly from the server. The ORMI server never fetches a registered URL. Two reasons:

- **Vantage.** A URL means what it means on the operator's machine. `http://localhost:8095` is the operator's GeoServer, not the ORMI container.
- **No SSRF surface.** The `/api/map-servers` routes store records and snapshots; they never dereference what they store.

The consequences are the browser's rules, stated below.

#### Mixed content

On an `https:` page, a tile or capabilities request to a plain `http:` server is blockable mixed content (MapLibre loads tiles with `fetch`). Discovery checks this before any request and reports `blocked-insecure` for an `http:` URL whose host is not loopback. `http://localhost`, `127.0.0.1` and `[::1]` are trustworthy origins and pass. The way out is the same as for `ws://` robots: serve the tile server over HTTPS, or allow insecure content for the ORMI site in the browser. There is no proxy fallback.

#### CORS

The server must answer cross-origin requests from the ORMI origin. `Access-Control-Allow-Origin: *` is enough for anonymous and query-token servers, since requests are never credentialed. **Header and basic auth add a preflight**: an `Authorization` (or custom) header makes every tile request a non-simple request, and the server's `Access-Control-Allow-Headers` must **name the header explicitly**. A wildcard `*` never covers `Authorization`. GeoServer's stock Jetty CORS filter does not list it; add it to `cors.allowed.headers` (or the equivalent) before choosing basic auth. Discovery reports `cors` when `fetch` rejects but an opaque `no-cors` probe gets an answer, which is what a refused preflight looks like.

### Authentication

Each adapter **declares** the auth kinds its server type supports (`MapServerAuthCapability`). Core owns the schema fragment (`mapServerAuthProperty(cap)`, a static `oneOf` over the declared kinds, `"none"` first and default) and the one function that turns a stored auth into wire material (`resolveMapServerAuth`). Adapters never see a credential.

| Adapter     | Kinds                                                                  |
| ----------- | ---------------------------------------------------------------------- |
| `geoserver` | none, basic, query token (`authkey`, needs GeoServer's authkey module) |
| `ogc-wms`   | none, basic                                                            |
| `titiler`   | none, bearer, query token (`access_token`)                             |
| `xyz`       | none, query token (parameter name stored with the auth), custom header |

How each kind travels:

- **Query token**: core appends the parameter to every tile template the adapter returns (and to a TileJSON `url`), and to discovery URLs through `DiscoveryContext.fetch`.
- **Basic, bearer, custom header**: headers. `useMapRasterLayers` returns a `transformRequest` that adds a server's headers **only** to requests whose URL is under that server's `origin + pathname` (`isUnderServerPrefix`, a path-segment match: `/geoserver` does not cover `/geoserver2`). A credential never rides along to the basemap or another host. A request URL that cannot be parsed never gets one.
- A kind the adapter does not declare is never sent.
- **Every path is scoped the same way.** The map's `transformRequest`, discovery (`createAuthedFetch(resolved, serverUrl, signal)`) and the Test-connection tile probe all go through `authForUrl`, so a query token or header is applied only to a URL under the server's prefix. A capabilities document or catalogue that points at another host is fetched bare.

Secrets (`auth.password`, `auth.token`, `auth.value`, listed once in `MAP_SERVER_SECRET_FIELDS`) are marked `writeOnly` by core, so the JSON Forms text control renders them masked with a show/hide toggle and `autoComplete="new-password"`. They are returned **only on the owner's own reads** (the owner is the session user, never an id from the request), are never logged (API errors log the error name and Prisma code only), and are never in `summaryProps`, a `MapLayerRef`, a catalogue entry's `params` or a `serverKey`. An edit that omits a secret, or sends it blank, keeps the stored one as long as the kind is unchanged. A secret belongs to the server it was typed for: an edit whose URL changes the `serverKey` keeps **none**. The edit dialog stops merging the stored secrets, asks for them again and warns "Maps using this server's layers show them as missing.", and the API answers a re-keying `PUT` that omits the secret (or the whole auth) with a 400 naming the field.

**No credential in a URL.** A server URL, an XYZ template or a TiTiler COG URL whose query has a credential-like key (`password`, `secret`, `token`, `authkey`, `api_key`, `key`, `signature`, `credential`, `X-Amz-*`) is refused: by discovery (`not-a-server`, naming the key and pointing at the Authentication field), by the form, and by the API. Use the Authentication field, which core scopes to the server and keeps secret. Layer ids follow the same rule: an XYZ or TiTiler layer id is the title's slug plus a short hash of the template or COG URL with its query removed (`roads-1x2y3z4`), never the URL itself, because the id is persisted in every widget that shows the layer. Renaming such a layer changes its id, and maps that used the old one show it as missing.

**Attributions are text.** An attribution comes from a third-party server and MapLibre writes it with `innerHTML`, so core reduces it to escaped text with `http(s)` links rebuilt from scratch (`sanitizeAttribution`). The API refuses `<` in a catalogue `params.attribution`; the XYZ adapter stores its attribution as plain text.

**What cannot be hidden from the browser.** Whatever the browser sends to fetch a tile is in the browser: the operator's devtools show the header or token, and any script on the page can read it. A query token is also in every tile URL, so it lands in the network panel, the tile server's access logs and any intermediary's logs (core strips query strings from the tile-error messages it logs). Owner-only reads keep a credential from **other ORMI users**, nothing more. Use read-only credentials scoped to the published layers, never an admin account.

### Stale states

Every stored ref resolves to exactly one state; none is ever dropped or rewritten until the operator removes it.

| State                 | Meaning                                                     | Dialog shows                              | Map draws  |
| --------------------- | ----------------------------------------------------------- | ----------------------------------------- | ---------- |
| `ok`                  | server, adapter and catalogue entry all present             | a normal row                              | if enabled |
| `missing-server`      | no registered server has this `serverKey`                   | `Server not registered (<serverKey>)`     | nothing    |
| `missing-layer`       | the server's snapshot no longer lists this layer            | `Layer not on <server title>`             | nothing    |
| `adapter-unavailable` | the server's type is not in this build, or `toSource` threw | `Server type not available (<adapterId>)` | nothing    |
| `not-web-mercator`    | the layer is in the catalogue but has no EPSG:3857 path     | a listed row, not switchable              | nothing    |

The three unresolvable states are grouped under **Not available** in the unsupported-configuration vocabulary (dashed border, puzzle icon, the named id, **Remove**). A layer that keeps failing at tile level carries "Not responding" on its row next time the dialog opens; the map itself draws nothing extra.

The registry itself has four states (`mapServersAtom`), and the dialog never writes the stored array in any but the last:

| Registry      | Dialog                                                      |
| ------------- | ----------------------------------------------------------- |
| `unavailable` | "Map servers are not available here." (no provider mounted) |
| `waiting`     | "Loading map servers"                                       |
| `failed`      | "Map servers could not be loaded. Saved layers are kept."   |
| `settled`     | the server groups, or "No map servers" with a settings link |

Stored settings from before this feature (`customLayers` on the standard map, `overlays` on the C2 mission map) are no longer read. They are undeclared leftovers, which the stale-configuration rule never reports as a mismatch; the layers they held are re-added through a server.

### For widget authors: putting map layers on a map

Any MapLibre map widget gets the registry in four steps. Imports come from two subpaths: `@workspace/ormi-core/map-layers` (schema helper, React-free apart from the dialog control) and `@workspace/ormi-core/map-layers/map` (the react-map-gl runtime, kept out of the barrel per the worker-import rule).

**1. Declare the setting.** Put `mapLayersProperty` in the schema and `[]` in `data`, and keep it out of `required`, so the dialog is valid on open:

```typescript
import { mapLayersProperty } from "@workspace/ormi-core/map-layers";

schema: {
	type: "object",
	properties: {
		mapLayers: mapLayersProperty({ title: "Map layers" }),
	},
},
data: { mapLayers: [] },
```

The property is a plain array of `MapLayerRef` carrying a `mapLayersSelect` keyword. Core's `mapLayersSelect` renderer (in `coreRenderer`) draws the per-server list **at render**, from the live registry. Never build the server or layer list into the schema as a `oneOf`/`enum`: it belongs to the user, changes at runtime, and validation must not depend on it. Place the control in the uischema like any other (`{ type: "Control", scope: "#/properties/mapLayers" }`).

**2. Resolve and draw.** Call the hook with the stored value and the map's zoom ceiling, pass its `transformRequest` to `<Map>`, and render `RasterOverlayLayers` inside it:

```tsx
import { MAP_MAX_ZOOM, ORMI_STYLE_ANCHORS } from "@workspace/utils";
import {
	handleMapError,
	RasterOverlayLayers,
	useMapRasterLayers,
} from "@workspace/ormi-core/map-layers/map";

const raster = useMapRasterLayers(settings.mapLayers, {
	maxZoom: MAP_MAX_ZOOM,
});

<Map
	mapStyle={mapStyle}
	maxZoom={MAP_MAX_ZOOM}
	transformRequest={raster.transformRequest}
	onError={handleMapError}
>
	<RasterOverlayLayers
		layers={raster.layers}
		beforeIds={[ORMI_STYLE_ANCHORS.overlay, "my-widget-fallback-layer"]}
	/>
	{/* the widget's own sources and layers */}
</Map>;
```

- **`beforeIds` are bare candidate ids, resolved against the live map.** This is the one sanctioned exception to "a `beforeId` always comes from `resolveAnchor`": `RasterOverlayLayers` adds its layers with no `beforeId` and moves them under the first candidate the **live** map contains (`applyRasterLayerOrder`), after every render and on every `styledata`, so it never names a layer the map lacks. Resolving against the style object instead is wrong during a basemap swap: the new style's anchor is computed while the live map still has the old style, and the overlay was lost until a reload. Put the overlay anchor first and a layer your widget always adds as the fallback (the C2 map uses `"c2-features-fill"`, the standard map its grid layer, the bag analyzer `"gps-track"`); with none present the stack is appended. Anything else that stacks with the overlay must resolve the same way: C2's radar does (`RainviewerOverlay` uses `applyRasterLayerOrder` too, and while it is on the map-server stack sits under its hidden `c2-rainviewer-anchor`, so the radar draws above every map-server layer).
- **`onError={handleMapError}` on every map.** MapLibre's default logs the raw error, request URL included, and a query token rides in that URL. `handleMapError` logs the message with every query string removed (a source error as a warning).
- `RasterOverlayLayers` renders declarative `<Source>`/`<Layer>` children as one contiguous stack. They re-add themselves on a style event and never change the style object, so imperative layers (C2's terra-draw) survive and a basemap swap re-applies the stack by itself.
- Draw order is **registry order** (server position, then catalogue position), never the order switches were clicked. Layer and source ids are `ormi-raster-<hash(serverKey)>-<layerId>`.
- Each source carries the layer's `bounds` (so MapLibre never requests world-wide tiles for a 200 m layer) and a `maxzoom` clamped to `maxZoom`. No layer `maxzoom` is set: that would hide the layer past a depth instead of overzooming it.
- `transformRequest` is **identity-stable** for the life of the component and reads its header rules at call time, so an auth change applies to the next tile without remounting the map. A widget with its own `transformRequest` composes the two: `composeTransformRequest(mine, raster.transformRequest)`.
- Only enabled `ok` refs are drawn. Until the registry settles nothing is drawn, and the stored refs are only read.

**3. Offer centre-on-layer.** Render `MapLayersOverlay` somewhere in the map's own chrome (the standard map puts it in its control panel, C2 in its in-map panel). It lists `raster.layers` with a centre button each and renders nothing when no layer is drawn. Inside `<Map>` it finds the map itself; outside, pass `mapRef`.

```tsx
<MapLayersOverlay layers={raster.layers} mapRef={mapRef} />
```

Keep it clear of the MapLibre attribution (bottom-right), which is a licence requirement.

**4. Hosts that are not a config dialog.** A surface with no JSON Forms dialog (a plugin page's own settings) renders the same control directly: `MapLayersSelectControl` (`@workspace/ormi-core/map-layers`) takes `value` and `onChange(next)` and behaves exactly like the dialog field.

`raster.resolved` carries every ref with its state, for a host that wants to name stale refs itself.

The registry is provided by `MapServersProvider` (`@workspace/ormi-core/map-layers`), which the web app mounts once in `apps/web/app/(home)/layout.tsx` (through `MapServersHost`), so workspaces and plugin pages share one registry; it calls an `onLoad` that returns the user's records and publishes them on `mapServersAtom` (`appStore`). Outside it (tests, foreign hosts) the state is `unavailable` and maps draw nothing.

### Writing a new adapter

An adapter is a `MapLayerProviderDefinition` (types from `@workspace/ormi-core/map-layers/model`, the React-free subpath) pushed onto `PluginsHooks.MAP_LAYER_PROVIDERS` from a plugin constructor:

```typescript
import { Plugin, PluginsHooks } from "@workspace/ormi-plugins";
import {
	mapServerAuthProperty,
	type MapLayerProviderDefinition,
	type MapServerAuthCapability,
	type MapServerSettings,
} from "@workspace/ormi-core/map-layers/model";

interface MySettings extends MapServerSettings {
	url: string;
}

const AUTH: MapServerAuthCapability = { kinds: ["none", "bearer"] };

export const myProvider: MapLayerProviderDefinition<MySettings> = {
	id: "my-server", // part of every serverKey: never rename it
	name: "My server",
	schema: {
		type: "object",
		properties: {
			url: { type: "string", title: "URL", default: "" },
			auth: mapServerAuthProperty(AUTH),
		},
		required: ["url"],
	},
	data: { url: "", auth: { kind: "none" } },
	summaryProps: ["url"],
	auth: AUTH,
	async discover(settings, ctx) {
		let res: Response;
		try {
			res = await ctx.fetch(`${settings.url}/layers.json`);
		} catch (error) {
			if (ctx.signal.aborted) throw error;
			return { status: "error", reason: "unreachable" };
		}
		if (res.status === 401 || res.status === 403)
			return { status: "error", reason: "unauthorized" };
		if (!res.ok) return { status: "error", reason: "not-a-server" };
		const body = (await res.json()) as { id: string; title: string }[];
		return {
			status: "ok",
			layers: body.map((l) => ({
				id: l.id,
				title: l.title,
				tileSize: 256,
				webMercator: true,
				params: {},
			})),
		};
	},
	toSource(layer, settings) {
		return {
			type: "raster",
			tileSize: layer.tileSize,
			tiles: [`${settings.url}/tiles/${layer.id}/{z}/{x}/{y}.png`],
		};
	},
};

// in the plugin constructor
this.addFilter(PluginsHooks.MAP_LAYER_PROVIDERS, {
	id: "my-map-server-providers",
	priority: 10,
	filter: (providers: MapLayerProviderDefinition[]) => {
		if (!providers.some((p) => p.id === myProvider.id))
			providers.push(myProvider);
		return providers;
	},
});
```

Rules the contract relies on:

- **Valid on open**: `data` satisfies every `schema.required`. Embed `mapServerAuthProperty(cap)` under `auth`; never declare secret fields yourself, so none can be left unmarked.
- **`summaryProps` is an allowlist** of settings keys safe to show on the settings row (the URL). Never `auth`, never a secret.
- **`discover` fetches only through `ctx.fetch`**, which applies the stored auth, and honours `ctx.signal`. Expected failures are returned as a `DiscoveryResult` error with a reason (`unreachable`, `blocked-insecure`, `cors`, `unauthorized`, `not-a-server`), never thrown; an abort is re-thrown. The `ormi-map-servers` adapters share helpers for this (`checkInsecure`, `fetchText`) in `src/shared/discovery-fetch.ts`.
- **A layer with no Web Mercator path** is still returned, with `webMercator: false`, so the operator sees it exists.
- **`toSource` is pure and synchronous** and never carries a credential: core appends query auth, sets `bounds` and clamps `maxzoom`. Use `{z}/{x}/{y}` or `{bbox-epsg-3857}`; expand subdomains yourself (MapLibre does not expand Leaflet's `{s}`). A `toSource` that throws makes the ref `adapter-unavailable` (with a console warning) instead of breaking the map.
- **`params` on a catalogue entry is adapter-private** (matrix set, format, style) and never a credential. The API refuses a snapshot whose `params` keys look like one.
- **Import runtime values only from `@workspace/ormi-core/map-layers/model`**, never a barrel that reaches React.
- `presets` (optional) are ready-made servers offered in Settings > Add; once added they are ordinary records.

`MAP_LAYER_PROVIDERS` is not read during the dashboard shell's render; its readers (`useMapLayerProviders`, used by the dialog control, the maps and the settings page) subscribe with `usePluginFiltersRevision`, so an adapter registered late still appears. The first registration of an id wins.

The shipped adapters, their settings and their discovery strategy (GeoServer reads GWC WMTS and WMS capabilities, never the REST API) are documented in `plugins/ormi-map-servers/README.md`.
