# Array — Online TechnoHub: Phase 5 Testing and Demo

**Status: proposed guide; no tests, demo, or application behavior are claimed
to have been run or completed here.** This is the final Array guide phase
within the whole-project Phase 1 Array milestone. It is not whole-project
Phase 5 Linked List or the later whole-project Phase 7 demo hardening.

## Goal

Verify the Array system from the packed in-memory catalog through SQLite,
services, API, browser, restart, and sales reporting; rehearse a safe,
repeatable demonstration using invented data and truthful evidence.

## Prerequisites and dependencies

- [ ] Complete the applicable whole-project Phase 0 and implement the behavior
  in [Array Phase 1](01-data-structure.md),
  [Phase 2](02-database-and-persistence.md),
  [Phase 3](03-services-and-api.md), and
  [Phase 4](04-user-interface.md). An isolated test double is useful for a
  component test but is not proof of the complete flow.
- [ ] Resolve or explicitly list blockers for P1 product fields and
  contact-retention policy, P9 xUnit version, P10 scaffold/OpenAPI, and P11
  application repository scope. Use invented contacts and products only.
- [ ] Agree the one-time request key's transport, storage representation, and
  unknown-outcome reconciliation. The source requires unique reservation in
  the checkout transaction but does not specify those details. Do not mark
  duplicate-submit or timeout recovery end-to-end complete on an invented
  contract.
- [ ] Know the actual app/database location, isolated test database procedure,
  admin sign-in setup, and real run/test commands before executing a demo.
  No command or path in this guide is a claim that an app already exists.

## Proposed responsibilities and files

These are proposed paths relative to the **future application solution root**;
they are not existing files or a decision about P11.

```text
Array - Online TechnoHub System/
├── TechnoHub.Array.Tests/
│   ├── Domain/CatalogArrayTests.cs              # packed array and boundaries
│   ├── Data/CatalogPersistenceTests.cs         # mapping, reload, seed
│   ├── Data/OrderPersistenceTests.cs            # snapshots and rollback
│   ├── Services/CheckoutTests.cs                # validation and concurrency
│   ├── Services/OrderServiceTests.cs            # completion and revenue
│   └── Api/EndpointTests.cs, AuthorizationTests.cs
└── TechnoHub.Array/                             # actual app and wwwroot
```

Use the actual project's README or agreed test-evidence location for verified
commands and results; no extra evidence file or browser automation framework is
required by this guide. Domain tests isolate array invariants; SQLite tests
verify durable state; API and browser checks prove boundaries and integration.

## Test setup and controlled fixture

- [ ] Use a fresh **disposable test database**, never a production/user
  database. Confirm the database path before any reset; do not delete or reset
  an existing non-test database without explicit authorization.
- [ ] Use a controlled fixture with active product 101 `Keyboard`, price
  12,500 centavos, stock 5; active product 102 `Mouse`, price 2,500 centavos,
  stock 3. Give them valid category mappings and display orders.
- [ ] For the revenue example, use three designated seeded `COMPLETED` orders
  totaling 10,000, 20,000, and 30,000 centavos, each with consistent snapshot
  lines. Their combined starting revenue is 60,000 centavos (PHP 600.00).
  These amounts are test examples, **not** required production seed values.
- [ ] Provide an authorized admin and an authenticated non-admin test principal
  through the actual test setup. Keep passwords/secrets out of code, logs,
  screenshots, and committed artifacts.
- [ ] For state-changing API scenarios, including race and busy cases, obtain
  a valid antiforgery token and cookie for each relevant principal/session
  where applicable, except in the separate invalid-CSRF tests.
- [ ] Before each independent scenario, restore its disposable fixture or
  account explicitly for prior stock/order changes. Do not assume tests may
  safely share mutable state or run concurrently against the same fixture.

## Ordered verification checklist

1. **Array unit tests**
   - [ ] Start with a packed row `[A, B, C, null]`, count 3; remove `B`.
     Expect `[A, C, null, null]`, count 2; add `D` and expect
     `[A, C, D, null]`, count 3. IDs remain stable as positions move.
   - [ ] Test empty, one-element, first/middle/last removal, missing ID,
     duplicate policy, and a full category. A rejected mutation preserves
     counts and contents; the next add after a removal reuses the free slot.
