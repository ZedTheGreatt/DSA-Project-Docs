# Queue system phase 5 — Testing and demo

**Goal:** Verify and demonstrate the complete Queue flow, including its FIFO structure, persistence, capacity and failure behavior.

> This is Queue-system phase 5 of 5; the complete Queue app is **whole-project Phase 2**. Whole-project Phase 7 is later cross-system demo hardening. Every test and file below is proposed unless actual evidence is recorded.
>
> Source baseline: merged revision `6b3d7d4`. The relative links below open local copies that may be behind it. From the docs repository root, use `git show 6b3d7d4:03-queue-technohub-queuing.md`, and repeat the revision before each other source filename when inspecting the baseline.

## Prerequisites and dependencies

- Complete [phase 1: ring](01-data-structure.md), [phase 2: persistence](02-database-and-persistence.md), [phase 3: services/API](03-services-and-api.md) and [phase 4: UI](04-user-interface.md), including their own focused tests.
- The team must decide business-day cutoff/timezone, staff permissions, intake fields and the missing store/board read contracts before claiming those production flows are accepted. The decision log's suggested midnight/Asia-Manila policy is not an approved decision.
- Use an isolated test database and invented customers/stores. The service's in-memory ownership assumes a single server process; a test of one process is not proof of multi-process safety.

## Proposed responsibilities and files

Paths are relative to the parent project workspace; these are not assertions that the files exist.

- `Queue - TechnoHub Queuing System/TechnoHub.Queue.Tests/TicketRingTests.cs`: array invariants and FIFO boundaries.
- `.../TechnoHub.Queue.Tests/QueuePersistenceTests.cs`: numbering, transactions and restart/rebuild.
- `.../TechnoHub.Queue.Tests/QueueServiceTests.cs` and `QueueApiTests.cs`: race, state-transition, authorization and API cases.
- The team's selected browser-test location, if any: intake, staff, admin, accessibility and failure flows. The source does not select a browser-test framework.
- The future app README/handoff: actual setup, run/test commands, safe seed/reset instructions, limitations and evidence. Do not store real contacts, passwords or database files in version control.

## Ordered verification checklist

- [ ] Restore and build the actual solution/app and test projects; record SDK, commands and outcome. Run the focused suites from phases 1–3, then the whole Queue test project.
- [ ] Prepare two active demo stores and invented requests. Establish their existing WAITING, PROCESSING and DONE states without assuming a particular staff-permission or date policy.
- [ ] Exercise the customer-to-claim path and compare the browser state with persisted data at each transition.
- [ ] Exercise capacity, partial intake, all-full, wraparound, simultaneous take-next, failure recovery and restart using the cases below.
- [ ] Check authorization, antiforgery, keyboard access, small-screen layout and public-data privacy.
- [ ] Rehearse the demo once from a fresh start. Record actual commands, test outcomes, screenshots if useful, and unresolved limitations; do not claim a test passed merely because it appears in this plan.

## Specific end-to-end and failure tests

