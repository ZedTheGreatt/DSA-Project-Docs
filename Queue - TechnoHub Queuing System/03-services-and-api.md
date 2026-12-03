# Queue system phase 3 — Services and API

**Goal:** Make intake and staff commands safe, FIFO-correct and recoverable through server-owned services and HTTP endpoints.

> This is Queue-system phase 3 of 5; the complete app is **whole-project Phase 2**. All files, interfaces and tests here are proposed; none are asserted to exist.
>
> Source baseline: merged revision `6b3d7d4`. Relative source links open local copies that may be behind it. From the docs repository root, use `git show 6b3d7d4:03-queue-technohub-queuing.md` and the corresponding command for each other linked source.

## Prerequisites and dependencies

- [Phase 1](01-data-structure.md) provides the tested ring; [phase 2](02-database-and-persistence.md) provides durable transactions, numbering and recovery.
- Agree on actual intake fields, staff/store permissions, business-day cutoff and timezone before declaring the relevant production flows complete. The decision log's defaults are proposals, not approvals.
- Confirm the single-server-process ownership boundary: `SemaphoreSlim` protects only that process. Do not run multiple instances or allow outside writers and assume these locks still enforce capacity/FIFO.
- The baseline names endpoints but does not fully define payloads, error envelopes, customer-safe store listing or a PROCESSING/DONE board query. Agree on those contracts before building their consumers.

## Proposed responsibilities and files

Paths are relative to the parent project workspace and are examples, not existing code.

- `Queue - TechnoHub Queuing System/TechnoHub.Queue/Services/StoreQueueCoordinator.cs`: owns each store's ring, per-store `SemaphoreSlim`, snapshots, ordered lock acquisition and recovery coordination.
- `.../TechnoHub.Queue/Services/IntakeService.cs`: validates distinct store requests, determines capacity while locked, persists one shared transaction and enqueues committed tickets.
- `.../TechnoHub.Queue/Services/TicketLifecycleService.cs`: server-derived take-next and conditional done/claim transitions with timestamps.
- Proposed `.../TechnoHub.Queue/Services/StaffAccessService.cs` and `.../TechnoHub.Queue/Data/StaffRepository.cs`: let authorized administrators manage persisted staff/store access under the eventual permission policy. The precise operations, account model and interface are not yet approved.
- `.../TechnoHub.Queue/Api/QueueEndpoints.cs`, `QueueDtos.cs`: request/response validation, authorization and error mapping. `Program.cs` wires services and routes; it should not contain the business algorithms.
- `.../TechnoHub.Queue.Tests/QueueServiceTests.cs` and `QueueApiTests.cs`: concurrency, error, authorization and route-contract tests.

**Dependency direction:** endpoint → service/coordinator → repositories and ring; the database is durable truth. Ring snapshots read under the same store lock, or from an atomically published immutable snapshot, so readers cannot observe an in-progress rebuild.

## Ordered implementation checklist

