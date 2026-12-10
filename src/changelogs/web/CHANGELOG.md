---
title: JavaScript SDK Changelog
permalink: /changelogs/web/
eleventyNavigation:
    parent: changelogs
    key: Web SDK Changelog
    order: 5
---

Changelog for MapsIndoors SDK for JavaScript. This document structure is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/) and the project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [4.63.0] - 2026-12-10

### Added

- Added support for giving the map `element` as an element id on Google Maps.
- Added loading of the location type icons from one sprite sheet after the solution provides one (`Solution.iconSpriteUrl`), without delaying icons requested before the solution loads, instead of one request per icon. Icons the sheet does not contain, icons whose source URLs already set resize parameters, and all icons if it fails to load within 5 seconds, are still requested one by one. Late solution responses do not restart sprite loading after the map is deallocated or its sprite cache is cleared or replaced. Clearing or replacing a sprite also cancelled its active downloads and prevented cleared icon requests from starting a fallback download.
- Added `MapsIndoors.getRenderedLocationsAt(area, options)`, which lists the Locations drawn at a screen point or inside a screen box, topmost first, as `{ locationId, clickable }`; `options.padding` grows the area on every side. Apps that make the map keyboard and screen-reader operable no longer need to query the map provider's internal layer ids. Supported on Mapbox v3 (`MapboxV3View`); it returns null when the map cannot tell (Google Maps, legacy Mapbox, before the map is ready, an invalid area), and an empty array only when nothing is drawn there.

### Changed

- Made the floor selector keyboard accessible: each floor stays an `<a>` element and now acts as a button (`role="button"`, `tabindex="0"`), so it can be reached with Tab and pressed with Enter or Space. It shows a visible focus outline and marks the current floor with `aria-current="true"`. The current floor is also marked by a dark bar on its left edge, since its light background alone is too faint (WCAG 1.4.11). The selector got `role="group"` and `aria-label="Floor selector"`, unless the element already has a role or a name (set `aria-label` before creating the selector to name it in another language). The `<a>` elements, the `active` class and the `data-floor` attribute are unchanged, so custom CSS and scripts that target `.floor-selector a` keep working.
- Changed the floor selector to show floor names as text: a name shows the same text as before, but markup in it is no longer rendered. Tags are dropped, and entities such as `&amp;` still show as the character. A floor whose name has no text (empty, or markup only) shows its floor index, so every floor has an accessible name. Compatibility: a floor name that relied on markup, such as `<b>`, now shows as plain text, so keep markup out of floor names.
- Changed `MapsIndoors.setSolutionConfig()` so a state rule such as `stateDisplayRules.hover` updates that state's rule instead of replacing it: the properties it does not set keep the solution's values, as `mainDisplayRule` already did, and a property set to `undefined` falls back to the SDK default, as before. A state rule that is not an object is reported and the state keeps its rule. Compatibility: before, the properties a partial state rule did not set took the SDK default; to get that now, set them to `undefined` or pass the full rule.

### Fixed

- Stopped detached map views from forwarding clicks, hover details, and model loading progress.

- Stopped config, movement, and ready callbacks from an old map view from changing the current viewport or building.

- Preserved queued floor selections when replacing a loading map view while preventing delayed ready events from restoring obsolete selections.

- Prevented a nested building selection from publishing an obsolete `building_changed` notification.

- Preserved the most recent hover when a mouseleave listener triggered another hover.

- Kept the provider and SDK on the latest solution configuration when a redraw listener changed it during an update.

- Prevented delayed language refreshes from restoring a previous venue or building, and preserved queued floor selections during same-venue metadata refreshes.

- Prevented an obsolete load from emitting `content_ready` or cancelling the next load’s timeout when a final progress listener restarted or disposed the map.

- Prevented pending selection icons from appearing on a replaced or deallocated map view.

- Prevented an older floor change from emitting a stale floor after a provider callback selected another floor.

- Prevented an older building lookup from replacing the building selected for the current venue.

- Fixed venue switches that skipped the clipping mask and `venue_changed` when a floor listener refreshed metadata for the incoming venue.

