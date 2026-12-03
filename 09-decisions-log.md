# Decision Log & Open Decisions

**Format:** `Date | System | Decision and reason | Owner | Status | Link/reference`
**Status values:** Proposed / Accepted / Rejected / Superseded

---

## 1. Decisions already settled in the docx (treat as Accepted unless challenged)

| System | Decision | Source status |
|--------|----------|---------------|
| All | One solution, six app projects, separate databases and ports | Proposed default |
| All | Local-first deployment, bound to localhost | Proposed default |
| All | .NET 10 LTS, ASP.NET Core Minimal API, SQLite, vanilla JS, cookie auth, xUnit | Baseline |
| Array | 6 categories × 10 slots, config-driven | Approved |
| Array | Revenue counts COMPLETED orders only | Approved |
| Array | GCash = recorded choice only, no payment integration | Approved |
| Array | Delivery out of scope; stop at order confirmation | Approved |
| Array/Queue | Catalog orders do NOT create queue tickets | Approved |
| Queue | One ticket per store under one transaction reference | Approved |
| Queue | Ticket format `A-001`, resets daily | Approved |
| Queue | 50 waiting tickets per store | Approved |
| Queue | Cancellation out of v1 | Approved |
| Graph | ~8-location seeded demo graph, weights in km, labelled demo | Approved |
| Graph | Ranking by total route weight, ties by supplier ID | Approved |
| Stack | 20-item summary; second OK on same item rejected | Approved |
| Stack | Next never pushes; only OK pushes | Approved |
| Stack | Saved summaries per browser session, no accounts | Approved |
| Linked List | No PowerPoint import/export in MVP | Approved |
| Linked List | Order changes on publish; viewers see last published version | Approved |
| Tree | 7-node minimum applies to whole demo tree | Approved |
| Tree | Deleting a node with children is blocked | Approved |
| Medical ×3 | Each item carries source + review date; placeholders labelled | Approved |

> Caution: the docx's "Team decision" column mostly echoes proposals rather than recording real decisions (no date/owner). Treat the table above as defaults, not sign-off.

---

## 2. BLOCKING — resolve before Phase 0 closes

| # | System | Question | Proposed default | Why it blocks |
|---|--------|----------|------------------|---------------|
| B1 | All | One solution with six app projects, or six separate app projects? | One solution, six apps | Spec states both; determines repo/scaffold shape |
| B2 | Graph | Live map or static coordinate diagram? Provider? | Static SVG from stored coordinates, labelled "demo distance" | Spec contradicts itself; live tiles break local-first and need a provider key |
| B3 | Array | How does an order become COMPLETED? (no endpoint exists) | Admin `PATCH /api/admin/orders/{id}/complete` + 3 seeded completed orders | Without it, the sales report is permanently zero |
| B4 | Medical ×3 | Who approves medical content and review dates? | Zedrick reviews; placeholders labelled | Blocks seeding 3 apps with defensible content |
| B5 | Queue | Business-day cutoff + timezone | Local midnight, Asia/Manila | Decides A-001 duplication across midnight and unique-constraint validity |
| B6 | Stack | Saved-summary ownership | Persist a stable `session_key` cookie + `saved_summaries.session_key` column | Spec says "per browser session" but the table has no owner column |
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

---

## 4. Spec inconsistencies found during review

1. **Graph map contradiction.** "Live map?" row: default says "No; static diagram", team-decision column says "Live map"; body says live map with provider TBD. Resolve B2.
2. **Standalone vs shared solution.** Overview says "six standalone apps"; table default says "One solution, six app projects" but decision column says "1 separate app per project". Resolve B1.
3. **Array sales lifecycle hole.** Delivery is out of scope, yet revenue depends on COMPLETED ("COD completes on delivery"). No endpoint/screen moves an order to COMPLETED. Resolve B3.
4. **Stack saved-summary ownership hole.** "Saved per browser session" but `saved_summaries`/`summary_items` have no session/user key, and the acceptance test requires reload after restart. Resolve B6.
5. **Queue has no "Functional requirements" subsection** (all other systems do); rules are scattered in invariants/lifecycle text.
6. **"Team decision" column is not a real decision log** — no date/owner; some rows marked "approved" are still open questions elsewhere in the same doc.

---

## 5. Decision log (fill as work proceeds)

| Date | System | Decision and reason | Owner | Status | Ref |
|------|--------|---------------------|-------|--------|-----|
| | | | | | |
| | | | | | |
| | | | | | |
