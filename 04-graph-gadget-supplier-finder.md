# System 3 — Gadget Supplier Finder (Graph)

**Folder:** `Graph - Gadget Supplier Finder/`
**Data structure:** Custom weighted adjacency-list graph
**Original sketch:** `references/03-graph-gadget-supplier-finder.jpg`
**Status:** Spec drafted from docx (2 Dec 2026); no code yet

---

## 1. Purpose and scope

Buyers search for gadgets and see matching suppliers on a map. Suppliers list their offerings and pin their locations. The demo graph uses about **8 locations** and distances in kilometers; results identify suppliers with **no known route**.

**In scope:** buyer search, supplier registration with location pin, graph-based ranking, route display, match summary, admin data management.
**Proposed interpretation:** locations + connections are a weighted graph; weight is distance in one unit per search.
**Map:** live map as base layer is the chosen design, but provider is open; a static coordinate view can support development/offline demos. Live road directions + geocoding are out of the graph calculation.
**Demo label:** results must clearly say "graph-based demo distance"; never claim live routing.

## 2. Roles and workflow

| Role | Steps |
|------|-------|
| Buyer | Enter name, contact, origin, desired gadget → Find → review matching suppliers with route/weight → summary |
| Supplier | Enter contact/business details, product offerings, location pin → submit/save |
| Administrator | Review/manage suppliers, products, locations, graph connections |

## 3. Data structure — weighted adjacency-list graph

**Invariants**
- Each location is a vertex with a stable ID; each edge has a non-negative weight + unit.
- Undirected edges only when travel really works both ways; a two-way link adds an entry in each direction.
- One weight unit per route calculation. Missing endpoints, negative weights, mixed units → rejected.

**Operations**

| Operation | Time |
|-----------|------|
| Add/remove vertex; add/remove/update edge | O(1) to O(deg) |
| List neighbors | O(deg) |
| Shortest paths from one origin (linear min selection) | O(V² + E) |
| Rank R reachable suppliers | O(R log R) |

A priority queue improves Dijkstra beyond O(V² + E). Dijkstra requires non-negative weights; unreachable vertices have no path.

**Matching flow**
1. Resolve gadget → active suppliers carrying it. None → `NO_MATCHES`.
2. Run Dijkstra once from the buyer's vertex.
3. Rebuild each supplier's path via predecessor IDs, or mark unreachable.
4. Sort reachable suppliers by total graph weight, ties by supplier ID. List unreachable matches separately.

**Worked example:** A–B = 2 km, B–C = 3 km, A–C = 9 km → shortest path A → B → C = **5 km** (demo edges, not real roads).

## 4. Data model (SQLite)

| Table | Columns |
|-------|---------|
| locations | id, label, latitude, longitude |
| graph_edges | id, from_location_id, to_location_id, weight, unit, directed |
| suppliers | id, business_name, contact, address, location_id, active |
| gadgets | id, name |
| supplier_gadgets | supplier_id, gadget_id |
| searches (optional) | id, origin_location_id, query, created_at |

Load active locations + validated edges at startup. Persist edits in a transaction; rebuild affected adjacency lists. Keep buyer contact/address only if a real workflow needs it; limit who can view contact data.

## 5. API and screens

| Method + path | Purpose |
|---------------|---------|
| `GET /api/gadgets` | Gadget list |
| `POST /api/supplier-search` | Body `{originLocationId, gadgetId}` → supplier, route vertex IDs, total weight, unit, reachable flag |
| `GET /api/suppliers/{id}` | Supplier detail |
| `POST /api/suppliers` | Registration (or admin-only form) |
| CRUD `/api/admin/locations`, `/edges`, `/suppliers` | Admin data management |

Screens: buyer search, supplier registration with pin, map + results, match summary, admin data management.

## 6. Pseudocode summary

```
Find(origin, gadgetQuery):
    validate; candidates = active suppliers matching gadget
    if none → NO_PRODUCT_MATCHES
    distance, previous = Dijkstra(graph, origin)
    split reachable/unreachable by finite distance
    if no reachable → NO_KNOWN_ROUTE(unreachable)
    rebuild each route by following previous → reverse
    sort by distance, tie by supplier ID
    return ranked routes + labelled unreachable

Dijkstra(graph, origin):
    all distances ∞; distance[origin] = 0
    while unsettled vertex with finite distance:
        u = min-distance unsettled; settle u
        for each (u,v,weight): if relajar → update distance[v], previous[v]
    return distance, previous
```

## 7. Acceptance tests

| Area | Test | Expected |
|------|------|----------|
| Algorithm | 5 km example; origin == destination | Weight 5; weight 0 |
| Reachability | Disconnected supplier; one-way edge | Marked unreachable; direction respected |
| Matching | No gadget match; several suppliers at one vertex | Empty state; tie broken by supplier ID |
| Validation | Negative weight, missing endpoint, invalid location, duplicate edge | Rejected per policy |
| Persistence | Restart | Graph rebuilt identically |
| UI | Any result screen | Says "graph-based demo distance"; never claims live routing |

## 8. Build steps

1. Seed locations/edges/offerings.
2. Implement adjacency lists + Dijkstra; verify costs and unreachable cases.
3. Buyer search, supplier registration, admin data management.
4. Map/static coordinate diagram with demo-distance labelling.

## 9. Open decisions

Map provider + demo area/edge-weight sources (spec's "Team decision" column says **Live map** but purpose says static diagram possible — resolve explicitly).
Supplier verification and consent to share contact details.
Duplicate-edge policy, direction convention, edge unit consistency.
