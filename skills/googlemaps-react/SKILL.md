---
name: googlemaps-react
description: "Use for React 19+ web apps (react >= 19, including 19.x RC/canary, Next.js 15+, greenfield apps, and chat-only React Q&A) building 2D or 3D Google Maps with @googlemaps/react and native <gmp-*> elements. Do NOT use for React <=18, existing @vis.gl/react-google-maps codebases (unless migrating), React Native/Expo, or Preact; use gmp-framework-react for React <=18 or existing @vis.gl apps."
license: Apache-2.0
metadata:
  version: 1.0.0
---

> [!IMPORTANT] **Core Dependency:** When used alongside the `google-maps-platform` entry skill, follow its global compliance, ToS (`compliance-review`), and sub-skills-first workflow. Ignore `@vis.gl/react-google-maps` snippets if you consult `maps-javascript-api-javascript/references/*.md` on a React 19+ app.

# Working with @googlemaps/react

> [!IMPORTANT] **React Version Check (Inspect `package.json` First):**
> 1. Locate the target app's `package.json` (in monorepos, inspect the target workspace package such as `apps/web/package.json` and resolve `"catalog:"` entries in `pnpm-workspace.yaml`).
> 2. **Exclude React Native / Expo:** If `react-native` or `expo` is present, **stop**; neither web-DOM React skill applies.
> 3. **Exclude Preact / `preact/compat`:** If `preact` or `npm:@preact/compat` is aliased as `react`, **stop**; `@googlemaps/react` requires React 19's `use()` hook (which fails on `preact/compat`). Use `@googlemaps/js-api-loader` + native `<gmp-*>` custom elements directly.
> 4. **Switch to `gmp-framework-react` (`@vis.gl/react-google-maps`)** when `@vis.gl/react-google-maps` is already installed (and the user did not request migration) **or** React major version is `< 19` (including Next.js 14).
> 5. **Use THIS skill (`googlemaps-react`, `@googlemaps/react`)** when React major version is `>= 19` (including `19.0.0-rc-*` / `canary` and Next.js 15/16) without existing `@vis.gl/react-google-maps`, for greenfield web apps, or for chat-only Q&A with no workspace.

`@googlemaps/react` provides minimal React 19+ bindings for official Google Maps
Platform web components — both **2D** (`<gmp-map>`, `<gmp-advanced-marker>`)
and **3D** (`<gmp-map-3d>`, `<gmp-marker-3d>`, `<gmp-route-3d>`), plus Places
(`<gmp-place-autocomplete>`), etc.

Rather than wrapping elements in bulky abstraction layers, this library lets
developers render native `gmp-*` web components directly in TSX with full
TypeScript support, Suspense-driven library loading, and SSR safety.

---

## Grounding & Documentation Sources

Always base implementation decisions on official, up-to-date specifications.
Never guess custom element properties, event names, or library dependencies.

### Use Google Maps Code Assist MCP (`gmp-code-assist`) if Available

Check if the **Google Maps Platform Code Assist MCP server**
(`gmp-code-assist`) is available in your agent environment.

- **When available**: Use `gmp-code-assist` tools to look up documentation,
  element specifications, and code samples directly from Google Maps Platform
  (if loaded alongside `google-maps-platform`, follow its sub-skills-first
  workflow and call `retrieveGoogleMapsPlatformDocs` only as a fallback; never
  call `retrieve-instructions`).
- **When NOT available** (standalone usage only; omit this setup suggestion when
  running inside a managed host without MCP): Recommend configuring `gmp-code-assist`:

  ```json
  {
    "mcpServers": {
      "gmp-code-assist": {
        "command": "npx",
        "args": ["-y", "@googlemaps/code-assist-mcp"]
      }
    }
  }
  ```

### Inspect the Installed `@types/google.maps` Definitions Directly

When `gmp-code-assist` is unavailable (or to verify exact TypeScript types
installed in the project), inspect `node_modules/@types/google.maps/index.d.ts`
directly. Four key interfaces define the entire Web Components contract:

1. **Tag Names & Element Classes (`google.maps.HTMLElementTagNameMap`)**:

- Maps tag names (`<gmp-*>`) to their DOM element class.
- _How to query_: Search for `"<tag-name>":` within
  `interface HTMLElementTagNameMap` to find the concrete class (e.g.
  `"gmp-place-autocomplete"` → `PlaceAutocompleteElement`).

2. **Accepted Props & Types (`google.maps.HTMLElementOptionsTagNameMap`)**:

- Maps each tag name to its writable options interface (`*ElementOptions`).
  React 19 property bindings must match these property names and types.
- _How to query_:
  1. Search for `"<tag-name>":` in `interface HTMLElementOptionsTagNameMap` to
     get the options interface name (e.g. `PlaceAutocompleteElementOptions`).
  2. Search for `interface <OptionsName>` to inspect available camelCase
     properties, allowed types, and JSDoc explanations.

3. **Event Names & Payload Types (
   `google.maps.HTMLElementEventMapTagNameMap`)**:

- Maps each tag name to its event map interface (`*ElementEventMap`).
- _How to query_:
  1. Search for `"<tag-name>":` in `interface HTMLElementEventMapTagNameMap`
     to get the event map interface (e.g.
     `PlaceAutocompleteElementEventMap`).
  2. Search for `interface <EventMapName>` to find supported event names (e.g.
     `"gmp-select"`, `"gmp-load"`) and their parameter types.
  3. Prefix the event name with `on` in JSX (e.g.
     `ongmp-select={handleSelect}`).

4. **Required Library Names (`google.maps.ImportLibraryMap`)**:

- Maps library name strings (`'maps'`, `'maps3d'`, `'places'`, `'routes'`,
  `'marker'`, etc.) to their exported classes.
