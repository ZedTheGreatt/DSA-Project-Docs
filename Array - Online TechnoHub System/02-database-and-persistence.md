# Array — Online TechnoHub: Phase 2 Database and Persistence

**Status: proposed guide; the application, schema, and tests described here are
not established as implemented.** This is Phase 2 of the **Array guides**.
The whole-project build plan calls the entire Array milestone Phase 1; its
Phase 2 is the separate Queue system.

## Goal

Make SQLite the durable record for the Array system, reconstruct the packed
catalog deterministically after restart, and persist orders without changing
their historical product names or prices.

## Prerequisites and decisions

- [ ] Complete the applicable whole-project Phase 0 setup and its blockers.
  Finish the in-memory behavior in [Array Phase 1](01-data-structure.md),
  including packed rows, stable product IDs, and capacity checks.
- [ ] Resolve P1 product fields and contact-retention policy before fixing the
  affected schema; contact details are visible to admins only. P9 xUnit major,
  P10 scaffold/OpenAPI choice, and P11 application repository scope also need
  decisions before their respective work. The guide folder is not proof of the
  eventual application repository location.
- [ ] Decide how category-to-row assignments are stored and how retired
  categories or row reuse are handled. Existing assignments must survive
  reload; sorting categories alone cannot guarantee that when categories
  change. Also decide whether inactive products occupy catalog slots.
- [ ] Decide the one-time checkout request key's **transport and storage
  representation** before implementing that part. The specification requires
  unique reservation inside the checkout transaction, but does not specify a
  header, body field, table, column, or retry/lookup contract. Do not invent one.
- Use invented demo data. The source's 6 rows × 10 slots are configuration-driven
  defaults; the decision log cautions that source approvals do not necessarily
  constitute new team sign-off.

## Proposed responsibilities and dependencies

Paths are relative to the **future application solution root** and are
proposals, not existing files or a decision about P11.

```text
Array - Online TechnoHub System/
├── TechnoHub.Array/
│   ├── Domain/Product.cs, CatalogArray.cs       # Array Phase 1
│   ├── Data/Db.cs, Schema.sql                   # connections and schema
│   ├── Data/CatalogRepository.cs                # categories and products
│   ├── Data/OrderRepository.cs, Seed.cs         # orders and invented seed
│   ├── Services/CatalogStore.cs                 # snapshot and coordination
│   └── Program.cs, appsettings.json              # later wiring/configuration
└── TechnoHub.Array.Tests/
    └── Data/CatalogPersistenceTests.cs, OrderPersistenceTests.cs
```

`CatalogStore` uses repositories and the Phase 1 `CatalogArray`; the domain
structure does not call SQLite. Services and endpoints later use this store and
the repositories. The exact file split may follow the agreed app scaffold; the
responsibility boundaries and behavior matter more than these proposed names.

## Implementation checklist

Write a focused failing test for each behavior, implement it, and rerun it
before moving to the next item. The test examples below are proposed fixtures,
not evidence that tests already exist.

1. **Create a safe database boundary**
   - [ ] Resolve the database path from the app's content root. Use
     `Microsoft.Data.Sqlite` 10.0.15 as the build-plan baseline, subject to the
     actual project setup.
   - [ ] Initialize `journal_mode=WAL`; set `busy_timeout=5000` and
     `foreign_keys=ON` on every connection. Verify foreign keys per connection
     rather than assuming the default. Use parameterized SQL and explicit
     transactions.
   - [ ] Use a disposable database for tests; never reset an existing
     non-test database without explicit authorization.
2. **Define the schema and seed**
   - [ ] Model the source tables: `categories` (ID, name, display order,
     active); `products` (ID, category ID, name, description, price in
     centavos, stock, display order, active); `orders` (ID, unique reference,
     customer name, contact, address, payment method, status, total, creation
     time); and `order_items` (ID, order/product IDs, name and unit-price
     snapshots, quantity). Confirm P1 before finalizing product/contact fields.
   - [ ] Enforce the approved relationships and invariants, including unique
     order references, positive line quantities, and nonnegative stock.
     Preserve historical lines when a product is deactivated; do not use a
     product's current name or price to reconstruct an old line.
   - [ ] Persist category row assignments using the agreed representation and
     validate unique category IDs, unique valid rows, and configured capacity.
     Keep any request-key schema choice open until its contract is agreed.
   - [ ] Seed invented categories/products and **three COMPLETED demo orders**
     with internally consistent lines and totals. Guard the seed so restarting
     does not add the same demo orders again or overwrite subsequent changes.
     Store no real contacts, passwords, or secrets in seed files.
3. **Load and publish a consistent catalog**
   - [ ] Read categories in `display_order, id` order and products within each
     category in `display_order, id` order. Restore the persisted category-ID
     mapping instead of assuming a sorted index is a permanent row ID.
   - [ ] Validate mapping, configured row/slot limits, references, and loaded
     counts. An invalid mapping or too many records must produce a clear
     failure; do not silently truncate or publish a partial catalog.
   - [ ] Construct and validate a new packed `CatalogArray` off to the side,
     then atomically swap the published reference while holding the catalog
     gate. Do not expose mutable internals or mutate a published snapshot
     behind readers.
