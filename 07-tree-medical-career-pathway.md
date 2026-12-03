# System 6 — Medical Career Pathway System (Tree)

**Folder:** `Tree - Medical Career Pathway System/`
**Data structure:** Custom N-ary rooted tree (`CareerNode`)
**Original sketch:** `references/06-tree-medical-career-pathway.jpg`
**Status:** Spec drafted from docx (2 Dec 2026); no code yet

---

## 1. Purpose and scope

Users explore a branching career hierarchy and view the ordered path and details for a selected node.

**In scope:** expandable tree view, node details, selected-path summary, admin node editor with structure validation.
**Proposed interpretation:** a general N-ary rooted tree with **at least 7 nodes** in the demo tree.
**Educational only.** Paths are illustrative, not a verified licensing/admissions guarantee. Use clearly labelled placeholders until content is verified; store source + review date per node.
**Out of scope:** multiple valid paths to one node and cross-links (graph features; different model).

## 2. Roles and workflow

| Role | Steps |
|------|-------|
| User | Open pathway → expand node → inspect description or pick a branch → view ordered root-to-node path → return to explore alternatives |
| Administrator | Add/edit nodes, set parents, maintain sourced descriptions. Disconnected or circular structures blocked |

## 3. Data structure — N-ary rooted tree

**Fields:** `CareerNode {id, title, description, parent, children}` + `root` reference.

**Invariants**
- Exactly **one root**. Every other node has exactly one parent.
- A connected tree with n nodes has n−1 parent-child edges.
- No node is its own parent or the parent of its ancestor.

| Operation | Time |
|-----------|------|
| Add child (parent already located) | O(1) |
| Find by ID with DFS/BFS; full traversal | O(n) |
| List children | O(children) |
| Root-to-node path (follow parents, then reverse) | O(h) |

Use **iterative DFS** to avoid deep recursion. Build + validate the whole tree in O(n) with an ID lookup.

**Validation on load:** reject duplicate IDs → require exactly one root → require each parent to exist and differ from the node itself → traverse from root rejecting repeated visits → require visited count == row count.

**Admin edit rules:** no self-parent, no adopting a descendant as parent, no moving the root under another node. Block deletion of a node with children until they are moved or removed. Validate the resulting tree before publishing.

## 4. Data model (SQLite)

| Table | Columns |
|-------|---------|
| career_nodes | id, parent_id (nullable, references career_nodes.id), title, description, display_order, source_title, source_url, last_reviewed, active |

Load in display order, connect nodes, validate, then serve. Persist edits in a transaction; refresh the in-memory tree.

## 5. API and screens

| Method + path | Purpose |
|---------------|---------|
| `GET /api/pathway` | Tree or flat list with parent IDs |
| `GET /api/pathway/nodes/{id}` | Node detail |
| `GET /api/pathway/nodes/{id}/path` | Ordered root-to-node entries |
| `POST, PUT, DELETE /api/admin/pathway/nodes[/{id}]` | Admin edits, validated server-side |

Screens: tree overview, node detail, selected path summary, admin node editor. Responsive list fallback for small screens + keyboard navigation.

## 6. Pseudocode summary

```
LoadTree(records):
    nodes = ID lookup; reject duplicate IDs
    require exactly one root
    for each non-root: require valid parent != self; attach
    traverse from root; reject repeated visit
    require visited count == record count
    return valid tree or INVALID_TREE

GetPath(node):
    path = empty
    while node exists: append node; node = node.parent
    return reverse(path)

SaveNodeChange(actor, change):
    if actor cannot edit → FORBIDDEN
    if deleting node with children → HAS_CHILDREN
    apply change to a copy; check target IDs
    candidateTree = LoadTree(candidate records)
    if invalid → INVALID_TREE
    if commit fails → SAVE_ERROR
    refresh explorer; return confirmation
```

**Worked example (7 nodes, illustrative labels):**

```
Medical Careers
├── Doctor
│   ├── General Practice
│   └── Specialties
├── Nursing
└── Allied Health
    └── Diagnostics
```

Selecting Diagnostics returns **Medical Careers → Allied Health → Diagnostics**. Deleting Allied Health with Diagnostics attached is rejected; moving a node under its own descendant is rejected.

## 7. Acceptance tests

| Area | Test | Expected |
|------|------|----------|
| Shape | Root-only, 7-node, many siblings, leaf nodes | Loads and renders |
| Integrity | Missing parent, duplicate ID, disconnected data, self-parent, descendant-parent cycle | Rejected |
| Search | DFS/BFS for existing node | Found |
| Path | Select deep node | Ordered root → destination |
| Deletion | Delete node with children | Follows chosen policy (block) |
| Persistence | Restart | Same hierarchy and order |

## 8. Build steps

1. Implement parent/child links, integrity validation, path retrieval.
2. Seed 7 connected nodes.
3. Build explorer + node detail + path summary.
4. Admin node editor with server-side validation.

## 9. Open decisions

Career categories and pathway content; who reviews/approves; whether viewers can save a selected path (not in v1 default).
Confirmed in docx: 7-node minimum applies to whole demo tree; deleting a node with children is blocked.
