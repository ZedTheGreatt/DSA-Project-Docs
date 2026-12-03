# Stack Phase 3 — Services and API Implementation Plan

**Goal:** Connect career navigation and session-isolated stack commands to the saved-summary repository through a protected, testable API.

**Architecture:** The server derives a session key from its own protected cookie, finds that session's stack and semaphore, and performs each stack command under that semaphore. Services enforce business rules; endpoints validate requests, authorization, and antiforgery tokens before calling services.

**Tech stack:** Proposed ASP.NET Core .NET 10 Minimal API, SQLite, cookie authentication, and xUnit. This is a single-process, local prototype design; multi-process coordination is not specified.

> **Reading convention:** These five Stack phases subdivide **whole-project Phase 4 — Stack**. All files, endpoint additions, response shapes, commands, and tests below are proposed unless explicitly sourced; none is evidence of existing code or passing tests. Code paths start at the project workspace root, the parent of `docs/`; application repository scope is open.
>
> Local linked source copies may be behind merged baseline `6b3d7d4`. From the `docs/` repository root use `git show 6b3d7d4:<source-file>` for each authoritative source, e.g. `git show 6b3d7d4:05-stack-medical-career-information.md`.

## Prerequisites and dependencies

- [Stack Phase 1](01-data-structure.md): tested stack, item snapshots, and explicit full/duplicate results.
- [Stack Phase 2](02-database-and-persistence.md): parameterized content access and transactional, owner-scoped saved-summary repository.
- **Accepted B6:** saved summaries belong to the server-issued protected-cookie session ID, without accounts. Browser-close/restart persistence and cookie lifetime remain open; this does not reopen ownership.
- Agree on the xUnit major, app project location, label format, empty-stack save behavior, registry lifetime/cap policy, and any new API contracts before implementing those affected pieces. The reviewer remains open.

## Proposed responsibilities and data flow

- `Stack - Medical Career Information System/MedicalCareer.Info/Services/SessionRegistry.cs`: map each validated session key to **one** stack and `SemaphoreSlim`. A registry can be shared; a single global stack cannot.
- `.../Services/SessionIdentity.cs`: issue an unpredictable server-generated ID in an app-unique, protected cookie and validate it on later requests. Never accept an owner/session ID supplied in a query, route, or JSON body as authority.
- `.../Services/SummaryService.cs`: coordinate OK, Undo, Clear, Save, owner-scoped list/load, and the session lock.
- `.../Services/CareerService.cs`: search/list careers, fetch active items, and choose the next active related item in deterministic link order without touching the stack.
- `.../Api/`: endpoint mappings, request/response DTOs, authorization, antiforgery validation, and the shared error envelope.
- `.../Program.cs`: configure cookies, persistent Data Protection keys, SQLite/repositories, endpoint registration, and admin authentication.
- `Stack - Medical Career Information System/MedicalCareer.Info.Tests/Services/` and `.../Api/`: concurrent service and HTTP integration tests.

Flow: browser → protected cookie + validated request → endpoint → service → per-session stack and/or repository → JSON. `SummaryStack` itself is not responsible for thread safety.

## Endpoint contract

The specification lists these routes; shapes not stated there remain proposals:

- `GET /api/careers?query=`, `GET /api/careers/{id}/items`, `GET /api/items/{id}`: read active career content.
- `POST /api/session/summary/items` with `{ "itemId": ... }`: OK. Recheck missing/inactive item, then duplicate, then capacity under the session lock; capture title/body and push only on success.
- `DELETE /api/session/summary/last`: Undo; `DELETE /api/session/summary`: Clear.
- `POST /api/session/summary/save`: save an ordered copy; exact label format/body rules remain open.
- `GET /api/session/summaries` and `GET /api/session/summaries/{id}`: list and load only the validated session's saves, even if another session knows an ID.
- Authorized CRUD under `/api/admin/careers` and `/api/admin/items`: manage careers, items, sources, review dates, and ordering/links. Exact link-editing request shapes require agreement.

**Contract gaps, not approved decisions:** The listed API has no read of the current unsaved stack. Propose `GET /api/session/summary` for refresh/reconciliation and agree on it before implementing the UI. For Next, propose including the next active related item ID in the item response; a terminal item reports `END_OF_SEQUENCE` and stays visible. The spec does not say whether loading a saved summary replaces the working stack: propose that the existing GET reconstructs and returns a separate preview without mutating it; agree on any future restore command separately. Do not silently turn GET into a state-changing request.

For the unspecified sign-in flow, propose `POST /api/auth/login`, `POST /api/auth/logout`, and `GET /api/auth/me`; for antiforgery and initial session bootstrap, propose `GET /api/antiforgery/token`. These are proposed routes, not routes approved by the Stack specification. Decide whether an empty summary can be saved and test the resulting contract; neither outcome is specified in the baseline.