4. **Coordinate writes and recovery**
   - [ ] Use the same catalog-wide `SemaphoreSlim` for writers and snapshot
     captures. A writer holds it from state-dependent validation and database
     mutation through commit, rebuild, and publication; do not hold a C#
     `lock` across `await`.
   - [ ] A reader acquires that gate, checks catalog availability, and captures
     one immutable published snapshot before releasing it. Build the response
     from that snapshot without recapturing or mixing it with newer catalog
     state. A reader arriving between commit and publication must wait; it
     cannot capture the old snapshot during that gap.
   - [ ] A read that captured the old snapshot **before** the writer acquired
     the gate may finish after the commit using that old snapshot. Preventing
     such in-flight responses requires stronger semantics and a separate team
     decision; do not promise them from snapshot capture alone.
   - [ ] The gate coordinates only one app process. External writers or another
     process can change SQLite without acquiring it, leaving this process's
     snapshot stale. Require all catalog-affecting writes to use this process,
     or agree on cross-process coordination/invalidation before claiming
     freshness with external writers. Database constraints and transactions
     remain necessary to protect durable data in either case.
   - [ ] Check capacity and the agreed duplicate policy before catalog writes.
     Commit the database change, rebuild the affected catalog state
     consistently with the full published snapshot, and swap only after
     validation. A rollback must leave no partial database change; reload from
     SQLite after a failed write or rollback rather than trusting changed
     in-memory state.
   - [ ] If the database commit succeeds but refresh fails, do **not** claim
     that the commit rolled back. Mark the catalog unavailable under the gate
     before releasing it; reject new snapshot captures and catalog mutations
     until a successful rebuild from SQLite is published under that gate.
     Agree how this committed-but-unavailable outcome is reported and
     reconciled, particularly for checkout.
5. **Provide transactional order persistence**
   - [ ] Support saving an order and all its snapshot lines in one transaction,
     together with stock changes and the uniquely reserved request key once
     its storage is agreed. Validate failures by inspecting durable state, not
     merely the returned error.
   - [ ] Keep the database as the authoritative source for current stock and
     prices; [Array Phase 3](03-services-and-api.md) specifies the checkout
     and admin-completion behavior that uses these repository operations.

## Targeted tests and failure cases

- [ ] **Order and mapping:** with at least three configured rows, assign
  categories `30 → row 0` and `10 → row 1`. Insert category 30 products in a
  different order:
  `id 7, display_order 1`; `id 4, display_order 1`; `id 9, display_order 2`.
  Load, restart, and reload. Expect category 30's IDs `[4, 7, 9]`, category
  10 still at row 1, packed rows, and identical mappings. Add another category
  whose display order sorts earlier; the existing assignments must not move.
- [ ] **Capacity/mapping failure:** configure one row with two slots and load
  three products into it, or supply duplicate/out-of-range row assignments.
  Expect a clear load failure and no partially published replacement catalog.
- [ ] **Snapshots:** save a line for `Keyboard` at 12,500 centavos, quantity
  2; rename, reprice, and deactivate that product. After restart the saved line
  still reads `Keyboard`, 12,500, quantity 2, while the product reflects its
  current state and cannot be ordered when inactive.
- [ ] **Rollback and connection rules:** inject a failure after a stock update
  but before all order lines are saved. Expect the original stock and no order
  or lines. Separately attempt an invalid foreign-key insert on a newly opened
  connection; expect rejection without a partial write.
- [ ] **Repository stock condition:** use two independent SQLite connections
  to the same disposable database and independent lock owners, bypassing the
  shared application gate. Start with stock 1 and coordinate two direct
  conditional decrement attempts. Let one transaction update one row and
  commit; the other must, in a fresh transaction after that commit, update
  zero rows. Expect final stock 0, never negative. A `SQLITE_BUSY`/timeout
  during the overlap is a separate database-busy outcome, not proof that the
  stock predicate worked; after the winner commits, start a fresh repository
  attempt to verify the zero-row condition.
- [ ] **Repository request-key uniqueness:** once its storage is agreed, use
  two independent connections and lock owners against the same disposable
  database, with stock 10 and quantity 2. Bypass the shared application gate
  and coordinate same-key transactions so one can reserve the key, save its
  order, decrement stock, and commit. On a fresh transaction after that commit,
  the other connection's direct reservation must be rejected by the
  database-enforced uniqueness constraint, not merely an app-level check.
  Expect one key reservation, one order, and stock 8. Classify any concurrent
  busy/timeout separately; if it occurs, verify the constraint with the fresh
  transaction after the winner commits, without assuming an HTTP response or
  automatic retry policy.
- [ ] **Seed/restart:** a clean disposable database has exactly three
  designated completed seed orders. Run initialization again and restart:
  those same three records remain, with no duplicate seed orders.
- [ ] **Capture barrier:** start with a captured snapshot showing stock 5.
  Pause a writer with a test barrier after its database commit changes stock
  to 4 but before publication, while it still holds the gate. Start a reader
  and signal that it is attempting capture; verify it cannot complete capture
  while the writer is paused. Release the writer and expect the reader to
  capture the complete new snapshot with stock 4. A read that captured stock 5
  before the writer acquired the gate may still finish later with stock 5.
- [ ] **Refresh failure:** repeat the barrier setup but force the rebuild to
  fail. Expect the committed database stock to remain 4, the waiting reader
  and new mutations to receive an unavailable result rather than stale stock,
  and successful reads only after a validated rebuild is published.

## Phase done criteria

- [ ] Schema, mapping policy, repositories, seeded demo records, and reload
  behavior are implemented and reviewed in the actual application.
- [ ] The targeted tests pass against isolated SQLite databases; record the
  real build/test commands, date, and output. `dotnet build` and `dotnet test`
  are proposed commands, not a claim of execution or passing results.
- [ ] Record approved P1/key/mapping decisions and any remaining blockers.
  Demonstrate a restart and an injected failure without claiming that the API
  or UI is complete.

## References

- [Array Phase 1: Data Structure](01-data-structure.md)
- [Array system specification](../02-array-online-technohub.md)
- [Shared architecture](../01-architecture.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)

These relative links open local files, which may be behind the merged GitHub
baseline **`6b3d7d4`**. For authoritative text while the checkout is behind,
inspect `git show 6b3d7d4:<filename>` from the documentation repository root.
