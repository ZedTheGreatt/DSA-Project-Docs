# System 3 — Graph - Gadget Supplier Finder

**DSA:** Graph (nodes = supplier locations, edges = connections/routes)  
**Folder:** `Graph - Gadget Supplier Finder\`  
**Source:** Image 4 (hand-drawn sketch)

---

## Purpose

A map-based supplier locator. Users find gadget suppliers near them. The system shows supplier locations on a map/graph, allows saving pin locations, and shows neighbor/supplier relationships.

---

## Actors

- **User** — searches for suppliers, views map, saves pin locations.
- **Supplier** — listed with name, contact number, address.

---

## Data Model (Models)

```
Supplier (Node)
  - Id: string/int
  - Name: string
  - ContactNumber: string
  - Address: string
  - Latitude: double
  - Longitude: double

Edge (Connection)
  - From: Supplier
  - To: Supplier
  - Weight: double (distance/travel time)

Graph
  - Nodes: Supplier[]
  - Edges: Edge[]
```

**Graph usage:** Suppliers as nodes, roads/connections as edges. Pathfinding or nearest-neighbor search.

---

## Services (Logic)

- `GraphService` — add supplier node, add connection edge, find neighbors, find shortest path.
- `MapService` — save pin location, render/map view (text-based in console).
- `SearchService` — find nearest supplier by location.

---

## Entry Point (Thin)

`Program.cs` — menu: add supplier, add connection, view map, find nearest, save pin.

---

## Key Screens / Flows (from sketch)

1. **Supplier details** — Name, CN, Address
2. **Neighbormap** — map with pins (supplier locations)
3. **Pin Loc / Save** — save a user's pin location
4. **Summary Array** — summary of results (array-backed)

---

## Constraints & Edge Cases

- No supplier nodes: empty graph message.
- Supplier not found: graceful error.
- No path between two suppliers: report disconnected.
- Invalid coordinates.

---

## Trade-offs Considered

| Approach | Gain | Give Up | Verdict |
|----------|------|---------|---------|
| Adjacency list graph | Good for sparse supplier maps | Slightly more code than matrix | ✅ Chosen |
| Adjacency matrix | Simple lookup | Wastes space for few suppliers | Rejected for this scale |
| Real map API (Google Maps) | Visual map | External key, cost, complexity | Out of scope v1 |

**Chosen:** Text-based graph with adjacency list. No external APIs.

---

## Approval Needed

Confirm: Is pathfinding (shortest route between suppliers) needed, or just neighbor lookup? Any map visualization beyond text?
