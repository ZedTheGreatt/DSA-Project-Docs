# Tree implementation phase 01 — Data structure

> **Planning, not implementation:** The files, interfaces, commands, and tests below are proposed. They do not claim that application code or tests already exist.
>
> These five Tree-specific phases subdivide **whole-project Phase 6 — Tree**. Their numbers do not refer to whole-project Phases 1–5. Final rehearsal also supports whole-project Phase 7.
>
> **Source baseline:** This plan follows merged revision `6b3d7d4`. Relative source links open the local working copies, which may be older. From the `docs` repository, inspect the baseline with, for example, `git show 6b3d7d4:07-tree-medical-career-pathway.md`.

## Goal

Build a custom, validated N-ary rooted tree that supports ordered children, iterative lookup and traversal, and an ordered root-to-node path. The structure—not a database query alone—must drive the pathway feature.

## Prerequisites and dependencies

- Whole-project setup and the shared .NET 10/ASP.NET Core, SQLite, vanilla JavaScript, cookie-authentication, and xUnit baseline are described in the [architecture](../01-architecture.md) and [build plan](../08-build-plan.md). Choose the xUnit major version before creating tests; that choice is still open.
- The overall build plan puts the Stack career schema/content work before Tree. Coordinate reusable source material and schema concepts, but do **not** assume that the medical apps share a database. One shared source list is still a proposed decision.
- Work initially with records in memory; Phase 02 supplies persisted records. The proposed implementation projects live under `PROJECT_ROOT/Tree - Medical Career Pathway System/`, where `PROJECT_ROOT` is the parent of `docs/`. They are **not** inside this documentation folder; future code repository boundaries remain undecided.

## Proposed responsibilities and interfaces

- `MedicalCareer.Pathway/Domain/CareerNodeRecord.cs`: flat input fields including `id`, nullable `parentId`, title, description, order, source fields, review date, and `active`.
- `MedicalCareer.Pathway/Domain/CareerNode.cs`: one node's content, one parent reference, and an ordered, externally read-only children collection.
- `MedicalCareer.Pathway/Domain/CareerTree.cs`: root, build/validation, iterative depth-first traversal and lookup, and path retrieval. A proposed `Build(records)` returns either a complete tree or `INVALID_TREE` with a useful reason; `FindById(id)` reports missing IDs; `GetPath(id)` returns root-first nodes or a missing-ID result.
- `MedicalCareer.Pathway.Tests/Domain/CareerTreeTests.cs`: proposed xUnit tests against these behaviors. Exact C# signatures are implementation proposals, not existing APIs.

The builder may use an ID dictionary to connect records in O(n). Published trees are snapshots: build a new candidate rather than mutating a tree currently being read. The application can expose read-only node data rather than writable parent/children references.

## Ordered implementation checklist

1. [ ] Define the node/record representation. Each node has an ID, at most one parent, and any number of children; there are no cross-links or multiple parents.
2. [ ] Write a failing test for a single root, then implement `Build`: reject duplicate IDs, require exactly one null-parent root, require every other parent to exist, and reject self-parenting.
3. [ ] Attach each non-root node to its parent. Preserve input order **only if** records are already ordered by `display_order, id`; otherwise sort them first. Thus siblings have deterministic order even when `display_order` ties.
4. [ ] Traverse from the root with an explicit stack and a visited-ID set. Reject a repeated visit and reject any records not reached. A detached cycle may be reported as unreachable; it must still be invalid and must not cause an infinite loop.
5. [ ] Implement iterative DFS lookup and full traversal. Follow parent references iteratively for a path, then reverse it so the result runs from root to destination.
6. [ ] Cover proposed candidate edits using copies of records: reject moving the root under a node, moving a node under its descendant, a nonexistent parent, and deleting a node with children. Rebuild and validate the **entire** candidate before it can be published. Deleting the only root is invalid because it leaves no root.
7. [ ] Run the new unit tests and record the actual commands/results when the projects exist. Do not claim these proposed tests have already run.

**Why this boundary:** The tree owns shape and path rules; SQLite and HTTP should not each implement a competing version. Finding by iterative DFS and full traversal are O(n). **Once the target node is located**, following parents and reversing the path takes O(h); lookup by ID followed by path reconstruction takes O(n+h) without a retained lookup index. An ID dictionary used only during building does not accelerate later lookups. Appending to an already located parent's list is amortized O(1), but a safe edit still requires candidate validation. Building from already ordered records is O(n); any required sorting is extra, normally O(n log n).

## Failure cases to handle

- Empty input, multiple roots, duplicate IDs, missing parent, self-parent, a detached cycle, repeated traversal visits, or an unreachable record: reject the whole tree; never return a partially attached tree.
- A missing selected ID: return a clear not-found result, not a fabricated path.
- Delete a parent with children, reparent the root, or reparent beneath a descendant: reject without changing the previous snapshot.
- Very deep trees: avoid recursive construction, traversal, and path reconstruction so depth does not exhaust the call stack.

## Proposed focused tests and expected results

Use a test-only, illustrative fixture: `1 Medical Careers` is root; its children are `2 Doctor`, `5 Nursing`, `6 Allied Health`; Doctor has `3 General Practice` and `4 Specialties`; Allied Health has `7 Diagnostics`. IDs are fixture identifiers, not established medical claims.

- Single root `[1]`: builds successfully; path to `1` is `[1]`; it has no children.
- Seven-node fixture: iterative traversal visits each ID once; path to `7` is `[1, 6, 7]`; unknown ID `99` is not found.
- Add siblings with IDs `8` and `9`, equal display orders and the same parent: child order uses ascending ID for that tie, independent of input order after sorting.
- Duplicate ID, no root, two roots, `2 → missing 99`, `2 → 2`, and detached cycle `1 → null, 2 → 3, 3 → 2`: each produces `INVALID_TREE`; no traversal hangs.
- If a malformed internal graph is made available to the validator by a test fixture, a repeated visit is rejected rather than emitted twice.
- Delete `6` while `7` is its child: `HAS_CHILDREN`; move `6` under `7` or move root `1` under `2`: `INVALID_TREE`; in all three cases the original `[1, 6, 7]` path remains unchanged.
- Build a 10,000-node chain and retrieve its last path: 10,000 IDs, first `1`, last `10000`, without recursive stack overflow.

## Phase completion criteria

- [ ] Valid trees build deterministically; invalid shapes never publish.
- [ ] Proposed unit tests pass, including a deep chain, ordered ties, and unchanged state after rejected edits.
- [ ] The team can explain the one-root, one-parent, n−1-edge, no-cycle, and reachability invariants, including O(h) path reconstruction after lookup and O(n+h) for DFS lookup plus path.
- [ ] Phase 02 can consume the builder without giving persistence control over the node links.

## References and next phase

- [Tree system specification](../07-tree-medical-career-pathway.md)
- [Shared architecture](../01-architecture.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- Next: [02 — Database and persistence](02-database-and-persistence.md)
