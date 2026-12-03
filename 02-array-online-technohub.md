# System 1 — Online TechnoHub System (Array)

**Folder:** `Array - Online TechnoHub System/`
**Data structure:** Custom 2D array `Product?[,]`
**Original sketch:** `references/01-array-online-technohub.jpg`
**Status:** Spec drafted from docx (2 Dec 2026); no code yet

---

## 1. Purpose and scope

Customers browse a gadget catalog by category, build a cart, and place an order. Administrators manage products and review sales.

**In scope:** category browsing, product search, cart, checkout, order reference, admin product management, sales summary.
**Out of scope:** real payment processing, delivery tracking. COD/GCash are recorded as the chosen method only.
**Demo:** local-first; records the COD or GCash choice and returns an order reference.

## 2. Roles and workflow

| Role | Steps |
|------|-------|
| Customer | Browse category → inspect product → add to cart → enter name, contact, address → review quantities/total → choose COD or GCash → confirm → receive order reference |
| Administrator | Sign in → add / edit / deactivate / restock products → review orders → complete placed orders → review sales summaries |

Order lines keep a **name and price snapshot**, so later catalog edits never change past orders.

## 3. Data structure — 2D array

**Invariants**
- Row index maps to a category ID via a parallel array; the mapping survives reload.
- Each row is **packed**: slots `0 .. count[row]-1` are filled, all later slots are null.
- Product IDs are stable; positions are not.
- Row/column capacities come from configuration. A full row returns `CATEGORY_FULL`.

**Operations**

| Operation | How | Time |
|-----------|-----|------|
| Access known slot | `catalog[row, col]` | O(1) |
| Insert | First free slot of the row | O(1) |
| Search by ID or name | Scan every row | O(C×P) |
| Update | In place | O(1) once found |
| Remove | Shift later entries left, clear last slot | O(P) |
| Display a category | Traverse one row | O(P) |

Space O(C×P). Database time is separate.

**Packed-row invariant example:** `[Keyboard, Mouse, Headset, empty]` → remove Mouse → `[Keyboard, Headset, empty, empty]`. A later add reuses the last slot.

**Implementation note:** if you keep an optional ID-to-slot index, rebuild that row's entries after every removal (shifting changes every later column).

## 4. Data model (SQLite)

| Table | Columns |
|-------|---------|
| categories | id, name, display_order, active |
| products | id, category_id, name, description, price_centavos, stock, display_order, active |
| orders | id, reference (unique), customer_name, contact, address, payment_method, status, total_centavos, created_at |
| order_items | id, order_id, product_id, name_snapshot, price_centavos, quantity |

Load rows in category + display order on startup. Refresh the affected row after each committed catalog change.
Order status starts as `PLACED`; an authorized administrator can change it to `COMPLETED`. Seed three completed orders for the demo.

## 5. API and screens

| Method + path | Purpose |
|---------------|---------|
| `GET /api/categories` | List categories |
| `GET /api/products?categoryId=&query=` | Browse and search |
| `GET /api/products/{id}` | Product detail |
| `POST /api/orders` | Place an order |
| `PATCH /api/admin/orders/{id}/complete` | Complete a PLACED order (authorized admin only) |
| `POST /api/admin/products` | Add product (admin) |
| `PUT /api/admin/products/{id}` | Edit product (admin) |
| `GET /api/admin/orders`, `GET /api/admin/reports/sales` | Orders / sales (admin) |

Order body: `{customerName, contact, address, paymentMethod, items:[{productId, quantity}]}`. Server returns reference, validated total, status; validation/stock conflicts create no partial order.

Screens: category cards, product detail, cart, checkout, confirmation, admin product editor, order/sales dashboard.

## 6. Rules and edge cases

- Only active, in-stock products can be ordered.
- Totals come from **server-side prices**, never the browser.
- Validate each submitted quantity **before** merging duplicate product IDs; then validate merged cart + stock.
- Prevent duplicate submission (one-time checkout token).
- Revenue = COMPLETED orders only; checkout confirmation ≠ reportable sale.
- Checkout creates a PLACED order. Only an authenticated, authorized admin may complete it; reject an already-completed order and distinguish a missing ID from an invalid status.
- Complete with an atomic conditional update on ID and `PLACED` status; check affected rows. If none changed, check existence to report missing versus invalid status. Concurrent attempts must not complete the same order twice.
- Seed three COMPLETED orders for the demo.
- Show contact details to admins only.

## 7. Pseudocode summary

```
Checkout(cart, customer, method, requestKey):
    validate quantities, merge by product ID, validate fields/method/requestKey
    begin transaction; reserve requestKey uniquely (else rollback)
    for each item: check active + current price + stock
        decrement stock conditionally; failure → rollback STOCK_CONFLICT
        record quantity + unit-price snapshot
    total = Σ snapshot qty × unit price
    save PLACED order + lines atomically (failure → rollback SAVE_ERROR)
    refresh changed catalog rows; return confirmation(reference, total)

CompleteOrder(id, actor):
    require authenticated authorized admin
    begin transaction
    UPDATE orders SET status = 'COMPLETED' WHERE id = idParameter AND status = 'PLACED'
    if affected rows == 1: commit; return success
    if order with id does not exist: rollback; return NOT_FOUND
    rollback; return INVALID_STATUS

Add(product, row): if full → CATEGORY_FULL; if duplicate → DUPLICATE
    catalog[row, count[row]] = product; count[row]++
Remove(row, col): shift later entries left; clear last; count[row]--
```

## 8. Acceptance tests

| Area | Test | Expected |
|------|------|----------|
| Array | Remove middle product | Remaining order preserved, last slot null |
| Array | Add to full row / missing ID | Clear capacity or not-found error |
| Checkout | Two submissions race for last unit | Stock never below zero |
| Checkout | Mixed cart with one out-of-stock item | Checkout fails, all stock restored |
| Checkout | Tampered price/qty/total in payload | Server ignores, recomputes |
| Validation | Empty cart, zero/negative qty, missing address, unsupported payment | Rejected |
| Persistence | Restart | Orders/array order unchanged; deactivated products remain in past orders |
| Payment | COD/GCash chosen | Shown as selection only; no payment success claimed |
| Completion | Authorized admin completes PLACED order | Success; status becomes COMPLETED |
| Completion | Two authorized requests concurrently complete the same PLACED order | Exactly one succeeds; the other is rejected as invalid status |
| Completion | Complete an already-COMPLETED order / missing ID | Invalid status / not found, respectively |
| Authorization | Unauthenticated request / authenticated non-admin attempts completion | Denied; status unchanged |
| Revenue | Include PLACED and COMPLETED orders; retry completion | Only COMPLETED totals counted once, including the three seeded demo orders |

## 9. Build steps

1. Define sample categories/products/capacity; build + test the array independently of the DB.
2. Create schema and repositories; load the array; catalog CRUD with capacity checks.
3. Build catalog and cart; add transactional checkout + order snapshots; then admin + sales views.
4. Connect browser via Fetch; handle errors/loading; run acceptance checks.

## 10. Open decisions

- Confirm product fields.
- Category/slot limits (proposed default: 6 categories × 10 slots — marked approved in docx).
- GCash verification: record only (approved).
- Delivery out of scope (approved).
- Catalog orders do NOT create queue tickets (approved: separate apps).