The bootstrap GET may issue a protected anonymous session cookie when none exists and may supply an antiforgery token. It must not push, pop, clear, or otherwise mutate a working summary, or create/change saved-summary data. Repeated or concurrent bootstrap requests carrying the same valid cookie preserve the same session identity and owner, even if a cookie is reissued. Two initial requests without a cookie cannot reliably be identified as the same browser: do not merge them or trust a client-supplied owner; the client must complete one bootstrap before parallel session commands.

The spec names `MISSING_ITEM`, `DUPLICATE`, `FULL`, `EMPTY`, `SAVE_ERROR`, and `END_OF_SEQUENCE`. Return clear errors without changing state. A shared `{ code, message, fieldErrors? }` envelope and conflict/not-found HTTP statuses are proposals; agree and test the exact status/body contract rather than treating it as already approved. Use an indistinguishable not-found response for another owner's known summary ID and a nonexistent ID.

## Registry bounds and safe cleanup

The registry must be bounded rather than grow indefinitely. Before implementing cleanup, agree on a maximum number of entries, an idle-lifetime policy, whether an idle session with unsaved items may be evicted, and the response when the bound is reached. These policies and their values are **open**; the stack's approved 20-item limit is not a registry-size limit. A proposed approach is configurable capacity and idle expiry with admission rejection or deferral when all entries are active or otherwise ineligible for eviction; never discard active state just to admit another session.

Coordinate lookup, acquisition, expiry, and removal atomically so cleanup cannot replace or evict a session entry while a request holds a lease, is waiting for its semaphore, or is using the lock, including during Save. A lease/reference count and remove-if-still-the-same-entry check are one proposed implementation; recheck idle status under the same synchronization. Never hold a registry-wide lock while awaiting a session semaphore or database work. At the cleanup/request boundary either the request acquires the old entry before cleanup or cleanup finishes before a new entry is created—never two active locks for one session.

If the agreed policy allows an idle entry containing unsaved items to be removed, its in-memory stack can be lost; communicate that risk and report the loss when detectable. If the server cannot determine what was lost, use a general warning that unsaved selections may be gone rather than asserting they were saved. If that cookie remains valid, it still identifies the same saved-summary owner: later access may start with an empty working stack, but owner-scoped saved summaries remain available. If unsaved entries are ineligible for eviction, preserve them and reject or defer admissions as needed rather than exceeding the configured bound. Registry expiry is distinct from cookie lifetime and must not revoke or reassign saved ownership.

## Ordered implementation checklist

- [ ] Write failing tests for two independently issued session cookies and two separate stacks. Implement the session registry so concurrent lookups for one ID share the same state **and** the same semaphore. Do not evict/replace a session entry while an operation still uses its lock.
- [ ] Agree the registry entry cap, idle/unsaved-state eviction policy, and admission behavior; implement bounded cleanup with leases or equivalent coordination. Do not choose an unapproved duration or capacity.
- [ ] Configure the session and admin-auth cookies with distinct app-unique names, `HttpOnly`, and `SameSite=Strict`; use `Secure` when served over HTTPS. Use a stable, app-specific Data Protection application name and purpose, and persist/protect its key ring across server restarts. Keep keys and raw session identifiers out of source control and logs.
- [ ] Validate the cookie before deriving ownership. A missing, invalid, or tampered cookie must not grant access to any previous owner's data; creating a new anonymous session when appropriate must not claim another session's saves.
- [ ] Bootstrap a fresh browser with one GET that establishes the session cookie before starting parallel session commands; verify it does not mutate working or saved summaries. Requests arriving without any established cookie cannot reliably be identified as the same browser; never merge them using a client-supplied owner.
- [ ] Write failing OK/Undo/Clear tests. Under the same per-session `SemaphoreSlim`, check existence/activity, duplicate and capacity in that order; perform each mutation atomically and release in `finally`. Never use a C# `lock` across `await`.
- [ ] Implement Save: while holding that session's semaphore, copy the bottom-to-top snapshot and write its header/items in one transaction. On failure roll back, return `SAVE_ERROR`, and leave the working stack unchanged. Preserve per-session isolation while allowing unrelated sessions to proceed.
- [ ] Implement owner-filtered list/load and the read-only saved preview. If reconstruction is invalid, return an error rather than a partial result. Do not automatically repopulate the unsaved working stack at server startup.
- [ ] Implement content reads/search and deterministic active-link navigation; Next only reads/navigates. Add authorized admin operations and validate item sources, review dates, and link references.
- [ ] Add an antiforgery-token GET endpoint and require its `X-CSRF` token on state-changing requests, including JSON `POST` and `DELETE` and admin actions. In Minimal APIs, use explicit validation/filtering that actually covers DELETE; merely registering middleware or setting `SameSite` is not sufficient.
- [ ] Add admin sign-in/sign-out and cookie authentication/authorization server-side, hash any seeded admin password using the framework hasher, and obtain it through user secrets rather than hard-coding it. Anonymous/unauthorized API calls return 401/403, not admin data; reacquire the antiforgery token after an authentication change.
- [ ] Test a server restart against the same database and persisted protection keys while replaying the **same still-valid cookie**. Do not require a persistent browser cookie for this server-only test.

