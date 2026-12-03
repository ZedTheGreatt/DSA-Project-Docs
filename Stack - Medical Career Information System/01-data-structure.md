# Stack Phase 1 — Data Structure Implementation Plan

**Goal:** Build and test the array-backed stack that records a session's confirmed information, before connecting it to a database or web interface.

**Architecture:** An immutable `SummaryItem` is stored in a fixed array; the `top` index identifies the newest item. A small ID index supports duplicate checks, but the array—not `Stack<T>`—remains the LIFO structure. Session ownership and locking belong to a later service, not to this class.

**Tech stack:** Proposed C# / .NET 10 and xUnit. The xUnit major remains an open project decision.

> **Reading convention:** These five Stack phases are subdivisions of **whole-project Phase 4 — Stack**, not whole-project Phases 1–5. This is a plan: the proposed files, commands, interfaces, and tests below are not evidence that code exists or tests pass. Code paths are relative to the project workspace root, the parent of `docs/`; the application repository boundary is still open.
>
> The linked local source documents may be behind merged baseline `6b3d7d4`. From the `docs/` repository root, use `git show 6b3d7d4:05-stack-medical-career-information.md` and repeat the revision for each other source when checking the authoritative baseline.

## Prerequisites and boundaries

- The approved Stack rules are capacity **20**, duplicate OK rejected, and only OK pushes; Next is navigation.
- Set up the proposed `MedicalCareer.Info` and `MedicalCareer.Info.Tests` projects in the agreed solution, scaffolding it if needed, when the repository location and xUnit major are settled. Do not treat the documentation folder as the application project.
- This phase does not make the stack durable. Unsaved per-session state may disappear when the server restarts.

## Proposed responsibilities and interfaces

- `Stack - Medical Career Information System/MedicalCareer.Info/Domain/SummaryItem.cs`: immutable record with `long ItemId`, `string TitleSnapshot`, and `string BodySnapshot`. These are examples of concrete types/names, not new approved domain decisions.
- `Stack - Medical Career Information System/MedicalCareer.Info/Domain/SummaryStack.cs`: fixed 20-slot nullable array, `top = -1`, and an auxiliary set of selected IDs. Unused/popped slots are `null`; the set and occupied slots must agree.
- `Stack - Medical Career Information System/MedicalCareer.Info.Tests/Domain/SummaryStackTests.cs`: focused xUnit tests of the public behavior.

Suggested surface, to keep later phases consistent:

```text
public enum PushResult { Added, Duplicate, Full }
public sealed record SummaryItem(long ItemId, string TitleSnapshot, string BodySnapshot);

// SummaryStack
public const int Capacity = 20;
public int Count { get; }
public PushResult TryPush(SummaryItem item);
public bool TryPop(out SummaryItem? removed);
public bool TryPeek(out SummaryItem? item);
public SummaryItem[] SnapshotBottomToTop();
public void Clear();
```

`SnapshotBottomToTop` returns a new array of immutable records. `TryPop` and `TryPeek` return `false` with a null output when empty. Check the ID set before capacity: a duplicate in a full stack is still `Duplicate`. With the set, duplicate-aware push and pop are **O(1) on average**, not a worst-case guarantee for hashing; peek is O(1), display/clear O(n), and space O(K), with K = 20.

## Ordered implementation checklist

- [ ] Agree on the proposed interface and project location; create or reference the app and test projects without changing unrelated systems.
- [ ] Write failing tests for a new stack, its first two pushes, peek, pop, and confirmation-order snapshot. Run the focused tests and confirm they fail for the intended missing behavior.
- [ ] Implement the array, `top`, count, and immutable item; implement push, peek, pop, and an independent snapshot. Re-run those tests.
- [ ] Write failing duplicate and capacity tests, including a duplicate when full and re-adding an item after pop. Add the ID set and keep it synchronized with each successful mutation.
- [ ] Write failing clear/reuse tests. On pop or clear, release occupied references and remove the corresponding IDs; do not resize the array or overwrite an earlier entry.
- [ ] Run the complete Stack test project. Inspect that no UI, SQLite, global session, or framework stack substitutes for the custom array.

## Failure cases and focused tests

These are **planned** xUnit cases; `A`, `B`, and `C` below have different IDs and synthetic text.

1. **New/empty:** count is 0, snapshot is `[]`, and peek/pop each return `false` with `null`; the state remains empty.
2. **LIFO and order:** push A then B: both return `Added`, snapshot is `[A, B]`, peek is B; pop returns B and snapshot becomes `[A]`.
3. **Duplicate:** push A twice: results are `Added`, then `Duplicate`; count stays 1. Pop A, then push A again: `Added`, count 1.
4. **Full:** push 20 distinct IDs successfully, then push distinct C: `Full`; count remains 20 and all 20 original items remain in their original order. Pushing an already selected ID at full returns `Duplicate`, also unchanged.
5. **Clear and reuse:** after pushing A and B, clear yields count 0 and empty snapshot; A can be added again. Clear on empty is safe.
6. **Snapshot isolation:** retain `[A, B]`, then pop B and push C; the retained array stays `[A, B]`, while a new snapshot is `[A, C]`. Replacing an element in the returned array must not alter the stack.
7. **Separate instances:** push A into stack 1 and B into stack 2; popping stack 1 leaves stack 2 as `[B]`. Request-level concurrency is tested in [Stack Phase 3](03-services-and-api.md), not by pretending this class is thread-safe.

From the project workspace root, the intended command after scaffolding is:

```powershell
dotnet test "Stack - Medical Career Information System/MedicalCareer.Info.Tests/MedicalCareer.Info.Tests.csproj"
```

Expected after implementation: all selected tests pass; this command has **not** been run for this plan.

## Completion criteria

- [ ] The array and `top` invariant hold through every operation; capacity and duplicate failures leave the stack unchanged.
- [ ] Tests above pass, including empty/full boundaries, independent snapshots, and separate instances.
- [ ] The handoff to [Stack Phase 2](02-database-and-persistence.md) includes the actual types and test command if they differ from this proposal.

## References

- [Stack system specification](../05-stack-medical-career-information.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
