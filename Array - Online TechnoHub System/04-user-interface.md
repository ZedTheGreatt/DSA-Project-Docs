# Array — Online TechnoHub: Phase 4 User Interface

**Status: proposed guide; the pages, browser behavior, and tests described
here are not established as implemented.** This is Array guide Phase 4 within
the whole-project Phase 1 Array milestone, not whole-project Phase 4 Stack.

## Goal

Let a customer browse the array-backed catalog and place an order, and let an
authorized admin manage products, complete orders, and inspect sales with clear
loading, error, and confirmation states.

## Prerequisites and dependencies

- [ ] Complete the applicable whole-project Phase 0 and the working catalog,
  persistence, and API behaviors in
  [Array Phase 1](01-data-structure.md),
  [Phase 2](02-database-and-persistence.md), and
  [Phase 3](03-services-and-api.md), or use clearly labelled test doubles while
  developing the UI. A mock cannot prove the real API or database works.
- [ ] Agree P1 product fields and contact-retention policy before finalizing the
  affected form and display. Contact details are admin-only; use invented
  customer data for demos.
- [ ] Agree how the one-time checkout request key is transported and stored,
  and how to reconcile a timeout or lost response. The specification does not
  define a key header/body field, storage representation, or lookup/replay
  response. Do not hard-code an invented contract or claim checkout is ready
  before this is resolved.
- [ ] Use the agreed app scaffold and server-side authentication, authorization,
  antiforgery, and error contracts. P9/P10/P11 remain open where applicable.
  No UI design, field list, cart persistence, or endpoint beyond the source is
  settled merely by this guide.

## Proposed responsibilities and files

Paths below are examples under the **future application solution root**, not
existing files or a decision about where the application repository lives.

```text
Array - Online TechnoHub System/
├── TechnoHub.Array/
│   ├── wwwroot/index.html, product.html         # catalog and product detail
│   ├── wwwroot/cart.html, checkout.html         # review and customer form
│   ├── wwwroot/confirmation.html, admin.html     # result and admin workflows
│   ├── wwwroot/css/site.css                     # shared presentation
│   └── wwwroot/js/
│       ├── api.js                               # Fetch, CSRF, error handling
│       ├── catalog.js, cart.js, checkout.js     # customer interactions
│       └── admin.js                             # protected admin interactions
└── TechnoHub.Array.Tests/                       # server/API tests from Phase 3
```

The browser renders data and collects input; the API/services own validation,
authorization, stock, order totals, and sales. HTML/JS filenames are proposed;
choose the actual file boundaries during app work. Do not treat a browser cart
as a stock reservation or rely on client-side checks for security.

## Implementation checklist

Build one screen or responsibility at a time. Exercise the specified behavior
with a focused browser test or the agreed test double, then verify against the
real API when available.

1. **Shared Fetch and states**
   - [ ] Request data from the same app's specified endpoints. Show a visible
     loading state, a meaningful empty state, and a recoverable error state;
     preserve useful entered input when an operation fails.
   - [ ] Obtain the antiforgery token using the app's agreed token endpoint and
     send the build plan's `X-CSRF` header on non-GET requests. Use the app's
     cookie-auth setup; do not invent the token endpoint path.
   - [ ] Render API/customer-supplied strings as text, not executable HTML.
     Associate labels and errors with controls, support keyboard use, and keep
     the interface usable on a narrow screen.
2. **Catalog and product detail**
   - [ ] Display category cards, products in the selected category, and the
     agreed name search using `GET /api/categories` and
     `GET /api/products?categoryId=&query=`. Handle no categories, no products,
     no matches, and failed requests distinctly.
   - [ ] Display a product by stable ID via `GET /api/products/{id}`. Show the
     agreed product fields, price, availability, and an add-to-cart action.
     An unavailable or inactive item must not be represented as orderable.
3. **Cart and checkout**
   - [ ] Let a customer adjust/remove items and review quantities and estimated
     total. Reject empty, non-integer, zero, and negative quantities in the UI
     for feedback, while still relying on server validation. Treat prices and
     availability as potentially changed since the cart was built.
   - [ ] Collect customer name, contact, address, and COD or GCash; show
     field-specific errors without discarding valid entries. Label the payment
     choice as **recorded only**, not proof of payment.
   - [ ] Submit the specified order fields to `POST /api/orders` and use the
     agreed one-time key contract. Duplicate sends for the same checkout
     attempt must use the same key. Disable repeated confirmation while a
     request is in progress; this is a convenience, not the
     duplicate-submission guarantee.
   - [ ] On stock or validation rejection, show the error and allow review of
     the cart without implying an order was placed. On timeout, lost response,
     or post-commit refresh failure, show that the outcome may be unknown;
     do not automatically create a new key and submit a second order. Follow
     the agreed reconciliation path once one exists.
