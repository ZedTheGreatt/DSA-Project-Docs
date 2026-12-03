# Decision Log & Open Decisions

**Format:** `Date | System | Decision and reason | Owner | Status | Link/reference`
**Status values:** Proposed / Accepted / Rejected / Superseded

---

## 1. Decisions and source defaults

| System | Decision | Source status |
|--------|----------|---------------|
| All | One solution, six independently runnable app projects; separate databases and ports; repository scope remains open | Accepted solution shape; DBs/ports proposed defaults |
| All | Local-first deployment, bound to localhost | Proposed default |
| All | .NET 10 LTS, ASP.NET Core Minimal API, SQLite, vanilla JS, cookie auth, xUnit | Baseline |
| Array | 6 categories × 10 slots, config-driven | Approved |
| Array | Revenue counts COMPLETED orders only | Approved |
| Array | Authorized admin completes PLACED orders; three completed orders seeded for demo | Accepted |
| Array | GCash = recorded choice only, no payment integration | Approved |
| Array | Delivery out of scope; stop at order confirmation | Approved |
| Array/Queue | Catalog orders do NOT create queue tickets | Approved |
| Queue | One ticket per store under one transaction reference | Approved |
| Queue | Ticket format `A-001`, resets daily | Approved |
| Queue | 50 waiting tickets per store | Approved |
| Queue | Cancellation out of v1 | Approved |
| Graph | ~8-location seeded demo graph, weights in km, labelled demo | Approved |
| Graph | Static SVG from stored coordinates, labelled graph-based demo distance; no map provider or key | Accepted |
| Graph | Ranking by total route weight, ties by supplier ID | Approved |
| Stack | 20-item summary; second OK on same item rejected | Approved |
| Stack | Next never pushes; only OK pushes | Approved |
| Stack | Saved summaries owned by the server-issued session, no accounts; browser-restart persistence remains open | Accepted ownership |
| Linked List | No PowerPoint import/export in MVP | Approved |
| Linked List | Order changes on publish; viewers see last published version | Approved |
| Tree | 7-node minimum applies to whole demo tree | Approved |
| Tree | Deleting a node with children is blocked | Approved |
| Medical ×3 | Each item carries source + review date; placeholders labelled | Approved |

> Caution: the docx's "Team decision" column mostly echoes proposals rather than recording real decisions (no date/owner). The four explicitly accepted decisions are recorded in §5; other source defaults are not new sign-off.

---

## 2. Phase 0 decisions and blockers

| # | System | Question | Proposed default | Why it blocks |
|---|--------|----------|------------------|---------------|
| B1 | All | Solution shape | Accepted: one solution, six independently runnable apps | Repository scope remains separate and open |
| B2 | Graph | Map mode | Accepted: static SVG from coordinates, labelled "graph-based demo distance" | Demo area and edge-weight sources remain open |
| B3 | Array | How does an order become COMPLETED? | Accepted: authorized admin `PATCH /api/admin/orders/{id}/complete` + 3 seeded completed orders | Lifecycle specified; implementation remains |
| B4 | Medical ×3 | Who approves medical content and review dates? | Zedrick reviews; placeholders labelled | Blocks seeding 3 apps with defensible content |
| B5 | Queue | Business-day cutoff + timezone | Local midnight, Asia/Manila | Decides A-001 duplication across midnight and unique-constraint validity |
| B6 | Stack | Saved-summary ownership | Accepted: server-issued protected-cookie session ID and `saved_summaries.session_key` | Browser-restart persistence and cookie lifetime remain open |
| B7 | All | Deadline, rubric, demo format | 1 live demo + README + docs | Determines scope cuts |

## 3. Decide before the relevant phase

| # | System | Question | Proposed default |
|---|--------|----------|------------------|
| P1 | Array | Product fields; contact retention/visibility | Name, price, stock, description, image optional; contact admin-only, purged on reset |
| P2 | Queue | Intake fields; staff accounts per store | Name/contact/store/request; one login per store |
| P3 | Graph | Supplier verification + contact consent | Business contact only; no buyer PII displayed |
| P4 | Graph | Duplicate-edge policy; direction convention | Minimum weight wins; explicit `directed` flag per edge |
| P5 | Stack | Information window close behavior; summary label format | Modal with close button; "Career summary — <date>" |
| P6 | Linked List | Who edits/publishes; demo careers | Admin only; 2 careers × 4 slides |
| P7 | Tree | Pathway content approver; save selected path? | Same reviewer; not in v1 |
| P8 | Medical ×3 | One shared content source list? | Single list reused across systems 4–6 |
| P9 | All | xUnit major: v2 (default scaffold) or v3 (manual packages)? | v2 default (`xunit` 2.9.3) unless v3 is wanted |
| P10 | All | OpenAPI scaffold: `dotnet new web` + add package, or `dotnet new webapi` + strip sample? | `dotnet new web` + `Microsoft.AspNetCore.OpenApi` package |
| P11 | All | Repository scope for future application code | Open; one solution does not decide repository boundaries |
| P12 | Graph | Demo area and edge-weight sources | Open |
| P13 | Stack | Browser-close/restart persistence and cookie lifetime | Open |

---

## 4. Spec inconsistencies found during review

1. **Graph map contradiction — resolved (B2).** Historical source alternatives conflicted; the live spec now specifies static SVG.
2. **Standalone vs shared solution — resolved (B1).** Independent apps can be projects in one solution; repository scope remains open.
3. **Array sales lifecycle hole — resolved (B3).** The live spec defines admin completion and seeded completed orders.
4. **Stack saved-summary ownership hole — resolved (B6).** The live spec defines session ownership and server-restart behavior; browser-restart persistence remains open.
5. **Queue has no "Functional requirements" subsection** (all other systems do); rules are scattered in invariants/lifecycle text.
6. **"Team decision" column is not a real decision log** — no date/owner; some rows marked "approved" are still open questions elsewhere in the same doc.

---

## 5. Decision log (fill as work proceeds)

| Date | System | Decision and reason | Owner | Status | Ref |
|------|--------|---------------------|-------|--------|-----|
| Not recorded | All | B1: one solution with six independently runnable apps; solution shape does not decide repository scope | Not recorded | Accepted | `00-overview.md` |
| Not recorded | Graph | B2: static SVG from stored coordinates; no provider or key | Not recorded | Accepted | `04-graph-gadget-supplier-finder.md` |
| Not recorded | Array | B3: authorized admin completes PLACED orders; seed three completed orders | Not recorded | Accepted | `02-array-online-technohub.md` |
| Not recorded | Stack | B6: saved summaries owned by server-issued session; browser persistence remains open | Not recorded | Accepted | `05-stack-medical-career-information.md` |
