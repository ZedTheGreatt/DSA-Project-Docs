# Array — Online TechnoHub: Phase 3 Services and API

**Status: proposed guide; the services, endpoints, and tests are not established
as implemented.** This is Array guide Phase 3, inside the whole-project build
plan's Phase 1 Array milestone; it is not the whole-project Phase 3 Graph.

## Goal

Expose catalog browsing, atomic checkout, authorized product administration,
order completion, and COMPLETED-only sales reporting without trusting browser
prices or allowing partial orders.

## Prerequisites and open contracts

- [ ] Complete the applicable whole-project Phase 0 and the relevant behavior
  from [Array Phase 1](01-data-structure.md) and
  [Array Phase 2](02-database-and-persistence.md): packed catalog, persistent
  mapping, deterministic reload, repositories, and safe snapshot refresh.
- [ ] Resolve P1 product fields and contact retention; keep contact details
  admin-only. Resolve P9/P10/P11 before the affected test, scaffold, and
  repository work. Confirm the Phase 1 duplicate/search/category-change
  policies before exposing those behaviors.
- [ ] Agree on how the required **one-time request key** reaches the server,
  how its uniqueness is stored within the checkout transaction, and how a
  client reconciles an unknown outcome. The source does not specify a header,
  body field, storage schema, or replay/lookup response. These are open, not
  implementation choices settled by this guide. Do not claim the HTTP checkout
  contract is complete until they are agreed.
- [ ] Establish the project's authentication, authorization, antiforgery, and
  error-envelope setup. Exact error bodies and HTTP codes beyond the stated
  401/403 access checks remain to be agreed; the error names below describe
  behavior from the source, not an already implemented wire format.

## Proposed responsibilities and dependencies

Paths are relative to the **future application solution root** and are
proposed, not claims that code exists.

```text
Array - Online TechnoHub System/
├── TechnoHub.Array/
│   ├── Api/CatalogEndpoints.cs, OrderEndpoints.cs, AdminEndpoints.cs
│   ├── Api/Contracts.cs                         # requests and responses
│   ├── Services/CatalogService.cs               # browse/admin mutations
│   ├── Services/CheckoutService.cs              # validation and transaction
│   ├── Services/OrderService.cs                 # completion and reporting
│   ├── Data/                                    # Phase 2 repositories
│   └── Domain/                                  # Phase 1 catalog and models
└── TechnoHub.Array.Tests/
    ├── Services/CheckoutTests.cs, OrderServiceTests.cs
    └── Api/AuthorizationTests.cs, EndpointTests.cs
```

Endpoints validate input and authorization, call services, and translate
results; services own business rules and coordinate repositories and the
catalog. Browsing must actually use one snapshot of the custom array captured
under the catalog gate described in Phase 2, while checkout obtains
authoritative current prices and stock from SQLite within the transaction.
Tests use isolated data and exercise both service behavior and HTTP boundaries.
Independent repository/connection tests in Phase 2 bypass the shared app gate
to prove the database's stock and request-key protections separately.

## Implementation checklist

Write a focused test before each behavior; implement and rerun it before the
next behavior.

1. **Catalog and admin product operations**
   - [ ] Expose the specified `GET /api/categories`,
     `GET /api/products?categoryId=&query=`, and `GET /api/products/{id}`.
     Browse/search the array, return active products to customers, and use
     stable IDs, never array positions, as public identity.
   - [ ] Implement authorized `POST /api/admin/products` and
     `PUT /api/admin/products/{id}` for the agreed add/edit/deactivate/restock
     workflow. Do not invent separate endpoint paths for operations not fixed
     by the source. Apply the agreed field, duplicate, category, stock, and
     capacity rules before committing; refresh the catalog as in Phase 2.
   - [ ] Return clear validation, `CATEGORY_FULL`, `DUPLICATE`, and not-found
     results as applicable. Prevent deactivated or out-of-stock products from
     being ordered even if an old browser cart still lists them.