4. **Confirmation and administration**
   - [ ] On confirmed success, display the server's reference, final total, and
     `PLACED` status, not a browser-calculated receipt or payment-success
     message. Do not expose customer contact/address on a public confirmation.
   - [ ] Provide an admin sign-in entry using the actual authentication
     contract. After authorization, support product add/edit/deactivate/restock
     using the specified admin product endpoints.
   - [ ] List orders and allow an authorized admin to complete a `PLACED`
     order; distinguish database-busy errors from missing/already-completed
     and access errors. Do not change the displayed status as if the command
     succeeded when it failed.
   - [ ] Display sales returned by the admin report, explaining it counts only
     `COMPLETED` orders. A new `PLACED` confirmation is not yet revenue.
     Admin-only contact details must never appear in public lists or responses.
5. **Connect and inspect**
   - [ ] Check user-visible errors against real API results, including expired
     authentication and failed CSRF checks. The server must enforce access
     even when someone bypasses the interface.
   - [ ] Check keyboard navigation, focus visibility, field labels, narrow
     layouts, loading, empty, and error states. Avoid leaking invented test
     contacts or credentials in screenshots and logs.

## Targeted browser scenarios and expected results

- [ ] **Browse/search:** with an active `Keyboard` and `Mouse` in a category,
  opening that category shows both; a search with no matches displays a
  no-results message. A failed catalog request displays an error rather than
  a misleading empty catalog.
- [ ] **Cart/review:** add `Keyboard` at 12,500 centavos twice and `Mouse` at
  2,500 once; the estimate is 27,500 centavos (PHP 275.00). Setting a
  quantity to zero shows an error or requires removal; checkout remains
  blocked until valid. The server remains authoritative about the final total.
- [ ] **Checkout success:** with enough stock, valid invented contact details,
  COD, and the agreed unused key, confirmation shows the returned reference,
  `PLACED`, and the server's total. It does not say payment was received or
  expose the contact/address publicly. Repeat with GCash as a recorded choice.
- [ ] **Stale stock:** let a product become unavailable after it is added to
  the cart; submission shows a stock conflict and no success reference.
- [ ] **Double click/replay:** in a separate fixture with stock 10, submit
  quantity 2 twice with the same key, including with the button guard
  bypassed. In a controlled run where one submission can commit and no
  other failure is injected, expect one order and stock 8, not two orders or
  two decrements. The duplicate response format remains an open contract.
- [ ] **Unknown outcome:** simulate a lost response after the server commits.
  Expect an outcome-unknown message and no automatic fresh-key resubmission;
  use only the agreed reconciliation path to determine the actual order state.
- [ ] **Admin and sales:** an unauthorized visitor cannot retrieve protected
  data or complete an order by calling the API directly. For an authorization
  test of a mutation, use a valid antiforgery token issued for that visitor's
  own session where applicable, so CSRF does not mask the access check. An
  authorized admin completes a placed order, sees its status change, and sees
  the report include it once; repeating completion shows a rejection.
- [ ] **Admin CSRF:** with an otherwise authorized admin session, submit a
  protected mutation with a missing or invalid antiforgery token. Expect CSRF
  rejection and no mutation; with the valid session-matched token, the
  otherwise valid operation succeeds.
- [ ] **Accessibility and safety:** navigate all controls with a keyboard at
  a narrow viewport; labels and errors remain usable. A product name containing
  markup such as `<script>` is displayed as text and does not execute.

## Phase done criteria

- [ ] The customer and admin flows are connected to the real API and satisfy
  the scenarios above, including the agreed key/reconciliation behavior.
- [ ] Record the actual app/browser setup, test commands or manual steps,
  date, and observed results. A mock-only run or a proposed command is not
  evidence of an end-to-end pass.
- [ ] Record remaining UI/accessibility limitations and open product/contact
  decisions. No real payment or delivery capability is implied.

## References

- [Array Phase 1: Data Structure](01-data-structure.md)
- [Array Phase 2: Database and Persistence](02-database-and-persistence.md)
- [Array Phase 3: Services and API](03-services-and-api.md)
- [Array system specification](../02-array-online-technohub.md)
- [Shared architecture](../01-architecture.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)

These relative links open local files, which may be behind the merged GitHub
baseline **`6b3d7d4`**. For authoritative text while the checkout is behind,
inspect `git show 6b3d7d4:<filename>` from the documentation repository root.