- [ ] Define DTOs together with the UI owner. Propose rejecting duplicate store IDs as invalid rather than issuing two tickets for one store; confirm this validation contract. Validate unknown/inactive stores and request data before writing.
- [ ] After an administrator creates a store, commit its database record and register/initialize its ring and lock in the running process; a restart must not be required. Use the same guarded initialization path when the first request races registration, and recover WAITING rows in sequence order rather than assuming the ring is empty. Normal intake must not bypass this guard: while initialization is incomplete, it must wait or return unavailable without writing.
- [ ] Propose a thread-safe per-store registry with one stable synchronization context per store ID: atomically obtain the shared context, serialize initialization/recovery using its lock, and publish the fully built ring only when ready. Never let competing first requests operate on different locks or rings. Initialize contexts before acquiring multiple store locks, then use the stable ID ordering below.
- [ ] If registration, initialization or recovery fails, treat the store as unavailable, not empty or full; reject its queue work until a guarded recovery succeeds. If the store record already committed, report that creation succeeded but the store is not ready; do not report a rollback or expose a partially initialized ring.
- [ ] Acquire all distinct selected store locks in one stable total order by store ID; track successfully acquired locks and release those in reverse order in `finally`, including when acquisition is cancelled. Use `WaitAsync`, never a C# `lock` held across `await`. Every mutation, including done/claim, uses its store lock.
- [ ] While holding the selected locks, check store availability, then partition stores into eligible and full. A proposed safe default is to reject the entire intake before writing if any selected store is unavailable; agree on that contract and never misreport unavailable as full. If all are full, return the full-store list with no transaction/reference/tickets. Otherwise, in one database transaction allocate numbers and persist one reference plus one WAITING ticket for **each eligible store only**.
- [ ] Commit before updating rings. Enqueue the committed tickets while their store locks remain held. If an update fails, rebuild **every store whose committed ring update may be incomplete**, including stores not yet updated; if any reload fails, make that store unavailable. Never claim an already committed transaction rolled back; resolve an unknown outcome before retrying.
- [ ] Implement take-next by peeking the server's oldest ring entry, not by trusting a browser-supplied ticket ID. Conditionally update that ticket for the same store from WAITING to PROCESSING, record the timestamp and commit; only then dequeue it. On zero updated rows, do not dequeue: rebuild and return a conflict.
- [ ] Implement PROCESSING → DONE and DONE → CLAIMED with store-aware conditional updates and stage timestamps. Repeated or skipped transitions must fail without changing the status or overwriting the original timestamp. Derive a ticket's store on the server and recheck the state under its lock.
- [ ] Map the source routes: `POST /api/transactions`, `GET /api/stores/{id}/queue`, `POST /api/stores/{id}/take-next`, `POST /api/tickets/{id}/done`, `POST /api/tickets/{id}/claim`, `GET/POST /api/admin/stores`, and `GET /api/admin/stores/{id}/summary`.
- [ ] Resolve the missing read contracts with the team. Options **proposed, not specified endpoints**: a customer-safe active-store listing such as `GET /api/stores`, and a store-authorized PROCESSING/DONE query such as `GET /api/stores/{id}/tickets?status=...`; an agreed alternative response shape is also possible. The intake listing must not exclude a selectable active store merely because it is full; the server decides capacity when the request is submitted.
- [ ] After role and permission decisions are approved, provide an administrator-only staff-access management mechanism, for example an interface for assigning or revoking staff access to a store through the proposed service/repository. Agree on its transport and commands rather than inventing fixed routes; enforce the current approved access policy on the server, including after an access change.
- [ ] Validate and authorize on the server; protect staff/admin operations even if the UI hides them. Use parameterized SQL, hashed passwords, appropriately configured cookies and antiforgery token/`X-CSRF` protection for non-GET requests. Exact role permissions remain open.
- [ ] Agree on HTTP/error-envelope details. For example, validation 400, missing resource 404, state/full conflict 409 and unauthorized 401/403 are **proposals**, not source-approved codes. Do not imply UI button disabling guarantees server-side idempotency.

**Why lock the whole operation?** Capacity check, durable write and ring update must represent one ordered operation per store. Stable ordering of multiple store locks prevents two requests selecting A/B in opposite orders from deadlocking.

## Failure cases and tests

Implement these planned tests using isolated stores/databases and synchronization barriers where needed.

