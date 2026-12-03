# Team Review — Architecture, Verification, Inventory

Synthesis of the five STARK specialist reviews (3 Dec 2026). This file records findings, not new commitments.

**Current status:** The findings below are historical. See [decision log §2](09-decisions-log.md#2-phase-0-decisions-and-blockers) and [§4](09-decisions-log.md#4-spec-inconsistencies-found-during-review) for the current B1, B2, B3 and B6 decisions and remaining blockers; [§3](09-decisions-log.md#3-decide-before-the-relevant-phase) retains open repository scope and other choices. No decision date or owner is inferred from this review.

---

## 1. VISION — architecture review

**Verdict:** Keep one solution with 6 app + 6 test projects, separate SQLite DBs and ports. Independently runnable, small blast radius.

> Note: VISION's review referenced the earlier `00_PROJECT_CHARTER.md`; that file is now archived under `archive-console-drafts/` and superseded by this doc set.

**Recommended changes:**
- **Shared security library** (`Shared.Web`): auth wiring, antiforgery, SQLite connection factory, error envelope are otherwise copy-pasted six times — six chances to get CSRF/FK pragmas wrong. Runtime independence is unaffected.
- **Cookie collision is real:** cookies scope by host, not port. Six apps on `localhost:500x` with the default `AspNetCore.Cookies` name overwrite each other. Fix: unique cookie name per app + explicit Data Protection `SetApplicationName`.
- **Config:** put ports in `appsettings.json:Kestrel:Endpoints` (launchSettings only applies to `dotnet run`). Resolve SQLite path from `ContentRootPath`, never CWD. Set `journal_mode=WAL`, `busy_timeout=5000`, `PRAGMA foreign_keys=ON` per connection (foreign keys are **off** by default).
- **Build coupling:** `dotnet test` builds all 12 projects, so one broken system blocks every demo. Accept it or use `.slnf` filters.

**Per-system pitfalls:**
| System | Top pitfalls |
|--------|--------------|
| Array | `count[]` is the only packed-row truth; rebuild ID→slot index on every insert/remove; category→row is derived, never persisted; conditional `UPDATE … WHERE stock >= @q` (never read-then-write); merge duplicate IDs after per-quantity validation but before stock checks |
| Queue | `head == tail` is ambiguous — `count` is the only discriminator; commit DB **before** ring mutation, reload on failure; `daily_no = MAX+1` inside the transaction, not `COUNT(*)`; acquire per-store locks in sorted ID order |
| Graph | `int.MaxValue` infinity overflows on `dist + w` — use `long`/`double`/nullable; reject negative weights at startup load as well as admin write; undirected edges must add/remove both directions; duplicate-edge policy undefined |
| Stack | DI lifetime is the isolation mechanism — singleton with instance state = one global stack; must be keyed per server-issued session id with per-session `SemaphoreSlim`; duplicate scan is TOCTOU (lock capacity + scan + push together); `Clear` must null entries, not resize; `saved_summaries` lacks an owner column |
| Linked List | Read `left`/`right` before nulling; single-node delete must set head=tail=null; reject `anchor == node`; version check must be conditional `UPDATE … WHERE version = @base` with rows-affected tested; unique `(presentation_id, position)` reorder needs two-pass temporary positions |
| Tree | Validate the candidate copy on every edit (one root, parent exists, parent ≠ self, parent not descendant, visited count == n); guard `GetPath` with depth > n; inactive intermediate nodes orphan active descendants; children must be ordered by `display_order` (a HashSet loses sibling order) |

**Cross-system:** never `lock` across `await` — use `SemaphoreSlim` per aggregate; build-then-swap references atomically; deterministic `ORDER BY display_order, id`; CSRF token endpoint needed for cookie+JSON; PII lands in two SQLite files — mask contacts, keep DBs out of Git, ship a reset script; systems 4–6 need one shared career seed or the same career is described three ways.

**VISION's top 5 confirmations:** Graph map mode; Array order lifecycle; medical content owner; Queue business-day cutoff; saved-summary ownership. (All captured in `09-decisions-log.md`.)

---

## 2. ULTRON — implementation blueprint

- One solution `Dsa6.sln`; each app gets a copied `Shared/` folder (no shared class library, per standalone decision). Ports 5001–5006; DB at `App_Data/<app>.db` (gitignored). Money in integer centavos. Error envelope `{ code, message, fieldErrors? }`.
- Spec omits sign-in routes → every app adds `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`.
- Key structure classes per system: `CatalogArray`, `TicketRing`, `WeightedGraph`, `SummaryStack`, `SlideList`, `CareerTree` — full method surfaces and endpoint lists are in each system doc and `08-build-plan.md`.
- Extra fixes ULTRON flagged: Array needs `orders.request_key UNIQUE`; Queue needs `stores.code` for the `A-001` letter + a business-day cutoff; Graph should hide the map behind `IMapView` (SVG now, tiles later); Stack needs `saved_summaries.session_key`; Linked List needs a draft-persistence decision; Tree bootstrap: `parentId:null` valid only when count = 0, and never delete the last root.
- 6-week plan: W1 baseline+Array, W2 Queue, W3 Graph, W4 Stack, W5 Linked List, W6 Tree + hardening. Systems 5–6 reuse W4's career schema/seed.

---

## 3. F.R.I.D.A.Y. — workflow package

- 14-file documentation set proposal (this set is a consolidated version of it).
- Phase 0–7 checklist with owners (D1 backend/DSA/API/tests; D2 UI/fixtures/integration/browser tests) — adopted in `08-build-plan.md`.
- Issue/branch/PR conventions, QA template, handoff template, decision-log format — adopted.
- **Historical blocking list:** B1 solution shape, B2 map mode, B3 deadline/rubric/demo format; phase-blocking: B4–B12. This historical numbering differs from the current decision log: current B3 is Array order completion, and B7 is deadline/rubric/demo format.

---

## 4. E.D.I.T.H. — toolchain verification (as of 3 Dec 2026)

| Claim | Verdict | Detail |
|-------|---------|--------|
| .NET 10 is LTS and supported | **Confirmed** | Released 11 Nov 2025; Active; end of support **14 Nov 2028**. Latest patch **10.0.15** (10 Nov 2026); SDK **10.0.404** / 10.0.115. .NET 11 (STS) shipped 10 Nov 2026 — .NET 10 remains valid |
| `dotnet new web` scaffolds Minimal API | **Confirmed, with caveat** | Still "ASP.NET Core Empty"; defaults to `net10.0`. **It does NOT include OpenAPI** — `webapi` / `webapiaot` do |
| Minimal API changes in .NET 10 | **Additive** | Built-in validation (`AddValidation()` + DataAnnotations); OpenAPI **3.1** default; `Microsoft.OpenApi` 2.0 (breaking for transformers only); SSE support |
| Microsoft.Data.Sqlite | **Version fix** | Latest stable 11.0.0; version-aligned with .NET 10 is **10.0.15** — pin that (or choose 11.0.0 deliberately). EF Core SQLite provider is the ORM counterpart (not used here) |
| xUnit | **Version mismatch** | Current major is **v3 (xunit.v3 4.0.3)**; but `dotnet new xunit` in the .NET 10 SDK still scaffolds **v2 (xunit 2.9.3)**. Spec is true but pins the legacy major unless v3 packages are added manually |
| Cookie auth + antiforgery | **Confirmed** | No .NET 10 behavior change; `app.UseAntiforgery()` remains explicit opt-in. Auto-injected CSRF middleware is **.NET 11**, not 10 |
| Kestrel/SQLite/vanilla JS/localhost | **Confirmed** | No structural impact |

**Action items from verification:**
- Scaffold with `dotnet new web` + add `Microsoft.AspNetCore.OpenApi` manually, **or** use `dotnet new webapi` and strip the sample weather endpoint.
- Pin `Microsoft.Data.Sqlite` **10.0.15** in the spec/commands (the docx says "latest" implicitly).
- Decide xUnit v2 (default scaffold) vs v3 (manual packages) before writing tests.

---

## 5. D.U.M.-E & U — spec inventory

- Section map and completeness checklist built for all 6 systems. **Single hard gap:** Queue has no "Functional requirements" subsection. Secondary: Graph/Queue/Stack lack a dedicated "Rules and edge cases" heading despite the doc promising one; Graph's worked example sits under "Data structure".
- 39 de-duplicated open-decision items captured (see `09-decisions-log.md`).
- Top inconsistencies: Graph live-map contradiction; standalone-vs-shared contradiction; Array COMPLETED lifecycle hole; Stack saved-summary ownership hole; "Team decision" column isn't a real decision log.
- Encoding damage in the docx export (arrows/²/dashes replaced by `�`; tree diagram at line 1313 unreadable) — re-export before team review if the source matters.

---

## 6. Verified repo state

- `docs/` now holds the authoritative plan set (this file set).
- `docs/archive-console-drafts/` holds the earlier console-app drafts (00_PROJECT_CHARTER … 08_TEAM_ALLOCATION). They are **superseded** by the docx web spec and must not be built from.
- `prototype/` contains earlier sketch prototypes (`linked list/`, `queue/`, `stack/`, `.playwright-mcp/`); no production code exists yet in any of the six system folders.
- No build, database, or deployment has been performed. All claims in these docs are design-level.