- Kept the shared image cache and pending sprite icons alive when one of several MapsIndoors instances was deallocated; the last instance still cancelled downloads and released cached URLs.
- Fixed MapsIndoors not emitting `ready` on Mapbox when the map `element` was given as an element id, and `hideProviderLogo` throwing for that input.
- Gave the position control's button a visible keyboard focus outline, blue with a white inner band so it shows on any map style; it had `outline: none` and no other focus indicator.
- Gave the MapsPeople logo on the map a text alternative (`alt="MapsPeople"`), so screen readers announce it and accessibility audits no longer report a missing image description.
- Made `MapsIndoors.setSolutionConfig()` work when called before the solution config has loaded; before, such a call was ignored. The values are applied when the config loads, in the order of the calls, with one `solutionconfig_changed`. They are copied when the method is called, so changing the passed object afterwards has no effect, and image elements in them keep their identity. As before, the values apply to the current solution only: switching to a venue in another solution loads that solution's config as the server has it.
- Fixed the floor selector removing a class added to a floor element (for example by an integrator's script) when the floor changed.
- Fixed icons given as `data:` or `blob:` URLs, in display rules or in the directions renderer, by no longer appending size parameters to them. An icon URL that is not absolute no longer throws; it is requested as given.
- Fixed routes being hidden under 2D models on Mapbox v3. 2D models now draw in the same order as on the iOS and Android SDKs. Compatibility: flat labels, walls and room extrusions now draw over 2D models that are not placed on a room extrusion.
- Fixed off-floor pins and stale icons in Mapbox v3 selection overlays with `ignoreViewportBounds` enabled.

### Internal

- Upgraded the `mapbox-gl` dev dependency (tests and type checks) from `3.32.0` to `3.36.0`, and the Mapbox v3 test pages to Mapbox GL JS `3.36.0`. The runtime version remains host-controlled.
- Set the `package.json` version to the placeholder `0.0.0-development`, as release CI sets the version from the tag. Builds without a tag, such as local builds and branch pipelines, now produce `release/mapsindoors-0.0.0-development.js` and an `@mapsindoors/web-sdk@0.0.0-development` package instead of the stale 4.57.2.
- Ran the opt-in package build and its consumer type check in the branch pipeline, so they no longer break unnoticed.
- Covered the `DirectionsRenderer` step and leg navigation, its floor switch and camera fit, the route animation, the progress logged when directions complete, and its visibility with tests.

## [4.62.4] - 2026-11-24

### Fixed

- Fixed the map taking long to show its icons on a first visit, most noticeably on slow connections and in solutions with many different icons.

## [4.62.3] - 2026-11-20

### Added

- Added `LiveDataManager.deallocate()`, which removes the manager's listeners on MapsIndoors, the map and the global SDK config, disconnects from the Live Data broker and stops pending updates. Calling it when a map is torn down stops the `userroles_changed` and `locations_changed` listeners from adding up, and the MaxListenersExceededWarning that follows, when an app creates maps again.
- Added restricted rooms to the map: when the solution's `restrictedRoomDisplayRule` is visible, rooms the app's user roles cannot see are drawn as non-interactive shapes instead of a gap (with walls and extrusion on Mapbox when the solution has the 3D walls and extrusions modules; a flat polygon on Google Maps). They use the `MI_RESTRICTED_ROOM` display rule, which `setDisplayRule('MI_RESTRICTED_ROOM', …)` can restyle or hide. A rule that is off in the CMS cannot be turned on at runtime. The rooms stay visible while `filter` is applied, like building outlines, and are not part of `locations_changed`.

### Changed

- Reused already loaded map content on Mapbox v3 when a pan stays inside the loaded area, instead of rebuilding it, matching what zooming does. Compatibility: the undocumented `locations_changed` event no longer fires on a pan that reuses the loaded area.
- Sent the app user roles set with `MapsIndoors.setUserRoles` with `LocationsService.getLocation` requests, so Locations restricted to those roles still resolve, including for `click` and `mouseenter`, once the backend applies roles to Location details. Requests without roles are unchanged.

### Fixed

- Fixed authentication and Live Data depending on the page-level `mapsindoors` global being available. Compatibility: replacing the entire `mapsindoors.services.SolutionsService` object no longer redirects Live Data; overriding `getSolution` on the existing instance still works.
- Fixed Mapbox v3 rebuilding all map content on every zoom in release builds instead of reusing content already loaded for the area (since 4.59.1), and Google Maps showing icons, floating labels and 2D models outside their zoom range when the solution had the Mapbox module enabled. Compatibility: the undocumented `locations_changed` event no longer fires on a zoom that reuses the loaded area.
- Fixed the legacy Mapbox view showing icons, floating labels and 2D models outside their zoom range when the solution had the Mapbox module enabled.
- Fixed Locations whose icon and badge have different zoom ranges: the icon and the badge now each show only within their own range, instead of both showing across the combined range (since 4.51.0). A floating label is placed beside the icon only at zooms where the icon is shown.
- Fixed Locations with a hidden icon and a visible badge drawing the icon under the badge (since 4.51.0); only the badge is drawn now.
- Fixed visible polygons being painted outside their polygon zoom range when the Location's general zoom range (`zoomFrom`/`zoomTo`) was wider (since 4.51.0). Between the two ranges a polygon is no longer painted; it is only a transparent click area, and only when the Location is clickable and its icon or label is visible.
- Fixed floating labels on Google Maps keeping the position they were first drawn at when zooming to where the icon or badge beside them appears, disappears or changes size.
- Fixed a failed Location details request, such as for a Location the app user roles no longer grant, raising an unhandled promise rejection on a map click and cancelling the `highlight` fit for the other highlighted Locations on solutions with the Mapbox module.
- Fixed `LocationsService.getLocation` reusing a failed request until the venue changed or `synchronizeContent()` was called; the next call, click or hover now requests the Location again.
- Fixed `MapsIndoors.getDirectionsRenderer()` throwing on Google Maps and returning a renderer that was not attached to the `MapsIndoors` instance on Mapbox. It returns the map provider's internal renderer, not the `directions.DirectionsRenderer` class, and `deallocate()` now removes it from the map.
- Fixed the Google Maps and Mapbox v3 map views returning `undefined` before their map was ready: `rotatable` and `tiltable` now return `false`, Google Maps `getZoom()` and `getBounds()` return `null` and `getBearing()` returns `0`, and Mapbox v3 `getDiv()` returns `null`.
- Fixed the Google Maps directions provider leaving out the origins and destinations of its distance matrix when no travel mode was given, which `DirectionsService` needs to build a route to or from a place outside the venue.

### Internal

- Added an opt-in ES module build (`npm run build:package`). It is not part of the release output.
- Added TypeScript declarations and an `@mapsindoors/web-sdk` package manifest to the opt-in package build, so `package/` can be packed with `npm pack`. The declarations are bundled into one file with the new `@microsoft/api-extractor` dev dependency. Nothing is published.
- Exported the public TypeScript types by name from the opt-in `@mapsindoors/web-sdk` package, so consumers can import types such as `MapsIndoorsOptions`, `Location`, `DirectionsResult` and `LatLngLiteral`. Nothing is published.

## [4.62.2] - 2026-11-11

### Added

- Added a public `selection_changed` event on `MapsIndoors`, emitted with `{ previous, current }` when the selected Location changes.

### Fixed

- Fixed a Location with a Live Data badge showing its badge on the base icon instead of the selection pin when selected (regression since 4.28.0); it now shows the selection pin with the badge.
- Fixed Live Data listeners when several domains are enabled: disabling one domain no longer stops floor changes from refreshing the others, every update runs the default badge handler once instead of once per domain, disabling the last domain removes the map's `idle` listener instead of leaving one behind, and enabling Live Data again subscribes the floor that is shown instead of the one shown when it was disabled.
- Fixed `fitVenue` and `fitBuilding` ignoring the `padding` and `maxZoom` options when called before the map was ready.
- Rejected non-finite Mapbox v3 label size multipliers before updating map layers.

### Internal

- Made unit tests fail when they run no assertion, stopped unmocked fetch requests from reaching the network, and fixed the 12 tests that asserted nothing.
- Made every unit test pass in any order, and ran the suite in a random order in CI with the seed printed.
- Covered the MapsIndoors directions provider's route parsing, entry points and step context with tests, and added a live routing test against the real backend.
- Covered enabling and disabling Live Data with tests over real events.
- Added opt-in live tests for Live Data against a solution with live sensors.
- Covered `goTo`, `fitVenue`, `fitBuilding` and `setVenue` with tests before and after the map is ready, and kept the remaining known bug (`fitBuilding` waiting for a `ready` that already fired) as an expected-to-fail test.
- Moved the last MapsIndoors tests with their own fake map view onto the shared one, which can now become ready during a test.
- Split Mapbox v3 label sizing and 2D model translation into tested helpers and added live rendering checks.

## [4.62.1] - 2026-10-26

### Internal

- Moved the type check, the bundle build and the API docs generation into the branch pipeline, so they run on every push instead of only on release tags.

### Fixed

- Fixed Live Data freezing the page when topics were subscribed while the broker connection was down, and stopped every reconnect from doubling the subscription list.
- Kept the Live Data connection open when a single message could not be parsed; the error is now emitted as `live_data_error` instead.
- Stopped `LiveDataManager.unsubscribe()` from removing the wrong queued topic while the connection was still being established.
- Made `LocationsService.getLocation()` return a location and reject empty results instead of resolving to `undefined`.
- `Solution.solutionConfig` is now required; typed solution fixtures must include it.
- Aligned solution configuration types with their contracts and preserved partial updates in `MapsIndoors.setSolutionConfig()`.
- Aligned `DirectionsRequest` with supported route options and reused it in `DirectionsService`.
- Returned `null` when any required route segment was missing.
- Ignored non-object configuration blocks when merging `SolutionConfig`.
- Icons on Locations that show a graphic label now grow with icon zoom scaling like every other icon. Since 4.62.0 they stayed at their normal size, because the layer they are drawn on did not get the zoom-scaling icon size.
- Fixed `MapsIndoors.deallocate()` leaving its `EventBus` and `LocationsService` listeners behind and removing every other module's `config` listeners.
- Made a second `MapsIndoors.deallocate()` call do nothing.

### Refactor

- Accepted `Partial<Location>` in the internal `assignModelData` helper and removed nullable inputs and returns.
- Split the MapsIndoors constructor into focused setup methods and extracted pure logic into standalone helpers.
- Add extra tests for polygon holes, multipart buildings, cached areas, and settings inheritance.
- Added coverage for startup races, listener wiring, and request failures.
- Verified filtered features reach the renderer and fitted bounds.
- Moved runtime models to `src/models/` and ambient declarations to `src/declarations/`, changing source and emitted declaration deep import paths.
- Replaced the private `LocationSettings` class with a merge utility preserving settings precedence; `MapsIndoors.getLocationSettings()` now returns plain objects, with untouched settings keys omitted instead of initialized to `undefined`.
- Documented the existing `steps` and `busway` values in `MPHighway`.

## [4.62.0] - 2026-10-09

### Added

- Zoom-responsive icon scaling (Mapbox v3 only): a solution-wide zoom band (`solutionConfig.iconScaleZoomFrom`/`iconScaleZoomTo`, MapsIndoors zoom, 1–24) and a per-display-rule growth factor (`iconZoomFactor`, wire name `imageZoomFactor`, 0 < factor ≤ 4) grow icons from their authored size at the start of the band to factor × size at the end. A solution without a band is untouched and renders byte-identically to before.
- Floating labels lead the growth curve: the label offset scales one zoom level ahead of the icon (plus a small slack), so a growing icon never overtakes its label. Fully yields to the `dynamicLabelPosition` module when that is active.
- Selection pins and badges grow with their icon inside the band. A badge shown without an icon keeps its normal size.
- Mutual exclusion with the `dynamicIconScaling` module: a valid band turns the module's collision handling off (the band wins); without a valid band the module behaves exactly as before.

### Changed

- Split the `MapsIndoors` constructor into private setup methods for data sources and map view setup. No behaviour change.
- Reduced CPU work during location loading and viewport updates by normalizing display rules once instead of twice. Changes to returned display rules remain isolated from cached location data.

### Fixed

- Overlapping graphic labels on Mapbox now hide, and the label closer to the camera stays. A label is no longer hidden by its own icon. Icons that belong to a graphic label still cull when they overlap, instead of all staying visible.
- On Mapbox v3, a selection pin or a route start or end marker on the same point no longer hides that location's graphic label. Hovering a graphic label draws the larger copy without hiding neighbouring labels, and the label no longer fades back in when the pointer leaves.

### Internal

- `mapbox-gl` dev dependency (tests and type checks) upgraded from `3.20.0` to `3.32.0`.

## [4.61.3] - 2026-09-30

### Changed

- `search_finalized` reports `scoped_venue_ids` instead of `venue_id`. The value is a comma-separated list, matching the mobile SDKs. Web still resolves at most one venue, and the field is left off when the search is not venue-scoped, including a search scoped by building.

### Fixed

- Some solutions showed no indoor content on the first load. A venue change fetched the floor plan before `setFloor` had stored a floor, so the request used floor `NaN` and painted an empty plan. The plan is fetched only once the map is ready and the floor is set, and a response is dropped if the floor changed while it was in flight.
- A `goTo` zoom that happens before the app config arrives is no longer missed, so locations for that camera are still drawn. `ignoreViewportBounds` still skips viewport rebuilds on pan and zoom once the flag is known, and the floor selector still follows the building in view.
- A camera move during the first paint no longer leaves the map on the view that was current when painting started. If a newer view was ignored while that paint was in progress, it is drawn when the paint finishes. The first load still paints once when nothing changed.
- Mapbox no longer drops a floor plan that was written before the style had finished loading. The plan is written again when the map is idle, and a later plan cannot be overwritten by an older retry.

## [4.61.2] - 2026-09-23

### Fixed

- Rapid clicks no longer leave a selection pin on two locations. A view build that starts under one selection and finishes under another is dropped, and a follow-up update publishes the location that is current when it starts. That follow-up still runs when the selection change never re-entered `update()`, and when the queued update would only swap the floor cache or reuse the loaded viewport.
- Mapbox v3 no longer throws `Cannot read properties of undefined (reading 'paint')` on rapid location clicks. Mapbox GL JS 3.21 and later throws when feature-state is set on a source that also has a symbol layer with no feature-state paint. Flat labels carry an unused probe so that path is never taken.
- Mapbox hover no longer stays painted on a polygon after the pointer moves. Click rebuilds were baking the hover color into the geometry. Hover stays as feature-state and is restored on the location still under the pointer after feature ids are reassigned. If the rebuild dropped that location, the hover overlay is cleared.
- Graphic labels on Mapbox grow by 3px while hovered, the same bump Google Maps already applies.

## [4.61.1] - 2026-09-22

### Changed

- All `@turf/*` dependencies upgraded to `7.4.0`.
- Upgraded `esbuild` from `0.16.17` to `0.28.2`.
- `MPBooking`: `bookingId`, `locationId`, `participants`, `title` and `description` now allow `null`, as providers return.
- Changed from eslint to biome as a formatter
- Pointer hover fetches location details after a 200 ms pause and once per hover instead of twice. Pending fetches are cancelled by `hoverLocation()`, `unhoverLocation()`, `deallocate()`, and removing the last `mouseenter`/`mouseleave` listener; late responses are ignored.

### Removed

- Dropped the hand-written turf type declarations from `src/types/vendor.d.ts`; v7 ships its own.
- Dropped `@eslint/eslintrc` and `@mapsindoors/eslint-config`; their rules are now inline.
- `@sass` dependency and converted existing scss to css
- Dropped `box-intersect` and the dead `CollisionHandler` module that was its only consumer; icon collision has run on `rbush` in `IconCollisionHandler` since the ViewState rewrite.
- Dropped `whatwg-fetch`; the name was only a Jest alias for the local fetch mock, now `mockFetch`.
- Dropped `storage-factory`; HTTP now uses the existing `StorageProvider` fallback.

### Fixed

- Off-venue directions no longer send a `"lat,lng"` string as `origin_location_id` / `destination_location_id` on `directions_started` and `directions_completed`. A coordinate endpoint is attributed only when it sits on a routing graph. A venue id next to a location id is always that location's venue; an off-graph coordinate inside a venue still reports the containing venue with no location id.
- Directions return no route when a required matrix is missing, empty, or a Mapbox error response, and skip unreachable matrix elements instead of throwing.
- Mapbox v3 3D models no longer vanish when zooming between levels 19 and 20. Mapbox was culling densely packed instances (for example locker banks).
- `SolutionConfig.mainDisplayRule` now logs an error and ignores non-object or array input during construction, assignment, and config merges, preserving existing settings.
- `SolutionConfig.stateDisplayRules` now logs descriptive errors and ignores malformed collections, non-object or array overrides, and unknown or inherited state names while continuing to apply valid overrides. Absent collections remain a silent no-op.
- `BookingService` throws a `TypeError` on a malformed booking response instead of building a half-empty `MPBooking`.
- `getBuildingOutlineOptions()` no longer reads `visible`/`zoomFrom`/`zoomTo` off a rule that never declared them.
- `getDistanceMatrix()` now splits pipe-separated `origins`/`destinations` strings, so the returned arrays pair index-wise with `rows` instead of collapsing to a single entry.

### Internal

- Extracted display-rule resolution and building-focus selection from `MapsIndoors` into internal modules
- TypeScript upgraded from `5.9.3` to `7.0.2`, with compiler configuration and type declarations updated for compatibility.
- `DistanceMatrixResult.rows` corrected to the row-wrapper shape the API returns (`rows[#].elements[#]`, not `rows[#]`).
- `MPBooking` fields allow `null`, matching the backend booking model.
- Mapbox layer-id constants moved to `src/MapViews/layerIds.ts`, so the v3 directions renderer no longer imports from the retired v2 view.
- ESLint upgraded to `10.9.1`.
- `no-unused-vars` swapped for its TypeScript-aware equivalent, clearing 143 false positives and the disable comments they needed.
- Jest upgraded to `30.5.1`.
- Dropped `any` from the Mapbox v3 view, the `SolutionConfig` merge, the `mapsindoors` global, `rbush`, and the turf calls in `utilities/Geometry`.
- Directions tests renamed after their behaviour, not their ticket.
- Correct Google directions bounds and polyline types, and represent Mapbox matrix failure results explicitly.

## [4.61.0] - 2026-09-02

### Added

- Handles for host apps to show their own splash screen until the first map load is done:
  - `loading_progress` events with `phase` (`initializing`, `fetching_locations`, `building_geometry`, `loading_2d_models`, `loading_3d_models`, `applying_to_map`, `complete`) and `progress` from 0 to 1.
  - `content_ready` when the first locations have been painted on the map, not only fetched. This is later than `ready` on large solutions. Forced after 45 seconds if the first load never finishes, so a host splash cannot hang forever.
  - `getLoadingProgress()` so a subscriber that attaches after construction can read the current phase.

## [4.60.0] - 2026-09-02

### Fixed

- `ImageCache.get`: blob object URL is now revoked when the browser fails to decode a successfully fetched image, preventing a memory leak.
- `MQTTSubscriptionClient.subscribe`/`unsubscribe` no longer crash when called without an established connection; they now reject cleanly.
- `MQTTSubscriptionClient.disconnect` no longer throws when called before a connection exists.
- Null-safety guards in `GoogleMaps2DModel`: `getPanes()` return value, `fromLatLngToDivPixel` pixel coordinates, and `parentNode` in `onRemove` are now checked before use.
- `style.zIndex` was assigned a raw `number`; converted to `String()` as the DOM property requires.
- Pre-existing logic bug in `MapsIndoorsDirectionsProvider.getEntryPointsFor`: `(!graphIds as any) > ''` always evaluated to `false`; corrected to `!graphIds`.
- `GoogleMaps/index.ts` `#setStyle` was incorrectly returning `{}` instead of `null` for the no-viewmodel case.
- `Mapboxv3/index.ts` `#onMouseMove` property access semantics restored after optional-chaining was inadvertently introduced during typing.
- `config.language` setter widened to `string | null | undefined` to match the falsy input its `normalized > ''` guard already handles; getter explicitly annotated `string` so reads stay narrow.
- `ViewState.DataSourceFunction` corrected to allow nulls inside the returned array, which the pipeline has always filtered.
- `Http.getApiConfig` assigned `null` to `#apiConfig`, declared `Promise<ApiConfig> | undefined`; now assigns `undefined`.
- 2D model elevation bookkeeping in `Mapboxv3/index.ts` (beyond `main`): `setViewData` no longer overwrites the stashed `_model2DTranslation` with `[0, 0, 0]` when the per-floor view-model cache hands back already-flattened features, and it now also restores the stash when 3D extrusions are visible, so a floor switch while extrusions are toggled cannot leave 2D models stuck at floor level.

### Changed

- **Breaking (types only):** `IndoorLatLng.zLevel` is now optional. An outdoor endpoint carries no level, which is what makes a building entrance split a leg at all; the declaration no longer contradicts the `zLevel ?? 0` coalescing its consumers already do. TypeScript callers assigning `point.zLevel` straight to a `number` will need to coalesce. No runtime behaviour changes.

### Internal

- JSDoc now runs against transpiled TypeScript output and fails when the docs index is missing.
- `Config` exported from `src/core/config`, replacing ten `new (config.constructor as any)()` casts in tests with `new Config()`.
- `byClass` narrowing predicate added to `BuildViewModels` tests, removing six union-property casts.
- `tsc --noEmit` is clean across the repo (was 10 errors).
- `MapsIndoors.getRawDisplayRule(target)` added (private) — returns the rule as set rather than the merged effective rule, so a caller that temporarily replaces one can restore it. `setDisplayRule`'s `target` type widened to include the batched `Map` form that `DisplayRuleCollection.set` already implemented, and `displayRule` made optional to match.
- `SolutionConfig.directionsRendererConfig` accepted and merged recursively on update (arrays overwrite); a configless solution keeps it `undefined`.
- `RouteStopIconProvider.getImage` now returns `Promise<HTMLImageElement | null>` — a custom stop icon URL resolves `null` when it fails to load. The interface also gains an optional `scale`. `DirectionsRenderer` handles both.
- `DefaultRouteStopIconProvider` accepts `iconUrl` and `scale`: a configured URL replaces the drawn numbered pin and is fetched server-resized at 24 × scale × DPR.
- TypeScript migration of `reducedMotion`, `arrowGlyphs`, and `resolveIconFetch` (+ tests), ported from `main`. `ARROW_GLYPHS` frozen `as const` with an exported `ArrowStyle` key union; `URLSearchParams.set` values in `resolveIconFetch` wrapped in `String()` (previously relied on implicit coercion, output unchanged).

- TypeScript migration of `src/ViewState/` — ViewModels, BuildViewModels, IconCollisionHandler, ViewState class, and tests; the folder is now tsc- and eslint-clean.
- Additions: `ViewModelProperties.ts` with a `featureClass` union over view-model property shapes plus shared `ViewDataFeature`/`ViewModelFeature`/`ViewModelMap`/`Size`/`PixelPoint` types; `StatefulDisplayRule` (merged-rule type with default-guaranteed fields required, returned by a typed `getStatefulDisplayRule`); `renderTemplate` typed with a generic conditional return (`RenderedTemplate<T>`) so guaranteed templates yield `string`; `createMockMapsIndoors` typed mock factory pattern for tests; `#selectedLocation`/`#hoveredLocation` typed `Location | null`, fixing property-access-on-never errors in `mapsindoors.ts`.

- TypeScript migration of `src/modules/` — `BadgeRenderer`, `CollisionHandler`, `DisplayRuleCollection`, `FloorSelector`, `ImageCache`, `LiveData` (incl. `LiveDataService`, `LiveDataInfo`, `MQTTSubscriptionClient`, `DefaultLiveDataBadgeForLocation`), `PositionControl`, `PositionProviderBase`, `ResourceCache`.
- `setLiveUpdate` and `getTopicsForCurrentMapBounds` converted from async to sync; the `await`s were redundant.
- `@typescript-eslint/no-explicit-any` raised from `warn` to `error`.
- TypeScript migration of `src/directions/DirectionsProviders/GoogleMaps/` and `src/directions/DirectionsRenderers/GoogleMaps/`. `GoogleMapsProvider.getRoute` loop typed with `Partial<Leg>`; `mapSteps` returns `Partial<Step>[]`. `Leg` extended with optional `arrival_time`/`departure_time` (Google Maps transit passthrough fields); `Step.highway` widened to `string | null`.

- TypeScript migration of `src/directions/DirectionsProviders/Mapbox/` and `src/directions/DirectionsRenderers/` (`DefaultRouteAnimation`, `DefaultRouteStopIconProvider`, `DirectionsRenderer`).

- TypeScript migration of `src/services/` and `src/directions/DirectionsProviders/MapsIndoors/`. All service files now type-check under `strict: true` / `noImplicitAny: true`. Key additions: `Service.cacheableRequest<T>` generic; `DistanceMatrixRequest` interface; internal `DirectionsMatrix` / `DirectionsMatrixRow` / `DirectionsMatrixElement` types for route-matrix merging; `DirectionsResult` interface extended with `IndoorLatLng`, `LegReason`, and backend-confirmed fields on `Leg`, `Step`, and `StepContext`; `LatLng.toUrlValue` / `computeDistanceBetween` widened to accept structural `{lat, lng}` shape.

- `GoogleMaps/index` and `Mapbox/index` directions renderers ported from `main` with types applied on top, plus their test suites. Shared option blocks moved to `src/interfaces/DirectionsRendererOptions.ts`.
- `setStepIndex` sets `legIndex` unconditionally again in both renderers; the `undefined` guard added during typing suppressed a real KVO transition, leaving the previous leg drawn.
- `DirectionsRenderer` ported from `main` with types applied on top, plus its three test suites; new `ProviderDirectionsRenderer` and `DirectionsRendererConfig` interfaces.
- `DirectionsService.getRoute` resolves the analytics-only navigation context (location and venue ids) concurrently with the route request instead of before it, so directions no longer wait on the `/locations?near=` lookup.
- `getGlyph(arrowStyle)` added to `arrowGlyphs`, replacing the duplicated lookup-and-fallback in both renderers and the `as ArrowStyle` cast each needed. It matches own properties only, so an `arrowStyle` naming an inherited member such as `toString` now falls back to the default glyph instead of resolving to a truthy function and drawing nothing. Deliberate divergence from `main`.

- TypeScript migration of `GoogleMaps2DModel`, `GoogleMapsBlueDot`, and partial `Mapboxv3/MapboxBlueDot` with concrete field and method types.

- New shared interfaces: `Model2DViewModelProperties` / `Model2DFeature` (`src/interfaces/Model2DViewModel.ts`) and `PositionCoords` / `PositionEvent` (`src/interfaces/PositionEvent.ts`), reusable across all map provider implementations.
- `calculate2DModelBounds` return type narrowed from `number[]` to `GeoJSON.BBox`.
- `tsconfig.json` updated to include test files for editor jest-globals support; `tsconfig.test.json` added for CI type-checking of tests.
- TypeScript migration of `MapboxV3View` and supporting files (`FeatureType`, `Mapbox2DModel`, `MapboxBlueDot`) with concrete field and method types.
- `MapboxV3ViewOptions` interface defined, extending `mapboxgl.MapOptions`, to type the constructor.
- `getMap(): mapboxgl.Map | null` typed, propagating the map type to all internal call sites.
- `#getGeoJSONSource()` private helper centralises `getSource()` → `GeoJSONSource` casts for `setData()` calls.
- Mapbox expression variables typed as `mapboxgl.ExpressionSpecification`; `ZOOM_RANGE_FILTER` as `mapboxgl.FilterSpecification`.
- `FeatureType` converted from `Object.freeze({})` to `as const` with an exported union type.
- `mapbox-gl@3.20.0` added as devDependency for compile-time type checking; runtime version remains host-controlled.
- `src/types/mapboxgl-global.d.ts` replaces the `declare const mapboxgl: any` stub with a typed global and namespace backed by the package types.
- `tsconfig.json` `types` array set to `["google.maps", "mapbox-gl", "node"]`.

- TypeScript migration of `src/types/` and `src/interfaces/` — `DisplayRule`, `SolutionConfig`, `LocationSettings`, `Location`, `Building`, `Venue`, `LatLng`, `LatLngBounds`, `Settings3D`.

- TypeScript migration of `src/core/` — `Http`, `Logger`, `StorageProvider`, `config`, `EventBus`. New interfaces: `ApiConfig`, `AuthClient`, `ApiConfigWithHeaders` (Http), `LogEvent`, `LogEntry` (Logger). `esbuild` upgraded `0.14.54 → 0.16.17` for `satisfies` keyword support.

- TypeScript migration of `src/mapsindoors.ts`:
  - `MapsIndoorsObservables` interface types the `#observables` KVO store, eliminating `unknown` casts on every `get`/`set` call.
  - `FitViewOptions`, `DisplayRuleTarget`, and `LocationSettingsTarget` introduced to type the public fit-view, display-rule, and location-settings method signatures.
  - Constructor and method signatures updated to use specific types (`FloorIndex`, `SelectionMode`, `MapView`, `Building`, `Venue`, `MapStyle`, `LabelOptions`, `BuildingOutlineOptions`) throughout.
  - Dead boolean comparison against `AppConfig.appSettings` values (always `string`) removed.
  - Floor-prefetch set narrowed from `Set<string>` to `Set<FloorIndex>`.
  - New `MapView` interface (`src/interfaces/MapView.ts`) contracts all three view implementations; `PositionProvider` interface introduced for blue-dot duck-typing.
  - Legacy Mapbox v2 files silenced with `// @ts-nocheck` pending retirement.

- Unit-test coverage initiative (tests-only, no source changes) — overall line coverage raised from ~30% to ~49%:
  - Pure logic & collections: `ViewModel`, `WallExtrusionViewModel`, `IconViewModel`, `IconCollisionHandler`, `DisplayRuleCollection`.
  - DOM & browser APIs: `FloorSelector`, `ImageCache`, `StorageProvider`.
  - Live data, route animation & logging: `DefaultRouteAnimation`, `LiveData`/`LiveDataInfo`, `MQTTSubscriptionClient`, `ShareService`, `SyncService`.
  - `MapsIndoors` class: shared `__fixtures__/mapsIndoorsTestKit.ts` plus statics, display-rule, state and interaction suites (`mapsindoors.ts` 0% → ~72%).
  - Rendering pipeline: `BuildViewModels` (50% → 83%) and `ViewState` (82% → 98%).

- Smoke-test fixtures corrected: removed a dead solution alias and bumped Mapbox GL JS to 3.22.0 to match the Web App.

- `ignoreViewportBounds` is honoured again when the app config supplies a JSON boolean `true` rather than the string `'true'`. The boolean arm of the check was dropped during the TypeScript conversion of `mapsindoors.js` (it had been kept as `=== true as any`, then removed with the `any`), while both readers of the field still tested for either form. `AppConfig.appSettings` is typed `Record<string, string | boolean>` accordingly — the previous string-only type is what made the boolean comparison a type error in the first place.

- Merged `main` through release 4.59.1. The directions-renderer work was already ported, so the merge carried the ten perf/fix commits: Mapbox v3 pointer hit-testing and duplicate zoom handlers, `ViewState` viewport reuse (`LatLngBounds.contains`, `reuseContainedViewport`), floor-prefetch removal (`ViewState.prefetchFloors` and the `LocationsService` all-floors warming both deleted), merged outdoor requests, `buildViewModels` display-rule/settings memoization, `deselectLocation`/floor-change short-circuits, and the zero-size-container resize heal.
- TypeScript migration of `resizeHeal` and `hoverStateGating` (+ tests), ported from `main`. `deriveHoverGating` narrows the hover rule's numeric fields explicitly rather than asserting, since `DisplayRule`'s index signature types them `unknown`.
- `mapboxgl-global.d.ts` re-exports `GeoJSONFeature`, needed to type the rendered features the single mousemove query now fans out to both handlers.
- `ViewState`'s two ported floor-sequencing tests live in `index.floorSequencing.test.ts`: they require `jest.mock('./BuildViewModels')`, which would break the real-pipeline tests in `index.test.ts`.

## [4.59.4] - 2026-08-28

### Fixed

- Mapbox v3: 2D models no longer stay floating after 3D extrusions are hidden (for example via the 2D/3D switch). Models drop to the floor immediately and lift again when extrusions are shown, instead of waiting for a zoom or camera move.
- Mapbox v3: 2D models that are not sitting on a room extrusion (point furniture) are no longer lifted to the default extrusion height with nothing underneath.

## [4.59.3] - 2026-08-21

### Fixed

- Maps now reach `ready` after otherwise-successful initialization even if a consumer `venue_changed` or startup `zoom_changed` listener throws; those errors remain observable, and genuine SDK or map initialization failures still prevent `ready`.
  - Startup `zoom_changed` isolation applies only during the synchronous `enableZoom22()` call; elsewhere, listener errors still throw synchronously.
- Mapbox v3 now initializes reliably when zoom level 22 is enabled, without a `Style is not done loading` error.
- Improved backend discovery so maps initialize and recover more reliably when a previously used host is slow, down, or stale:
  - Retries transient failures with a 5-second timeout per round, sharing one three-round budget across remembered hosts and default fallbacks.
  - After the first remembered-host round fails, default fallbacks join any transient survivors from that round.
  - Invalid configuration responses and session tokens that cannot be sent as headers cannot be chosen.
  - Candidate URLs are normalized to HTTP(S) origins; malformed URLs are ignored, and a stale remembered host does not hide an equivalent default.
  - Overlapping forced configuration refreshes are coalesced.

## [4.59.2] - 2026-08-18

### Features

- Added the building-entrance (`entry`) connector type to `legBoundaryIcons`, shown at building entrances alongside the floor-transition connectors and using the same shared scale.

### Fixed

- Fixed connector icons at a leg boundary (notably the building-entrance `entry` icon) rendering on only one of the two legs they join, and floor-transition icons lingering on a later leg that merely revisited the same floor. A boundary connector is now scoped to the legs it borders, so it shows while any of them is navigated and never on an unrelated leg; a same-floor boundary icon sits on a shared junction vertex so it touches both adjoining legs' lines. An entrance with an undefined outside-endpoint level still renders a single ground marker.
- Fixed connector icons (`legBoundaryIcons`) sometimes sitting off the route line: markers now land on the drawn polyline — the arc-length midpoint of the segment for same-floor connectors, and the actual end vertices for floor-transition connectors — instead of the semantic start/end location or their off-line arithmetic mean.

## [4.59.1] - 2026-08-07

### Performance

- Reduced Mapbox v3 pointer hit testing by sharing rendered-feature queries between mouse-enter and location-hover handling and limiting processing to approximately 60 frames per second.
- Reduced Mapbox v3 redraw work and visual flashing during zoom by reusing MapsIndoors data while the new viewport remains within the last successfully loaded viewport. Expanded or shifted viewports still reload data, and dynamic icon scaling continues to update on every zoom.
- Reduced view-model build work by resolving each location's display rule and settings once per update instead of repeating the same resolution across rendering passes.
- Avoided a redundant full view-state rebuild when deselecting while no location is selected, reducing startup work in applications that clear selection after the map becomes ready.
- Removed ineffective full-venue, all-floor location and derived-geometry request warming. Floor changes use viewport-grid cache keys, so the speculative requests generally could not be reused and only added startup network activity.
- Kept the previous floor visible until the next floor is fully built, preventing incomplete or empty partial data from flashing during rapid floor changes or on slower connections.
- Removed automatic view-model prebuilding for every floor, preventing background work from racing active floor changes on large solutions. Previously visited floors remain cached and uncached floors load on demand.
- Reduced outdoor location and derived-geometry requests by merging visible grid cells into one request per venue while preserving viewport bounds and `ignoreViewportBounds` behavior.

### Fixed

- Fixed Mapbox v3 style changes accumulating duplicate zoom handlers, which caused every later zoom to repeat basemap building-opacity and label-visibility updates. The zoom handler is now registered once and checks the active style at runtime, reducing redundant work and CPU usage after switching styles.
- The map no longer stays blank until the first zoom/drag/resize when its container has no size at load time; it re-renders once the container reaches a real size.
- Mapbox v3: the room hover-highlight again honors `stateDisplayRules.hover` and can be disabled by neutralizing the rule.

## [4.59.0] - 2026-07-30

### Features

- DirectionsRenderer now reads solution-level style defaults from `solutionConfig.directionsRendererConfig` (configured in the CMS under Solution Settings → Directions Renderer). Precedence is built-in defaults < CMS config < explicit constructor/`setOptions()` options, so existing integrations are unchanged; solutions without a directions-renderer config keep the current look.
- Added `strokeStyle` option (`'solid' | 'dashed' | 'dotted'`, default `'solid'`) to DirectionsRendererOptions, rendered on both the Mapbox and Google Maps engines and updatable live via `setOptions()`.
- Added route line halo/casing support via the CMS `halo` block (enabled, color, weight, opacity): a wider casing line drawn beneath the route on both engines, toggling and restyling live via `setOptions()`.
- Added `fitBoundsMaxZoom` option to DirectionsRendererOptions, capping how far the map zooms in when fitting the viewport to the route (falls back to the solution's `automatedZoomLimit` when unset).
- The route animation now respects the OS/browser `prefers-reduced-motion` preference, including toggling it mid-session — animation stops/starts live without a new `setRoute()`. The CMS `forceAnimation` flag (kiosk/signage) overrides the preference, and an app that sets its own `animation` keeps full control.
- Clearing an option by passing `undefined` to `setOptions()` now reverts that key to its CMS-configured value (or the built-in default) instead of leaving the style undefined; passing `null` keeps its meaning as an explicit "off".
- Nested style blocks (`halo`, `stamp`, `legBoundaryIcons`, `startDisplayRule`, `endDisplayRule`, `elevation`) merge field-by-field with their CMS/default values, matching display-rule override behavior — a partial update like `setOptions({ halo: { color } })` keeps the CMS-configured fields it doesn't mention; clearing with `undefined` still reverts the whole block.
- Added route line stamps via the CMS `stamp` block: repeated direction arrows (`preset: 'arrow'`) in one of five `arrowStyle` shapes (`chevron`, `chevronDouble`, `triangle`, `arrow`, `dart`) tinted by `color`, or a custom Media Library icon (`iconUrl`, which wins over the preset), with `spacingPx` and `scale`. Mapbox renders custom icons; Google Maps renders the arrow instead (its polyline symbols are vector-only) and clamps spacing to at least 1.25 × the arrow size. On Mapbox, non-elevated stamps hide behind 3D walls together with the route line instead of drawing on top of them.
- Added named route animation types `pulse` (opacity oscillation) and `comet` (travelling streak) alongside the existing `flow`, via `directionsRendererConfig.animation.type`.
- Added start/end route markers via `startDisplayRule`/`endDisplayRule`: icon (with `iconSize` or `scale` sizing), label with `labelStyle`, `iconVisible`/`labelVisible`, and a `zoomFrom`/`zoomTo` range. No marker renders unless a rule is configured.
- Added intermediate stop-icon styling via the CMS `stopIcons` block: numbered-pin colour, numbering toggle, custom icon URL and scale.
- Added connector icons via `legBoundaryIcons`: a per-connector-type icon (elevator, escalator, stairs, ramp, wheelchairramp, wheelchairlift, ladder, plus a `default` fallback) shown at floor transitions, with one shared scale.
- POI icons sitting behind a rendered route marker are now hidden while the route shows (the origin/destination POI when a configured start/end marker has an icon, and any POI anchored within 3 m of a connector icon); the POI's polygon/3D extrusion is left intact. Restored when the route changes or is cleared. A display rule the app set on those locations via `setDisplayRule` is preserved: the hide only flips `iconVisible` on top of it, and the exact rule comes back on restore.
- Added `DirectionsRenderer.destroy()`: releases the renderer's map layers, sources and images, detaches its event listeners, stops the route animation and restores every POI icon it hid — for apps that create and drop renderers over the map's lifetime.
- Documented the batched Map form of `setDisplayRule`: passing a `Map` of id → DisplayRule applies each entry's own rule in a single change (one redraw).
- Added 3D route elevation via the `elevation` block (Mapbox GL JS v3 only): the line, halo, animation and all route markers lift together at `heightMeters`; elevated routes render above 3D geometry and show through occluding walls at 40% opacity. Ignored by the Google Maps engine and Mapbox GL v2. Markers and stamps also follow elevation changes made live via `setOptions()` instead of stranding at their previous height.
- Route stop and terminus labels now inherit the solution's label colours (`mainDisplayRule.labelStyle`); a terminus rule's own `labelStyle` overrides per field.
- All DirectionsRenderer icons (stamps, stops, termini, connectors) render at a fixed 24 px base × their scale, fetched server-resized at the device pixel ratio for sharp rendering.

### Changed

- Route markers (stops, termini, connectors) now render above POI markers on all routes, styled or not, so they can no longer be hidden behind POI icons.
- Route stop labels are no longer fixed grey — they follow the solution's configured label colours.
- Restoring an auto-hidden POI puts back the exact display rule the app had set on that location (or clears the slot when the app had none); a rule the app sets on a hidden POI mid-route is left untouched.

### Fixed

- Fixed `setVisible()` throwing when the route animation is disabled (`animation: null`, animation type `none`, or reduced-motion).
- Fixed enabling the halo at runtime without a color crashing the Mapbox renderer; the documented defaults (white, opacity 1) now apply.
- Fixed overlapping `setRoute()` calls: the newest call now always wins — a slower earlier call no longer overwrites the newer route's rendering, camera fit or hidden-POI state, and a failed call no longer un-hides POIs the still-rendered route covers.

## [4.58.7] - 2026-07-30

### Fixed

- Mapbox v3: `clearHighlightBadges()` no longer calls `setData()` when nothing is highlighted. The empty update still dirtied the GeoJSON source and forced a render, so a consumer re-applying `highlight([])` on every map `idle` created a self-sustaining render loop that pinned CPU/GPU at 100%.

### Performance

- Mapbox v3: hover detection (`queryRenderedFeatures` across all hoverable layers) is now skipped while the user is panning or zooming. It previously ran on every `mousemove`, including mid-drag, adding significant CPU cost during map navigation for no benefit (hover is meaningless mid-gesture and unused on touch kiosks).

## [4.58.6] - 2026-07-03

### Features

- Added new analytics log: `venue_loaded`, emitted whenever the map settles on a venue. The event is debounced so the initial default venue set during startup is superseded by the venue the app actually settles on, and re-fires with the new venue id on subsequent venue changes (re-setting the same venue is ignored).

## [4.58.5] - 2026-06-16

### Fixed

- Fixed a bug where switching venues could leave a building from the previous venue selected.

### Features

- Added `setAnalyticsContext` / `clearAnalyticsContext` / `configureAnalytics` API on MapsIndoors instances, allowing host apps to attach a viewVariant (mobile, desktop, kiosk) to all SDK analytics events.
- Added `MapsIndoors.AnalyticsViewVariants` static constant exposing the supported view variant values.
- Deferred bootstrap lifecycle events (`sdk_loaded`, `mapsindoors_instantiated`, `map_instantiated`) until viewVariant is set, ensuring these events always carry the correct context. Events flush automatically after a 1-second timeout if no context is provided.
- Renamed analytics events for clarity:
  `directions_requested` → `directions_started`, `directions_rendered` → `directions_completed`
  `map_clicked` → `location_clicked`
  `search_performed` → `search_finalized`
- Added new analytics log: `location_searched`
- Enriched directions events with venueId, route_duration, usage_percentage, and usage_duration. Venue ID is resolved via location reference, graph ID, or coordinate-based polygon lookup.
- Added directions usage tracking in DirectionsRenderer: logs directions_started when a route is set and directions_completed (with elapsed time and progress percentage) when navigation ends.
- Added search_finalized event debounced at 2 seconds after the last search call, capturing the query, result count, and resolved venue ID.
- Added location_searched event when a location selected by the user originated from a search result.
- Promoted venueId and viewVariant to top-level log entry fields (extracted from event parameters). Numeric parameter values are stringified; null/undefined values are omitted.
- Reduced log session flush interval from 30 seconds to 5 seconds.

## [4.58.4] - 2026-06-04

### Fixed

- Fixed a bug where all backends being unreachable would cause repeated failures instead of retrying on the next call.
- Fixed HTTP requests retrying forever when the backend is down. Requests now stop after 3 attempts and throw `MaxRetriesError`.
- Restored the `mouseenter` and `mouseleave` events on the `MapsIndoors` class.

## [4.58.3] - 2026-05-22

### Features

- New `hideProviderLogo` constructor option on `MapboxView`, `MapboxV3View`, and `GoogleMapsView` (default `false`). When `true`, hides both the map provider's wordmark and the attribution control ("© Mapbox / © OpenStreetMap …" / "Map data ©…"). The MapsPeople logo is repositioned to the bottom-left when this option is enabled (otherwise stays bottom-right as before).

### Fixed

- Runtime updates to `config.language` now immediately re-render the map view.

## [4.58.2] - 2026-05-20

### Added

- Bump version to fix release

## [4.58.1] - 2026-05-20

### Added

- Added `VenuesService.getVenueList()` returning `{ id, name, displayName }` per venue without fetching full venue data.

## [4.58.0] - 2026-05-13

### Fixed

- An issue when Clipping Mask was not applied for Mapbox v3 in some edge-cases.
- Fixed a memory leak where rapidly resizing the map viewport could stack multiple `locations_changed` listeners in `LiveDataManager`.

## [4.57.4] - 2026-05-12

### Features

- Normalized Chinese locale tags (`zh`, `zh-CN`, `zh_Hans`, `zh-TW`, etc.) to canonical `zh-Hans` / `zh-Hant` on `config.language`.

## [4.57.3] - 2026-05-01

### Changes

- Updated internal `uuid` dependency

## [4.57.2] - 2026-04-23

### Changes

- Location and derived geometry prefetch requests are now batched, and floor prefetching is scoped per venue to prevent request storms on large solutions.

## [4.57.1] - 2026-04-09

### Changes

- For Mapbox v3, mouse-wheel event is less sensitive.

## [4.57.0] - 2026-03-27

### Features

- Prefetch view models for all floors in background for instant floor switching
- Cache per-floor view data to skip full update pipeline on floor changes

### Improvements

- Floor changes now use optimized cache-based rendering path
- Automatic cache invalidation on venue changes

## [4.56.2] - 2026-03-26

### Fixed

- An issue with `ignoreViewportBounds` boolean check.

## [4.56.1] - 2026-03-26

### Features

- Implemented nearest building selection based on centroid distance for initial load scenarios

### Improvements

- Selection rendering now respects `ignoreViewportBounds` configuration
- Building area is cached for performance

## [4.56.0] - 2026-03-25

### Features

- Added efficient hover state management for Mapbox with overlay-based rendering
- Implemented highlight badge system with customizable styling and hover scaling

### Improvements

- Hover interactions now use lightweight overlay sources instead of full ViewState updates on Mapbox
- Graphic labels automatically swap to highlight backgrounds when highlighted

## [4.55.0] - 2026-03-23

### Features

- Added Mapbox-optimized selection rendering for improved performance.

### Improvements

- Building-in-view detection now uses distance-based threshold for better floor selector UX.
- Selection/deselection uses native Mapbox rendering when available.

## [4.54.0] - 2026-03-18

### ⚠️ Breaking Changes

- **Automatic floor switching on viewport-based building changes is now disabled**
  - When the viewport moves to a different building, the floor will no longer automatically switch.
  - Applications must manually handle floor changes via `setFloor()` if needed.
  - User-initiated building changes still trigger automatic floor switching.

### Features

- Improved building detection using polygon-based point-in-polygon testing with area-based tie-breaking.

### Improvements

- Clear hover state on zoom start.
- Updated Mapbox GL JS to v3.20.0 for all test environments.
- Added `@turf/boolean-point-in-polygon` dependency for accurate building geometry calculations.

## [4.53.0] - 2026-03-13

### Added

- Improved internal Slack bot messaging when the new official release of the Web SDK is out.

### Improvements

- Added `skipPartialUpdates` option to prevent 3D element flickering during selection/highlight changes.
- Optimized mouse move debounce and hover timeout to 16.66ms (60fps) for smoother interactions.
- Simplified highlight clearing on location selection.

### Bug Fixes

- Fixed zoom-based display rule filtering for Google Maps by implementing view model-level zoom filtering.
- Changed zoom event listener from `zoom_level_changed` to `zoom_changed` for Google Maps compatibility.

### Features

- Added `getModules()` method to retrieve enabled solution modules.

## [4.52.2] - 2026-03-04

### Fixed

- Simplified layer filter logic by always applying zoom range filtering for display-rule-based visibility.

## [4.52.1] - 2026-03-03

### Fixed

- Fixed `setExtrudedBuildingsVisibility` timing issue: visibility is now applied immediately when the style is already loaded, instead of only on the next `style.load` event. Added basemap check to avoid errors when the style has no basemap import.

## [4.52.0] - 2026-02-27

### Features

- Added building-in-view synchronization for floor selector when `ignoreViewportBounds` is enabled

### Improvements

- Optimized viewport-based building detection with debounced idle event listener

## [4.51.1] - 2026-02-26

### Fixed

- Fixed duplicate source errors by ensuring idempotent source addition in MapboxV3View (prevents errors from multiple `style.load` events or failed style diffs)

## [4.51.0] - 2026-02-26

### Performance Enhancements

- Introduced zoom range filtering for Mapbox layers to manage feature visibility without triggering ViewState updates when `ignoreViewportBounds` is enabled.
- Removed unnecessary ViewState update listeners (move, center_changed, maptypeid_changed, touchstart, tilesloaded, dragstart, drag, rotateend) to reduce performance overhead.
- Reduced hover timeout from 100ms to 50ms for faster hover state updates.
- Conditional ViewState updates: ViewState now only updates on dragend and `zoom_level_changed` when `ignoreViewportBounds` is disabled.

### Features

- Added `ignoreViewportBounds` configuration option via AppConfigService to control viewport-based ViewState updates.
- Added `removeMapboxExtrudedBuildings` configuration option to control visibility of Mapbox extruded buildings.
- Implemented zoom range filter utility functions (withZoomFilter, layerFilter) for display-rule-based layer visibility.

### Improvements

- Reordered graphic labels layer to render after point layers, ensuring proper z-ordering (icons behind, graphic labels in front).
- Changed `MI_POINT_LAYER` slot from 'middle' to 'top' for better visual hierarchy.
- Updated all layer filters to use explicit `['get', 'propertyName']` syntax for better Mapbox compatibility.
- Added clarifying comments for ViewState updates in hover and selection methods to document why full updates are required.

### Bug Fixes

- Fixed bug in `ViewModel.isWithinZoomRange()` where zoomTo validation was incorrectly checking `zoomFrom` instead.
- Fixed feature state bleeding between locations by clearing highlighted locations on selection.

## [4.50.0] - 2026-02-23

### Added

- Introduced a check for Mapbox version 3 to conditionally set the 'slot' property for layers.
- Refactored layer options into separate constants for better readability and maintainability.
- Enhanced icon layout configuration to include version-specific properties, improving compatibility with Mapbox v3.

## [4.49.1] - 2026-02-13

### Fixed

- Various performance improvements.

## [4.49.0] - 2026-02-04

### Added

- Added support for hover effects on polygons and points, including darkening colors on hover (Mapbox v3).
- Introduced new properties for managing hover states and timeouts.
- Updated icon size calculations to incorporate hover scaling.

## [4.48.1] - 2026-01-20

### Fixed

- An issue when pixelOffset for Floating Labels would not work as expected.

## [4.48.0] - 2026-01-15

### Added

- Introduced `setExtrudedBuildingsVisibility` method to toggle the display of 3D objects based on the provided visibility parameter.
- Ensured the method waits for the map style to load before applying the visibility setting.

## [4.47.1] - 2026-01-12

### Fixed

- An issue when avoid stairs was not respected in some cases.
- An issue when clip layer was not applied correctly to the map.

## [4.47.0] - 2026-01-09

### Added

- Increased unit tests coverage.
- Validation for mapDiv dimensions to prevent NaN errors during viewport calculation.
- Support for dynamic positioning of MI_POINT_PRIORITY_LAYER if it exists, alongside MI_POINT_LAYER and MI_HIGHLIGHT_LAYER.

### Fixed

- An edge-case where Google Maps labels were not properly rendered on the map.

## [4.46.1] - 2025-12-16

### Fixed

- Introduced 'fill-extrusion-line-width' with a value of 0.03 to enhance the visual representation of wall extrusions in the MapboxV3View.

## [4.46.0] - 2025-12-04

### Added

- Introduced a private label text size multiplier in both views to allow dynamic adjustment of label font sizes.
- Implemented methods to set, get, and reset the label text size multiplier.
- Updated existing labels to reflect changes in the multiplier when applied.

## [4.45.0] - 2025-12-03

### Added

- Enhanced viewport bounds checking in LocationsService with the ability to disable filtering via `appSettings.ignoreViewportBounds` configuration option.

## [4.44.4] - 2025-11-25

### Fixed

- Improved 2D Models async fetching for Mapbox v3.

## [4.44.3] - 2025-11-14

### Fixed

- Fixed an issue when house numbers were visible on the basemap (Mapbox v3).

## [4.44.2] - 2025-11-13

### Fixed

- Fixed an issue when highlighted locations would not be visible on higher zoom levels.

## [4.44.1] - 2025-11-06

### Fixed

- Fixed an issue where the map would not load when only essential cookies were accepted.

## [4.44.0] - 2025-10-31

### Added

- Introduced two new functions:
  - `setNonCollidingLocation` — allows setting a specific location’s icon to ignore collision detection.
  - `isNonCollidingLocation` — checks whether a given location is configured as non-colliding.

## [4.43.0] - 2025-10-16

### Added

- Added new supported highway type for `avoidHighwayTypes` and `excludeHighwayTypes` parameters: `busway`

## [4.42.2] - 2025-09-16

### Fixed

- Fixed an edge case where certain 2D models would flicker or glitch.

## [4.42.1] - 2025-09-08

### Fixed

- An edge-case when some 3D Models were not loading, preventing the map from loading.

## [4.42.0] - 2025-09-02

### Added

- Possibility to set and get Mapbox v3 map style.

## [4.41.3] - 2025-08-07

### Fixed

- Improved detection of context switches in route legs.

### Changed

- Updated `VenuesService` to consistently return instances of `Building` and `Venue` classes from `getVenues()`, `getVenue(id)`, `getBuildings()`, and `getBuilding(id)` methods, improving type consistency and enabling object-oriented interactions.
- **Improved performance when calculating directions and routes** by updating the API endpoint for fetching entry points. This change utilizes a more efficient, dedicated endpoint, which reduces the amount of data transferred and leads to faster loading of directional information.

### Added

- Added `getFieldForKey` method to the `Venue` class, allowing case-insensitive retrieval of custom properties from `venueInfo.fields`.
- Added `getFieldForKey` method to the `Building` class, allowing case-insensitive retrieval of custom properties from `buildingInfo.fields`.

## [4.41.2] - 2025-07-21

### Added

- Added a `showMapMarkers` option to the `GoogleMapsView` constructor, allowing control over the visibility of Google Maps' Points of Interest markers.

### Fixed

- Resolved an issue where API requests would fail by ensuring the API key is correctly appended to API host URLs.
- Improved **floor plan display reliability** when the floor index isn't properly set.
- Fixed an issue where 2D models would appear to float when 3D extrusions were disabled.

## [4.41.1] - 2025-06-23

### Fixed

- Resolved an issue where active location filtering was inconsistent due to mixed date formats (milliseconds vs. seconds). All date calculations for active location filtering are now consistently handled in seconds.
- Fixed an issue where changing the Mapbox map style at runtime could cause errors because the Blue Dot and accuracy circle layers were not re-initialized for the new style.

### Changed

- Improved the type definition for the `maneuver` property within the `DirectionsResult` interface to provide a more precise and accurate representation of its possible values.
- Updated documentation and type annotations for various interfaces, classes, and methods, including `Location`, `DistanceMatrixService`, `LocationsService`, `BookingService`, `AppConfigService`, `MapboxV3View`, `GoogleMapsView`, `Building`, `AppConfig`, and `MapsIndoors` to enhance clarity and consistency.

## [4.41.0] - 2025-05-27

### Added

- Added `setLocationSettings` method to the `MapsIndoors` class for setting LocationSettings on individual locations or location types.

### Changed

- Improved feature prioritization on hover for Google Maps and Mapbox views, ensuring hovered features are rendered above others, and isn't hidden due to collisions.

### Fixed

- Corrected clipping mask initialization logic to properly wait for a map view to be set before attempting to apply the mask, resolving an issue where the mask might not be applied if called too early.
- Elevated 2D models are now correctly placed on the ground when 3D extrusions are disabled.

## [4.40.2] - 2025-05-14

### Fixed

- Fixed an issue where the clipping mask might not be applied correctly if set before the map view or necessary modules were fully ready.
- Improved map rendering performance by optimizing feature processing and caching.
- Implemented caching for badge rendering results to improve performance.
- Improved performance of internal data lookups within the SDK.

## [4.40.1] - 2025-05-01

### Fixed

- Fixed a timing issue that could prevent the clipping mask from being applied correctly during initialization or venue changes, potentially causing errors.

## [4.40.0] - 2025-04-29

### Added

- Introduced support for icons to dynamically scale down to avoid overlapping each other, improving map readability in dense areas. This feature is active when the `Dynamic Icon Scaling` module is enabled for the solution. Selected, highlighted, or hovered icons are exempt from this scaling.
- Introduced support for labels to dynamically adjust their position relative to their associated icon (choosing from top, bottom, left, or right) to minimize collisions and improve visibility when the `Dynamic Label Positioning` module is enabled for the solution.
- Introduced support for displaying 2D models at elevations corresponding to associated extruded geometry in the Mapbox view.
- Introduced support for clipping mask functionality that removes Mapbox 3D models, e.g., trees, within a venue's geometry on Mapbox v3. This is controlled by the "Clip layer (Mapbox v3)" module in the CMS.

### Fixed

- Improved the handling of Mapbox map style changes to guarantee the consistent rendering of all map features, including 2D overlays, 3D models, and displayed directions. This ensures a seamless visual experience when switching between map styles.

## [4.39.4] - 2025-04-07

### Fixed

- Fixed an issue where setting the `clickable` property of a `DisplayRule` to `false` would have no effect.
- Building outlines are now always displayed above other outlines. Routes are still displayed above the building outlines.
- Fixed an issue preventing 3D models from being clickable in `MapboxV3View`.

## [4.39.3] - 2025-04-03

### Changed

- Improving the performance of the MapsIndoors SDK by optimizing the map rendering process.
- Updated reference documentation for `LocationSettings`, `AdditionalDetails`, and `RouteAnimationOptions`.

## [4.39.2] - 2025-03-25

### Fixed

- Refactored `AppConfigService` to use an internal cache instead of `SessionStorage` to ensure `AppConfig` reloads on window refresh.

## [4.39.1] - 2025-03-12

### Fixed

- Fixed a bug that prevented the `synchronizeContent` function from updating the MapsIndoors data.

## [4.39.0] - 2025-03-05

### Added

- `fitVenue` method now accepts an optional `options` object with `padding` and `maxZoom` parameters.
- `fitBuilding` method now accepts an optional `options` object with `padding` and `maxZoom` parameters.

### Fixed

- Fixed an issue where calling `fitBuilding` on a MapsIndoors instance would throw an `Uncaught (in promise) Error: Invalid GeoJSON object!` error.
- Fixed an issue where 2D models in some cases weren't clickable.

## [4.38.7] - 2025-02-27

### Fixed

- Fixed an edge case in which locations placed far from the venue could cause performance issues or crash the SDK.
- Fixed URL encoding for the `getLocations` function in `LocationsService` and other API request functions, resolving potential issues with special characters in query parameters.

## [4.38.6] - 2025-01-27

### Fixed

- Fixed an issue where inactive `Locations` would show up on the map.
- Fixed an issue where the `DirectionsService` could crash when no route could be found between two points.
- Fixed the click handling for `Flat Labels` on `MapboxView` and `MapboxV3View`.
- Fixed an issue where `GoogleMapsView` would throw an `Uncaught TypeError: a.url.substr is not a function` error in the console, related to `Graphic Labels`.

## [4.38.5] - 2025-01-21

### Fixed

- Fixed an issue that sometimes caused the 3D buildings on `MapboxV3View` to block the MapsIndoors data.

## [4.38.4] - 2025-01-13

### Fixed

- Fixed an issue that caused the `DirectionsRenderer` to throw an unexpected error.
- Fixed an issue where setting a different Mapbox style on the `MapboxV3View` would cause the SDK to throw an error.
- Fixed an issue where 2D models on Google Maps wouldn't get removed from the map when changing floors.

## [4.38.3] - 2025-01-07

### Fixed

- Fixed missing labels for Google Maps. A misconfiguration in the label rendering logic caused this issue.
- Fixed an issue where calling `fitVenue()` on a MapsIndoors instance would throw an `Uncaught (in promise) Error: Invalid GeoJSON object!` error.
- Fixed the `getFloor` method to ensure it returns a string value.

## [4.38.2] - 2024-12-18

### Fixed

- Fixed an issue where the `floorNames` property on `Venue` objects could be null. This ensures venue objects always have valid floor names, preventing potential errors when accessing floor information.
- Fixed an issue where the `DirectionsRenderer` would throw an `Uncaught (in promise) Error: Invalid GeoJSON object!` error.
- Fixed an issue where setting the `venue` parameter for `LocationsService.getLocations()` would return an empty result.

## [4.38.1] - 2024-12-12

### Fixed

- Fixed an issue where calling `goTo` would reset the map's pitch/tilt. The map now retains the same pitch/tilt as it had before calling `goTo`. This was fixed in the `fitBounds` method on both `MapboxView` and `MapboxV3View`.

## [4.38.0] - 2024-12-10

### Added

- Added optional `automatedZoomLimit` property to `SolutionConfig`. The `automatedZoomLimit` controls how far the SDK automatically zooms in, e.g., when fitting to a venue, building, or location.
- Added the `goTo` method in the MapsIndoors class to improve the map navigation. This method fits the map view to a given feature with optional padding and a maximum zoom level. If the maximum zoom is not set when calling `goTo`, it will fall back to the `automatedZoomLimit` in the `SolutionConfig`. If neither is set, it will use the map's maximum supported zoom level.

### Changed

- To improve performance, the strategy for loading data is changed from eager to lazy. This means the initial data load is much faster because the SDK only loads the data needed to render the initial map view. Then, when the map changes, more data is loaded as needed, e.g., if the floor is changed. This is an internal change and has been implemented without any changes to the SDK's public interface.

## [4.37.1] - 2024-11-26

### Fixed

- Fixed a potential `TypeError: Cannot read properties of undefined`.
- Fixed typo in internal variable name that could cause unexpected behavior.

## [4.37.0] - 2024-11-25

### Added

- Support for Label Positioning for Floating Labels. (Mapbox only)
- New section to Label Style Display Rules:
  - `labelStylePosition`: sets the position of the label, relative to the Locations' anchor point. It can be set to: 'top', 'right', 'bottom', or 'left'.

## [4.36.3] - 2024-10-10

### Fixed

- The SDK will no longer throw an error if the `venue.styles` property is undefined. This fixes a potential issue where the application might crash if the venue data was missing the styles property.

## [4.36.2] - 2024-08-29

### Fixed

- `showMapMarkers` boolean also shows/hides Mapbox’s transit icons.
- Fix issue with 2D geometry not always being shown.

## [4.36.1] - 2024-07-22

### Fixed

- `getVenue()` and `getBuilding()` on the MapsIndoors instance wouldn't return the correct translation after calling `setLanguage()`.

## [4.36.0] - 2024-06-27

### Added

- **Multi-Stop Navigation:**
  - The `mapsindoors.services.DirectionsService.getRoute` now supports multi-stop routes with:
    - **`stops` parameter** (array of `LatLngLiteral`): Defines stop locations, including optional floor.
    - **`optimize` parameter** (boolean, defaults to `false`): Optimizes the route for the shortest travel time.
  - The `mapsindoors.directions.DirectionsRenderer` has a new constructor parameter:
    - **`defaultRouteStopIconProvider`**: Sets the default route stop icon provider. Setting this parameter to `null` disables the rendering of default stop icons.
  - The `mapsindoors.directions.DirectionsRenderer.setRoute` now takes an extra parameter:
    - **`stopConfigs`**: A map of `RouteStopConfig` objects. The key is the stop index, and the value is the `RouteStopConfig` object.
  - **`RouteStopConfig`**: An interface describing two properties, `label` and `iconProvider`. `{ label: string, iconProvider: RouteStopIconProvider }`.
  - **`RouteStopIconProvider`**: An interface containing the `getImage(stop_number: number)` method. Implemented by the `mapsindoors.directions.DefaultRouteStopIconProvider` class.

### Fixed

- Fixed an issue with the `mapsindoors.BadgeRenderer` and the `scale` parameter.

## [4.35.0] - 2024-06-12

### Changed

- Only selectable locations can be hoverable.

### Added

- Missing live data domain types to JSDocs.

## [4.34.0] - 2024-06-05

### Added

- Extended Mapbox v3 functionalities:
  - The fade effect for extruded buildings now uses numeric values between 0 and 1.
  - New constructor parameter on the MapboxV3View:
    - `showRoadNameLabels`: A boolean parameter that dictates whether Mapbox road names should be shown. By default, Mapbox road names are hidden when MapsIndoors data is shown.
  - The `MapboxFeatures` getter is deprecated. Use the similar `FeatureType` getter instead to show or hide specific Mapbox features.

### Fixed

- Fixed an issue where an empty tileUrl on a Venue would break directions functionality.

## [4.33.0] - 2024-04-29

### Fixed

- Fixed an issue with polygons that were clickable even though they were not visible.

### Added

- Extended Mapbox v3 handles:
  - Added two new functions: `setSlot()` and `getSlot()`. It is now possible to set a different value for `slot` property on a specific layer.

## [4.32.0] - 2024-04-16

### Fixed

- Fixed an issue where labels were not visible in the Safari browser for Google Maps.
- Fixed an issue where the direction polyline was rendered in the wrong order for Mapbox v3.

### Added

- Extended Label Style:
  - Added new `labelType` called Graphic Label.
  - `Graphic Label`: Only visible when Graphic Label type is selected. Opens Media Library with prefiltered MapsIndoors Labels. Controls what image is used as background image of a Graphic Label.

## [4.31.0] - 2024-03-25

### Fixed

- Fixed selection issue when selection pin was not elevated on top of extrusions for Mapbox v3.
- Fixed an issue with `labelStyle.haloWidth`, `labelStyle.haloBlur` and `labelStyle.textOpacity` not respecting value 0.
- Fixed an issue when Mapbox v3 map markers were visible even when they were disabled.
- Fixed an issue with setting solution API Key not working after the map was initialized.

### Added

- Exposed three new methods for Mapbox v3 map view:
  - `hideFeatures()`: sets visibility of passed array of MapboxFeatures to none.
  - `MapboxFeatures`: gets MapboxFeatures that visibility can be set to none.
  - `getHiddenFeatures()`: gets currently hidden features.

## [4.30.0] - 2024-02-15

### Changed

- Upgraded MICommon to v3.6.1 to accommodate more strict CSP headers.

### Fixed

- Fixed the `TypeError: this.getMapView(...).setFloorPlan is not a function` error.
- Fixed an issue where using fractional zoom levels in DisplayRules caused rendering issues.

### Added

- Support for setting Locations as selectable or non-selectable.

## [4.29.3] - 2024-02-06

### Fixed

- Fixed an issue with the `setDisplayRule()` method that prevented the set DisplayRule from being applied.

## [4.29.2] - 2024-02-05

### Fixed

- Fix Flat Label interpolation on zoom levels above 22.

## [4.29.1] - 2024-01-30

### Fixed

- Issue when Mapbox' extruded buildings were visible after the page reload.

## [4.29.0] - 2024-01-24

### Added

- Support for two new types of labels: Text and Flat.
- New section to Display Rules called Label Style where you can style:
  - `labelType`: Label type displayed on the map, either Text or Flat.
  - `textSize`: Controls the size of the label.
  - `textColor`: Controls the color of the label.
  - `textOpacity`: Controls the opacity of the label.
  - `haloColor`: Controls the color of the halo effect around the label.
  - `haloWidth`: Width of the halo effect around the label.
  - `haloBlur`: Controls the blur effect of the halo effect.
  - `bearing`: Only visible when Flat Label type is selected. Controls bearing of the Flat Label.

## [4.28.0] - 2024-01-23

## Added

- Support for 2D Walls (floor plans).
- Constructor parameter: `buildingSelectionMode` for specifying the building selection mode (`manual` or `automatic`). Defaults to `automatic`.
- Constructor parameter: `floorSelectionMode` for specifying the floor selection mode (`manual` or `automatic`). Defaults to `automatic`.
- `setBuildingSelectionMode(mode)`: Sets the building selection mode to either `manual` or `automatic`.
- `getBuildingSelectionMode()`: Returns the current building selection mode.
- `setFloorSelectionMode(mode)`: Sets the floor selection mode to either `manual` or `automatic`.
- `getFloorSelectionMode()`: Returns the current floor selection mode.
- `avoidHighwayTypes` and `excludeHighwayTypes` parameters to `DistanceMatrixService.getDistanceMatrix()`:
  - Both parameters are optional string arrays of highway types to avoid or exclude when calculating a distance matrix.
  - Both parameters take precedence over the `avoidStairs` parameter.
- `avoidHighwayTypes` and `excludeHighwayTypes` parameters to `DirectionsService.getRoute()`:
  - Both parameters are optional string arrays of highway types to avoid or exclude when calculating a route.
  - Both parameters take precedence over the `avoidStairs` parameter.
- Supported highway types for `avoidHighwayTypes` and `excludeHighwayTypes` parameters:
  - `'ramp'`, `'stairs'`, `'ladder'`, `'escalator'`, `'travelator'`, `'elevator'`, `'unclassified'`, `'residential'`, `'footway'`, `'wheelchairramp'`, `'wheelchairlift'`

### Fixed

- Live data badges is now also visible when the POI is highlighted or selected.

## [4.27.0] - 2024-01-16

### Added

- New MapView: `MapboxV3View`.
  - Support for Mapbox GL JS v3.
  - Exposed map view constructor parameters:
    - `mapsIndoorsTransitionLevel`: controls transition between Mapbox and MapsIndoors data.
    - `showMapMarkers`: boolean parameter that dictates if Mapbox map markers should be shown or not. By default Mapbox markers will be hidden when MapsIndoors data is shown.
    - `lightPreset`: sets global light. Can be set to: 'day', 'dawn', 'dusk' or 'night'.

## [4.26.5] - 2023-12-11

### Fixed

- A Mapbox-related issue where highlighted `Locations` were hidden due to collisions with other `Locations`.

## [4.26.4] - 2023-12-07

### Fixed

- To avoid rendering issues, the ViewState is not updated before a floor has been set.
- Google Maps DirectionsService now uses the set language.

## [4.26.3] - 2023-11-29

### Fixed

- Resolved issue where Mapbox DistanceMatrix calls failed if only one origin and one destination were specified.

## [4.26.2] - 2023-11-28

### Fixed

- Fixed default `badgePosition` for the `hoverHighlight` state.

## [4.26.1] - 2023-11-24

### Fixed

- Fixed an issue with DisplayRules where the `iconPlacement` property would not be respected.
- Fixed an issue with DisplayRules where the `badgePosition` property would not be respected.

## [4.26.0] - 2023-11-23

### Added

- Highlight locations: Introduced a new `highlight()` method to visually emphasize specific locations on the map. This method takes an array of location IDs as its argument. It shares the same functionality and arguments as the `filter()` method, providing an alternative way to filter locations based on their IDs. The `getHighlight()` method returns an array containing the IDs of all currently highlighted locations.
- Select a location: Added new methods `selectLocation()` and `deselectLocation()` to control the selection of specific locations on the map. Use `selectLocation()` to select a location and `deselectLocation()` to clear the current selection. The `getSelectedLocation()` method returns the currently selected location object.
- Hover a location: Introduced methods `hoverLocation()` and `unhoverLocation()` to manage the hovered location. Use `hoverLocation()` to set a location as hovered and `unhoverLocation()` to remove the hovered state. The `getHoveredLocation()` method returns the currently hovered location object.
- State DisplayRules: Added `stateDisplayRules` to the Solution Config, allowing users to specify which states should be displayed for locations on the map. Available states include `hover`, `highlight`, `selection`, `hoverHighlight`, and `hoverSelection`.

## [4.25.0] - 2023-10-30

### Added

- Added new `tilt(pitch: number)` and `rotate(bearing: number)` methods to the MapboxView class to align the interface between the `GoogleMapsView` and `MapboxView` classes.
- Added a common set of `getBearing()` and `getPitch()` methods to both `GoogleMapsView` and `MapboxView` classes.

## [4.24.9] - 2023-10-10

### Changed

- Direction polyline is placed below wall/room extrusion and 3D Model.

## [4.24.8] - 2023-09-19

### Added

- Support for Building Outline

## [4.24.7] - 2023-08-28

### Added

- Added support for zoom levels 23, 24, 25 and 999 (acting as "max zoom"). These are only rendered when using Mapbox map.

## [4.24.6] - 2023-08-22

### Fixed

- For 3D models, the Z and Y axis have been swapped to align with the glTF specification (See https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#coordinate-system-and-units)

## [4.24.4] - 2023-08-03

### Fixed

- Labels for Venues and Building were set not to be visible by default.

## [4.24.3] - 2023-07-26

### Fixed

- Clicking on a 3D model would under some circumstances emit the wrong Location in the click event.
- `mouseenter` and `mouseleave` events now also trigger for polygons with an opacity of 0.
- `mouseenter` and `mouseleave` events now also trigger when Locations appear or disappear when zooming in or out (due to Display Rule zoom levels).

## [4.24.2] - 2023-07-12

### Fixed

- Only sync derived geometries, if the 3D module is enabled.

## [4.24.1] - 2023-07-11

### Fixed

- The rendering of 2D models on iOS devices.

## [4.24.0] - 2023-07-06

### Added

- Support for an upcoming position control Web Component.

## [4.23.1] - 2023-06-29

### Fixed

- Directions on Google Maps rendering below polygons with a fill color.
- Polygon styling from the main display rule would show on venue, building, and floor polygons.
- Setting the polygon stroke width to 0 would render a 2px width stroke around it.
- The PositionControl button would under some circumstances not be visible.
- In some cases, Mapbox wouldn’t show tiles when zoomed to the max zoom level.

## [4.23.0] - 2023-06-23

### Added

- `mapsindoors.MapsIndoors.addVenuesToSync(venueIds: string[])` - Adds one or more venue IDs to the list of venues to synchronize data for.
- `mapsindoors.MapsIndoors.removeVenuesToSync(venueIds: string[])` - Removes one or more venue IDs from the list of venues to synchronize data for.

### Fixed

- The SDK usage logging is now correctly sent before the page unloads.

### Changed

- The rendering of 2D models on Mapbox now uses WebGL and three.js to improve performance.

## [4.22.0] - 2023-06-14

### Added

- The MapsIndoors class will now emit a `mouseenter` event when the cursor of a pointing device is moved so it is within the bounds of a Location.
- The MapsIndoors class will now emit a `mouseleave` event when the cursor of a pointing device is moved so it leaves the bounds of a Location.

## [4.21.6] - 2023-05-31

### Fixed

- Rare timing issue causing the Mapbox map to crash.

## [4.21.5] - 2023-04-25

### Fixed

- A leftover console message was removed.

## [4.21.4] - 2023-04-18

### Changed

- The light setup for 3D models for a more accurate color representation.

### Fixed

- The issue that caused the 3D models to blink when panning the map.

## [4.21.3] - 2023-04-13

### Added

- Support for Solution Config
- Support for Settings 3D

### Changed

- Updated the MapsPeople logo

### Fixed

- Fixed a bug occuring when using deallocate with the map
- Aligned 3D rotation across platforms
- Fixed timing issue for 2D and 3D layers on Mapbox.

## [4.21.2] - 2023-02-22

### Fixed

- Fix slow animation in Mapbox when fitting to new map bounds.

## [4.21.1] - 2022-12-13

### Fixed

- Fix a bug where wrong or flickering MapsIndoors tiles were sometimes shown on a Google Maps map.
- MapsIndoors tiles will now be correctly changed when changing the MapsIndoors API key.

## [4.21.0] - 2022-10-27

### Added

- Support for getting locations by external ID.

## [4.20.2] - 2022-10-25

### Fixed

- Fix bug where a runtime 3D model URL change would not render the new model.

## [4.20.1] - 2022-10-11

### Fixed

- Fix a bug where the wrong floor was sometimes shown.

## [4.20.0] - 2022-10-06

### Added

- Support for 2D models on Mapbox maps.

## [4.19.0] - 2022-09-29

### Added

- Support for 2D models on Google maps.

### Changed

- MICommon has been updated to the latest version.

## [4.18.1] - 2022-09-07

### Fixed

- Labels are now centered when the icon is not visible.

## [4.18.0] - 2022-08-31

### Added

- Support for wall extrusions, room extrusions, and 3D models on Mapbox maps.

## [4.17.7] - 2022-07-12

### Fixed

- Device position dot and circle are now always shown no matter how `PositionControl.watchPosition` is invoked.

## [4.17.6] - 2022-04-22

### Fixed

- Fix bug where Live Data badges on locations were not always removed when disabling a Live Data Domain.

## [4.17.5] - 2022-04-13

### Fixed

- Creating MPBooking objects now works again.

## [4.17.4] - 2022-04-11

### Fixed

- Animated directions will now always start when rendering a route, and will also render on a per-leg level.

## [4.17.3] - 2022-04-05

### Fixed

- Renamed the `labelTemplate` property on the `DefaultDisplayRule` to `label` to match with the `DisplayRule` interface.
- Fix bug where directions line on a Mapbox map in some instances would not be rendered.
- Add missing documentation of required parameter in the `mapsindoors.directions.MapboxProvider`.
- Fix bug where the set language was not used when requesting Mapbox directions.

## [4.17.2] - 2022-02-03

### Fixed

- Locations receiving Live Data `position` updates will no longer disappear when panning the map.
- Live Data is now correctly resumed with the most recent updates when changing user role.
- Floor Selector styles are no longer missing.

## [4.17.1] - 2022-01-13

### Fixed

- In some cases, the MapsPeople logo would not be visible.
- All icons are now added to MapBox, to prevent the "Image ... could not be loaded." warning in the console.
- `strokeFill`, `strokeColor`, and `strokeWeight` is now correctly applied when using `setBuildingOutlineOptions()`.

## [4.17.0] - 2021-12-21

### Added

- User authenticated booking.

### Fixed

- Label and icon can now be visible at different zoom level ranges.

## [4.16.0] - 2021-12-07

### Added

- Disabling Live Data will now remove badges from icons when using the default callback.

### Fixed

- In some cases, when adding the MapsPeople logo to the map, the SDK would throw an error.
- Live Data now sends correct Http headers.
- `LiveDataInfo.activeDomainTypes()` now always returns a promise.

## [4.15.0] - 2021-11-18

### Added

- Labels on Google Maps now support line breaks. A label containing `\n` will now be broken into two lines.
- `labelMaxWidth` on `DisplayRule` sets the max-width in px for a label. Longer labels will be wrapped over multiple lines.

## [4.14.1] - 2021-11-03

### Fixed

- `AppUserRoles` set via `MapsIndoors.setUserRoles` is now applied when calling `DirectionsService.getRoute`

## [4.14.0] - 2021-09-13

### Changed

- Updated the JSDOC template used for the reference guide.

### Added

- The `LocationsService` now supports filtering by `Location` type. (`mapsindoors.services.LocationsService.getLocations({types: ['Stairs']})`).
- `synchronizeContent()` has been added to MapsIndoors as a static member. It will synchronize the MapsIndoors data from the backend to the client when called.

## [4.13.0] - 2021-08-17

### Added

- Animated directions for MapBox

### Fixed

- The "Uncaught (in promise) TypeError: Cannot read property 'flush' of undefined" error.

## [4.12.1] - 2021-06-24

### Fixed

- Location icons are now internally requested with size parameters instead of scale.

## [4.12.0] - 2021-06-17

### Added

- Support for (and default rendering of) Live Data Domain Types `co2` and `humidity`.
- The Location id is now added to the request when deleting a booking.

### Fixed

- Reduce icon flicker when applying Live Data badges.
- Default badge rendering of unknown Live Data Occupancy can now handle unknown number of people.
- In some cases setting the stroke- and fill-opacity for a Location Type would fail.

## [4.11.2] - 2021-06-03

### Fixed

- Calling `mapsindoors.MapsIndoors.setLanguage()` will now trigger a refresh of the cached Locations.
- Reduces the amount of HTTP requests when using Live Data.

## [4.11.1] - 2021-05-27

### Fixed

- The `radius` combined with the `near` parameter will now reduce the number of Locations returned by `LocationsService.getLocations()` to those within that radius from the location (MapsIndoors Location or latitude/longitude) specified by `near`.
- The `LocationsService` will now log usage statistics.

## [4.11.0] - 2021-05-20

### Added

- Support for (and default rendering of) Live Data Domain Types `temperature` and `count`.

### Fixed

- The default Live Data badge rendering is now based on Domain Type hierarchy: `availability+occupancy` > `availability` > `occupancy` > `temperature` > `count`.
- The default label styling has been refreshed and is now aligned with out showcase web app.

## [4.10.0] - 2021-05-18

### Added

- Animated directions for Google Maps.

### Fixed

- A bug that caused the outdoor parts of the directions polyline to not be shown if the current Floor Index wasn't 0.

## [4.9.1] - 2021-05-05

### Fixed

- A bug that caused icons with Live Data badges to look unsharp/fuzzy.
- A timing issue that could cause a `TypeError: Cannot read property 'toString' of undefined` error in the console.

## [4.9.0] - 2021-04-28

### Added

- `deallocate` method on MapsIndoors class that will clean up and release resources associated with the MapsIndoors instance.

## [4.8.1] - 2021-04-28

### Fixed

- A bug in the DirectionsService that would cause routes between Venues to fail.
- A bug in the styling of labels that prevented the ShadowBlur from being changed.
- A bug in the styling of labels where strokeStyle would not be applied for labels on Google Maps.

## [4.8.0] - 2021-04-19

### Added

- SDK Event logging.

### Fixed

- Labels are now clickable on Google Maps.
- The directions steps are now aligned across the different directions providers.

## [4.7.0] - 2021-04-12

### Added

- Live Data icon badges can now show badges that combine info from both the Occupancy and Availability Domains.
- The LocationsService will now emit a `update_completed` event when data has been synchronized with the backend.

### Fixed

- Fixed a bug in DirectionsRenderer, that could cause a route polyline not to be shown on the map.
- Fixed label placement for Mapbox, so they are placed in the same location as labels on Google Maps.
- Fixed a bug in the processing of display rules, that caused room polygons not to be clickable.
- Fixed maxZoom offset for MapBoxView.

## [4.6.2] - 2021-03-15

### Fixed

- A bug in the processing of display rules caused some locations to be missing from the map.

## [4.6.1] - 2021-03-11

### Fixed

- Fixing an issue where the Location Service in some circumstances wouldn't return Locations
- Fixed bug where Live Data was not shown

## [4.6.0] - 2021-03-01

### Added

- Areas - It's now possible to render Areas on the map using Display Rules.

## [4.5.2] - 2021-02-23

### Fixed

- MICommon updated to 2.1.0 with improved distance/text ranking correlation.

## [4.5.1] - 2021-02-16

### Fixed

- A bug in the directions renderer where directions going from a POI not on the ground floor to an external address would not render correctly on the map.

## [4.5.0] - 2021-02-01

### Added

- Booking service - Adds support for booking of Locations. It requires integration to a calendar provider e.g. Google Calendar for this to work. For more information about our Booking service and how to get started, please contact our sales team.

### Fixed

- Prevent crash in case of nonexisting venue on location
- Prevent crash in case of rendering badge on nonexisting icon
- Improved distance/text ranking correlation (micommon)
- In some cases the route step would have a wrong travel mode when routing from one venue to another.

## [4.4.0] - 2021-01-11

### Added

- `fitBoundsPadding` has been added as an optional parameter to the `DirectionsRenderer` constructor. It can be used to add a padding around the route when the map is fitted to a route leg or route step.
- Step switching has been added to the `DirectionsRenderer`. It is now possible to call `nextStep()` or `previousStep()` to navigate between each step of the route. `setStepIndex(stepIndex, legIndex)` can be used to set the renderer to a specific step on a specific leg. If the `legIndex` is not specified then the current `legIndex` is used.

### Fixed

- External IDs are now searchable.
- Updated the documentation for the `BuildingOutlineOptions`.
- `getBuildingOutlineOptions()` no longer returns undefined.
- The optional parameters for `DirectionsRenderer` will now have an effect when set in the constructor.
- Updated the documentation for `LabelOptions`. Added missing `fontWeight` property. Do note that `fontWeight` is not supported by MapBox.

## [4.3.1] - 2021-01-06

### Fixed

- Fixed wrong icon scale calculation.

## [4.3.0] - 2021-01-04

### Added

- LiveDataInfo class for checking if live data domain type is available on the loaded solution.

### Changed

- LiveDataManager `enableLiveData()` and `subscribe()` will no longer attempt to make subscription if the live data domain type is not available on the solution.

### Fixed

- Prevent faulty travel modes when getting directions inside MapsIndoors venues.

## [4.2.1] - 2020-12-17

### Fixed

- The Directions Service would in some cases not return the most optimal route.

## [4.2.0] - 2020-12-16

### Added

- Support for Live Data via a new `mapsindoors.LiveDataManager` class. For more information about Live Data and how to get started, please contact our sales team.
- `mapsindoors.BadgeRenderer` helper class to apply a badge onto an image.
- Support for overriding a display rule and removing the override again (`overrideDisplayRule()`, `revertDisplayRule()`).
- Optional `ignoreOverrides` parameter on `getDisplayRule` (defaults to `false`).

## [4.1.5] - 2020-12-17

### Fixed

- The Directions Service would in some cases not return the most optimal route.

## [4.1.4] - 2020-12-16

### Fixed

- Google Maps will enable zoom level 22 by default if the `maxZoom` is not specified. The SDK will now set `maxZoom` to 21 if `maxZoom` hasn't been specified when creating the MapView.

## [4.1.3] - 2020-12-15

### Fixed

- An issue where the default styling of labels would render almost unreadable labels.
- An issue where the My Position icon didn't follow the users' movement.
- Improved internal caching of the services to reduce network traffic.
- Improved performance of the ViewState.

### Changed

- The SDK will now check if the 'z22' module is enabled and set the max zoom on the MapView to 22 unless the MapView is initialized with max zoom specified. (Contact our sales team to hear more about this feature).
- The default color of the building outlines to `#EF6CCE`.
- The default color for the Directions Renderer to `#3071D9`.
- MICommon has been updated to the latest version.

## [4.1.2] - 2020-12-03

### Fixed

- An issue where directions between two venues would cause an error.

### Changed

- Minor updates of the documentation.

## [4.1.1] - 2020-11-20

### Fixed

- An issue where the Directions polyline would visible on all floors.

## [4.1.0] - 2020-11-12

### Added

- Added static functions setUserRoles and getUserRoles to the MapsIndoors object. `mapsindoors.MapsIndoors.setUserRoles()` and `mapsindoors.MapsIndoors.getUserRoles()`.
- Added start_context and end_context properties to MapsIndoors directions steps. The properties contain references to the venue, building, and floor for a given start or end location for a given step.

### Changed

- The MapsIndoors Directions Provider now uses the globaly set userRoles. The userRoles parameter on the Directions service if set will override this.
- MICommon have been updated to the latest version.

### Fixed

- The Google Map is now properly shown even though map center is not set.
- An issue when the user clicked a room on a Google Map the click event would return `null` as the location property.
- An issue where settting floor early would cause wrong map tiles to be shown.

## [4.0.0] - 2020-10-29

The MapsIndoors JavaScript SDK V4 can now be used with [Google Maps](https://developers.google.com/maps/documentation/javascript/overview) and [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/). It introduces several **breaking changes**, so read this carefully.

### Added

#### Classes

mapView classes that acts as map library adapters (map creation and common interface) to MapsIndoors:

- `mapsindoors.mapView.GoogleMapsView`: mapView for Google Maps.
- `mapsindoors.mapView.MapboxView`: mapView for Mapbox GL JS.

#### Methods

- `mapsIndoors.getFilter()` returns the array of locations ids that the locations on the map are currently filtered by.

#### Events

- `venue_changed` event on MapsIndoors that fires if the venue changes after calling `mapsIndoors.setVenue()`.

### Changed

#### MapsIndoors class

Instantiation:

- Create an instance of a mapView, either `mapsindoors.mapView.GoogleMapsView` or `mapsindoors.mapView.MapboxView`.
- Then create an instance of MapsIndoors like this: `const mapsIndoors = new mapsindoors.MapsIndoors({mapView: mapViewInstance});`.

Methods:

- `setApiKey()` is renamed to `setMapsIndoorsApiKey()`.
- `getMapStyle()` is renamed to `getMapIndoorsStyle()`.
- `getMapStyles()` is renamed to `getMapIndoorsStyles()`.

#### Services

- All services (DistanceMatrixService, GeoCodeService, LocationsService, AppConfigService, DirectionsService, ShareService, SolutionsService, VenuesService) must now be accessed by the `mapsindoors.services` namespace, eg. `mapsindoors.services.AppConfigService`.

#### DirectionsService

- The class must now be instantiated and given an instance of en external directions provider, either `mapsindoors.directions.GoogleMapsProvider` or `mapsindoors.directions.MapboxProvider`.
- A route `Leg` now encompasses a part of a route until a change in floor level, no matter the travel mode.
- `Step.abutters` is changed to `Step.route_context`, and the value `OutsideOnVenue` is now always `Outside`.
- All steps from an external directions provider will have `routeContext` set to `Outside`.
- The route results (and the legs) now includes a `geometry` object that contains a GeoJSON LineString for the route or leg.

#### Directions renderer

- DirectionsRenderer class must now be accessed under the directions namespace, i.e. `mapsindoors.directions.DirectionsRenderer`.
- DirectionsRenderer no longer requires the map as a constructor parameter.

### Removed

- `MapsIndoors.setMap()` is removed.
- `DirectionsRenderer.getMap()` is removed.
- `zIndex` is removed on `DirectionsRendererOptions`