- [ ] **Full lifecycle:** submit a valid request for Store A; assert one reference and one A ticket, then WAITING → PROCESSING → DONE → CLAIMED. Each successful transition persists its stage timestamp; repeated done/claim and skipped states are rejected without a second change.
- [ ] **FIFO and store isolation:** issue A tickets with sequences 1, 2, 3 and a B ticket. Take two from A; assert 1 then 2 are served, A's 3 remains first, and B is unchanged. In a separate ring fixture of capacity 3, enqueue 101, 102, 103; remove 101; enqueue 104; assert remaining order 102, 103, 104.
- [ ] **Partial intake:** make active Store A full with 50 WAITING and leave active Store B with room. Confirm both remain selectable and submit A+B; assert one reference and one B ticket, A reported full, and no new A ticket. With both stores full and selectable, assert an explicit all-full result and no new reference, transaction, tickets or consumed numbers.
- [ ] **Waiting capacity only:** with 50 WAITING in A, another intake for only A is full. Take one to PROCESSING; assert A now has 49 WAITING and a new intake may fill the freed slot. PROCESSING/DONE/CLAIMED do not occupy the ring.
- [ ] **Concurrent requests:** with 49 WAITING, race two intakes for A; exactly one gets the final place. With two or more WAITING tickets, race two take-next requests; each receives a different one of the oldest two, regardless of which caller finishes first. Submit A+B and B+A concurrently and verify bounded completion without deadlock.
- [ ] **Runtime store initialization:** create a store while the server is running and issue its first ticket without restarting; assert its ring and database agree. Race two first accesses and assert one shared synchronization context and no lost/duplicate tickets. Inject registration/recovery failure after creation commits: the store remains unavailable and no intake is written until guarded recovery succeeds.
- [ ] **Restart and day boundary:** persist WAITING sequences 1 and 3 plus PROCESSING 2 and DONE 4; restart and assert WAITING order 1, 3, with processing/done still available outside the ring. Using an injected date policy, cross to a new business date: daily numbering restarts at 1 while durable sequence continues and older waiting tickets retain priority. Display business dates or an agreed equivalent so repeated daily numbers are distinguishable. Verify the actual cutoff/timezone only after the team approves it.
- [ ] **Save/rebuild failure:** force a pre-commit insert failure and assert the entire eligible intake rolls back. Separately force a ring failure after a multi-store commit but before every ring is updated; assert every potentially incomplete ring is rebuilt with its committed ticket once, or its store is unavailable if reload fails. Never assert that a committed write rolled back.
- [ ] **Security and UI:** unauthenticated or unauthorized direct staff/admin calls and missing/invalid antiforgery tokens are rejected without mutation; untrusted request text is rendered as text; public screens omit phone/address. Verify loading, empty, error, keyboard focus and narrow-screen states.
- [ ] **Staff-access management:** using the approved policy, an authorized administrator changes staff/store access and subsequent requests enforce the change. An unauthenticated or unauthorized actor, or a request with an invalid antiforgery token, cannot change access or mutate protected state.
- [ ] **Uncertain response:** drop an intake response after the server may have committed. The UI warns that the outcome is unknown and does not auto-retry; reconcile before a manual retry. Do not claim duplicate-submission idempotency unless separately designed and tested.

After the proposed test project exists, run from the parent project workspace:

```powershell
dotnet build "Queue - TechnoHub Queuing System\TechnoHub.Queue\TechnoHub.Queue.csproj"
dotnet test "Queue - TechnoHub Queuing System\TechnoHub.Queue.Tests\TechnoHub.Queue.Tests.csproj"
dotnet run --project "Queue - TechnoHub Queuing System\TechnoHub.Queue\TechnoHub.Queue.csproj"
```

Expected: build and tests succeed, then the app starts with its configured endpoint. The build plan proposes port 5002; verify actual configuration rather than assuming it. These commands have not been run for this plan. Record browser tool/steps and observations separately.

## Suggested demo sequence

1. Show the ring's `head`, `tail`, `count` and the capacity-3 wraparound example; explain why `count` distinguishes full from empty.
2. Submit a multi-store request with one full store. Show the common reference, issued ticket for the available store and full-store message.
3. Take the oldest ticket, mark it done and claimed; repeat a transition to show the conflict. Show the other store's waiting order is unchanged.
4. Restart and show that waiting order and processing/done records return from SQLite. Explain that displayed daily numbers can repeat on different business dates, while sequence preserves FIFO.
5. Summarize the single-process boundary, approved business-day policy and any unresolved limitations. Use screenshots as an offline fallback if the team prepares them.

## Phase completion and open questions

- [ ] Every applicable case above has recorded evidence; build, tests and the browser flow pass on the actual environment.
- [ ] Business-day cutoff/timezone, staff roles and access-management contract, intake fields and required board/store read contracts are agreed and documented. Store-prefix mapping and behavior beyond the illustrated `A-001` format should also be clarified if needed.
- [ ] The team has decided or documented duplicate-submit behavior, real-customer data retention and whether sales reporting is in scope. Cancellation, no-shows, reprioritization and transfers remain out of v1.
- [ ] Failures are honest: report any untested or blocked check, unknown write outcome or unsupported multi-process deployment instead of marking the phase complete.

## References

- [Queue specification and acceptance tests](../03-queue-technohub-queuing.md)
- [Whole-project build plan and QA checklist](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
