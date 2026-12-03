# Linked List — Phase 1: Data Structure

**Status:** Implementation plan, not existing code or tests. These are the five
phases for the Linked List system; the whole-project build plan calls the
entire system **Phase 5**.

**Goal:** Build and test the doubly linked slide list that editing,
publication, and navigation will use.

**Architecture:** A list owns its slide nodes and their links. A viewer or
editor owns its own cursor; a cursor identifies the current node, not the
current node of every user. Later phases rebuild a list from published rows
and publish a traversal of a separate draft.

## Prerequisites and dependencies

- Use the shared project setup from whole-project Phase 0: .NET 10, an
  independently runnable `MedicalCareer.Presentation` app, and its xUnit
  test project. The xUnit major is still a team decision.
- Application project paths below are **proposed** relative to the project
  root that contains `docs/`, not relative to this documentation folder.
  The application and test projects have not yet been created.
- No database, career seed, or user-interface decision is needed to exercise
  the list with invented test data.
- The medical reviewer, actual source/review dates, and demo careers remain
  open. PowerPoint import/export is outside the MVP.
- The exact ID representation is not decided. Tests can use distinct
  stand-in IDs `A`, `B`, and `C`; the implementation must preserve each
  slide's ID when its content or position changes.

## Proposed files and responsibilities

- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Domain/SlideNode.cs`:
  slide ID, title, body, source/review metadata, and read-only-to-consumers
  `Previous`/`Next` links.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Domain/SlideList.cs`:
  owns `Head`, `Tail`, `Count`, node membership, and all link mutations.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Domain/SlideCursor.cs`:
  per-viewer or per-preview current node and boundary-aware navigation.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation.Tests/SlideListTests.cs`
  and `SlideCursorTests.cs`: structure, edit, cursor, and invariant tests.

These names are implementation proposals, not claims about files that exist.
The browser-side navigation proposed in [Phase 4](04-user-interface.md) must
obey the same link and cursor rules; a JSON array alone does not demonstrate
linked-list navigation.

## Contract and ordered implementation checklist

1. [ ] Define an empty list as `Head = null`, `Tail = null`, and `Count = 0`.
       For a nonempty list, require `Head.Previous = null` and
       `Tail.Next = null`.
2. [ ] Make link setters private to list operations. Prevent a node already
       owned by a list, a node from another list, or a duplicate slide ID from
       being inserted as a new member. An internal owner marker can check
       membership of an already-known node in O(1), but it does not detect a
       different node with the same ID. Check ID uniqueness separately by a
       list scan or a consistently maintained ID index.
3. [ ] Write a failing test, then implement append and insert-after. A null
       anchor means insert at the head; an existing tail anchor appends.
       Update both neighboring links, the relevant endpoint, and `Count`.
4. [ ] Write deletion tests before implementing detach: connect the left and
       right neighbors, adjust head or tail as needed, decrement `Count`, and
       clear the removed node's links and membership.
5. [ ] Implement move-after without creating a new slide ID or changing
       `Count`. A null anchor moves to the head. As a proposed safe contract,
       moving after itself or to its existing position is a no-op. A move is
       not a deletion for cursor purposes: a cursor on that slide stays on it.
6. [ ] Give each player/preview a separate cursor. Next follows `Next`;
       Previous follows `Previous`; a missing neighbor leaves the cursor in
       place and reports a boundary. An empty cursor reports an empty list.
7. [ ] When a node is deleted from a list with an active cursor, its owner
       updates that cursor: use the removed node's former next node, otherwise
       its former previous node, otherwise null. If an implementation allows
       more than one cursor on a mutable list, it must update **each** affected
       cursor; do not leave a cursor pointing at a detached node.
8. [ ] After every mutation in the tests, traverse both ways and check the
       same IDs appear exactly once in reverse order, every adjacent pair
       links back to each other, and the number visited equals `Count`.
       Bound traversal by the expected count so a cycle fails instead of
       hanging the test.
9. [ ] Keep the displayed current position consistent after edits: for
       example, a cursor that stays on a moved node must show its new
       position. Recomputing the position after an edit may take O(n);
       following a known Next/Previous link remains O(1).

For known, verified nodes, the **link rewiring** for append with a tail,
insertion, removal, or movement is O(1), as is following a known Next or
Previous link. This is not automatically the total operation cost:

- Detecting a duplicate ID by scanning the list is O(n). A consistently
  maintained ID index can provide expected O(1) lookup and duplicate checks,
  at the cost of extra O(n) space and updates to the index on mutations;
  the index is a proposal, not an existing implementation.
- Finding an ID without an index, displaying the whole list, walking it for
  save, and recomputing a position are O(n). Resolving an ID or verifying
  membership before rewiring adds the cost of that check.
- Deleting a node with `k` affected cursors requires O(k) cursor updates.
  Finding those cursors can add a scan of all `c` active cursors, O(c),
  unless they are tracked by node.
- The list itself uses O(n) space. Claim a total O(1) mutation only when
  membership and uniqueness checks and any cursor work also meet that bound.

## Failure cases to handle

- Delete or move a missing/foreign node, insert a duplicate ID, or attach an
  already-owned node: reject without changing links or count.
- Navigate an empty list or beyond either end: report empty/boundary; never
  dereference null or wrap around.
- Delete the only node or the current node: update both endpoints and the
  affected cursor as specified above.
- Move head, middle, or tail: do not lose nodes, duplicate nodes, or change IDs.

## Tests and expected results

Write each test first, observe it fail for the missing behavior, implement the
smallest change, then rerun it. Suggested xUnit cases:

- Empty: forward/backward walks are `[]`, endpoints are null, count is `0`;
  Next and Previous report empty.
- Append `A`, `B`, `C`: forward is `[A,B,C]`, backward `[C,B,A]`, count `3`;
  `A.Previous` and `C.Next` are null.
- Starting with `[A,C]`, insert `B` after `A`: forward `[A,B,C]`, with
  `A.Next = B`, `B.Previous = A`, `B.Next = C`, and `C.Previous = B`.
  Insert at head and after tail in separate tests and verify both endpoints.
- Delete head, middle, tail, and the last remaining node in separate cases:
  expected IDs exclude only the removed slide; reverse traversal and count
  match; the removed node has null links.
- Move `A` after `C` in `[A,B,C]`: `[B,C,A]`, count `3`, same three IDs.
  Move `B` to the head of `[A,B,C]`: `[B,A,C]`. Self-move changes nothing.
- Two cursors on independent snapshots begin at `A`; advancing one gives
  `B` while the other stays at `A`. Previous at `A` and Next at `C` keep
  the same node and report a boundary.
- Delete the current middle node `B` in `[A,B,C]`: the editing cursor moves
  to `C`; deleting current tail `C` moves it to `A`; deleting `A` makes it
  null. Moving the current node instead keeps that node current.
- On one mutable `[A,B,C]` list, place two cursors on `B` and a third on `A`.
  Delete `B`: both affected cursors move to `C`, the third stays at `A`, and
  the list is `[A,C]` with count `2` and consistent links. Delete `C`: both
  move to `A`; delete `A`: all three become null and the list is empty.
- With current node `A` at `1/3` in `[A,B,C]`, move `A` after `C`: current
  remains `A` and its displayed position becomes `3/3`.
- Try a duplicate ID, a foreign node, and an already-owned node: each is
  rejected and the original traversal, endpoints, and count are unchanged.

After the proposed test project exists, from the project root run:

```powershell
dotnet test "Linked List - Medical Career Presentation System\MedicalCareer.Presentation.Tests\MedicalCareer.Presentation.Tests.csproj" --filter "FullyQualifiedName~SlideListTests|FullyQualifiedName~SlideCursorTests"
```

Expected: all selected tests pass. This is a proposed future command, not a
claim that the project or tests already exist.

## Phase completion criteria

- [ ] All listed structure and cursor tests pass, including invariant checks
      after each mutation.
- [ ] An editor can hand Phase 2 an ordered traversal with unchanged IDs.
- [ ] The list, not an array index or a database sort, supplies each
      navigation link.

## References

The links below point to local copies, which may be behind the authoritative
merged baseline `6b3d7d4`. From the `docs` repository root, inspect an exact
baseline file with `git show 6b3d7d4:<filename>`.

- [Linked List specification](../06-linked-list-medical-career-presentation.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
- Next: [Phase 2 — Database and Persistence](02-database-and-persistence.md)