- [ ] `PartialIntake_OneReferenceOnlyEligibleStores`: A has 50 waiting and B has 49. Submit A+B; assert one reference, one B ticket, A listed full, no A ticket and B now has 50.
- [ ] `AllFull_CreatesNothing`: A and B both have 50 WAITING; assert explicit all-full result and no transaction, reference, ticket or counter change.
- [ ] `LastSlot_TwoConcurrentIntakes_IssuesOne`: start with 49 waiting; race two single-store intakes. Exactly one fills slot 50; the other reports full without writing a transaction for that all-full request.
- [ ] `CreatedStore_IssuesTicketWithoutRestart`: create and commit a store while the server is running, then issue its first ticket; assert one persisted ticket and the same ticket in its ready ring without restarting.
- [ ] `ConcurrentFirstAccess_UsesOneStoreContext`: with a fixed test date and sufficient capacity, pause initialization after the new store commits, then race two normal intake requests. While paused, assert neither bypasses guarded initialization, commits a transaction/ticket, or accesses an unready ring; each waits or returns unavailable without writing. Release initialization and retry only requests confirmed unavailable with no write. Assert both successful intakes use the same published lock/ring, their tickets appear exactly once in sequence order, and sequence/daily numbers are distinct.
- [ ] `StoreInitializationFailure_IsUnavailableUntilRecovered`: inject a registration or recovery failure after the store record commits; assert the store exists but is unavailable, intake creates no transaction/ticket, and no empty fallback ring is used. A guarded successful recovery loads persisted WAITING rows before queue work resumes.
- [ ] `OppositeStoreOrders_DoNotDeadlock`: concurrently submit A+B and B+A; both complete within a bounded test timeout, with no capacity violation and one ticket per eligible store per successful request.
- [ ] `ConcurrentTakeNext_ReturnsDistinctOldestTickets`: with sequences 1, 2, 3, race two take-next commands; the returned tickets have sequences 1 and 2 in either caller order, and sequence 3 remains first WAITING.
- [ ] `ConditionalTransitions_RejectRepeatSkipAndWrongStore`: attempt done before processing, repeat done, claim twice and supply a mismatched store context; assert no extra transition or timestamp change. Also reject an actor denied access by the eventually approved permission policy.
- [ ] `DatabaseOrRingFailure_ReconcilesWithoutDuplicate`: inject pre-commit database failure, zero-row conditional update and post-commit ring failure separately. Assert no premature dequeue; committed state is rebuilt, or the store is unavailable if rebuild also fails.
- [ ] `MultiStorePostCommitFailure_ReconcilesEveryStore`: commit A and B tickets, then fail before B's ring update; assert each ring reflects its committed ticket exactly once or its store is unavailable if reload failed.
- [ ] `UnavailableStore_DoesNotMasqueradeAsFull`: under the proposed fail-closed contract, submit an unavailable A with an available B; assert an unavailable result, no new transaction or ticket, and no misleading A-full message.
- [ ] `Api_RejectsInvalidUnauthenticatedAndMissingCsrf`: exercise validation, a protected operation without authorization, and a state-changing cookie request without a valid token; assert rejection and no writes.
- [ ] `StaffAccessManagement_RequiresAuthorization`: with an approved policy fixture, assert that an authorized administrator can make an allowed staff/store access change, while unauthenticated users and actors denied that operation cannot change it; missing/invalid antiforgery tokens also leave access unchanged.
- [ ] `StaffAccessChange_EnforcedOnSubsequentRequests`: under an approved grant/revoke policy, grant a staff member access to a test store and verify the permitted operation succeeds; revoke it and verify the next protected operation is denied without mutation. Do not assume a specific role model before approval.

After the proposed projects/tests exist, from the parent project workspace run:

```powershell
dotnet test "Queue - TechnoHub Queuing System\TechnoHub.Queue.Tests\TechnoHub.Queue.Tests.csproj" --filter "FullyQualifiedName~QueueServiceTests|FullyQualifiedName~QueueApiTests"
```

Expected: all selected service/API tests pass. The command has not been run for this plan.

## Phase completion

- [ ] The planned tests pass, including runtime store registration, first-access races, unavailable-on-failure, staff-access authorization, capacity races, lock ordering, conditional transitions and recovery.
- [ ] A partial intake issues exactly one ticket for each eligible store under one reference; an all-full intake persists nothing.
- [ ] The team has approved endpoint payloads, read contracts, business-date policy and permissions; unresolved items are documented as blockers, not silently implemented defaults.
- [ ] Duplicate-submit/idempotency semantics are decided or explicitly documented as a limitation: two independently accepted submissions can otherwise create two transactions. Do not automatically retry an intake whose response was lost.
- [ ] Record actual commands/results and hand the agreed contracts to [phase 4](04-user-interface.md).

## References

- [Queue specification, consistency and API](../03-queue-technohub-queuing.md)
- [Whole-project build plan](../08-build-plan.md)
- [Open decisions](../09-decisions-log.md)
- [Shared architecture and security](../01-architecture.md)
