# Graph implementation phase 3 — Services and API

**Goal:** Connect validated supplier matching to the graph and expose safe search, registration and administration endpoints.

**Numbering:** This is Graph's own phase 3 of 5. The entire Graph system is **whole-project phase 3**; the numbers happen to match here but describe different scopes.

**Baseline:** This plan follows merged documentation commit `6b3d7d4`. Linked local copies may be behind it; use the `git show` references below if needed. Every file, endpoint behavior and test described here is **proposed**, not an existing implementation.

## Prerequisites and decisions

- Complete [phase 1](01-data-structure.md) and [phase 2](02-database-and-persistence.md), including a validated graph snapshot, transactional repositories and their tests. Use the phase 1 fixture for the expected results below.
- Agree on request/response DTOs and error envelope before wiring UI to API. **Source mismatch:** the Graph spec calls the no-product-match state `NO_MATCHES` in one place and `NO_PRODUCT_MATCHES` in another. Decide and document one wire value before freezing the contract; both mean no active supplier carries the requested gadget.
- **P3 remains open:** decide supplier verification and consent to share contact details. The shared architecture prohibits public phone-number/address display; do not expose either publicly, even if consent is later given, unless that shared rule is separately changed.
- The spec allows supplier registration or an admin-only form. Decide who may submit it before finalizing authorization and the related tests. Apply antiforgery protection to state-changing requests and server-side authorization to every admin operation.
- Demo area/edge-weight sources remain open under P12; use fictional test data meanwhile.

## Proposed responsibilities and contract

Paths are relative to the project root, inside `Graph - Gadget Supplier Finder/`:

- `SupplierFinder.Graph/Services/SupplierSearchService.cs` — validate the origin/gadget, capture matching active suppliers and the corresponding graph snapshot, run Dijkstra **once**, reconstruct routes, and split/sort results.
- `SupplierFinder.Graph/Services/SupplierRegistrationService.cs` — validate and coordinate an atomic supplier, location and offering write, respecting the chosen registration/verification rules.
- `SupplierFinder.Graph/Api/SupplierDtos.cs` and `Api/SupplierEndpoints.cs` — define DTOs and map request validation, service results and errors to JSON.
- `SupplierFinder.Graph/Api/AdminEndpoints.cs` — protect location, connection and supplier management. `Program.cs` wires the services, auth, antiforgery, routes and startup load together.
- `SupplierFinder.Graph.Tests/SupplierSearchServiceTests.cs` and `SupplierApiTests.cs` — test matching independently, then test HTTP, authorization and persistence integration.

Proposed public search body, matching the source, is `{ "originLocationId": 101, "gadgetId": 501 }`. A successful response contains a reachable list and a separate unreachable list. Each item contains a supplier ID and safe business name, route vertex IDs, total weight, unit and reachability flag; for no route use an empty route and a null total rather than `0` or infinity. Exact property names are part of the DTO agreement, not an existing contract.

The listed source endpoints do not define how the browser obtains the SVG's locations and connections. **Proposed supporting contract:** `GET /api/graph` returns only public-safe vertex IDs, non-address labels and coordinates plus connections and direction; `GET /api/antiforgery/token` issues the token for subsequent non-GET requests. Include a graph-snapshot revision in both graph and search responses so the UI can detect changes between the two requests. Agree on these additions and their DTOs before implementing the UI. Use invented locations until the rules for sharing real supplier locations and contact details are approved.

Suggested flow: resolve gadget and active suppliers → if none, return the agreed no-product-match state → otherwise run one Dijkstra from the origin → reconstruct each reachable path → sort reachable results by **ascending total weight, then ascending supplier ID** → list matched but unreachable suppliers separately. If all matches are unreachable, return the no-known-route state plus those suppliers.

## Ordered implementation checklist

