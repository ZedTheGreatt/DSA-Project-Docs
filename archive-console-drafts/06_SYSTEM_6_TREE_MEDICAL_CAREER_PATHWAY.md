# System 6 — Tree - Medical Career Pathway System

**DSA:** Tree (hierarchical nodes; root = Doctor, branches = career paths)  
**Folder:** `Tree - Medical Career Pathway System\`  
**Source:** Image 6 (hand-drawn sketch)

---

## Purpose

A medical career pathway system. Shows career progression as a tree: root node (Doctor) branches into specializations/pathways, each with sub-pathways. Users explore career options hierarchically. Each node holds doctor/career info.

---

## Actors

- **User** — explores career pathways, views node details.
- **Admin** — manages tree structure (add pathways/nodes).

---

## Data Model (Models)

```
CareerNode
  - Id: int
  - Name: string (e.g., "Doctor", "Surgeon", "Pediatrician")
  - Description: string?
  - Parent: CareerNode (null for root)
  - Children: List<CareerNode>

CareerTree
  - Root: CareerNode
```

**Tree usage:** Hierarchical career pathways. Root = "Doctor", children = specializations, grandchildren = sub-specialties or path steps.

---

## Services (Logic)

- `TreeService` — add node (under parent), find node by ID, traverse (pre-order/in-order/post-order), get path from root to node.
- `PathwayService` — show full career path from root to a target node.
- `NodeService` — create/validate career nodes.

---

## Entry Point (Thin)

`Program.cs` — menu: view tree, explore pathway, add node, find node, show path to node.

---

## Key Screens / Flows (from sketch)

1. **Doctor (root)** with branching nodes
2. **Tree structure** — circles = nodes, lines = parent-child links
3. **Min Node / Max Node** — find min/max in tree (possibly by ID or name)
4. **Path 1 node** — specific pathway highlighted
5. **Doctor info block** — node details panel

---

## Constraints & Edge Cases

- Empty tree: no root yet.
- Adding node under non-existent parent: error.
- Cycles: must not allow (tree, not graph).
- Finding node that doesn't exist: graceful message.

---

## Trade-offs Considered

| Approach | Gain | Give Up | Verdict |
|----------|------|---------|---------|
| General tree (unlimited children) | Flexible career hierarchy | Slightly more complex than binary | ✅ Chosen |
| Binary tree | Simpler (2 children max) | Too restrictive for career paths | Rejected |
| Graph | Supports multiple parents | Not a hierarchy, violates sketch | Rejected |

**Chosen:** General tree (node with children list). Matches sketch (Doctor branching to many paths).

---

## Approval Needed

Confirm: Should the tree support deleting nodes (and re-parenting children)? Is traversal order important for display?
