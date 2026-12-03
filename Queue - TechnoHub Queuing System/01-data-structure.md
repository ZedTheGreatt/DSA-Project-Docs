# Queue system phase 1 — Circular data structure

**Goal:** Build and test the array-backed FIFO ring that represents one store's waiting line.

> These are **Queue-system phases 1–5**, not the whole-project phases. The complete Queue app belongs to **whole-project Phase 2** in the [build plan](../08-build-plan.md). This file describes proposed work, not existing implementation or passing tests.
>
> Source baseline: merged revision `6b3d7d4`. The relative source links below open local copies, which may be behind that revision. From the docs repository root, use `git show 6b3d7d4:03-queue-technohub-queuing.md` to inspect the authoritative Queue specification without changing the checkout.

## Prerequisites and dependencies

- Read the [Queue specification, sections 1–3 and 8](../03-queue-technohub-queuing.md), plus the [shared architecture](../01-architecture.md).
- The scaffold and shared conventions from whole-project Phase 0 and the Array pattern in Phase 1 are prerequisites for integration. If not yet available, the ring can still be designed and unit-tested in isolation after the Queue app/test projects are created.
- Use the approved production limit of **50 WAITING tickets per store**. A smaller capacity is useful only as a test fixture. PROCESSING, DONE and CLAIMED tickets do not occupy waiting slots.
- The Queue application folder was empty when these plans were written. Paths below are **proposed**, relative to the parent project workspace, not to this `docs/` folder.

## Proposed responsibilities and interfaces

- `Queue - TechnoHub Queuing System/TechnoHub.Queue/Domain/Ticket.cs`: ticket identity, store, durable sequence, business date, daily number and status data. Prefer immutable ticket data so a status change cannot silently mutate an entry still in the ring.
- `Queue - TechnoHub Queuing System/TechnoHub.Queue/Domain/TicketRing.cs`: one ring's array and operations. It does not perform SQL, authorization or lifecycle transitions.
- `Queue - TechnoHub Queuing System/TechnoHub.Queue.Tests/TicketRingTests.cs`: isolated xUnit tests. The xUnit major remains a team choice.
- Proposed interface: `TicketRing(int capacity)`, `Count`, `Capacity`, `TryEnqueue(Ticket ticket)`, `TryPeek(out Ticket? ticket)`, `TryDequeue(out Ticket? ticket)` and `Snapshot()`. `Try` returns `false` for full/empty respectively; reject null or non-WAITING entries explicitly rather than treating them as full. The service in phase 3 owns the ring for each store and coordinates synchronization.

**Why a ring?** `head` identifies the oldest WAITING ticket, `tail` the next free slot, and `count` distinguishes full from empty when `head == tail`. Advancing an index modulo capacity reuses freed array slots without shifting all tickets. Enqueue, dequeue, peek and count are O(1); a FIFO snapshot is O(n).

## Ordered implementation checklist

- [ ] Create the Queue app and test projects according to the shared scaffold; reference the app from the test project. Confirm the source and test paths before creating them.
- [ ] Define ticket data and WAITING status; do not embed database or HTTP behavior in the model.
- [ ] Write failing tests for construction, empty operations, FIFO, full capacity and wraparound.
- [ ] Implement `Ticket?[] slots`, `head`, `tail`, `count` and capacity; reject a nonpositive capacity. Maintain `0 <= count <= capacity` and `tail == (head + count) % capacity`.
- [ ] Enqueue at `tail` only when not full; dequeue at `head`, clear the removed slot, then advance the index. Peek must not mutate state.
- [ ] Return a snapshot in FIFO order without exposing the mutable backing array. Instantiate separate rings for separate stores.
- [ ] Run the focused tests; refactor only while retaining the same observable behavior.

## Failure cases and tests

These are **tests to implement**, not results already obtained.

- [ ] `EmptyRing_PeekAndDequeueReturnFalse`: a new ring returns no ticket, keeps `Count == 0`, and does not move its indexes.
- [ ] `Ring_PreservesFifoAfterWraparound`: capacity 3; enqueue 101, 102, 103; dequeue 101; enqueue 104; snapshot and subsequent dequeues are exactly 102, 103, 104.
- [ ] `FullRing_RejectsAnotherTicketWithoutMutation`: fill capacity 3, attempt a fourth enqueue, and assert `false`, unchanged count and unchanged FIFO snapshot. Repeat at capacity 50: ticket 51 is rejected.
- [ ] `PeekAndSnapshot_DoNotChangeRing`: repeated peek and modifying a caller-owned snapshot cannot change count, head ticket or later dequeue order.
- [ ] `InvalidCapacityOrNonWaitingTicket_IsRejected`: zero/negative capacity and invalid ticket inputs fail explicitly; the ring remains unchanged.
- [ ] `SeparateStoreRings_DoNotInterfere`: mutate Store A's ring and assert Store B's count and sequence are unchanged.

After the proposed test project exists, from the **parent project workspace** run:

```powershell
dotnet test "Queue - TechnoHub Queuing System\TechnoHub.Queue.Tests\TechnoHub.Queue.Tests.csproj" --filter "FullyQualifiedName~TicketRingTests"
```

Expected: the named tests pass. This command has not been run for this plan.

## Phase completion

- [ ] All listed ring tests pass and cover empty, full, wraparound, FIFO, invalid input and store isolation.
- [ ] The implementation has no SQL/HTTP dependency and contains WAITING tickets only.
- [ ] No arbitrary removal or cancellation is added: cancellation is out of v1, even though the source discusses its theoretical complexity.
- [ ] Record actual test commands and results, then hand the ring to [phase 2](02-database-and-persistence.md) and [phase 3](03-services-and-api.md). In production, only the service may remove a ticket after its database transition commits.

## References

- [Queue specification](../03-queue-technohub-queuing.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
