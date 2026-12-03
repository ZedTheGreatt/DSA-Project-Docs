# Build Plan — Milestones, Order, Workflow

Synthesis of the spec's build order, ULTRON's implementation blueprint, VISION's architecture review, and F.R.I.D.A.Y.'s workflow package.

> Day-to-day Git/GitHub commands for the two-person team: see `12-git-workflow.md`.  
> Machine and tool installation (SDK, Git, editor): see `13-tools-setup.md`.

---

## 1. Recommended build order

**Skeleton → Array → Queue → Graph → Stack → Linked List → Tree → Demo hardening**

This follows the spec's own order (Array first sets the shared pattern; Stack before Linked List/Tree so the shared career seed exists). VISION suggested moving Graph last because it is self-contained and can slip without blocking others — treat that as a fallback if Graph runs long, not the default.

| Week | System | Why here |
|------|--------|----------|
| 1 | Baseline + Array | Proves the full pattern once: structure → repo → service → endpoint → UI; auth, error envelope, seed |
| 2 | Queue | Hardest concurrency case, while the transaction+memory-refresh pattern is fresh; adds per-store locking + recovery |
| 3 | Graph | Independent; Dijkstra + validation; unit-testable without UI |
| 4 | Stack | Introduces per-session state + shared Career schema/seed |
| 5 | Linked List | Needs week 4's career seed; adds versioning + reorder |
| 6 | Tree | Needs week 4 schema; pure validation, shortest path to finished demo + hardening |

Dependencies: systems 2–4 need only week 1. Systems 5–6 reuse week 4's career content/schema.

## 2. Project scaffold (per app)

| System | App project | Test project | Port |
|--------|-------------|--------------|------|
| Array | `TechnoHub.Array` | `TechnoHub.Array.Tests` | 5001 |
| Queue | `TechnoHub.Queue` | `TechnoHub.Queue.Tests` | 5002 |
| Graph | `SupplierFinder.Graph` | `SupplierFinder.Graph.Tests` | 5003 |
| Stack | `MedicalCareer.Info` | `MedicalCareer.Info.Tests` | 5004 |
| Linked List | `MedicalCareer.Presentation` | `MedicalCareer.Presentation.Tests` | 5005 |
| Tree | `MedicalCareer.Pathway` | `MedicalCareer.Pathway.Tests` | 5006 |

Layout inside each existing system folder:

```
<System Folder>/
├── <App>/                Program.cs, appsettings.json
│   ├── Api/              endpoints, DTOs, validation, auth filters
│   ├── Domain/           entities + custom structure
│   ├── Services/         business rules
│   ├── Data/             Db.cs, schema, seed, repositories
│   └── wwwroot/          html/css/js (Fetch)
└── <App>.Tests/          xUnit, references <App>
```

Each app copies a small `Shared/` helper folder (`Db`, `Auth`, `ErrorEnvelope`, `Cents`, `SeedGuard`) — no shared class library, preserving independent runnability.

### Scaffolding commands (Array shown; repeat per app)

```powershell
cd "C:\Users\Zedrick\Desktop\CODE\DSA 6 Data Structures System Project"
dotnet new sln -n Dsa6
dotnet new gitignore

dotnet new web   -n TechnoHub.Array       -o "Array - Online TechnoHub System\TechnoHub.Array"
dotnet new xunit -n TechnoHub.Array.Tests -o "Array - Online TechnoHub System\TechnoHub.Array.Tests"
dotnet add "Array - Online TechnoHub System\TechnoHub.Array" package Microsoft.AspNetCore.OpenApi
dotnet add "Array - Online TechnoHub System\TechnoHub.Array" package Microsoft.Data.Sqlite --version 10.0.15
dotnet sln add "Array - Online TechnoHub System\TechnoHub.Array" "Array - Online TechnoHub System\TechnoHub.Array.Tests"
dotnet add "Array - Online TechnoHub System\TechnoHub.Array.Tests" reference "Array - Online TechnoHub System\TechnoHub.Array"
dotnet run --project "Array - Online TechnoHub System\TechnoHub.Array"
```

