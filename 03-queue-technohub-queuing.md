# System 2 — TechnoHub Queuing System (Queue)

**Folder:** `Queue - TechnoHub Queuing System/`
**Data structure:** Array-backed circular queue, one per store
**Original sketch:** `references/02-queue-technohub-queuing.jpg`
**Status:** Spec drafted from docx (2 Dec 2026); no code yet

---

## 1. Purpose and scope

Customers receive numbered tickets for selected stores. Staff track processing, completion, and claims. Each store serves tickets in FIFO order; tickets issued for one request share a transaction reference.

**In scope:** intake form, transaction reference, one ticket per store, per-store queue board, take-next, done, claim, admin store dashboard.
**Out of scope (v1):** cancellation, no-shows, reprioritization, transfers (they break strict FIFO and need team approval).
**Capacity:** 50 waiting tickets per store. Ticket format `A-001`, resets daily per store.

## 2. Roles and workflow

| Role | Steps |
|------|-------|
| Customer/intake | Enter name, contact, address if needed, store + request details → receive transaction reference + store ticket |
| Store staff | View waiting list → take next → process → mark done → mark claimed |
| Administrator | Configure stores, manage staff access, view queue counts (sales summary only if added to scope) |

Lifecycle: **WAITING → PROCESSING → DONE → CLAIMED**. Each transition is a server-side command that verifies current state and store; repeated/out-of-order transitions are rejected; timestamps recorded per stage.

## 3. Data structure — circular queue

**Fields:** `Ticket?[] slots, head, tail, count, capacity`.

**Invariants**
- Only WAITING tickets live in the ring. DONE/CLAIMED stay in the database.
- `head` = oldest waiting ticket; `tail` = next free slot. Both wrap modulo capacity.
- `count` distinguishes empty from full when `head == tail`.
- FIFO order holds within each store; stores never affect each other.

**Operations**

| Operation | Behavior | Time |
|-----------|----------|------|
| Enqueue | Write at tail, advance tail | O(1) |
| Dequeue | Read head, clear slot, advance head | O(1) |
| Peek, count | Read head / read count | O(1) |
| Waiting snapshot | Walk `count` slots from head | O(n) |
| Find/cancel arbitrary ticket | Scan + rebuild ring in original order | O(n) |

Space O(K) per store. Enqueue on full / dequeue-peek on empty return explicit errors.

**Wraparound example:** capacity 3 → enqueue 101, 102, 103 → take 101 → enqueue 104 into reused slot → next takes return 102, 103, 104.

## 4. Data model (SQLite)

| Table | Columns |
|-------|---------|
| stores | id, name, active |
| transactions | id, reference, customer_name, contact, address, created_at |
| tickets | id, transaction_id, store_id, sequence_no, ticket_date, daily_no, request_details, status, created_at, processing_at, done_at, claimed_at |
| staff | id, account fields, store_id |

Unique `(store_id, sequence_no)` for durable FIFO; unique `(store_id, ticket_date, daily_no)` for displayed numbers. Allocate both inside the transaction.

## 5. Consistency and recovery

- Hold a **per-store lock** around every mutation: conditional DB update first, then ring update.
- Prevent double-taking with `UPDATE ... WHERE status = 'WAITING'`; zero rows affected = conflict.
- After rollback or failed in-memory update: reload that store's ring from WAITING tickets ordered by `sequence_no`.
- At startup: rebuild every ring the same way; load PROCESSING/DONE tickets separately.
- The server derives the next ticket — never trusts a ticket ID from the browser for take-next.

## 6. API and screens

| Method + path | Purpose |
|---------------|---------|
| `POST /api/transactions` | Create transaction + store ticket(s) |
| `GET /api/stores/{id}/queue` | Ordered waiting list |
| `POST /api/stores/{id}/take-next` | Take oldest waiting ticket |
| `POST /api/tickets/{id}/done` | Mark done |
| `POST /api/tickets/{id}/claim` | Mark claimed |
| `GET/POST /api/admin/stores`, `GET /api/admin/stores/{id}/summary` | Store admin |

Screens: intake form, ticket confirmation, per-store queue board, processing/done/claim board, admin dashboard.

## 7. Pseudocode summary

```
SubmitIntake(customer, storeRequests):
    validate; lock selected stores in stable ID order
    split distinct stores by free capacity; if none → queues_full(full)
    begin transaction; create one shared reference
    for each eligible store: assign daily number; save WAITING ticket
    commit (else rollback SAVE_ERROR)
    enqueue committed tickets at tails; reload any failed ring
    return reference, issued tickets, full stores

Enqueue(ticket): if count == capacity → FULL
    slots[tail] = ticket; tail = (tail+1) mod capacity; count++

TakeNext(store):
    lock ring; if count == 0 → EMPTY
    ticket = slots[head]
    conditional WAITING→PROCESSING commit (fail → reload, CONFLICT)
    clear slot; head = (head+1) mod capacity; count--
    return processing ticket + refreshed board
```

## 8. Acceptance tests

| Area | Test | Expected |
|------|------|----------|
| Ring | Wraparound, empty, full, FIFO after slot reuse | Correct order, explicit errors |
| Concurrency | Two simultaneous Take Next | Each gets a different ticket |
| Lifecycle | Repeat done/claim; skip a state | Rejected with conflict |
| Capacity | Enqueue when full | Queue-full message |
| Isolation | Act on Store A | Store B order unchanged |
| Recovery | Restart with waiting + processing tickets; DB failure | Rings rebuilt in sequence order |
| Browser | Intake → ticket → take next → done → claim | Full flow works |

## 9. Build steps

1. Implement + unit-test the circular queue first (wraparound, empty/full, FIFO after reuse).
2. Ticket repository, restart recovery, status commands.
3. Intake form + staff board; demo wraparound and independent queues.
4. Browser end-to-end test.

## 10. Open decisions

Confirmed/approved in docx: multiple stores per customer = yes (one ticket per store under one reference); ticket format `A-001` daily reset; capacity 50; cancellation out of scope.
Still open: intake fields; staff permissions; business-day cutoff; whether product/sales reporting belongs in the queue app.
