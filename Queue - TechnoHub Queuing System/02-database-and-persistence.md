# Queue system phase 2 — Database and persistence

**Goal:** Persist ticket history and numbering, then rebuild each waiting ring deterministically after a restart or failure.

> This is Queue-system phase 2 of 5; the entire Queue app is **whole-project Phase 2**. This is an implementation plan, not evidence that files or tests exist.
>
> Source baseline: merged revision `6b3d7d4`. Relative links open local source copies that may be behind it. From the docs repository root, inspect, for example, `git show 6b3d7d4:03-queue-technohub-queuing.md` and `git show 6b3d7d4:09-decisions-log.md`.

## Prerequisites and dependencies

- [Phase 1](01-data-structure.md) supplies a tested ring and ticket model; the shared scaffold supplies the app/test projects and SQLite configuration.
- **Business-day cutoff and timezone are still open** ([decision B5](../09-decisions-log.md)). Local midnight in Asia/Manila is only a proposed default. Use an injected business-date policy in tests; do not ship a hard-coded production policy as an approved decision.
- Staff permissions and intake fields remain open; persist the source fields without implying that all are mandatory or that a staff member has a particular role.
- The design below assumes one Queue server process owns the in-memory rings. A per-process lock cannot coordinate another server process or direct database writers; a multi-process deployment needs a different coordination design.

## Proposed responsibilities and files

Paths are relative to the parent project workspace; none are claimed to exist.

- `Queue - TechnoHub Queuing System/TechnoHub.Queue/Data/QueueSchema.sql`: tables, foreign keys and uniqueness constraints.
- `.../TechnoHub.Queue/Data/StoreRepository.cs`, `TransactionRepository.cs` and `TicketRepository.cs`: parameterized access to stores, shared references, tickets and conditional state updates.
- `.../TechnoHub.Queue/Services/QueueRecoveryService.cs`: read ordered WAITING rows, construct replacement rings, and report an unavailable store when recovery cannot be trusted.
- `.../TechnoHub.Queue.Tests/QueuePersistenceTests.cs`: use isolated temporary SQLite databases; never use real customer data.

The source model includes `stores(id, name, active)`, `transactions(id, reference, customer_name, contact, address, created_at)`, `tickets(id, transaction_id, store_id, sequence_no, ticket_date, daily_no, request_details, status, created_at, processing_at, done_at, claimed_at)` and `staff(id, account fields, store_id)`. Actual account fields depend on the unresolved access design.

## Ordered implementation checklist

- [ ] Create the schema with foreign keys, unique `(store_id, sequence_no)` and unique `(store_id, ticket_date, daily_no)`. Enforce unique transaction references; keep values parameterized.
- [ ] Configure each connection with `foreign_keys=ON` and `busy_timeout=5000`; enable WAL as described in the [build plan](../08-build-plan.md). Resolve the database path from the app content root; keep database files and secrets out of version control.
- [ ] Design allocation inside the **same database transaction** as transaction/ticket inserts. A proposed approach is a per-store durable last-sequence counter plus per-store/per-business-date daily counters, updated transactionally; if counters are introduced for an existing database, initialize them safely from persisted maxima. The source requires atomic allocation and uniqueness, not these particular extra tables.
- [ ] Never reset `sequence_no` at a date boundary. Reset `daily_no` to 1 for each store's new approved business date; use the source's `A-001` format without assuming an unapproved store-prefix mapping.
- [ ] For an intake with eligible stores, insert one transaction/reference and one WAITING ticket per eligible store. If any insert or allocation fails before commit, roll back the entire eligible set, including reference and counters. All-full intake creates no transaction, reference or ticket.
- [ ] On startup, load every store's WAITING tickets with `ORDER BY sequence_no`, build a new ring and atomically publish it only when complete. Load PROCESSING and DONE records separately; never insert them into the waiting ring.
- [ ] Expose ordered recovery independently of startup so the phase 3 coordinator can reuse it for stores created later. Runtime registration, guarded intake and unavailable-store handling belong to phase 3; phase 2 tests the recovery service directly.
- [ ] After a definite rollback or failed in-memory update, reload affected stores from SQLite under their store locks. If persisted WAITING rows exceed capacity, or rebuilding fails, mark the affected store unavailable until repaired; never silently truncate the queue or serve stale memory.
- [ ] Distinguish a failed write from a committed write followed by a memory failure. After a commit, reload/reconcile from SQLite; do not report that committed tickets were rolled back. If the outcome cannot be established, report an unknown outcome and reconcile before retrying.

**Why two numbers?** The durable sequence preserves FIFO across dates and restarts; the displayed daily number may repeat on another business date. An older WAITING ticket is not removed when the business date changes, and the display number alone is not a globally unique ticket identifier.

## Failure cases and tests

Implement these in `QueuePersistenceTests`; they are planned, not already passing.

- [ ] `Recovery_OrdersOnlyWaitingTicketsBySequence`: insert WAITING sequences 3 and 1 plus PROCESSING 2 and DONE 4; restart/rebuild and assert waiting order is 1, 3, with 2 and 4 available separately.
- [ ] `Allocation_IsPerStoreAndPerBusinessDate`: with an injected test date, issue two tickets for A and one for B; A receives daily 1, 2 and B daily 1. On a new injected date, A's daily number is 1 while its sequence continues increasing; an older waiting ticket stays ahead.
- [ ] `Constraints_RejectDuplicateStoreSequenceAndDailyNumber`: duplicate either unique key and assert the insert fails without corrupting existing tickets.
- [ ] `MultiStoreInsertFailure_RollsBackEligibleSetAndCounters`: force a failure after the first eligible store's insert; assert no transaction, tickets or consumed counter values from that attempt remain.
- [ ] `FailedRingUpdate_RebuildsFromCommittedDatabase`: commit a WAITING ticket, simulate an enqueue failure and assert a replacement ring contains that ticket once in sequence order.
- [ ] `RecoveryFailureOrMoreThan50Waiting_FailsClosed`: force a reload failure, then separately seed 51 WAITING rows for one store; assert that store is unavailable rather than truncated or served stale.
- [ ] `RecoveryService_ReconstructsPersistedWaitingInOrder`: seed a store's WAITING rows with sequences 3, 1 and 2 in that insertion order. Call the recovery service directly and assert its ring snapshot has sequences 1, 2, 3; no coordinator or intake service is required.
- [ ] `ForeignKeys_AreEnabledOnEachConnection`: insert a ticket referencing a missing store or transaction and assert rejection on newly opened connections.

After the project exists, run from the parent project workspace:

```powershell
dotnet test "Queue - TechnoHub Queuing System\TechnoHub.Queue.Tests\TechnoHub.Queue.Tests.csproj" --filter "FullyQualifiedName~QueuePersistenceTests"
```

Expected: these tests pass against isolated databases. The command has not been run for this plan.

## Phase completion

- [ ] Schema, allocation, restart recovery, rollback and failure-rebuild tests pass; uniqueness is enforced by SQLite as well as application logic.
- [ ] The team has recorded the actual business-day cutoff/timezone before enabling real daily numbering. Store-prefix mapping and formatting beyond the specified example are not assumed.
- [ ] Recovery never silently discards committed tickets, serves a stale ring or treats a displayed daily number as the ticket's unique identity.
- [ ] Record actual test evidence and provide repositories/recovery to [phase 3](03-services-and-api.md).

## References

- [Queue specification, data model and recovery](../03-queue-technohub-queuing.md)
- [Whole-project build plan](../08-build-plan.md)
- [Open decisions](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