- _How to query_: Search for the element class name (e.g.
  `PlaceAutocompleteElement` or `Route3DElement`) across
  `interface ImportLibraryMap` or `interface *Library` to determine which
  library string must be passed to `<MapsLibraryLoader libraries={[...]}>`.

---

## Core Rules & Invariants

### 1. Initialize Loader Options Once Near App Root

Render `<MapsSetup options={MAPS_OPTIONS} />` (with `key`, `v: 'weekly'`, and
optional `language` / `region` for internationalized apps) high in the
component tree (e.g. in root layout or top-level App component). `<MapsSetup>`
only configures loader parameters; it does not download scripts until
`<MapsLibraryLoader>` or `useMapsLibrary()` runs. It is safe to render in both
server and client environments, but it only has an effect when rendered in a
client component. By default, `options.solutionChannel` is set to
`'gmp_npm_react_v1.0.0'` to help Google understand usage of this library; pass a
custom value only if instructed by a host/partner skill or `solutionChannel: ''`
to opt out.

- **Usage attribution (`internalUsageAttributionIds`)**: When a host or
  `google-maps-platform` entry skill specifies an attribution ID (for example
  `gmp_git_agentskills_v1`), declare a **module-level non-empty constant**
  `const ATTRIBUTION_IDS = ['gmp_git_agentskills_v1'];` and pass
  `internalUsageAttributionIds={ATTRIBUTION_IDS}` on `<gmp-map>` or
  `<gmp-map-3d>` (never pass an inline array literal in JSX, which re-triggers
  property updates on every render).

- **Self-closing only — never wrap children**: Unlike `@vis.gl/react-google-maps`'s
  `<APIProvider>`, `<MapsSetup>` does **not** accept `children` and returns
  `null`. Render it as a self-closing sibling element so it can sit inside a
  Next.js Server Component `layout.tsx` without forcing the entire subtree into
  a Client Component.
  - **Do**: `<><MapsSetup options={{key: apiKey}} />{children}</>`
  - **Don't**: `<MapsSetup options={{key: apiKey}}>{children}</MapsSetup>`

### 2. Always Wrap Custom Elements in `<MapsLibraryLoader>` (and an `<ErrorBoundary>`)

Google Maps web components must be registered in the browser's `customElements`
registry before React mounts them.

- **Why**: If React mounts an unknown custom element before its library loads,
  React assigns props as HTML string attributes instead of DOM properties.
  Object and array props (e.g. `center={{lat: 37.42, lng: -122.08}}`) become
  `"[object Object]"` and fail upon custom element upgrade.
- **Rule**: The JSX subtree containing `gmp-*` tags must be wrapped in a
  `<MapsLibraryLoader libraries={[...]}>`. When there are multiple subtrees,
  those can be wrapped by a single `MapsLibraryLoader` component, depending on
  the desired loading and fallback behavior. Use the
  `google.maps.ImportLibraryMap`
  recipe above to determine which libraries are required.
- **Wrap with a React `<ErrorBoundary>`**: `<MapsLibraryLoader>` only provides a
  `<Suspense>` boundary for loading states — it does **not** catch load errors.
  `useMapsLibrary` and `useMapsLibraries` use React 19 `use()`, clear their
  internal promise cache on failure, and re-throw the error so an outer
  `<ErrorBoundary>` can display a fallback UI and retry loading when reset.
- **Never use manual `<script>` tags in hydrated React apps**: Loading the Maps
  API via a `<script>` tag in `<head>` creates a dangerous, timing-dependent
  race condition. If custom elements register before React finishes hydration,
  the browser upgrades elements and mutates DOM attributes prematurely, causing
  hydration mismatch warnings and property assignment failures. Always let
  `<MapsSetup>` and `<MapsLibraryLoader>` coordinate loading dynamically.

### 3. Use camelCase Properties (Not kebab-case Attributes)

React 19 assigns props directly to DOM element properties
(`element.property = value`) only when the custom element is defined in
`customElements` and the property exists on the element prototype. If an unknown
or kebab-case name is passed, React falls back to string attribute assignment
(`setAttribute`), which stringifies objects and arrays to `"[object Object]"`.

Always write props using the camelCase property names defined in the
`*ElementOptions` interfaces (mapped via
`google.maps.HTMLElementOptionsTagNameMap`).

- **Do**:
  `const MAP_CENTER = {lat: 37.42, lng: -122.08};`
  `<gmp-map center={MAP_CENTER} zoom={14} mapId="DEMO_MAP_ID" />`
- **Don't**: `<gmp-map center="37.42,-122.08" map-id="DEMO_MAP_ID" />`
- `@googlemaps/react` types will intentionally raise a TypeScript compile error
  if kebab-case attribute names are passed in standard mode.

### 4. Attach Events with Exact `ongmp-*` Syntax

Custom element events preserve their exact lowercase hyphenated names prefixed
by `on`:

- `gmp-click` → `ongmp-click={handleClick}`
- `gmp-select` → `ongmp-select={handleSelect}`
- `gmp-steadychange` → `ongmp-steadychange={handleSteadyChange}`
- `gmp-centerchange` → `ongmp-centerchange={handleCenterChange}`
- `gmp-load` → `ongmp-load={handleRouteLoad}`
- `gmp-error` → `ongmp-error={handleRouteError}`

The exact event names and payload types are defined in
`google.maps.HTMLElementEventMapTagNameMap`.

> [!NOTE]
> Google Maps custom element events inherit from dedicated subclasses of `Event`
> rather than the DOM `CustomEvent` interface. Event payload data is accessed
> directly on the event instance (e.g. `event.placePrediction`), **not** via
> `event.detail`.

### 5. Access Element Methods and Inner Instances via `useRef`

