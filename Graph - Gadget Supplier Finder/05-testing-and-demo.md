# Graph implementation phase 5 — Testing and demo

**Goal:** Verify the complete Graph system from persistent data through API and SVG, then rehearse an honest, reproducible demonstration.

**Numbering:** This is Graph's own phase 5 of 5, not whole-project phase 5. Graph as a system is **whole-project phase 3**; the whole project also has a later demo-hardening phase.

**Baseline:** This plan uses merged documentation commit `6b3d7d4`. Local copies reached by the links may be behind that baseline; use the listed `git show` commands to verify. The commands, tests, endpoints and demo below are **proposed**; none is claimed to have been implemented or run.

## Prerequisites and outstanding decisions

- Complete [Graph phases 1–4](04-user-interface.md), including the structure, persistence, API and UI tests. Establish a disposable test database and invented test contacts, never a real/shared database.
- Resolve and record the duplicate-edge/direction policy (P4), the API's `NO_MATCHES` versus `NO_PRODUCT_MATCHES` wire-name inconsistency, the location-loading rule, and who may register suppliers.
- **P12 is a demo-release blocker:** choose the demo area and edge-weight sources before calling the final ~8-location seed ready. Do not present the sample weights as measured roads or a live route.
- Supplier verification and consent to share contact details (P3) are open. Decide before any real supplier data is used; public phone numbers and street addresses remain prohibited under the shared architecture. Obtain approval for sharing any real locations as well.

## Proposed responsibilities and files

Paths are relative to the project root, inside `Graph - Gadget Supplier Finder/`:

- `SupplierFinder.Graph.Tests/GraphEndToEndTests.cs` — create isolated data, call the API, verify route/ranking/authorization and restart behavior.
- `SupplierFinder.Graph.Tests/GraphConcurrencyTests.cs` — exercise overlapping writes and snapshot reads, including reload-failure recovery.
- `SupplierFinder.Graph.Tests/Fixtures/GraphFixture.cs` — seed the phase 1 A–E example plus any extra invented vertices needed for a near-eight-vertex integration fixture.
- The app's proposed `wwwroot/` pages — browser acceptance and accessibility checks against the same isolated fixture.
- An agreed project README or team demo notes, when created during implementation — actual run commands, DB path, seed/recovery instructions and known limits. This plan does not claim those files exist or authorize deleting an existing database.

## Proposed verification commands

Run from the project root **after** the projects have been created. These are suggested .NET commands, not commands verified in this documentation task:

```powershell
dotnet restore "Graph - Gadget Supplier Finder/SupplierFinder.Graph.Tests/SupplierFinder.Graph.Tests.csproj"
dotnet build "Graph - Gadget Supplier Finder/SupplierFinder.Graph.Tests/SupplierFinder.Graph.Tests.csproj" --no-restore
dotnet test "Graph - Gadget Supplier Finder/SupplierFinder.Graph.Tests/SupplierFinder.Graph.Tests.csproj" --no-build
dotnet run --project "Graph - Gadget Supplier Finder/SupplierFinder.Graph" --no-build
```

**Expected after implementation:** restore/build/test exit successfully; the output gives actual test counts and failures; the app starts on its configured local address. Port `5003` is the build plan's proposed Graph default, not proof it is configured. Record the actual SDK, command output, URL and database location. Stop and investigate a failure instead of reporting the suite as passed.

## Ordered verification checklist

1. [ ] Run all phase 1 structure tests, phase 2 persistence tests and phase 3 service/API tests; retain the actual output. Cover duplicate policy, one-way edges, negative/mixed weights, origin-equals-destination and unreachable vertices.
2. [ ] Seed an isolated **integration fixture** with the five phase 1 vertices and three more invented vertices if an eight-vertex example is useful. This fixture is test data, not the approved P12 demo area.
3. [ ] Exercise the end-to-end search and browser assertions below, including both “no product matches” and “matches but no known route.” Confirm the SVG uses stored coordinates and the returned route, not geometric line length.
4. [ ] Exercise supplier registration and admin connection edits using the approved access and consent rules. Verify denied and antiforgery-free requests do not change data.
5. [ ] Force transaction and snapshot-rebuild failures in the isolated test environment; check rollback, the saved-but-unavailable case, recovery, and no stale route exposure. Repeat after an app restart.
6. [ ] Check concurrent search/edit and duplicate submissions against documented policies. Verify no orphan rows or half-published graph; do not assume two valid registration submissions are automatically idempotent unless that policy was implemented.
7. [ ] Review public API responses, rendered results and logs for contacts/addresses and accidental real data. Test keyboard, visible focus, loading/empty/error states and a narrow screen.
8. [ ] Once P12 is decided, prepare the actual ~8-location demo seed with invented supplier details, record the origin/edge-weight provenance or explicitly label fictional weights, and confirm its expected routes separately from the fixture.
9. [ ] Rehearse the live script and one failure case. Save actual test evidence and known limitations; do not claim live mapping or road directions.