Checklist:
- [ ] `dotnet --version` is 10.x (10.0.404 / 10.0.115 or later)
- [ ] `Microsoft.AspNetCore.OpenApi` added manually (`dotnet new web` does **not** include it)
- [ ] `Microsoft.Data.Sqlite` pinned to **10.0.15**
- [ ] xUnit major chosen: v2 (default scaffold, 2.9.3) or v3 (`xunit.v3` 4.0.3, added manually)
- [ ] Root `Directory.Build.props` with `Nullable` + `ImplicitUsings` enabled
- [ ] `.gitignore` covers `bin/ obj/ App_Data/ *.db*`
- [ ] Fixed port per app in `appsettings.json:Kestrel:Endpoints` (not only launchSettings)
- [ ] Per-app capacities in config (`Catalog:Rows/Slots`, `Queue:WaitingCapacity=50`)
- [ ] Admin seed password via `dotnet user-secrets`, hashed with `PasswordHasher<T>`
- [ ] Antiforgery token endpoint + `X-CSRF` header on all non-GET
- [ ] Cookies `HttpOnly` + `SameSite=Strict`; unique cookie name per app + explicit Data Protection `SetApplicationName`
- [ ] SQLite path resolved from `ContentRootPath`; `journal_mode=WAL`, `busy_timeout=5000`, `PRAGMA foreign_keys=ON` per connection

## 3. Per-phase task checklist

### Phase 0 — Setup
- [ ] Close blocking decisions in `09-decisions-log.md`
- [ ] Repo scaffold: solution, 6 app + 6 test projects, `.gitignore` (D1)
- [ ] Shared folder skeleton + README with real commands (D1)
- [ ] Shared CSS/JS, Fetch wrapper, loading/empty/error components (D2)
- [ ] GitHub labels, PR template, branch naming live (D2)
- [ ] Smoke test: one endpoint + one page on localhost (both)

### Phase 1 — Array (pattern-setter)
- [ ] `CatalogArray`: packed rows, counts, capacity/duplicate errors (D1)
- [ ] xUnit: insert, search, update, remove-with-shift, full row (D1)
- [ ] Schema + repositories + ordered startup load (D1)
- [ ] Products/orders endpoints; transactional conditional stock decrement (D1)
- [ ] Catalog, product, cart, checkout, confirmation screens (D2)
- [ ] Admin product editor + COMPLETED-only sales view + completion command (D2)
- [ ] Browser: tampered payload, double submit, mixed out-of-stock cart (D2)

### Phase 2 — Queue
- [ ] `TicketRing`: `Ticket?[]`, head/tail/count, modulo wrap (D1)
- [ ] xUnit: wraparound, FIFO after reuse, empty/full, store isolation (D1)
- [ ] Schema, daily number allocation, ring rebuild from WAITING (D1)
- [ ] take-next/done/claim: per-store `SemaphoreSlim` + conditional status update (D1)
- [ ] Intake form + multi-store ticket receipt + full-store message (D2)
- [ ] Queue board + processing/claim lanes (D2)
- [ ] Browser: two take-next, repeat claim, restart recovery (D2)

### Phase 3 — Graph
- [ ] `WeightedGraph`: add/remove edge, neighbors, Validate() (D1)
- [ ] Dijkstra + predecessor path rebuild (D1)
- [ ] xUnit: 5 km example, same origin, unreachable, negative weight (D1)
- [ ] Seed 8 locations/edges; supplier-search endpoint (D1)
- [ ] Buyer search + ranked results, unreachable labelled (D2)
- [ ] Static SVG from coordinates, "graph-based demo distance" label (D2)
- [ ] Supplier registration + admin location/edge editor (D2)

### Phase 4 — Stack
- [ ] `SummaryStack`: `SummaryItem[]`, top = −1, capacity 20, duplicate reject (D1)
- [ ] xUnit: push/pop/peek, empty undo, full push, session isolation (D1)
- [ ] Session cookie + per-session stack + per-session lock; snapshot save (D1)
- [ ] Career list, info modal (OK/Next), keyboard access (D2)
- [ ] Summary panel: Undo/Clear/Save + saved list (D2)
- [ ] Browser: Next never pushes, duplicate OK, two sessions (D2)