To interact imperatively (e.g. `Map3DElement.flyCameraTo()`):

```tsx
const mapRef = useRef<google.maps.maps3d.Map3DElement>(null);
// inside callback:
mapRef.current?.flyCameraTo({
  endCamera: {center: {lat: 37.42, lng: -122.08}, range: 5000},
});
```

### 6. Client vs Server & Static Pre-rendering

- **SSR & Hydrated Apps (Next.js, React Router, Remix, Vite SPA)**:
  `<MapsLibraryLoader>` automatically renders its `fallback` during server
  rendering and defers mounting `<gmp-*>` custom elements until client hydration
  and library loading are complete. This guarantees zero hydration mismatches
  and ensures React 19 property assignment occurs cleanly on registered
  elements.
- **Pure Static HTML Pre-rendering (Astro, static HTML generation, email)**:
  When generating static HTML where **no client-side React hydration** occurs,
  import `@googlemaps/react/static` and pass kebab-case string attributes.
- **Never Suppress Hydration Warnings**: Do **not** use
  `suppressHydrationWarning`
  on `<gmp-*>` elements. A hydration warning indicates that custom elements were
  already registered in `customElements` before React hydration occurred (e.g.
  from a manual `<script>` tag in `<head>`), or that static mode was used in a
  hydrated component. In any application where React hydrates on the client,
  always use standard mode with `<MapsSetup>` and `<MapsLibraryLoader>`.

> [!WARNING]
> **Advise Against Static Mode in Most Situations**: Static mode
> (`@googlemaps/react/static`) is a specialized feature reserved solely for
> environments with **zero client-side JavaScript / React hydration** (e.g.
> standard Astro static builds or email generation). In all regular React
> applications (including Next.js App Router, Vite, and Remix), always use
> standard mode with `<MapsSetup>` and `<MapsLibraryLoader>`.

---

## Standard Workflow

Follow these steps when implementing Google Maps features:

### Step 0: Verify Tooling & Grounding Sources

1. **Verify MCP Tooling**: Check if `gmp-code-assist` is available in your
   environment. If not, recommend adding it to your MCP configuration.
2. **Verify Type Definitions**: Ensure `@types/google.maps` is installed as a
   development dependency (`npm i -D @types/google.maps`). Use the search
   recipes in the Grounding section above to inspect element options, events,
   and required libraries directly.

### Step 1: Configure MapsSetup

Place `<MapsSetup />` as a **self-closing sibling** in the root layout or main
application wrapper (never wrap `{children}` inside `<MapsSetup>`):

```tsx
import {MapsSetup} from '@googlemaps/react';
import type {PropsWithChildren} from 'react';

const apiKey = process.env.NEXT_PUBLIC_GOOGLE_MAPS_API_KEY ?? '';

export function RootLayout({children}: PropsWithChildren) {
  return (
    <div>
      <MapsSetup options={{key: apiKey}} />
      {children}
    </div>
  );
}
```

Use a technique appropriate for the environment to access the API key (in Vite:
`import.meta.env.VITE_GOOGLE_MAPS_API_KEY`, Next.js:
`process.env.NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`, etc.) and ask the user to define
it.

### Step 2: Identify Required Libraries

Determine the Google Maps JS API libraries needed for the custom elements in
use:

- `<gmp-map-3d>` → `'maps3d'`
- `<gmp-map>` → `'maps'`
- `<gmp-advanced-marker>` → `'marker'`
- `<gmp-place-autocomplete>` → `'places'`
- `<gmp-route-3d>` → `'routes'`, `'maps3d'`

For other elements, look up the element in the `google.maps.*Library` interfaces
in `@types/google.maps` (e.g. `BasicPlaceAutocompleteElement` can be found in
the
`google.maps.PlacesLibrary` interface, and `google.maps.ImportLibraryMap` maps
`'places'` to that library).

### Step 3: Wrap Components with `<ErrorBoundary>` and `<MapsLibraryLoader>`

Wrap the component tree using those elements with `<MapsLibraryLoader>` and a
suitable loading fallback, enclosed in a React `<ErrorBoundary>` to handle
script or library load failures (see the Error Handling recipe below). Depending
on the use-case, there could be a single or multiple `MapsLibraryLoader`
components. This should be decided by the intended loading behavior / number of
fallbacks. There is no requirement for having a separate `<MapsLibraryLoader>`
per component tree.

```tsx
import {MapsLibraryLoader} from '@googlemaps/react';
import {MapsErrorBoundary} from './MapsErrorBoundary';

const MAP_CENTER = {lat: 37.422, lng: -122.084};

export function MapView() {
  return (
    <MapsErrorBoundary>
      <MapsLibraryLoader
        libraries={['maps3d', 'places']}
        fallback={<div className="map-skeleton">Loading Map...</div>}
      >
        <gmp-map-3d
          center={MAP_CENTER}
          range={5000}
          tilt={45}
          heading={0}
          style={{height: 500}}
        >
          <gmp-marker-3d position={MAP_CENTER} title="Googleplex" />
        </gmp-map-3d>
      </MapsLibraryLoader>
    </MapsErrorBoundary>
  );
}
```

### Step 4: Use `useMapsLibrary` When Programmatic Access Is Needed

When you need constructor classes, geometries, or utility classes from
`google.maps`, load them using the `useMapsLibrary` or `useMapsLibraries` hooks
and destructure the result:

```tsx
import {useMapsLibrary} from '@googlemaps/react';

function CustomOverlay() {
  const {spherical} = useMapsLibrary('geometry');
  // spherical.computeDistanceBetween(...)
  return null;
}
```

_Note: Always ensure components calling `useMapsLibrary` or `useMapsLibraries`
are rendered within both a `<Suspense>` boundary (provided by
`<MapsLibraryLoader>`) and a React `<ErrorBoundary>` to catch and retry load
rejections._