2. **Persistence and recovery**
   - [ ] Load unsorted records using category/product `display_order, id`
     ordering; verify the persisted category-ID-to-row assignments and packed
     product order are unchanged after restart and when a new category sorts
     earlier. Exceeding row/slot capacity or an invalid mapping is an explicit
     failure, never silent truncation.
   - [ ] Rename, reprice, and deactivate a product after saving an order.
     Restart and confirm its old order line retains the original name and
     price snapshot. Run seed initialization twice: the same three designated
     completed seed orders remain, without duplicates.
   - [ ] Inject a database failure during checkout and verify rollback of
     stock, key reservation, order, and lines. Separately force refresh
     failure **after** commit: the committed database state remains, stale
     catalog use is blocked, and recovery follows the agreed contract.
   - [ ] Use the [Phase 2 capture barrier](02-database-and-persistence.md) to
     pause a writer after committing stock 5 → 4 but before publishing. A new
     reader attempting snapshot capture waits, then sees stock 4; a reader that
     captured stock 5 before the writer acquired the gate may finish later
     with that old snapshot. If refresh fails instead, the waiting reader is
     told the catalog is unavailable until recovery.
   - [ ] Run the [Phase 2 repository tests](02-database-and-persistence.md)
     against one disposable SQLite database with independent connections and
     lock owners, bypassing the app gate. For stock 1, expect one conditional
     update of one row and, after its commit, a fresh competing update of zero
     rows; final stock is 0. For the same request key with stock 10 and
     quantity 2, expect database-enforced duplicate rejection after one commit,
     one order, and stock 8. Classify busy/timeout separately; it does not prove
     either constraint, so verify each result in a fresh transaction after the
     winner commits.
3. **Checkout and inventory**
   - [ ] Submit `101 × 1`, `101 × 1`, `102 × 1` with valid invented customer
     data, COD, and a fresh agreed request key. Expect one `PLACED` order,
     lines `101 × 2` and `102 × 1`, 27,500 centavos (PHP 275.00), and stocks
     3 and 2. The order reference is present and unique.
   - [ ] Send false client price/total values; expect the same authoritative
     server total for the same current database prices and valid quantities.
     Test empty cart, zero/negative quantity, `101 × 2` plus `101 × -1`,
     missing address, unsupported payment, and overflow: each is rejected
     without any stock/order/line change.
   - [ ] Mix an available product with an out-of-stock or inactive one;
     expect stock conflict and no partial stock decrement or order. Repeat
     after an injected failure following the first decrement.
   - [ ] With stock 1, race two independent requests/connections through the
     shared application gate. With no other injected failure and one request
     allowed to commit, expect exactly one order, stock 0, and never negative;
     after that commit, another valid attempt encounters a stock conflict.
     Handle a database-busy error explicitly without partial writes.
   - [ ] In a separate fixture with stock 10, place a valid quantity-2 order
     with a new key. Require the first submission to commit: expect one order
     and stock 8. Replay the same request/key sequentially; expect still one
     order and stock 8. Stock was sufficient for two orders, so exhaustion
     cannot mask a broken key constraint. Do not assume a replay response.
   - [ ] In another fresh stock-10 fixture, submit two valid quantity-2
     requests concurrently with the same key. Coordinate the test so one can
     commit and inject no other failures. Expect exactly one committed order,
     one decrement, and stock 8; the other request cannot create another order.
   - [ ] Simulate lost response after commit and verify the **agreed**
     reconciliation behavior; never assume a timeout means rollback or
     automatically submit again with a new key.
4. **Authorization, completion, and revenue**
   - [ ] Call all admin operations without authentication and as an
     authenticated non-admin. For each non-GET, supply a valid antiforgery
     token and cookie issued for that caller's own principal/session where
     applicable. Expect 401/403 as applicable, no protected contact leakage,
     and no mutation; CSRF rejection is not proof of an authorization check.
     If an anonymous token cannot be issued, test the authorization boundary
     separately and record the end-to-end limitation.
   - [ ] Separately, use an otherwise authorized admin session to submit a
     protected mutation with a missing token and then an invalid token. Expect
     antiforgery rejection and no mutation. Verify the same valid operation
     succeeds with the admin session's valid token.
   - [ ] As an authorized admin, complete a placed order. Expect `COMPLETED`.
     In a controlled concurrent run without busy/timeout, two requests
     against one placed order produce exactly one success and one
     invalid-status rejection. An already-completed ID gives invalid status;
     a nonexistent ID gives not found.
   - [ ] Separately hold a SQLite write lock while an authorized admin attempts
     completion, keeping the lock through the configured busy timeout. Expect
     a database/operation busy failure, never invalid status. After releasing
     the lock, verify the controlled order remains `PLACED` and revenue is
     unchanged.
   - [ ] With the controlled seed above, expect 60,000 centavos revenue. A
     newly placed 27,500-centavo order leaves revenue at 60,000; authorized
     completion raises it to 87,500; repeat completion leaves 87,500.