1. [ ] Write service tests using the phase 1 fixture. Validate that the origin exists and the gadget ID is valid before calling the algorithm; reject bad input without querying arbitrary IDs or mutating state.
2. [ ] Implement active-offering lookup and a consistent snapshot capture using phase 2's coordination. Run Dijkstra once per search, not once per supplier; return no-product-match separately from no-known-route.
3. [ ] Reconstruct reachable routes and apply the stable weight/ID ordering. Keep unreachable suppliers as matches, but separate from ranked reachable results.
4. [ ] Add the specified endpoints: `GET /api/gadgets`, `POST /api/supplier-search`, `GET /api/suppliers/{id}`, `POST /api/suppliers`, and protected CRUD under `/api/admin/locations`, `/api/admin/edges`, and `/api/admin/suppliers`. After agreeing the supporting contracts, also provide public-safe graph data and an antiforgery token endpoint. Expose or edit supplier offerings through the agreed supplier/admin contract.
5. [ ] Validate registration fields, coordinates or selected location, and gadget IDs server-side. If a new pinned location is allowed, save its location, supplier and offerings in one transaction; it has no known route until valid connections are added.
6. [ ] Use cookie authentication for admin actions, hash any admin password, and protect non-GET requests with the shared antiforgery mechanism. Restrict contact data in DTOs and logs; never trust a hidden admin button or a client-supplied active/verified flag.
7. [ ] Translate invalid IDs/values into documented client errors; use a clear unavailable response when a graph snapshot cannot be trusted. Return a predictable error envelope, not stack traces or sensitive data.
8. [ ] Add HTTP and service integration tests, including unauthorized/forged writes and failure recovery. Run them together with all phase 1–2 tests and record actual results.

## Specific tests and expected results

These are tests to implement, not verified results:

- Search origin `101`, gadget `501`: reachable supplier IDs are `[17, 29]`, each with route `[101, 102, 103]`, weight `5 km`; unreachable supplier IDs are `40` and `50`, each with no route and null total. Inactive supplier `60` is absent. Equal weights prove supplier-ID tie ordering.
- Search origin `101`, gadget `502`: the reachable and unreachable lists are empty and the agreed **no-product-match** state is returned. Do not treat it as no-known-route.
- Extend the fixture with gadget `503` carried only by supplier `40` at disconnected `104`: search from `101` returns no reachable results, supplier `40` in the unreachable list, and the no-known-route state. A supplier at the origin instead has `[101]` and `0 km`.
- An unknown origin, unknown gadget, malformed body or negative edge update returns a documented client error; no partial write or graph change occurs.
- `GET /api/suppliers/{id}` and search responses contain no public phone number or address. A submitted contact is not echoed in a public response or log.
- The proposed graph endpoint returns the fixture's vertex coordinates and connections but no supplier contact or street address; its snapshot revision matches the search response when both capture the same graph. The token endpoint supplies a token accepted by a subsequent valid non-GET request.
- An unauthenticated request to each admin mutation receives `401` or `403` and changes nothing. A state-changing request without a valid antiforgery token is rejected and changes nothing.
- Under the chosen registration mode, a valid submission creates exactly the intended supplier, location and offerings; force an offering write to fail and verify none of that registration persists. For the admin-only mode, an anonymous submission must also be rejected.
- While a graph reload is failing after a committed edit, search reports temporary unavailability rather than a stale route. After recovery it returns the committed state. Instrument the algorithm call and assert one Dijkstra run for multiple matching suppliers.

## Failure cases and completion

- Distinguish invalid origin, unknown gadget, no product matches, and known product matches with no route. Do not turn database errors into empty successful search results.
- Only expose a stable snapshot assembled from the same committed data state; registration or admin edits must not leak half-written relationships.
- **Complete when:** service and HTTP tests pass; ranking and route/no-route behavior match the fixture; auth, antiforgery and data minimization are verified; and the no-match wire state and registration access policy are documented. Keep P3 consent/verification unresolved unless an owner actually approves it.
- Next: [Graph phase 4 — user interface](04-user-interface.md).

## References

- [Graph specification](../04-graph-gadget-supplier-finder.md) — `git show 6b3d7d4:04-graph-gadget-supplier-finder.md`
- [Whole-project build plan](../08-build-plan.md) — `git show 6b3d7d4:08-build-plan.md`
- [Decisions log](../09-decisions-log.md) — `git show 6b3d7d4:09-decisions-log.md`
- [Shared architecture](../01-architecture.md) — `git show 6b3d7d4:01-architecture.md`