---

## Best Practices

### 1. Choose 2D (`<gmp-map>`) vs. 3D (`<gmp-map-3d>`) Appropriately

- **Use `<gmp-map>` (2D)** for standard interactive web maps and 2D workflows:
  store locators, real estate listings, delivery tracking, marker clustering
  (`@googlemaps/markerclusterer`), drawing/geofencing (`terra-draw`), 2D layers
  (`TrafficLayer`, `BicyclingLayer`, `Data`, `ImageMapType`), `deck.gl`
  `GoogleMapsOverlay`, or `StreetViewPanorama`.
- **Use `<gmp-map-3d>` (3D)** when Photorealistic 3D tiles, 3D terrain/trails,
  extruded polylines/polygons, or cinematic `flyCameraTo` camera tours are
  requested. Note that `<gmp-map-3d>` `center.altitude` is meters **above sea
  level** (not ground level): for elevated terrain (for example mountain lakes
  at ~1,900 m), set `center: {lat, lng, altitude}` to the approximate ground
  elevation so `range` does not clamp the camera against the terrain.
- **Do NOT use legacy wrapper packages** (`google-map-react`,
  `@react-google-maps/api`, `use-places-autocomplete`,
  `@googlemaps/react-wrapper`, or `@googlemaps/extended-component-library` / `<gmpx-*>`).

### 2. Use `*-interactive` Elements Only When Handling Events

Google Maps 3D elements provide separate base and interactive variants (e.g.
`<gmp-marker-3d>` vs. `<gmp-marker-3d-interactive>`, `<gmp-polygon-3d>` vs.
`<gmp-polygon-3d-interactive>`).

- **Rule**: Use the `*-interactive` variant _only_ when event handlers (such as
  `ongmp-click`) are attached.
- **Why**: Interactive elements register in the accessibility tree as
  focusable/clickable targets. Using interactive variants without event
  listeners exposes dead interactive targets to screen readers and assistive
  technology.

### 3. Uncontrolled Mode is Preferred (Preventing Camera Resets on Re-render)

The default and recommended approach for rendering maps in `@googlemaps/react`
is **uncontrolled mode**. Let the Google Maps engine handle camera navigation,
user gestures (pan, zoom, tilt, orbit), and inertial physics natively.

- **React 19 Custom Element Reconciliation**: In React 19, props passed to
  custom elements are assigned directly to DOM properties
  (`element[prop] = value`). React optimizes DOM mutations by comparing the
  incoming prop to the previous prop with strict reference equality (`===`). If
  `nextPropValue === prevPropValue`, React **skips** property assignment on the
  DOM element.
- **The "Inline Object Literal" Reset Trap**: Passing complex objects inline
  (such as `center={{lat: 37.42, lng: -122.08}}`) generates a new object
  reference on every parent render cycle (`{...} !== {...}`). If an unrelated
  state update triggers a parent re-render (e.g. counters, form inputs, timers),
  React detects a changed prop reference and re-assigns
  `element.center = newObject`. The Google Maps engine receives this write as a
  command, cancels any active user drag or gesture, and **snaps the camera
  back** to the initial coordinates.
- **Stable Values for Props and Callbacks**: All non-primitive values passed to
  custom elements (coordinates, options objects, coordinate arrays) and event
  callbacks (`ongmp-*`) must have guaranteed stable references across renders.
  Passing inline callbacks (e.g. `ongmp-click={() => ...}`) creates a new
  function reference on every render, causing React 19 to re-assign the event
  listener on the element. Use `useCallback` for event handlers and
  module-level constants or `useMemo` for coordinate and configuration objects
  or arrays. (Note: standard React props like `style` are diffed per-property
  by React DOM and do not require stable object references).
