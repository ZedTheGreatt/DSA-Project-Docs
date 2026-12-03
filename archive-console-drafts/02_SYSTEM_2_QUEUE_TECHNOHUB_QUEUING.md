# System 2 — Queue - TechnoHub Queuing System

**DSA:** Queue (FIFO — first customer in is first served)  
**Folder:** `Queue - TechnoHub Queuing System\`  
**Source:** Image 2 (hand-drawn sketch)

---

## Purpose

A ticket-based queuing system. Customers register with details and receive a transaction number. The system tracks who is "On Process" vs "Done". Admin oversees shop product sales.

---

## Actors

- **Customer** — registers, gets queue number, waits to be served.
- **Admin** — marks customers as done, oversees product sales per shop.

---

## Data Model (Models)

```
Customer
  - TransactionNumber: int
  - Name: string
  - ContactNumber: string
  - Address: string
  - Plan: string?
  - Status: "OnProcess" | "Done"

QueueEntry
  - Customer: Customer
  - EnqueuedAt: DateTime
```

**Queue usage:** FIFO queue of customers waiting to be served.

---

## Services (Logic)

- `QueueService` — enqueue new customer, dequeue/serve next, peek at front.
- `StatusService` — move customer from On Process → Done.
- `AdminService` — admin actions (sales oversight, shop management).

---

## Entry Point (Thin)

`Program.cs` — menu: register customer, serve next, show queue, show done list, admin menu.

---

## Key Screens / Flows (from sketch)

1. **Customer registration** — Name, CN, Address, Plan → Transaction Number assigned
2. **Queue display** — boxes numbered 1–6 (queue positions)
3. **On Process / Done** — two columns; customers move from left to right as served
4. **Admin** — "In charge of products / sales of each shop"

---

## Constraints & Edge Cases

- Empty queue: cannot serve when no customers.
- Duplicate transaction numbers: must be unique/incremental.
- Serving a customer not at front of queue (should not be allowed in strict FIFO).
- Invalid customer input (empty name, bad phone format).

---

## Trade-offs Considered

| Approach | Gain | Give Up | Verdict |
|----------|------|---------|---------|
| Custom Queue class (linked nodes) | Teaches queue internals | More code | ✅ Chosen for DSA learning |
| `Queue<T>` (built-in) | Less code | Hides implementation | Alternative |
| Priority Queue | Serve VIPs first | Not FIFO, violates sketch | Rejected |

**Chosen:** Custom FIFO queue implementation. Matches sketch and DSA goal.

---

## Approval Needed

Confirm: Should admin be able to reorder the queue, or strictly FIFO? Any shop/product sales tracking needed in v1?