5. **Browser and restart**
   - [ ] Browse a category, search, view a product, add to cart, complete the
     form, choose COD, and confirm. Expect the server reference, final total,
     and `PLACED`; no public contact/address or payment-success claim.
     Repeat the selection check for GCash.
   - [ ] Restart the app without resetting its database. Expect the order,
     its snapshots, current inventory, category-row mapping, and catalog order
     to persist. Cart persistence across browser/app restart is not specified;
     do not assert it without a separate decision.
   - [ ] Verify loading, empty, server-error, expired-auth, stock-conflict, and
     unknown-outcome states; keyboard-only navigation, visible focus, labelled
     fields, and narrow-screen use. Render user-entered text safely as text.

## Demo sequence

Rehearse with the same isolated, invented fixture and an agreed admin account.
Do not expose or record passwords or contact details.

1. [ ] Show the real packed array behavior from a test or trace: remove `B`
   from `[A, B, C, null]`, show the shift and cleared slot, then add `D`.
   Explain stable product IDs versus movable array positions.
2. [ ] Browse products and place the controlled order. Show the reference,
   server-calculated PHP 275.00, `PLACED`, and COD as a selection only.
   Demonstrate one invalid or out-of-stock case with no partial order.
3. [ ] Sign in as admin without displaying the secret. Show the report before
   completion, complete the order, and show the 60,000 → 87,500-centavo
   change if using the exact controlled revenue fixture.
4. [ ] Restart without resetting; show the same order/snapshots, stock, and
   catalog ordering. If a step is unavailable, describe it as unverified
   rather than presenting a mock or screenshot as a live result.
5. [ ] Explain that GCash/COD are recorded choices only, delivery tracking is
   out of scope, and an Array order does not create a Queue ticket.

## Failure cases and evidence to retain

- [ ] Preserve the observed failure, input fixture, expected/actual result,
  error text without personal data or secrets, and whether database state
  changed. Separate pre-commit rollback from post-commit refresh/response
  failures; a timeout or busy error does not prove the order did not commit.
- [ ] Record actual app/runtime versions, database location type, date,
  verified restore/build/test/run commands, test summary, and manual browser
  observations in the team's chosen evidence location. `dotnet build` and
  `dotnet test` are proposed commands until run in the real solution.
- [ ] Report concurrency, restart, security, accessibility, and manual-demo
  checks separately. Identify blockers or failed/skipped cases instead of
  calling a partially tested system complete.

## Phase done criteria

- [ ] The phase-specific tests and end-to-end scenarios above pass on the
  actual application, with reproducible evidence and no leaked secrets or
  real customer data.
- [ ] The three completed demo orders seed once; `PLACED` orders do not count
  as sales until an authorized atomic completion; duplicate/concurrent
  actions preserve inventory and count revenue once.
- [ ] The team can reproduce the demo, explain the array invariant and
  snapshot recovery, and state any unresolved decisions or known limitations
  without claiming unverified behavior.

## References

- [Array Phase 1: Data Structure](01-data-structure.md)
- [Array Phase 2: Database and Persistence](02-database-and-persistence.md)
- [Array Phase 3: Services and API](03-services-and-api.md)
- [Array Phase 4: User Interface](04-user-interface.md)
- [Array system specification](../02-array-online-technohub.md)
- [Shared architecture](../01-architecture.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)

These relative links open local files, which may be behind the merged GitHub
baseline **`6b3d7d4`**. For authoritative text while the checkout is behind,
inspect `git show 6b3d7d4:<filename>` from the documentation repository root.