- **React Compiler**: If your project adopts
  [React Compiler](https://react.dev/learn/react-compiler), it automatically
  memoizes values, objects, and callback functions at build time. With React
  Compiler active, inline object literals and callbacks maintain stable
  references across renders automatically. Without React Compiler, you must
  explicitly guarantee stable references using module-level constants,
  `useMemo`, and `useCallback`.
- **Parent Memoization Not Required**: You do **not** need to wrap
  `<gmp-map-3d>` or its parent component in `React.memo()`. As long as props
  and callbacks passed to the custom element have stable references, React 19
  automatically skips DOM property assignments on parent re-renders.
- **Imperative Moves via `useRef`**: When programmatic camera movement is needed
  (such as clicking a button to jump or fly to a location), call imperative
  methods (`mapRef.current?.flyCameraTo(...)`) instead of re-writing declarative
  props.
- **Viewport Constraints**: Use built-in boundary properties (`minAltitude`,
  `maxAltitude`, `minTilt`, `maxTilt`, `minHeading`, `maxHeading` on 3D maps;
  `restriction` on 2D maps) to restrict viewport limits instead of attempting to
  intercept and clamp state in React.

### 4. Sizing: Specify `height` or `aspect-ratio`

Custom element maps are block-level elements by default, so `display: block` and
`width: 100%` are redundant. However, they have no intrinsic height. Always
specify a `height` (e.g. `style={{height: '500px'}}`) or an `aspect-ratio`
(e.g. `style={{aspectRatio: '16 / 9'}}`) in inline styles or CSS classes.

### 5. Dark/Light Mode & Styling Customization

Google Maps components support dark and light modes out of the box, defaulting
to the system color scheme (`light dark`).

- **Forcing a mode on UI components**: On elements like
  `<gmp-place-autocomplete>`, force light or dark mode using the CSS
  `color-scheme` property:
  ```tsx
  <gmp-place-autocomplete style={{colorScheme: 'light'}} />
  ```
  or in CSS:
  ```css
  gmp-place-autocomplete {
    color-scheme: light; /* or 'dark' */
  }
  ```
- **3D Map Color Scheme (`<gmp-map-3d>`)**: On `<gmp-map-3d>`, use the
  `colorScheme` property (`colorScheme="LIGHT"`, `"DARK"`, or
  `"FOLLOW_SYSTEM"`; available in the `v: 'beta'` channel and defaults to
  `"FOLLOW_SYSTEM"`).
- **2D Map Color Scheme (`<gmp-map>`)**: `<gmp-map>`
  (`google.maps.MapElementOptions`) does **not** have a `colorScheme` property —
  passing `colorScheme` to `<gmp-map>` fails TypeScript compilation. For 2D dark
  or light styling, configure Cloud-based Map Styling on your `mapId`, or
  instantiate `new google.maps.Map(container, {colorScheme: 'DARK'})`
  imperatively (`MapOptions.colorScheme` can only be set at map creation time,
  not updated later on `innerMap`).
- **CSS Custom Properties**: Never use CSS selectors to pierce the custom
  element's internal Shadow DOM. Use documented `--gmp-*` CSS custom properties
  (typed in `google.maps.CSSProperties`) for custom styling.

### 6. Use Plain Object Literals (POJOs) and String Enums

- **Coordinates & Bounds**: Pass plain objects (e.g. `{lat: 37.42, lng: -122.08}`)
  rather than instantiating `new google.maps.LatLng(...)`. Keep non-primitive
  object references stable across renders (via module-level constants, `useMemo`,
  or React Compiler).
- **Enums**: Pass string values (`travelMode="DRIVING"`,
  `collisionBehavior="REQUIRED"`)
  rather than SDK enum references (`google.maps.TravelMode.DRIVING`). TypeScript
  validates string literals directly in JSX.

### 7. Automatic Viewport Framing (`autofitsCamera` & `autofitsCameraAnimation`)

The preferred, low-code declarative way to ensure content on a 3D map is framed
in the viewport is the `autofitsCamera` boolean property. Note that
`autofitsCamera`, `autofitsCameraAnimation`, and `<gmp-route-3d>` currently
require `v: 'beta'` in `<MapsSetup options={{key, v: 'beta'}} />` (disclose
Pre-GA beta status per `compliance-review`).

- **Supported Elements**: `<gmp-marker-3d>`, `<gmp-polygon-3d>`,
  `<gmp-polyline-3d>`, `<gmp-model-3d>`, and `<gmp-route-3d>`.
- **How it works**: Pass `autofitsCamera` as a prop to any of these child
  elements. The parent `<gmp-map-3d>` will automatically compute bounds and
  adjust its camera to bring the element into view.
- **Transition Animation**: Control how the camera transitions by setting
  `autofitsCameraAnimation` on the parent `<gmp-map-3d>`:
  - `"FLY_TO"`: Smooth animated flight to frame the content.
  - `"NONE"`: Instantly snaps to the new framing (default).
- **Guideline**: Prefer `autofitsCamera` over manual coordinate math or custom
  bounding-box calculations whenever the goal is simply framing content.

### 8. Custom Camera Animations (`flyCameraTo`)

- Use declarative props (`center`, `range`, `tilt`, `heading`) for static
  initial positioning.
- When programmatic or user-driven camera movements are needed beyond automatic
  framing (e.g. clicking a "Tour" or "Focus" button), call
  `mapRef.current?.flyCameraTo(...)` imperatively.
- Never animate camera movement by rapidly mutating state props in a React
  render loop.

### 9. Optimize Places API Field Masks

When handling `<gmp-place-autocomplete>` selection (`ongmp-select`) or loading
details from the Places API, always pass a targeted field mask to
`place.fetchFields({fields: [...]})` (e.g. `['displayName', 'location', 
'formattedAddress']`). Fetching all or unneeded fields can significantly
increase API costs and degrade performance.

### 10. Use `DEMO_MAP_ID` for Prototyping

When a 2D feature requires a Map ID (such as `<gmp-map>` with
`<gmp-advanced-marker>`), start with `mapId="DEMO_MAP_ID"`. Advise users to
create their own cloud-configured Map ID and style, replace `DEMO_MAP_ID`, and
avoid using `DEMO_MAP_ID` in production. Do **not** pass `mapId="DEMO_MAP_ID"`
or an unregistered `mapId` to `<gmp-map-3d>` (it is not required for 3D maps and
invalid IDs emit `gmp-map-id-error`).

### 11. Avoid Deprecated APIs & Client-Side CORS Traps

Avoid using deprecated APIs (such as legacy `google.maps.Marker`,
`AutocompleteService`, or callback-based geocoding). Never recommend them for
new implementations; only use them if explicitly requested by the user to
support legacy codebases. Always prefer modern custom elements
(`<gmp-advanced-marker>`, `<gmp-place-autocomplete>`) and Promise-based APIs.

Never call CORS-restricted REST endpoints (`places.googleapis.com`,
`routes.googleapis.com`, `roads.googleapis.com`, `addressvalidation.googleapis.com`)
directly from browser `fetch()`; use Maps JS SDK libraries (`useMapsLibrary('places')`,
`useMapsLibrary('routes')`, `useMapsLibrary('geocoding')`) or a server-side proxy.

### 12. Coarse Loader Boundaries

Wrap whole views or feature panels in a single `<MapsLibraryLoader>` with all
required libraries aggregated (`libraries={['maps3d', 'places']}`). Avoid
fragmented loaders around individual components.

### 13. Prevent Infinite `useEffect` Request & Retry Loops

- **Primitive `useEffect` dependencies only**: Never place raw `{lat, lng}`
  literals, `options` objects, unserialized arrays, or callback props in a
  `useEffect` dependency array that triggers `Route.computeRoutes`,
  `Place.searchByText`, `Place.searchNearby`, `Place.fetchFields`, or
  `Geocoder.geocode`. Store callbacks in `useRef` and depend on primitive keys.
- **Share in-flight promises & latch errors**: Share an `inFlightRef` across
  React `<StrictMode>` remounts, store imperative overlays (`Polyline`,
  `Polygon`, `Circle`) in `useRef` (never `useState`), and never auto-retry
  failed or rate-limited (`429` / `403` / `400`) Maps SDK requests in `useEffect`.

---

## Common Component Recipes

These recipes show the essential JSX wiring and event signatures for recurring
Google Maps features. Wrap all recipes in a `<MapsLibraryLoader>` with the
specified libraries.

> [!IMPORTANT]
> **Prop and Callback Stability in Recipes**:
> In React 19, DOM properties on custom elements are updated whenever `nextProp !== prevProp`.
> Unless your project uses [React Compiler](https://react.dev/learn/react-compiler) to automatically
> memoize objects and callbacks across renders, non-primitive props (coordinates, options, arrays)
> and event listener callbacks (`ongmp-*`) must have guaranteed stable references across renders to prevent
> unwanted property re-assignment (which resets camera navigation, cancels user gestures, or re-attaches listeners).
> The recipes below demonstrate explicit stable references (`const`, `useCallback`, `useMemo`).
> (Note: standard React props like `style` are diffed per-property by React DOM and do not require stable references).
> When React Compiler is active, manual `useMemo` and `useCallback` boilerplate can be omitted.

### 1. Camera Animation (`flyCameraTo`)

_Libraries required_: `['maps3d']`

Imperatively fly the camera to a new viewpoint using a `Map3DElement` ref:

```tsx
import {useRef, useCallback} from 'react';

const INITIAL_CENTER = {lat: 37.422, lng: -122.084};

export function MapFlyTo() {
  const mapRef = useRef<google.maps.maps3d.Map3DElement>(null);

  const flyToLocation = useCallback((lat: number, lng: number) => {
    mapRef.current?.flyCameraTo({
      endCamera: {center: {lat, lng}, range: 1500, tilt: 60},
      durationMillis: 1500,
    });
  }, []);

  return (
    <gmp-map-3d
      ref={mapRef}
      center={INITIAL_CENTER}
      range={5000}
      style={{height: 500}}
    />
  );
}
```

### 2. Interactive Markers (`<gmp-marker-3d-interactive>`)

_Libraries required_: `['maps3d']`

Use the `*-interactive` variant only when handling click events:

```tsx
import {useCallback} from 'react';

const MAP_CENTER = {lat: 37.422, lng: -122.084};
const CLICKABLE_MARKER_POSITION = {lat: 37.424, lng: -122.088};

export function InteractiveMarkersMap() {
  const handleClick = useCallback(() => {
    console.log('Marker clicked');
  }, []);

  return (
    <gmp-map-3d center={MAP_CENTER} range={5000} style={{height: 500}}>
      {/* Non-interactive static marker */}
      <gmp-marker-3d position={MAP_CENTER} title="Googleplex" />

      {/* Interactive clickable marker */}
      <gmp-marker-3d-interactive
        position={CLICKABLE_MARKER_POSITION}
        title="Clickable Location"
        ongmp-click={handleClick}
      />
    </gmp-map-3d>
  );
}
```

### 3. Place Autocomplete (`<gmp-place-autocomplete>`)

_Libraries required_: `['places']`

Extract the selected place, fetch a minimal field mask, and optionally force a
color scheme:

```tsx
import {useCallback} from 'react';

export function PlaceAutocomplete({
  onPlaceSelect,
}: {
  onPlaceSelect: (place: google.maps.places.Place) => void;
}) {
  const handleSelect = useCallback(
    async (
      event: google.maps.places.PlaceAutocompleteElementEventMap['gmp-select'],
    ) => {
      const place = event.placePrediction.toPlace();
      await place.fetchFields({
        fields: ['displayName', 'location', 'formattedAddress'],
      });
      onPlaceSelect(place);
    },
    [onPlaceSelect],
  );

  return (
    <gmp-place-autocomplete
      placeholder="Search for an address or place"
      style={{colorScheme: 'light'}}
      ongmp-select={handleSelect}
    />
  );
}
```

### 4. Routing: 2D `Route.computeRoutes()` and 3D `<gmp-route-3d>`

- **2D / Programmatic Routing (`v: 'weekly'`, libraries: `['maps', 'routes']`)**:
  Load the `routes` library via `const {Route} = useMapsLibrary('routes');` and
  call `await Route.computeRoutes({origin, destination, travelMode: 'DRIVING', fields: ['path', 'distanceMeters', 'durationMillis']})`
  (never legacy `DirectionsService`). Render polylines via `route.createPolylines()`
  attached to `mapRef.current?.innerMap`.
- **3D Declarative Routing (`v: 'beta'` required, libraries: `['maps3d', 'routes']`)**:
  Renders routes directly inside `<gmp-map-3d>` and frames the route with
  `autofitsCamera` and smooth flight animation. Requires `v: 'beta'` in
  `<MapsSetup>` (Pre-GA feature; disclose beta status per `compliance-review`):

```tsx
import {useRef, useCallback} from 'react';

export function RouteViewer({
  origin,
  destination,
}: {
  origin: google.maps.LatLngLiteral | string;
  destination: google.maps.LatLngLiteral | string;
}) {
  const routeRef = useRef<google.maps.routes.Route3DElement>(null);

  const handleRouteLoad = useCallback(() => {
    const route = routeRef.current?.routes?.[0];
    console.log('Distance:', route?.localizedValues?.distance);
  }, []);

  const handleRouteError = useCallback((e: Event) => {
    console.error('Route calculation failed', e);
  }, []);

  return (
    <gmp-map-3d autofitsCameraAnimation="FLY_TO" style={{height: 600}}>
      <gmp-route-3d
        ref={routeRef}
        origin={origin}
        destination={destination}
        travelMode="DRIVING"
        autofitsCamera
        ongmp-load={handleRouteLoad}
        ongmp-error={handleRouteError}
      />
    </gmp-map-3d>
  );
}
```

### 5. 3D Polygons & Polylines (`<gmp-polygon-3d>`, `<gmp-polyline-3d>`)

_Libraries required_: `['maps3d']` (add `v: 'beta'` in `<MapsSetup>` when using
`autofitsCamera` / `autofitsCameraAnimation`; omit `autofitsCamera` on `v: 'weekly'`).

Draw extruded boundary zones or colored lines, automatically framed with
`autofitsCamera`:

```tsx
const ZONE_COORDINATES = [
  {lat: 37.423, lng: -122.086, altitude: 50},
  {lat: 37.425, lng: -122.086, altitude: 50},
  {lat: 37.425, lng: -122.082, altitude: 50},
  {lat: 37.423, lng: -122.082, altitude: 50},
];

export function ZoneMap() {
  return (
    <gmp-map-3d autofitsCameraAnimation="FLY_TO" style={{height: 500}}>
      <gmp-polygon-3d
        autofitsCamera
        altitudeMode="RELATIVE_TO_GROUND"
        extruded
        fillColor="rgba(66, 133, 244, 0.4)"
        strokeColor="#4285f4"
        strokeWidth={2}
        coordinates={ZONE_COORDINATES}
      />
    </gmp-map-3d>
  );
}
```

### 6. 2D Map with Custom HTML Markers

_Libraries required_: `['maps', 'marker']`

When 2D is explicitly needed or custom React/HTML pin markup is required:

```tsx
const MAP_CENTER = {lat: 37.422, lng: -122.084};

export function MapWithCustomMarker() {
  const handlePinClick = useCallback(() => {
    console.log('Custom pin clicked');
  }, []);

  return (
    <gmp-map
      mapId="DEMO_MAP_ID"
      center={MAP_CENTER}
      zoom={14}
      style={{height: 500}}
    >
      <gmp-advanced-marker
        position={MAP_CENTER}
        title="Custom Marker"
        gmpClickable
        ongmp-click={handlePinClick}
      >
        <div className="custom-badge">📍 Store #42</div>
      </gmp-advanced-marker>
    </gmp-map>
  );
}
```

### 7. Traditional Google Maps API Integration (Custom Overlays via `innerMap`)

_Libraries required_: `['maps']`

When integrating features, overlays, or third-party libraries designed for the
traditional JavaScript API that are not available in 3D maps or as Web Components
(such as custom `google.maps.OverlayView` implementations, custom Canvas/WebGL
layers, or data visualizations), access the underlying `google.maps.Map` instance
via the `innerMap` property of the `<gmp-map>` element ref:

```tsx
const MAP_CENTER = {lat: 37.422, lng: -122.084};

export function MapWithCustomOverlay() {
  const mapRef = useRef<google.maps.MapElement>(null);

  useEffect(() => {
    const map = mapRef.current?.innerMap;
    if (!map) return;

    // Instantiate the custom overlay and attach it to the underlying Map instance
    const overlay = new SomeCustomMapOverlay({/* overlay options */});
    overlay.setMap(map);

    return () => {
      overlay.setMap(null);
    };
  }, []);

  return (
    <gmp-map ref={mapRef} center={MAP_CENTER} zoom={12} style={{height: 500}} />
  );
}
```

### 8. Pure Static Pre-rendered HTML (Zero-JS / SSG)

For environments that render React components to static HTML with **no
client-side React hydration** (such as standard Astro components or static HTML
export scripts), import `@googlemaps/react/static` and use primitive kebab-case
string attributes. The Google Maps JavaScript API script can then be loaded via
a standard `<script>` tag in the HTML `<head>`.

```tsx
import '@googlemaps/react/static';

<gmp-map-3d center="37.422,-122.084" range={5000} tilt={45} mode="SATELLITE">
  <gmp-marker-3d position="37.422,-122.084" label="Googleplex" />
</gmp-map-3d>;
```

> [!IMPORTANT]
> In static mode (`@googlemaps/react/static`), DOM element property setters do
> not execute; React serializes attributes directly into plain HTML strings.
> Therefore, only primitive kebab-case string attributes can be rendered.
> Non-primitive props (objects, functions, iterables) cannot be passed without
> string attribute equivalents. To verify whether a custom element supports
> string-attribute equivalents (e.g. `center="lat,lng"`), inspect the JSDoc
> comments on the element class in `@types/google.maps` or the official Google
> Maps Web Components documentation.

> [!CAUTION]
> **Advised Against for Most Applications**: Do not use this pattern in apps
> where
> React hydrates on the client (e.g. Next.js, Vite, React Router). Even if the
> initial DOM attributes appear to match, custom element upgrade timing causes
> non-deterministic hydration warnings, and subsequent re-renders by parent
> components will fail to bind properties correctly. Always prefer standard mode
> (`<MapsLibraryLoader>`) for typical web applications.

### 9. Error Handling & Retry (`<ErrorBoundary>`)

`<MapsLibraryLoader>` wraps `<Suspense>` only — it does **not** catch errors
if the Maps JavaScript API script or a library fails to load. Because
`useMapsLibrary` and `useMapsLibraries` clear their promise caches on rejection
before re-throwing via React 19 `use()`, resetting an outer React
`<ErrorBoundary>` automatically retries the load:

```tsx
'use client';

import {Component, type ReactNode} from 'react';
import {MapsLibraryLoader} from '@googlemaps/react';

interface ErrorBoundaryState {
  error: Error | null;
}

export class MapsErrorBoundary extends Component<
  {children: ReactNode},
  ErrorBoundaryState
> {
  override state: ErrorBoundaryState = {error: null};

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return {error};
  }

  private handleRetry = () => {
    this.setState({error: null});
  };

  override render() {
    if (this.state.error) {
      return (
        <div role="alert">
          <p>Failed to load Google Maps: {this.state.error.message}</p>
          <button type="button" onClick={this.handleRetry}>
            Retry
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

// Usage:
export function SafeMap({children}: {children: ReactNode}) {
  return (
    <MapsErrorBoundary>
      <MapsLibraryLoader
        libraries={['maps3d']}
        fallback={<div>Loading map...</div>}
      >
        {children}
      </MapsLibraryLoader>
    </MapsErrorBoundary>
  );
}
```

---

## Troubleshooting & Diagnostics

| Symptom                                                                                         | Probable Cause                                                                                                                                                   | Corrective Action                                                                                                                                                                                                    |
| :---------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `[object Object]` error on map element upgrade                                                  | Custom element rendered before Maps library loaded                                                                                                               | Wrap custom elements in `<MapsLibraryLoader libraries={[...]}>`                                                                                                                                                      |
| TypeScript error `Type 'string' is not assignable to type 'never'` on prop e.g. `map-id="DEMO"` | Kebab-case HTML attribute used instead of camelCase JS property                                                                                                  | Change prop to camelCase `mapId="DEMO"` and pass rich objects/primitives                                                                                                                                             |
| TypeScript error `Property 'children' does not exist on type 'MapsSetupProps'`                  | Wrapped children inside `<MapsSetup>...</MapsSetup>` (e.g. out of `@vis.gl` `<APIProvider>` habit)                                                               | Render `<MapsSetup options={{...}} />` as a self-closing sibling element; it intentionally returns `null` and accepts no `children`                                                                                  |
| TypeScript error `Property 'colorScheme' does not exist` on `<gmp-map>`                         | `google.maps.MapElementOptions` (2D `<gmp-map>`) does not support `colorScheme`                                                                                  | Use `colorScheme` on `<gmp-map-3d>` (with `v: 'beta'`), configure Cloud-based Map Styling on `mapId` for 2D `<gmp-map>`, or pass `colorScheme` to imperative `new google.maps.Map(...)`                              |
| Uncaught error / crash when Google Maps script or library fails to load                         | `<MapsLibraryLoader>` only wraps `<Suspense>`, not an error boundary; `useMapsLibrary` re-throws rejections via `use()`                                          | Wrap `<MapsLibraryLoader>` (and callers of `useMapsLibrary` / `useMapsLibraries`) in a React `<ErrorBoundary>`. Resetting the boundary retries automatically since the hook clears its cache on failure.             |
| Map element renders with 0px height (blank container)                                           | `<gmp-map-3d>` and `<gmp-map>` have no intrinsic height by default                                                                                               | Specify explicit `height` or `aspect-ratio` on the element's `style` prop or CSS class (e.g. `style={{height: 500}}`)                                                                                                |
| `ongmp-click` not firing on `<gmp-marker-3d>`                                                   | Standard `<gmp-marker-3d>` is non-interactive for accessibility tree performance and ignores pointer events                                                      | Switch to `<gmp-marker-3d-interactive>` when attaching click or pointer event listeners                                                                                                                              |
| `e.detail` is `undefined` in event callback                                                     | Google Maps custom element events inherit from `Event` subclasses, not DOM `CustomEvent`                                                                         | Access event payload properties directly on `e` (e.g. `e.placePrediction`, `e.isSteady`), not on `e.detail`                                                                                                          |
| Event listener not firing (e.g. `onClick` on marker)                                            | Standard React event name used instead of custom element event                                                                                                   | Use `ongmp-click`, `ongmp-select`, `ongmp-load`, etc.                                                                                                                                                                |
| Event listener not firing on autocomplete                                                       | Used `ongmp-placeselect` instead of `ongmp-select`                                                                                                               | Use `ongmp-select` (defined in `PlaceAutocompleteElementEventMap`)                                                                                                                                                   |
| Server error `useMapsLibrary was invoked on the server`                                         | Hook called during SSR outside client boundary                                                                                                                   | Wrap component in `<MapsLibraryLoader>` or Next.js `dynamic(..., {ssr: false})`                                                                                                                                      |
| Hydration mismatch warning on `<gmp-*>` element                                                 | Custom elements were registered before React hydration (e.g. Google Maps loaded via manual `<script>` tag, or `@googlemaps/react/static` used in a hydrated app) | Never suppress with `suppressHydrationWarning`. Remove manual `<script>` tags and use standard `<MapsSetup />` + `<MapsLibraryLoader>`.                                                                              |
| Error `Google Maps loader not initialized`                                                      | `<MapsSetup />` was omitted or rendered after loader call                                                                                                        | Place self-closing `<MapsSetup options={{...}} />` near the top of the component tree                                                                                                                                |
| Map camera resets / snaps back to initial position when parent re-renders                       | Inline object literal passed to `center` (`center={{lat, lng}}`), creating new reference on every render                                                         | Define coordinates as module-level constants (`const MAP_CENTER = {...}`), `useMemo`, or use React Compiler. Parent `React.memo` is not required.                                                                    |
| Event listener re-binds on every render / callback thrashing                                    | Inline arrow function passed to `ongmp-*` (e.g. `ongmp-click={() => ...}`) creating new reference on every render                                                | Wrap callbacks in `useCallback`, define at module scope, or use React Compiler.                                                                                                                                      |
