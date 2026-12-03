# Graph implementation phase 4 — User interface

**Goal:** Let buyers search and understand ranked graph routes, let suppliers submit a location pin, and provide protected administration using a static SVG.

**Numbering:** This is Graph's own phase 4 of 5, not whole-project phase 4. The complete Graph system belongs to **whole-project phase 3**.

**Baseline:** The plan uses merged documentation commit `6b3d7d4`. Linked local copies may be behind it; use the baseline `git show` references below when necessary. The screens, files and tests are **proposed**, not existing features.

## Prerequisites and dependencies

- Complete [phases 1–3](03-services-and-api.md), with the supplier-search, graph-data, registration and admin contracts agreed. `GET /api/graph` and `GET /api/antiforgery/token` are supporting endpoint **proposals** from phase 3, not endpoints already guaranteed by the source.
- Use the approved map decision: a **static SVG based on stored coordinates**, without a map provider, API key, geocoding or live road directions. Label results **“graph-based demo distance”**; SVG line length is not a route weight.
- Demo area and edge-weight sources remain open. Develop with invented coordinates and suppliers; do not expose real supplier locations until the rules for sharing them are approved.
- Supplier verification/contact consent and the registration access mode remain open. The UI must honor the agreed server policy and must not publicly display phone numbers or street addresses.

## Proposed files and responsibilities

Relative to the project root, under `Graph - Gadget Supplier Finder/SupplierFinder.Graph/wwwroot/`:

- `index.html` — buyer name/contact inputs, origin and gadget selection, search, result/summary regions and the SVG container.
- `supplier.html` — registration fields, gadget selection, accessible coordinate/pin input and submission state, subject to the chosen registration access policy.
- `admin.html` — authenticated location, connection and supplier management; the server, not this page, enforces access.
- `css/site.css` — readable, responsive layout; distinct loading, empty, error, focus and selected-route states.
- `js/api.js` — Fetch/JSON/error handling and antiforgery token/header handling.
- `js/graph-svg.js` — project stored coordinates into an SVG, draw vertices and directed/two-way connections, highlight an ordered returned route and provide a text alternative.
- `js/buyer.js`, `js/supplier.js`, `js/admin.js` — page-specific state and events. Use safe DOM text assignment for supplied names/labels rather than injecting raw HTML.

These names are a proposed split, not a requirement to create unnecessary files. Browser testing may be manual or automated with a team-selected tool; no browser-test framework has been selected.

## Ordered implementation checklist

1. [ ] Agree on the graph-data DTO: safe vertex IDs, labels, coordinates, connection endpoints/direction, and a snapshot revision must be available before origin selection and drawing. Fetch gadgets and graph data; show loading, empty and failed-load states.
2. [ ] Build the buyer form. The source workflow asks for buyer name, contact, origin and gadget; use name/contact only transiently until a real retention/use policy exists. Do not send them in the specified search body, publish them in the result, or log them.
3. [ ] Implement projection from longitude/latitude to bounded SVG coordinates and the inverse conversion needed by a new pin. Handle equal minimum/maximum values on either axis without division by zero; reverse the SVG vertical axis as needed. Where an axis has no range, use explicit coordinate inputs rather than guessing from a click. This is a schematic display, not a promise of geographic accuracy.
4. [ ] Draw labels, connections and direction indicators from the agreed graph snapshot. Provide a text/list equivalent that can be used without distinguishing colors or interacting with the SVG.
5. [ ] Send `{originLocationId, gadgetId}` on Find. Display reachable suppliers ordered by weight and supplier ID, the ordered route and total, and a **separate** no-known-route list. Show a different empty message when there are no product matches.
6. [ ] Label the map, results and summary “graph-based demo distance.” Highlight only consecutive vertex pairs from a returned reachable path, respecting direction; never draw an invented route to an unreachable supplier.
7. [ ] Build supplier registration with a pin and a keyboard-accessible coordinate/selection alternative. A proposed flow creates a new location from validated pin coordinates and shows it as disconnected until an admin connects it; confirm this workflow and registration access before finalizing. Surface success, validation and save/reload errors without disclosing private contact data.
8. [ ] Build admin controls for locations, connections and suppliers using the approved direction/duplicate policies. Clearly indicate one-way versus two-way links, show server validation messages, and send antiforgery tokens on mutations.
9. [ ] Prevent stale displays: a failed or changed search must not keep an old route labelled as the new result. If the graph and search revisions differ or a returned path references an unknown vertex, reload/retry against matching revisions or report a refresh error rather than drawing an incorrect route. Check keyboard navigation, focus indication, narrow viewport behavior and safe rendering of user-supplied labels.

## Specific tests and expected results

Use the invented [phase 1 fixture](01-data-structure.md), supplemented by fictional coordinates. These are proposed browser checks; no test run is implied.

- Search origin `101`, gadget `501`: the result list shows supplier `17` before `29`, both `5 km` with `101 → 102 → 103`; suppliers `40` and `50` are explicitly “no known route.” The SVG highlights A–B–C, not direct A–C.
- Search from `101` for gadget `502`: display a no-product-matches message, with no old result or highlighted route. With gadget `503` added only to disconnected supplier `40`, display a no-known-route message and supplier `40`, not no-product-matches.
- Display or inspect the map, results and summary: each identifies distance as **“graph-based demo distance”**; nowhere claims live routing, real road distance, geocoding or a map provider.
- Choose the same represented position using a pointer and keyboard-accessible controls: both submit equivalent coordinates using the agreed rounding. An invalid latitude such as `91` shows an error and submits nothing.
- With all test longitudes equal, render finite, visible SVG coordinates without `NaN` or division-by-zero output; all locations remain available in the text alternative.
- Enter a label such as `<script>alert(1)</script>` as fixture text: it is displayed as text, no script runs, and no raw HTML is inserted.
- Simulate a graph-load or search failure: show an actionable error and no stale route as a successful result. A `401`/`403` admin response does not reveal editable controls as authorized or mutate data.
- Change an edge between graph fetch and search: mismatched snapshot revisions cause a refresh/retry or a clear error, not a route drawn on the wrong graph.
- At a narrow 320 px viewport and using only a keyboard, all search, pin alternative, result, registration and admin controls remain reachable; focus is visible and no essential information depends on color alone.
- Check public results, summary, SVG labels and browser logs: no supplier phone number or street address appears. Buyer contact is not persisted or echoed in the result.

## Failure cases and completion

- Missing coordinates or an empty graph must produce a clear empty/error state, not broken SVG. If one axis has zero range, retain the accessible text alternative even when points overlap.
- A supplier pin does not itself imply a traversable edge; the UI must not present a straight line as a route. Pending or disconnected locations must remain distinguishable from routed matches.
- **Complete when:** the agreed flows and SVG work with phase 3, the exact demo label and separate no-route states are visible, privacy and accessibility checks pass, and tests have recorded evidence. Real-data sharing and P12 remain explicitly gated on decisions.
- Next: [Graph phase 5 — testing and demo](05-testing-and-demo.md).

## References

- [Graph specification](../04-graph-gadget-supplier-finder.md) — `git show 6b3d7d4:04-graph-gadget-supplier-finder.md`
- [Whole-project build plan](../08-build-plan.md) — `git show 6b3d7d4:08-build-plan.md`
- [Decisions log](../09-decisions-log.md) — `git show 6b3d7d4:09-decisions-log.md`
- [Shared architecture](../01-architecture.md) — `git show 6b3d7d4:01-architecture.md`