## Specific end-to-end tests and expected results

Use the shared [phase 1 fixture](01-data-structure.md): `101 ↔ 102` at 2 km, `102 ↔ 103` at 3 km, `101 ↔ 103` at 9 km, `105 → 101` at 1 km, and isolated `104`.

1. **API to browser:** search from `101` for gadget `501`. Expect reachable suppliers `[17, 29]`, each route `[101, 102, 103]` and `5 km`, then a separate no-route list containing `40` and `50`; inactive `60` is absent. The SVG highlights the same A–B–C route and the page says **“graph-based demo distance.”**
2. **No match vs. no route:** gadget `502` yields the agreed no-product-match state and no suppliers. Extend the fixture with gadget `503` carried only by `40`; it yields the no-known-route state with `40`. Add a supplier at `101` carrying a test gadget and search from `105`: its route is `1 km`. Searching `501` from `101` still marks supplier `50` at `105` unreachable.
3. **Authorized edit and restart:** an authorized admin with a valid token adds a new one-way `101 → 104` edge of `4 km`. Search `501` now ranks reachable IDs `[40, 17, 29]` with weights `[4, 5, 5]`; `50` remains unreachable. Restart against the same isolated DB and expect the identical order/routes. Test deletion according to the approved edge policy.
4. **Rejected edits:** an anonymous admin mutation and a request without a valid token are rejected with no change. An authenticated negative-weight or missing-endpoint edge is rejected; a subsequent search gives the pre-attempt result.
5. **Registration:** submit an invented supplier offering gadget `501` under the approved access mode; a search from `101` lists the new supplier as unreachable if its new vertex has no incoming route. Force an offering insert to fail in a separate attempt: no supplier, new location or offering from that attempt remains.
6. **Failure and concurrency:** inject a failed transaction and verify the prior committed graph remains; inject a reload failure after commit and verify the response distinguishes saved data from graph unavailability. Concurrent readers see a coherent snapshot or a temporary-unavailable response, never a mixture or stale success; recovery reflects the committed database.
7. **Privacy and interface:** search, detail, SVG and summary expose no phone number or street address; supplied script-like labels render as text. Keyboard-only and 320 px checks remain usable, with clear loading, empty and error states.

## Failure cases

- If startup, the database, or graph reconstruction fails, stop the live run and report the cause; do not present an old snapshot as a current result or reset a real database.
- If fixture counts, expected rankings or the SVG revision disagree, investigate before the presentation; a screenshot is not evidence that the current app passed.
- If demo area/weight sources, registration access or the required privacy decisions remain unresolved, continue isolated testing but do not claim the final demo is ready.

## Rehearsal script and completion

- **Demo with the isolated fixture first:** show the adjacency entries and explain why one-way `105 → 101` does not imply the reverse; search and trace `2 + 3 = 5 km`; point out the unreachable suppliers and stable ID tie.
- Add the `4 km` admin edge, repeat the search, and restart to show persistence. For the final presentation, use the separately verified approved demo seed instead if it differs.
- Show a no-match or rejected negative-edge case, plus the static SVG label. Explain `O(V² + E)` for the linear-selection Dijkstra and that graph weights are demo distances, not live roads.
- **Complete when:** all planned automated and browser checks have recorded passing evidence; authorized edits survive restart; failure/recovery and privacy checks pass; the ~8-location seed and its sources are agreed; P3/P4 and the noted contract/schema ambiguities are resolved; and the demo can be repeated without touching real data. Otherwise record the blocker and do not claim final-demo readiness.

## References

- [Graph specification](../04-graph-gadget-supplier-finder.md) — `git show 6b3d7d4:04-graph-gadget-supplier-finder.md`
- [Whole-project build plan](../08-build-plan.md) — `git show 6b3d7d4:08-build-plan.md`
- [Decisions log](../09-decisions-log.md) — `git show 6b3d7d4:09-decisions-log.md`
- [Shared architecture](../01-architecture.md) — `git show 6b3d7d4:01-architecture.md`
