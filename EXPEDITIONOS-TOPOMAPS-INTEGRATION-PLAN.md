# ExpeditionOS + TopoMaps Integration Plan

**Status:** For user review. Planning only; no ExpeditionOS code has been changed.

**Prepared:** 14 December 2026

**Scope:** Add TopoMaps' South African topographic and aerial viewing experience to ExpeditionOS, then add hybrid manual/automatic route construction while preserving existing planning features.

## Executive recommendation

Keep ExpeditionOS on MapLibre GL JS. Add NGI's existing raster tile sources to its MapLibre maps and reuse TopoMaps' map blend and sheet-coverage behavior. Do not embed the TopoMaps Leaflet application or bring over its print/download workflow.

Keep route geometry, anchors, POIs, GPX, itinerary planning, and route metrics as ExpeditionOS data. Automatic cycling routes continue to come from Valhalla/OpenStreetMap. Add a per-segment manual mode so users can trace trails that are visible on the topo map but missing from the routing graph.

Build in two independently testable releases:

1. **Map foundation:** NGI Topographic and NGI Aerial modes, blend control, alignment validation, and regression coverage for all five existing map choices.
2. **Hybrid route builder:** automatic and manually traced segments in one route, persisted without changing the shape of existing routes.

Keep Terrain and Global working in the first release. Treat contour-only terrain as a follow-up until an appropriate elevation-contour source and rendering approach are selected.

## Goals

- Make NGI's detailed South African maps available in both the trip map and the route builder.
- Keep Liberty, Topographic, Terrain, Satellite, and Global selectable.
- Let users blend NGI topographic maps with NGI aerial imagery.
- Allow one route to combine auto-routed and manually traced segments.
- Preserve existing route editing, anchors, POIs, day planning, elevation profiles, saved trips, sharing, and GPX behavior.
- Validate map alignment against real-world control points before making the NGI layers the recommended planning view.

## Out of scope

- PDF creation, print layouts, map downloads, or copying the tile archive into ExpeditionOS.
- Replacing MapLibre with Leaflet.
- Changing the existing Valhalla routing provider or building a new road/trail graph.
- Replacing the existing Global globe projection.
- Promising that every trail visible on an NGI sheet is routable automatically.
- Building a custom global satellite service. Imagery freshness is controlled by its provider.

## Verified current state

Checked against the repositories' public `main` branches on 14 December 2026. Re-check these details against the active ExpeditionOS checkout before implementation.

| Area | Current behavior |
|---|---|
| Map renderer | ExpeditionOS uses MapLibre GL JS in both `ExpeditionMap` and `RouteBuilderMap`. |
| Base maps | `baseMapStyle.ts` uses OpenFreeMap Liberty, OpenTopoMap topographic tiles, and optional Google Terrain/Satellite tiles. |
| Map dropdown | `BaseLayerPicker.tsx` exposes Liberty, Topographic, Terrain, Satellite, and Global. Global changes the projection to a globe; its base remains Liberty. |
| Route drawing | `RouteBuilderMap.tsx` receives map clicks and dragged anchors and renders route/POI data as MapLibre sources and layers. This is independent of the selected raster background. |
| Automatic routing | `/api/route/build` calls `buildBicycleRoute`, which requests cycling routes from Valhalla using OpenStreetMap data. Elevation is currently sampled separately through Open-Meteo. |
| Saved route shape | `AdventurePlan` stores anchors and one flattened `RouteDataset`. A route currently has points, an elevation profile, bounds, start/finish, and metrics; it has no per-segment routing mode. |
| TopoMaps sources | TopoMaps uses the NGI tile endpoint for 1:50,000 and 1:250,000 topographic tiles, the NGI aerial tile endpoint, and sheet indexes in `data/sheets-50k.geojson` and `data/sheets-250k.geojson`. |
| Tile row scheme | TopoMaps configures the topographic Leaflet layer with `tms: true`; its aerial layer uses the regular XYZ tile scheme. MapLibre must be configured accordingly. |

### Source references

