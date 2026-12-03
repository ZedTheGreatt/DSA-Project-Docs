# Demo Script — Final Presentation

One flow per system: a normal path, a structure proof, and one boundary case. Rehearse each; keep this file open during the demo.

---

## 1. Array — Online TechnoHub (port 5001)

**Normal path:** Browse a category → open a product → add 2 items to cart → checkout with name/contact/address → choose COD → confirm → note the order reference.

**Structure proof:** Open the admin product editor; add a product to a full row (capacity error), then remove a middle product and show the row stays packed (remaining order preserved, last slot empty).

**Boundary case:** Submit checkout with one out-of-stock item → expect failure, stock unchanged, cart refreshed.

**Say:** "The catalog is a 2D `Product?[,]` — row = category, column = slot. Removal shifts later entries left, which is O(P)."

---

## 2. Queue — TechnoHub Queuing (port 5002)

**Normal path:** Intake for Store A → receive A-001 → staff board shows it waiting → Take Next → Mark Done → Claim.

**Structure proof:** Issue three tickets, take one, issue a fourth — show the reused slot keeps FIFO order (102, 103, 104).

**Boundary case:** Two staff press Take Next at the same time → each gets a different ticket, never the same one twice.

**Say:** "Each store owns a circular array queue — head, tail, count, modulo wrap. Only WAITING tickets are in the ring; done and claimed tickets live in SQLite."

---

## 3. Graph — Gadget Supplier Finder (port 5003)

**Normal path:** Buyer selects origin + gadget → Find → ranked suppliers with route and total weight → map/static diagram shows the path.

**Structure proof:** Show the 5 km example: A–B 2 km, B–C 3 km, A–C 9 km → shortest path A→B→C = 5 km, not the direct 9 km edge.

**Boundary case:** Search a gadget whose only supplier is on an isolated vertex → supplier appears as "no known route", not hidden.

**Say:** "The graph is a weighted adjacency list; Dijkstra runs once from the buyer, then each supplier's path is rebuilt from predecessor IDs."

---

## 4. Stack — Medical Career Information (port 5004)

**Normal path:** Open a career → read an item → OK (adds to summary) → Next (moves on, does not add) → open summary → Undo → Save.

**Structure proof:** OK on A, OK on B → summary shows A then B → Undo removes B only → re-OK on A is rejected as duplicate.

**Boundary case:** Push 20 items → the 21st returns a clear "summary full" error; Undo on an empty summary returns an empty-stack message.

**Say:** "The summary is an array-backed LIFO stack — `top` starts at −1, Push/Pop/Peek are O(1), and each browser session gets its own stack."

---

## 5. Linked List — Medical Career Presentation (port 5005)

**Normal path:** Choose a career → open presentation → Next/Previous through slides → show current/total position.

**Structure proof:** In the editor, insert a slide after Overview → order becomes Overview → Skills → Education → Work setting → publish → reopen viewer shows the new order.

**Boundary case:** Press Next on the last slide → stays put with a boundary message. Save with a stale version → rejected with a conflict, old version intact.

**Say:** "Slides are nodes in a doubly linked list — `head.previous` and `tail.next` are always null; navigation follows links, not a database sort."

---

## 6. Tree — Medical Career Pathway (port 5006)

**Normal path:** Open pathway → expand Medical Careers → expand Allied Health → select Diagnostics → path summary shows Medical Careers → Allied Health → Diagnostics.

**Structure proof:** Show the 7-node demo tree; add a child under Nursing → appears in order after reload.

**Boundary case:** Try deleting Allied Health while Diagnostics is attached → blocked with "has children". Try moving a node under its own descendant → rejected.

**Say:** "The pathway is an N-ary rooted tree — exactly one root, every other node has one parent, path retrieval follows parents and reverses, O(h)."

---

## Closing checklist

- [ ] All six apps started from a clean database (reset + seed verified)
- [ ] One boundary case rehearsed per system
- [ ] Each system's structure shown before/after a key operation
- [ ] Known limitations stated honestly (demo data, no real payments, no live routing)
- [ ] Decision log and README current