## Failure cases and focused tests

All are **planned** tests. Use separate cookie containers and disposable databases/key rings owned by the test run.

1. **OK validation:** missing or inactive ID → `MISSING_ITEM`; first OK on A → success; second OK on A → `DUPLICATE`, one A only. At capacity, an existing ID → `DUPLICATE`, a new valid ID → `FULL`; nothing is overwritten.
2. **LIFO/navigation:** OK A, Next to B without OK, then read summary → `[A]`; OK B then Undo → B removed and `[A]` remains. Next at the end → `END_OF_SEQUENCE`, current item and `[A]` unchanged.
3. **Races:** simultaneously OK the same item in one session → exactly one success and one duplicate, with one entry. At 19 items, simultaneously OK two different new items → one success, one full, and 20 unique items. A save racing with OK reflects one complete before-or-after state, not a torn snapshot.
4. **Session isolation:** S1 OKs A, S2 OKs B; each current summary contains only its own item. S2 cannot list or load S1's saved ID, even if it sends that ID or a forged owner field; nonexistent and other-owned IDs have the same outward result.
5. **Server restart:** S1 saves `[A, B]`; restart the server with the same SQLite data and Data Protection keys and replay S1's still-valid cookie → S1 can list/load `[A, B]`. Unsaved in-memory state need not survive. S2 still cannot load it. This does not test browser restart or determine cookie lifetime.
6. **Security:** missing/invalid antiforgery token on each non-GET mutation, including DELETE and admin routes → rejected, no state change. Anonymous admin mutation → 401/403; valid admin sign-in enables an authorized edit, invalid credentials and sign-out do not. A modified protected cookie or client-provided owner cannot access S1's data.
7. **Storage failure:** force save failure after a partial insert → `SAVE_ERROR`, no header/items committed, and the working stack remains intact.
8. **Bootstrap identity and GET safety:** with cleanup held inactive, S1 has working stack `[A]` and a saved summary. Send repeated and concurrent bootstrap GETs with the same valid S1 cookie → all retain S1's identity; `[A]` and saved rows are unchanged. Send two initial bootstrap requests without cookies, even with identical request headers → they cannot be assumed to be the same browser. Use the independently issued cookies to add A to the first session → the second session remains empty and cannot access the first session's saves.
9. **Expiry and in-flight races:** using a fake clock and synchronization barriers, pause an S1 operation holding a lease or waiting on its semaphore, then trigger expiry/cleanup → the entry and lock are not removed or replaced; the operation completes with its intended update, for example `[A]` → `[A, B]`. Race cleanup with a new S1 request → either the request acquires the old entry first or cleanup removes an idle entry first; never two active locks or a partial mutation. Repeat while Save is in flight → the transaction finishes before removal.
10. **Bound and unsaved loss:** use a small test-only cap, not an approved production value. When all entries are active or otherwise ineligible, a new admission is rejected/deferred, while existing sessions can continue and their stacks are unchanged by the admission attempt. If the agreed policy allows idle unsaved eviction, advance the fake clock past the test-only expiry and clean up → the next request with S1's still-valid cookie has an empty working stack, receives a loss notice or a general unsaved-loss warning, and can still load S1's saved snapshot; S2 remains denied. If the agreed policy instead protects unsaved entries, assert cleanup retains them and admission is rejected/deferred at capacity.

Run the Stack test project using the proposed command in [Stack Phase 1](01-data-structure.md). These results are expected **after implementation**, not previously observed.

## Completion criteria

- [ ] All session mutations and saves are serialized per session, with no shared global stack or cross-session read.
- [ ] Bootstrap preserves valid session identity without changing summaries; bounded cleanup and admission have passing expiry, lock-race, and unsaved-state tests using agreed policies.
- [ ] Cookie validation, persisted protection keys, CSRF enforcement, and server-side admin authorization pass the planned security tests.
- [ ] Listed endpoints implement approved rules; proposed additions and unresolved label, load, reviewer, and cookie-lifetime choices are identified rather than presented as decisions.
- [ ] Same-cookie server-restart recovery and transactional rollback are demonstrated against an isolated test database.

## References

- [Stack system specification](../05-stack-medical-career-information.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
- [ASP.NET Core antiforgery guidance](https://github.com/dotnet/aspnetcore.docs/blob/main/aspnetcore/security/anti-request-forgery.md) — check the .NET 10-specific documentation when implementing.
- [ASP.NET Core Data Protection key storage](https://github.com/dotnet/aspnetcore.docs/blob/main/aspnetcore/security/data-protection/implementation/key-storage-providers.md) — protect and retain the local key ring.
