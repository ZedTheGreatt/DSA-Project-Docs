# Graph implementation phase 1 — Data structure

**Goal:** Build and test the custom weighted adjacency-list graph and shortest-path calculation independently of SQLite and the interface.

**Numbering:** These are the Graph system's own phases 1–5. Graph as a whole is **whole-project phase 3** in the [build plan](../08-build-plan.md); shared setup and the Array pattern precede it.

**Baseline:** This plan uses merged documentation commit `6b3d7d4`. The relative links below point to local copies, which may be behind that baseline; use the listed `git show` commands when they differ. The implementation files and tests below are **proposed**, not existing code or passing tests.

## Prerequisites and decisions

- Read the Graph specification and shared architecture at the baseline revision. Establish the shared .NET 10/ASP.NET Core, SQLite and xUnit scaffold; choose the still-open xUnit major before writing tests.
- The project root is the parent of `docs/`. Proposed application paths below start at that project root, **not** this documentation folder. Whether application code belongs in this Git repository remains open.
- The demo uses kilometers. Dijkstra requires finite, non-negative edge weights and a single unit per calculation. A genuinely two-way connection is represented in both directions; a one-way connection is traversable only in its stated direction.
- **Open — duplicate edges and direction convention (P4):** settle how repeated or overlapping directed/two-way connections are represented, updated and removed before finalizing mutation behavior. The decision log's “minimum weight wins” is a proposal, not approval. Continue the unique-edge algorithm tests while this is unresolved.
- **Open — demo area and edge-weight sources (P12):** use the invented test fixture below for development, not as a claimed real place or the final approved demo dataset.

## Proposed responsibilities and interfaces

Paths are relative to the project root:

- `Graph - Gadget Supplier Finder/SupplierFinder.Graph/Domain/WeightedGraph.cs` — own vertex IDs and adjacency lists; validate and perform vertex/edge additions, removals, updates and neighbor queries.
- `.../Domain/GraphEdge.cs` — describe a destination, weight and unit for a stored adjacency entry.
- `.../Domain/Dijkstra.cs` and `.../Domain/ShortestPaths.cs` — calculate one origin's distances and predecessor IDs, then reconstruct ordered routes. Keep this logic independent of HTTP and SQLite.
- `Graph - Gadget Supplier Finder/SupplierFinder.Graph.Tests/WeightedGraphTests.cs` and `.../DijkstraTests.cs` — exercise the structure and algorithm in isolation.

Proposed collaboration: `WeightedGraph` exposes add/remove vertex, add/update/remove connection, neighbors and validation; `Dijkstra` consumes a graph and origin ID and returns distance/predecessor data; route reconstruction consumes those results and a destination. Choose concrete C# types and error representation consistently when implementing; do not return a fabricated route for an unreachable vertex.

**Why this boundary:** the graph owns its invariant; the algorithm only needs neighbor access. SQLite and the UI can change later without replacing Dijkstra. With a linear search for the next vertex, the expected algorithm cost is `O(V² + E)`; ranking `R` reachable suppliers later is `O(R log R)`.

## Shared invented fixture

Use this **test-only** fixture across the five plans. Vertex IDs are stable numeric IDs; `↔` means a true two-way connection and `→` a one-way connection:

```text
A(101) ↔ B(102): 2 km
B(102) ↔ C(103): 3 km
A(101) ↔ C(103): 9 km
E(105) → A(101): 1 km
D(104): isolated
```

For later matching tests, gadget `501` is carried by active suppliers `17` and `29` at C, `40` at D, and `50` at E; supplier `60` at B is inactive. Gadget `502` exists but has no active suppliers. These IDs and connections are test inputs, not approved business or location data.

## Ordered implementation checklist

1. [ ] Set up the proposed app/test projects under the system folder, referencing the app from its test project. Record actual scaffold and test commands; do not assume the projects already exist.
2. [ ] Write a failing vertex/neighbor test. Implement stable-ID vertices and adjacency entries; reject missing endpoints and invalid or mixed units before modifying the graph.
3. [ ] Add one-way and two-way connection tests. Implement directional insertion; a two-way connection creates both adjacency entries, while one-way insertion does not create the reverse entry.
4. [ ] Test and implement connection update/removal and vertex removal. Removing a vertex must not leave incoming or outgoing edges to a missing ID. Apply the approved duplicate/direction policy once decided.
5. [ ] Test Dijkstra with the fixture, then implement linear minimum selection, relaxing only on a strictly shorter distance and recording the predecessor. Stop when no unsettled finite-distance vertex remains.
6. [ ] Test route reconstruction and implement predecessor traversal followed by reversal. The origin-to-origin route contains the origin once; an unreachable destination has no route. Guard against a broken predecessor chain instead of looping forever.
7. [ ] Run the focused structure/algorithm tests and record actual results. Tests should fail for the intended reason before implementation and pass afterward.

## Specific tests and expected results

All tests here are to be written; “expected” is not a claim that they have run.

- From `101` to `103`, the route is `[101, 102, 103]` and total weight is `2 + 3 = 5 km`, not the direct `9 km`.
- From `101` to `101`, the route is `[101]` and weight is `0 km`.
- From `101`, both `104` and `105` are unreachable with no route; from `105` to `101`, the route is `[105, 101]` with weight `1 km`. This proves direction matters.
- A two-way insertion with no overlapping connections exposes each endpoint as the other's neighbor; removing it removes both entries. A one-way insertion does not implicitly create its reverse. Where P4 permits an independently stored, non-overlapping reverse connection, removing the forward connection leaves that reverse unchanged; behavior for overlapping connections depends on the open P4 policy.
- A negative, non-finite or missing-endpoint edge, and an edge in `mi` added to the `km` graph, are rejected; the adjacency lists remain unchanged. Zero-weight edges remain valid.
- A nonexistent origin produces a validation error, not an empty successful route. If adding finite weights would overflow the chosen numeric type, report an error rather than silently marking a reachable vertex unreachable.
- After removing a vertex, no remaining neighbor entry references it. Test duplicate or overlapping connections against the **chosen** P4 policy; there is no approved expected duplicate outcome yet.

## Failure cases and completion

- Invalid graph data must not leave a half-added bidirectional edge; mixed units must never be compared.
- A disconnected vertex is an ordinary no-route result, not a crash or a zero-distance match.
- **Complete when:** the ordered tests pass, graph invariants hold after each mutation, paths/weights and direction match the fixture, and the chosen duplicate/direction policy is documented and tested. Keep P12 open for the later demo seed.
- Next: [Graph phase 2 — database and persistence](02-database-and-persistence.md).

## References

- [Graph specification](../04-graph-gadget-supplier-finder.md) — `git show 6b3d7d4:04-graph-gadget-supplier-finder.md`
- [Whole-project build plan](../08-build-plan.md) — `git show 6b3d7d4:08-build-plan.md`
- [Decisions log](../09-decisions-log.md) — `git show 6b3d7d4:09-decisions-log.md`
- [Shared architecture](../01-architecture.md) — `git show 6b3d7d4:01-architecture.md`