2. **Validate checkout before any durable change**
   - [ ] Expose `POST /api/orders` and accept the specified order information:
     `customerName`, `contact`, `address`, `paymentMethod`, and `items`
     containing `productId` and `quantity`. Request-key transport remains
     open as noted above.
   - [ ] Reject empty carts, missing required customer/address information,
     unsupported payment choices, and each non-integer, zero, or negative
     submitted quantity **before** merging duplicate product IDs. Then merge
     valid duplicate IDs and validate the merged quantities and stock.
   - [ ] Obtain prices from the database, not client-supplied price or total
     fields. Compute totals in integer centavos with overflow handled as a
     validation/failure result. A positive submitted quantity is still the
     customer's requested quantity and must be validated; it cannot simply be
     inferred from a browser total.
3. **Place an order atomically**
   - [ ] Under the catalog coordination described in Phase 2, begin a database
     transaction and reserve the agreed one-time request key uniquely in that
     same transaction. A committed key cannot create a second order; a
     competing submission must not produce another committed order.
   - [ ] For every merged item, check current product eligibility and price,
     then conditionally decrement stock with a parameterized update constrained
     by product ID, active status, and `stock >= requested quantity`. Require
     exactly one affected row per item. A failed condition is a stock conflict,
     not permission to continue with other items.
   - [ ] Save one `PLACED` order with a unique reference and all product-name,
     unit-price, and quantity snapshots in the **same** transaction. On any
     pre-commit validation, stock, or save failure, roll back the key
     reservation, every stock change, the order, and all lines.
   - [ ] After commit, refresh and publish the catalog snapshot before normal
     success. If commit succeeds but refresh fails, distinguish that from a
     rollback, block stale catalog use, and follow the agreed recovery and
     reconciliation contract. Do not promise that a lost response means the
     order was not placed.
   - [ ] Return the server-calculated total, reference, and `PLACED` status on
     success. COD and GCash are **recorded selections only**: do not process or
     claim payment, delivery tracking, or a queue ticket.
4. **Complete orders and report sales**
   - [ ] Implement authorized
     `PATCH /api/admin/orders/{id}/complete`. Atomically update only the
     requested ID whose current status is `PLACED`, then check affected rows.
     One affected row means success; if none, check existence within the
     transaction to distinguish `NOT_FOUND` from `INVALID_STATUS`.
   - [ ] Treat a SQLite busy/timeout during completion as a database/operation
     failure, not as a successful zero-row update or `INVALID_STATUS`. Only
     classify the status after the conditional update actually returns zero
     rows and the existence check succeeds; leave the wire error contract open.
   - [ ] Make concurrent completion attempts safe: for one placed order,
     in a controlled run without a busy timeout, exactly one completion
     succeeds and the other is rejected as already completed/invalid status.
     Never count a completion twice.
   - [ ] Expose authorized `GET /api/admin/orders` and
     `GET /api/admin/reports/sales`. Revenue sums only `COMPLETED` order totals,
     including the three completed demo orders; `PLACED` is not a sale.
5. **Secure every boundary**
   - [ ] Check authentication **and** admin authorization server-side for all
     admin endpoints; hidden buttons alone are insufficient. Protect contact
     and address data from public responses, logs, and demo output.
   - [ ] Follow the build plan: antiforgery token endpoint and `X-CSRF` header
     on non-GET requests, appropriate per-app `HttpOnly`/`SameSite=Strict`
     cookies and Data Protection application name. Hash seeded admin passwords
     and keep their values in user secrets, not source or test output.

## Targeted tests and failure cases

Use a controlled test database with product 101 `Keyboard` at 12,500 centavos
and stock 5, and product 102 `Mouse` at 2,500 centavos and stock 3. For each
state-changing API scenario, including races and busy tests, obtain a valid
antiforgery token and cookie for the relevant principal/session where
applicable, except when deliberately testing invalid CSRF.

- [ ] **Valid order and duplicate IDs:** submit quantities `101 × 1`,
  `101 × 1`, `102 × 1`, with COD and an agreed unused request key. Expect one
  `PLACED` order, two snapshot lines (`101 × 2`, `102 × 1`), total 27,500
  centavos, stock 3 and 2 respectively, and a unique reference.
- [ ] **Validation before merge:** submit `101 × 2` plus `101 × -1`; reject
  the request, even though the sum is positive. Also reject empty cart, zero
  quantity, missing address, unsupported payment, and quantity overflow.
  Expect unchanged stock, orders, and lines.
