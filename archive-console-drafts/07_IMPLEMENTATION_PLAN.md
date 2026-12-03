# Implementation Plan — DSA 6 Systems

**Status:** Proposed (awaiting design doc approval)  
**Method:** One file at a time, per student's AGENTS.md  
**Build order:** Systems are independent; build one at a time

---

## Build Order (Recommended)

1. **Stack - Medical Career Information System** — simplest (LIFO, one actor pair). Good warm-up.
2. **Queue - TechnoHub Queuing System** — FIFO, similar complexity to stack.
3. **Linked List - Medical Career Presentation System** — CRUD on linked nodes.
4. **Array - Online TechnoHub System** — array + cart + payment logic.
5. **Tree - Medical Career Pathway System** — hierarchy, recursion for traversal.
6. **Graph - Gadget Supplier Finder** — most complex (edges, pathfinding).

*Reasoning:* Start with linear structures (stack, queue, linked list), move to hierarchical (tree), end with graph (most complex). Each builds confidence.

---

## Per-System File Template (C#)

Each system gets its own folder under the project root:

```
<System Folder>/
├── Program.cs              ← thin entry point, wires services
├── src/
│   ├── models/             ← data/state only (classes, records)
│   ├── services/           ← logic operating on models
│   └── utilities/          ← shared helpers (input validation, formatting)
```

**Dependency direction:** `Program.cs` → `services/` → `models/`; `utilities/` has no dependencies on services/models.

---

## Phase 1 — Scaffolding (per system)

1. Create folder.
2. Create `src/models/`, `src/services/`, `src/utilities/`.
3. Write model classes (no logic).
4. Write service classes (logic, no UI).
5. Write `Program.cs` (menu + wiring).
6. Test happy path + one edge case manually.

---

## Phase 2 — Review (per system)

- VISION reviews code for modularity, coupling, error handling.
- Verify no hardcoded secrets.
- Verify one implementer per file.

---

## Phase 3 — Integration

- Confirm all 6 folders compile/run independently.
- Confirm each demonstrates its DSA structure correctly.
- Update this plan with any changes.

---

## Who Does What (J.A.R.V.I.S. Team)

| Task | Agent |
|------|-------|
| Planning & design docs | J.A.R.V.I.S. |
| Implementation code | ULTRON |
| Architecture & code review | VISION |
| Project continuity, context | FRIDAY |
| File/folder creation, utilities | DUM-E & U |
| Browser/integrations (if needed later) | E.D.I.T.H. |

---

## Approval Needed

- Approve this build order? Or different sequence?
- Approve per-system file template?
- Once approved, we build System 1 first, one file at a time.