### Phase 5 — Linked List
- [ ] `SlideList`: head/tail/count, insert-after, detach, move (D1)
- [ ] xUnit: head/middle/tail edits, empty, one node, boundaries (D1)
- [ ] Ordered load; publish one transaction + conditional version check (D1)
- [ ] Viewer with position, boundary, empty states (D2)
- [ ] Editor: add/edit/delete/reorder/preview (D2)
- [ ] Browser: stale version rejected, script in body renders as text (D2)

### Phase 6 — Tree
- [ ] `CareerTree`: add child, DFS/BFS, path via parents, iterative traversal (D1)
- [ ] Build/validate: one root, missing parent, cycles, reachability (D1)
- [ ] xUnit: root-only, 7 nodes, self-parent, delete-with-children (D1)
- [ ] Seed 7 nodes; pathway + path endpoints (D1)
- [ ] Explorer, node detail, path summary, list fallback (D2)
- [ ] Admin editor with server-validated error messages (D2)

### Phase 7 — Demo hardening
- [ ] Fresh-clone run of all six; commands pasted into README (D1)
- [ ] Reset + seed script verified on empty DB (D1)
- [ ] One boundary case rehearsed per system (both)
- [ ] One-page structure summary per system: invariant + complexity (both)
- [ ] Known limitations + decision log current (both)
- [ ] Offline fallback screenshots (D2)

## 4. Two-developer split

| Developer 1 | Developer 2 |
|-------------|-------------|
| C# data structures, service logic, SQLite migrations, API, xUnit tests | Interface, sample fixtures, API integration, browser acceptance tests |

Workflow: agree on flow/payloads together → one issue per testable feature → small branches → PR checklist → integrate as soon as one flow works → demo together (D1 shows structure before/after, D2 runs browser flow + boundary case).

## 5. Issue and branch conventions

- Issue title: `[Array] Checkout rejects mixed out-of-stock cart`
- Fields: `system, type (structure/api/ui/test/docs), owner, status, dependency, acceptance, test evidence`
- Labels: `sys:array`, `owner:d1`, `blocked`, `contract`
- Branch: `array/checkout-atomicity` (system prefix, one system per branch)
- PR checklist:
  - [ ] `dotnet build` + `dotnet test` pass locally
  - [ ] Assigned structure drives the feature (state shown before/after)
  - [ ] No DB files, secrets, or real contact data committed
  - [ ] API changes recorded in decision log
  - [ ] QA lines ticked with evidence
  - [ ] Reviewed by the other developer; squash merge

## 6. QA checklist (copy per system)

- [ ] Normal path — one full flow end to end
- [ ] Structure — invariant holds after each mutation (show state)
- [ ] Boundary — empty, full, missing ID, capacity limit
- [ ] Invalid action — rejected with message, no partial write
- [ ] Duplicate/concurrency — double submit, simultaneous action
- [ ] Persistence — restart reproduces state and structure order
- [ ] Auth — unauthenticated admin call returns 401/403, not just a hidden button
- [ ] UI states — loading, empty, error, keyboard-only, narrow screen
- [ ] Data — invented data only; sources + review dates on medical content

## 7. Concurrency rules (cross-system, from VISION)

- **Never `lock` across `await`.** Use one `SemaphoreSlim` per aggregate (global catalog, per-store ring, per-session stack) held across both DB write and memory write.
- Rebuild order: construct the new structure, then swap the reference atomically — never patch in place mid-read.
- Always `ORDER BY display_order, id` (with tiebreak) so restart tests are deterministic.
- SQLite: `PRAGMA foreign_keys=ON` per connection (off by default); `busy_timeout` to avoid "database is locked" under concurrent Take Next.
- Cookie auth + JSON Fetch needs an antiforgery token endpoint + header; `SameSite` alone is not enough.

## 8. Handoff template

```
Repo / branch / commit:
Apps, ports, DB paths:
Commands (verified on: <date>): restore | build | test | run <app> | reset+seed
Seed data (counts, how to regenerate):
Implemented vs proposed endpoints:
Known issues + issue links + workaround:
Next 3 tasks and owner:
Blocked on:
Last verified: <date> — what was actually run
```
