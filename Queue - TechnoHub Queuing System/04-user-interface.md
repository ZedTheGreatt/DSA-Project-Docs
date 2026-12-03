# Queue system phase 4 — User interface

**Goal:** Let customers obtain tickets and authorized staff manage each store's queue using the agreed server contracts.

> This is Queue-system phase 4 of 5; the complete app is **whole-project Phase 2**. Screens, files and tests below are proposed work, not existing implementation.
>
> Source baseline: merged revision `6b3d7d4`. Relative links open local source copies that may be behind it; from the docs repository root use, for example, `git show 6b3d7d4:03-queue-technohub-queuing.md`.

## Prerequisites and dependencies

- [Phase 3](03-services-and-api.md) provides the intake, queue and lifecycle contracts, antiforgery flow and server-side authorization.
- The source does **not** define a customer-safe store-list endpoint or a PROCESSING/DONE list endpoint. Agree on those read contracts before implementing the intake selector and status lanes; do not assume the admin-only store endpoint is public.
- Intake fields, staff permissions and the business-day cutoff/timezone are open. Avoid presenting proposed defaults as final requirements. Phase 2's date policy must be decided for a real deployment.
- Use the shared HTML/CSS/vanilla JavaScript and Fetch conventions; do not introduce a frontend framework merely for this plan.

## Proposed responsibilities and files

Paths are relative to the parent project workspace and are not claimed to exist.

- `Queue - TechnoHub Queuing System/TechnoHub.Queue/wwwroot/index.html` and `intake.js`: intake fields, store selection, submission and receipt.
- `.../wwwroot/queue.html` and `queue.js`: store's ordered WAITING board, processing/done lanes, take-next, done and claim actions according to the agreed read and permission contracts.
- `.../wwwroot/admin.html` and `admin.js`: authorized store configuration, counts and proposed staff-access management controls after the access policy is agreed; no unapproved sales features.
- `.../wwwroot/styles.css` and `api.js`: accessible layout, shared Fetch/error handling and the agreed antiforgery token/header flow. Use existing shared assets instead where already available.
- Browser checks belong in the existing agreed test setup; no browser-test framework has been selected in the source.

**Data flow:** form/action → shared request helper → server validation/authorization → authoritative response → render or refresh. A button is not the source of truth for ticket state.

## Ordered implementation checklist

- [ ] Agree on labels, required intake fields and payloads with the service owner. Render selectable active stores according to the agreed customer-safe read contract, including full active stores: do not hide or disable one merely because it is full. A capacity indicator, if available, is informational; the server determines eligibility at submission and reports full/partial/all-full results.
- [ ] Build multi-store selection with one request detail per selected store as supported by the agreed contract. Show validation near the affected input and prevent a second click while the request is in flight.
- [ ] Render the server result: one shared reference, each issued store ticket, and a clear list of stores that were full. If every store is full, show that no reference or ticket was issued; do not display a fake receipt.
- [ ] Build the store board from the server's FIFO WAITING snapshot. Provide take-next without sending a chosen ticket ID, and render PROCESSING/DONE information using the agreed protected read contract.
- [ ] Show the business date alongside the unchanged ticket number on receipts and staff boards, or agree on an equivalent disambiguator: an older waiting ticket can coexist with a newer ticket bearing the same daily number.
- [ ] Show only permitted staff actions; after take-next, done or claim, refresh from authoritative data. Handle a conflict by explaining that the state changed and refreshing instead of applying an optimistic transition.
- [ ] Build the authorized admin store list/configuration and queue-count summary against the specified admin routes. Do not expose an admin control as a substitute for server authorization.
- [ ] If store creation commits but runtime initialization fails, show that the store was created but is unavailable; do not present it as a rolled-back creation or accept queue actions until the server reports it ready.
- [ ] Once staff roles, permissions and the management contract are agreed, add a proposed admin interface to manage staff/store access, such as assigning or revoking access. Send changes through the authorized server mechanism; do not assume fixed routes or an approved role model.
- [ ] Provide loading, empty, full, invalid-input, network-error, unavailable-store and success states. If an intake response is lost after submission, explain the outcome may be unknown; do not automatically resubmit or promise it failed.
- [ ] Render customer-entered values as text, never as executable HTML. Do not display contact numbers or addresses on public screens; use invented data in demonstrations.
- [ ] Associate inputs with labels, expose errors/status changes accessibly, support keyboard-only use and check narrow-screen layouts. Send the antiforgery token as agreed on every non-GET request.

**Why refresh after a command?** Another staff action may have changed the ticket first. A refreshed server result avoids showing a state that was never committed.

## Failure cases and tests

These browser/integration checks are planned; do not mark them passed until actually run.

- [ ] `PartialIntake_ShowsReceiptAndFullStores`: A is active/full and B is active/has room; assert both are selectable, submit both, then assert one reference, B's ticket, an A-full message and no A ticket.
- [ ] `AllFull_ShowsNoReceipt`: fill both active stores, confirm both remain selectable, then submit and assert a clear all-full message with no reference or ticket displayed.
- [ ] `CreatedStore_InitializationFailureShowsUnavailable`: simulate a committed store creation followed by setup failure; assert the admin sees that the store exists but is unavailable and queue actions do not proceed.
- [ ] `TakeNext_UsesOldestAndRefreshes`: with A's waiting tickets 1 then 2, trigger take-next; assert 1 moves to processing, 2 is next, and no client-selected ticket ID is sent.
- [ ] `StaleAction_ShowsConflict`: open two staff views; perform the same transition in both. The second reports the conflict and refreshes without pretending it succeeded.
- [ ] `RepeatedDailyNumber_IsDisambiguated`: show two tickets from the same store with the same displayed number on different business dates; both remain distinguishable and retain their separate FIFO positions.
- [ ] `NetworkFailure_DoesNotAutoRetryIntake`: drop the response after submission; assert an unknown-outcome message and no automatic second POST. A disabled button alone does not provide durable duplicate protection.
- [ ] `UntrustedText_RendersAsText`: submit request details containing `<script>alert(1)</script>`; assert the text is visible as text where permitted and no script executes. Public screens show neither phone nor address.
- [ ] `KeyboardAndNarrowScreen_KeepFlowUsable`: complete intake and a permitted staff action with keyboard only, visible focus and associated labels; repeat at a narrow viewport without inaccessible controls.
- [ ] `UnauthorizedDirectRequest_IsRejected`: bypass hidden buttons and call a protected action; the server rejects it and state stays unchanged.
- [ ] `StaffAccessControls_FollowApprovedPermissions`: under an approved policy fixture, an authorized administrator can perform an allowed access change; an unauthenticated or unauthorized user cannot perform it through the UI or by direct request, and the stored access remains unchanged.

Run the team's chosen browser checks after the app exists, and record the exact tool, command or manual steps and observed results. No browser framework, command or passing result is assumed by this plan.

## Phase completion

- [ ] Intake, partial/all-full results, store board, lifecycle actions, admin counts and staff-access management work against agreed real contracts and the approved access policy.
- [ ] Loading, errors, conflicts, unknown outcomes, privacy and keyboard/narrow-screen cases are verified.
- [ ] Open field/permission/read-contract decisions are resolved or explicitly block the affected flow.
- [ ] No cancellation, no-show, reprioritization or transfer controls are added in v1. Hand the integrated app to [phase 5](05-testing-and-demo.md).

## References

- [Queue specification, workflow and screens](../03-queue-technohub-queuing.md)
- [Whole-project build plan](../08-build-plan.md)
- [Open decisions](../09-decisions-log.md)
- [Shared architecture and security](../01-architecture.md)