- ExpeditionOS: [ExpeditionMap.tsx](https://github.com/JonathanDevoyPCD/ExpeditionOS/blob/main/src/components/map/ExpeditionMap.tsx), [RouteBuilderMap.tsx](https://github.com/JonathanDevoyPCD/ExpeditionOS/blob/main/src/components/planner/RouteBuilderMap.tsx), [BaseLayerPicker.tsx](https://github.com/JonathanDevoyPCD/ExpeditionOS/blob/main/src/components/map/BaseLayerPicker.tsx), [baseMapStyle.ts](https://github.com/JonathanDevoyPCD/ExpeditionOS/blob/main/src/lib/baseMapStyle.ts)
- ExpeditionOS routing and data: [routeProviders.ts](https://github.com/JonathanDevoyPCD/ExpeditionOS/blob/main/src/lib/routeProviders.ts), [route build API](https://github.com/JonathanDevoyPCD/ExpeditionOS/blob/main/src/app/api/route/build/route.ts), [route.ts](https://github.com/JonathanDevoyPCD/ExpeditionOS/blob/main/src/types/route.ts), [adventure.ts](https://github.com/JonathanDevoyPCD/ExpeditionOS/blob/main/src/types/adventure.ts)
- TopoMaps: [app.js](https://github.com/JonathanDevoyPCD/TopoSearch/blob/main/app.js), [50k sheet index](https://github.com/JonathanDevoyPCD/TopoSearch/blob/main/data/sheets-50k.geojson), [250k sheet index](https://github.com/JonathanDevoyPCD/TopoSearch/blob/main/data/sheets-250k.geojson)

## Proposed dropdown behavior

Keep the five options and their existing selection flow. The table below defines the proposed first-release behavior.

| Selection | First-release behavior | Blend default | Notes |
|---|---|---:|---|
| **Liberty** | Keep the current OpenFreeMap Liberty vector map. | Hidden | Preserve its existing labels and global coverage. |
| **Topographic** | Use NGI topographic tiles. Choose the 1:50,000 or 1:250,000 source based on sheet coverage and the selected scale/zoom policy. | 0% aerial | Replaces the current OpenTopoMap layer. |
| **Satellite** | Use NGI aerial imagery, with the NGI topo layer available as the other end of the blend. | 100% aerial | Replaces the current Google satellite view for this selection. Image dates still vary by location. |
| **Terrain** | Keep the current Google Terrain behavior for the first release; retain its existing fallback when the Google layer is unavailable. | Hidden | A later, separate phase can evaluate an elevation-contour-only view. |
| **Global** | Keep the current Liberty globe projection. | Hidden | NGI sources cover South Africa, not the globe. Switching to Global must not imply that NGI imagery is global. |

For Topographic and Satellite, show one shared **Topographic <-> Aerial** blend control. Selecting either option selects its corresponding endpoint; moving the slider produces a mixed NGI view. The UI should indicate the current blend percentage so the dropdown does not imply a pure layer when the user has chosen a mix.

This keeps the existing selector intact while giving TopoMaps' two imagery layers a clear home. The exact visual placement of the slider can be finalized during the UI implementation.

## Map source and alignment design

### Reuse the sources, not the Leaflet application

Use MapLibre raster sources for TopoMaps' existing endpoints:

- Topographic: `https://htonl.dev.openstreetmap.org/ngi-tiles/tiles/{layer}/{z}/{x}/{y}.png`, with the NGI layer names and coverage from TopoMaps.
- Aerial: `https://aerial.openstreetmap.org.za/layer/ngi-aerial/{z}/{x}/{y}.png`.
- Sheet coverage/index: reuse or port the 1:50,000 and 1:250,000 GeoJSON sheet indexes as metadata only. Do not download or bundle map tiles.

The user reports receiving NGI email approval for digital map viewing. This plan assumes that approval covers the proposed in-app display; retain required attribution and do not extend that approval to print/export or bulk tile redistribution.

Set the topographic MapLibre source to the TMS scheme. Keep the aerial source on XYZ. Validate max zoom, native zoom, tile bounds, and missing-tile behavior separately for each source.

Create shared MapLibre layer helpers in ExpeditionOS' existing map-style module and use them from both map components. Keep route lines, anchors, POIs, markers, and selection highlights above the raster layers. Keep the Liberty vector style and its labels available as the fallback outside NGI coverage.

Try direct tile loading first. Verify that both origins support the CORS behavior MapLibre needs. If they do not, add a narrowly scoped same-origin tile proxy in ExpeditionOS. That proxy must allow only the known providers and layer names, validate zoom and tile coordinates, set appropriate cache headers, and return explicit upstream errors. It must not become an unrestricted URL proxy.

Keep NGI attribution visible in both map views. Preserve the existing Google and OpenTopoMap attribution when those layers are active.

### Alignment validation

The renderer can place a tile at its correct Web Mercator/TMS location; it cannot repair positional errors already present in an underlying map or aerial image. Do not add a visual shift to make one location look right.

Before rollout:

1. Confirm tile rows and columns against known tile coordinates at multiple zoom levels.
2. Test 1:50,000 and 1:250,000 tiles, the scale transition, and sheet boundaries.
3. Compare topo features with stable, identifiable control points across several separated South African regions. Record the NGI stated positional accuracy where available.
4. Compare NGI topo with NGI aerial and Liberty/Google imagery without assuming their acquisition dates or ground accuracy are identical.
5. Require no systematic tile-transform offset. Where positional residuals are measurable, compare the 95th-percentile residual with the source's published accuracy; if no published tolerance is available, document the measured residuals and get user sign-off rather than claiming survey accuracy.
6. Confirm that route anchors placed on screen save and reload at the same latitude/longitude.

If these checks find a systematic offset, stop the rollout and diagnose tile scheme, source georeferencing, or coordinate conversion before exposing manual tracing.

## Hybrid automatic/manual route design

### User experience

- Keep **Auto** as the default for new segments. It routes between consecutive anchors through the current Valhalla/OSM service.
- Add **Draw manually** for the selected segment. The user traces the visible trail with successive map clicks; a finish action completes the segment.
- Let users switch modes between segments. One route can use auto-routing on mapped roads, manual tracing over unmapped tracks, then auto-routing again.
- Allow manual vertices to be selected, dragged, inserted, removed, and undone. Make the active segment and mode obvious.
- Keep anchor placement and map panning distinct from manual line drawing, so a click cannot unexpectedly add both a waypoint and a route vertex.
- Preserve existing day breaks, overnight anchors, route preferences, elevation profile, and GPX export.

Manual tracing should be usable on any selected base map, with Topographic recommended for detail. The route geometry is geographic data and should not be locked to a particular map provider.

### Data and routing behavior

Add an optional ordered segment representation to saved adventures. A segment should identify its start/end anchors, mode (`auto` or `manual`), and its own ordered geometry. Auto segments also retain routing provenance; manual segments retain the exact user-entered vertices. Keep the current flattened `RouteDataset` as the derived route used by existing maps, profiles, summaries, and GPX export.

Rebuild or update only affected automatic segments when an anchor moves. Do not replace neighboring manual geometry. If Valhalla cannot build an auto segment, show the error and keep the last valid route; never silently draw a straight line as a fake successful route.

Recalculate combined distance from the ordered geometry and regenerate bounds and elevation profile after edits. Keep manual-segment time and elevation estimates clearly identified as estimates. Use the existing elevation enrichment initially; validate its resolution for short, detailed manual traces before treating ascent/descent as precise.

Backward compatibility is mandatory. Existing saved plans without segment metadata must continue to load with identical geometry and metrics. Do not silently reroute them during migration. On first edit, require an explicit choice to keep the legacy geometry as fixed/manual geometry or rebuild selected sections as automatic.

## Terrain and Global follow-up

Terrain is a separate data problem from the NGI topo blend. Keep its current behavior during the initial map integration so users do not lose an existing selection. Later, evaluate whether ExpeditionOS should render contour lines from a DEM source or use a provider's contour tiles. Confirm licensing, interval, resolution, coverage, and performance before replacing the Google Terrain layer.

Keep Global as Liberty plus globe projection. It is not a suitable place for South Africa-only NGI tiles. A future globally fresher satellite layer requires a separate imagery-provider decision; MapLibre itself does not make imagery newer.

## Work sequence and dependencies

```text
1. Source/CORS/accuracy spike
             |
             v
2. Shared NGI MapLibre sources and dropdown/blend UI
             |
             v
3. Alignment and all-five-layer regression QA
             |
             v
4. Per-segment route model + backward-compatible persistence
             |
             v
5. Manual tracing + auto/manual route orchestration
             |
             v
6. GPX, elevation, collaboration, and end-to-end verification
```

### Phase 1: Source and alignment spike

- Verify both tile endpoints, CORS, TMS/XYZ behavior, supported zooms, tile sizes, coverage, and attribution.
- Render a small test view in MapLibre without changing the production map.
- Produce a control-point/residual report and confirm the 1:50,000/1:250,000 selection policy.
- Stop if source alignment or access behavior is not good enough for route tracing.

### Phase 2: Map integration

- Add shared source/layer setup and blend state.
- Update both `ExpeditionMap` and `RouteBuilderMap`.
- Wire Topographic and Satellite to NGI and preserve Liberty, Terrain, and Global.
- Add attribution, out-of-coverage fallback, loading/error states, and mobile-friendly blend UI.
- Test each dropdown option and verify route/POI overlays remain visible.

### Phase 3: Segment data and route engine

- Add the optional segment type and pure helpers for composing geometry, metrics, and bounds.
- Update route build orchestration to call Valhalla per auto segment.
- Add backward-compatible load/save behavior without changing old route geometry.
- Keep the flattened route shape consumed by existing screens and GPX export.

### Phase 4: Manual route editing

- Add per-segment Auto/Manual selection and map drawing interactions.
- Add vertex editing, undo, finish/cancel behavior, and clear mode feedback.
- Persist manual points and preserve them when adjacent auto segments recalculate.
- Add safe handling for invalid geometry, route-service failure, and interrupted edits.

### Phase 5: Regression and rollout

- Test trip map, route builder, saved/reloaded adventures, shared trips, route summaries, elevation profiles, day segmentation, and GPX import/export.
- Test all five basemap choices on desktop and mobile.
- Roll out behind a feature flag or controlled preview first. Keep the old base-layer path available for immediate rollback.
- Enable broadly only after alignment checks and existing planning flows pass.

## Acceptance criteria

1. Topographic loads NGI 1:50,000/1:250,000 tiles in both ExpeditionOS map components with correct TMS row orientation.
2. Satellite loads NGI aerial imagery; the blend control transitions continuously between the two NGI sources and reports the current blend accessibly.
3. Liberty, Terrain, and Global remain selectable and retain their intended behavior. No selection produces a blank map merely because Google tiles or NGI coverage are unavailable.
4. At least 12 documented control points across at least three separated regions are checked. Tile transforms have no systematic offset; measured residuals are within published source accuracy, or explicitly reported for user sign-off if no official tolerance is available.
5. Routes, anchors, POIs, and map interactions remain visible and usable above both raster layers.
6. A new route can contain at least one Valhalla-routed segment, one manually traced segment, and another Valhalla-routed segment in sequence.
7. Moving an anchor rebuilds only adjacent auto segments and leaves manual segment vertices unchanged.
8. A failed auto-route request reports an error and does not replace valid route geometry with a straight-line fallback.
9. Existing saved adventures without segment metadata load and export with unchanged route coordinates and metrics until the user explicitly edits/converts them.
10. Route distance, bounds, day splits, elevation profile, summary, and GPX output reflect the composed route after edits.
11. Automated unit, API/integration, and browser tests cover source configuration, blend state, segment composition, persistence compatibility, route failures, and the complete mixed-mode workflow.
12. NGI attribution appears whenever NGI tiles are visible. No PDF/download code is added to ExpeditionOS.

## Test plan

| Layer | Coverage |
|---|---|
| Unit | TMS/XYZ source config; scale/coverage selection; blend endpoints; route segment composition; deduplication at segment joins; distance/bounds/profile recomputation; legacy-plan behavior. |
| Integration | Tile proxy validation if needed; route build requests for auto segments; provider failure handling; save/load for old and new plan shapes; GPX round-trip. |
| Browser | Each of five map choices; blend slider; route anchor click/drag; manual vertex draw/edit/undo; Auto -> Manual -> Auto route; save/reload; mobile controls; missing tiles and route failures. |
| Visual/geospatial | Fixed screenshots at representative NGI locations and scale boundaries; control-point residual report; attribution and route-layer ordering. |

Use stubbed tile and Valhalla responses for deterministic automated tests. Keep a small manual smoke test against live NGI sources because provider availability and real georeferencing cannot be fully simulated.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| TMS/XYZ mismatch makes the topo layer appear shifted by a tile row. | Configure and test the source scheme explicitly; verify known tile coordinates before UI rollout. |
| NGI map or aerial source has local georeferencing differences. | Measure control points by region and scale; report source accuracy; never apply an unverified global offset. |
| Cross-origin restrictions prevent MapLibre from loading tiles. | Test early; add a strict same-origin cache proxy only if required. |
| High-volume tile requests affect provider availability. | Use normal viewport loading and browser caching; do not prefetch entire regions or cache-bust URLs. |
| Visible topo trails are absent from Valhalla's OSM graph. | Manual segment mode provides a direct route-drawing path; explain that automatic routing follows OSM data. |
| Segment edits corrupt or overwrite saved routes. | Preserve legacy geometry, store segment modes/points, update only affected auto segments, and test reload/rollback. |
| Manual geometry makes elevation/time metrics appear more precise than they are. | Recompute consistently and label manual estimates; test elevation sampling density and disclose uncertainty. |
| Users assume NGI coverage or freshness is global. | Keep Global separate and show NGI coverage/fallback behavior explicitly. |

## Rollback

- Map changes are isolated to MapLibre source/layer setup and the map selector. Revert the map integration commit or disable its feature flag to restore existing layers.
- Keep the segment model optional and preserve the existing flattened route fields. Rolling back the editor should still leave saved plans readable by the current application.
- Do not run a destructive migration or rewrite existing route geometry. If a data-shape migration becomes necessary, make it additive, versioned, and reversible before rollout.

## Files likely to change in ExpeditionOS

| File | Expected responsibility |
|---|---|
| `src/lib/baseMapStyle.ts` | Shared NGI raster source/layer setup, blend opacity, scale/coverage behavior, and attribution. |
| `src/components/map/BaseLayerPicker.tsx` | Keep all five choices; expose the NGI blend control for Topographic/Satellite. |
| `src/components/map/ExpeditionMap.tsx` | Install the shared NGI layers while preserving dashboard routes and POIs. |
| `src/components/planner/RouteBuilderMap.tsx` | Install the same layers and add manual route drawing without breaking anchors/places. |
| `src/types/baseMap.ts` | Type any additional blend or layer state. |
| `src/types/route.ts` / `src/types/adventure.ts` | Add optional route-segment metadata while retaining the legacy route shape. |
| `src/lib/routeProviders.ts` and `src/app/api/route/build/route.ts` | Build only automatic segments with Valhalla; preserve clear provider errors. |
| `src/lib/routeBuilder.ts` | Compose segment geometry and recalculate route metrics. |
| `src/lib/adventures.ts` / `src/lib/cloudAdventures.ts` | Preserve new segment data and legacy saved plans. |
| `src/app/api/itinerary/gpx/route.ts` | Confirm GPX uses the composed route geometry and retains anchors/waypoints. |
| `tests/` | Add focused map-source, route-segment, migration, and end-to-end coverage. |

## Decisions for review before implementation

1. **Topographic/Satellite endpoints:** Selecting Topographic starts at 100% topo; selecting Satellite starts at 100% aerial; one slider creates blends between them.
2. **Terrain:** Keep its current Google Terrain/fallback behavior in the map integration release; evaluate contour-only Terrain separately.
3. **Global:** Keep Liberty with globe projection and no NGI layer.
4. **Manual routing:** Make manual tracing available on any base map, with Topographic recommended; store mode per segment so a route can alternate between manual and automatic.
5. **Legacy routes:** Preserve existing route geometry without silently re-routing it; require explicit conversion when users first edit a legacy plan.

## Rough effort estimate

Initial engineering estimate, subject to the source/alignment spike and review of the active ExpeditionOS checkout:

| Workstream | Estimate |
|---|---:|
| Tile/CORS/alignment spike and source policy | 0.5-1.5 days |
| Shared map layers, dropdown, blend UI, map regression | 1.5-3 days |
| Segment model, backward compatibility, persistence, route composition | 2-4 days |
| Manual drawing/editing and mixed routing UX | 2-4 days |
| End-to-end, visual/geospatial QA, rollout | 1-2 days |

**Total:** roughly 7-14 engineering days. The manual editor and the accuracy spike are the main uncertainties. This is not a commitment or implementation approval.

## Definition of done

- All five map choices work in both map views.
- NGI topographic and aerial imagery align within the verified source accuracy and blend correctly.
- Users can build and save a mixed automatic/manual route without losing existing route-planning features.
- Old saved plans remain intact and usable.
- Automated tests and the documented live-source alignment checks pass.
- No print or download functionality is added.