- [ ] **Client tampering:** submit client price/total fields claiming 1
  centavo alongside valid quantities. Expect the server to ignore those fields
  and calculate 27,500 centavos from current database prices. Invalid or
  unavailable requested quantities are rejected, not trusted.
- [ ] **All-or-nothing:** request an available item together with an
  out-of-stock/inactive item, and inject a save failure after an earlier stock
  update. In each case expect no new order/lines, no consumed key after
  rollback, and every stock value unchanged.
- [ ] **Coordinated last-unit race:** use separate requests and connections
  through the application gate with distinct request keys and stock 1. With
  no other injected failure and one request allowed to commit, expect exactly
  one order, stock 0, and never negative; after that commit, another valid
  attempt sees stock conflict. Handle database-busy separately without partial
  writes; do not treat it as proof of a stock conflict.
- [ ] **Sequential request-key replay:** in a separate fresh fixture, use
  stock 10 and a valid order for quantity 2, enough stock for two orders.
  Require the first request to commit one order and reduce stock to 8.
  Resubmit the same request and key; expect exactly one order and stock 8,
  with no second decrement. Do not assume an unapproved replay response.
- [ ] **Concurrent request-key replay:** in another fresh stock-10 fixture,
  start two valid quantity-2 submissions with the same key. Coordinate them
  so one can commit, with no other injected failure. Expect exactly one
  committed order and one decrement, leaving stock 8; the other submission
  must not create a second order. Do not assign an unapproved wire response.
- [ ] **Completion race:** an authorized admin changes a `PLACED` order to
  `COMPLETED`. In a controlled concurrent run without busy/timeout, two
  completion requests yield one success and one invalid status. An
  already-completed ID gives invalid status; a missing ID gives not found.
- [ ] **Completion database-busy:** in a separate fixture, hold a write lock
  on another connection while an authorized admin attempts completion of a
  `PLACED` order. Keep the lock through the configured busy timeout. Expect a
  database/operation busy failure, **not** invalid status; release the lock
  and verify the order is still `PLACED` and revenue is unchanged.
- [ ] **Authorization independently of CSRF:** test all admin endpoints as an
  unauthenticated caller and an authenticated non-admin. For each non-GET
  request, use a valid antiforgery token and cookie issued for that caller's
  own principal/session where applicable. Expect 401/403 as applicable, no
  protected data, and no mutation; a CSRF rejection alone does not prove
  authorization. If anonymous token issuance is unavailable, exercise the
  authorization boundary separately and record the end-to-end limitation.
- [ ] **CSRF independently of authorization:** as a correctly authenticated,
  authorized admin, send a protected mutation with a missing token, then an
  invalid token. Expect antiforgery rejection and unchanged data; a valid
  session-matched token on the corresponding valid operation must be accepted.
- [ ] **Revenue:** with completed fixture totals 10,000, 20,000, and 30,000
  centavos, expect 60,000. Placing a 27,500 order leaves 60,000; completing it
  changes the total to 87,500; a second completion leaves 87,500. The three
  fixture amounts are examples, not prescribed seed values.
- [ ] **Failure after commit:** force refresh failure after a successful commit.
  Expect durable order/stock state to remain committed and the catalog to be
  marked unavailable under the gate before new captures are admitted. Allow
  reads again only after a successful rebuild; never report the transaction as
  rolled back or silently serve stale stock.

## Phase done criteria

- [ ] The documented catalog, checkout, product-admin, completion, and
  reporting behavior is implemented with the agreed request-key contract.
- [ ] Service and endpoint tests pass for validation, rollback, concurrency,
  replay, authorization, snapshots, and revenue; record actual commands, date,
  and output rather than presenting proposed `dotnet test` as a result.
- [ ] The team has recorded unresolved policies and tested how a committed
  order is reconciled when the response or subsequent catalog refresh fails.
  No browser/UI completion is implied by passing API tests.

## References

- [Array Phase 1: Data Structure](01-data-structure.md)
- [Array Phase 2: Database and Persistence](02-database-and-persistence.md)
- [Array system specification](../02-array-online-technohub.md)
- [Shared architecture](../01-architecture.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)

These relative links open local files, which may be behind the merged GitHub
baseline **`6b3d7d4`**. For authoritative text while the checkout is behind,
inspect `git show 6b3d7d4:<filename>` from the documentation repository root.
