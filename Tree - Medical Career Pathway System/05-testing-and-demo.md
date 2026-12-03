# Tree implementation phase 05 — Testing and demo

> **Planning, not implementation:** The following commands, fixtures, and outcomes are a proposed verification plan. Nothing below is a claim that projects, tests, or a passing demo already exist.
>
> This is Tree-specific Phase 05 inside **whole-project Phase 6 — Tree**; the final rehearsal also supports whole-project Phase 7 — Demo hardening. It is not whole-project Phase 5. Relative source links may open local copies older than merged baseline `6b3d7d4`; inspect it with `git show 6b3d7d4:<source-file>`.

## Goal

Prove the complete browser → API → custom tree → SQLite flow, its failure behavior, and recovery after restart; rehearse a transparent seven-node educational demo.

## Prerequisites and dependencies

- Implement [01 — Data structure](01-data-structure.md), [02 — Database and persistence](02-database-and-persistence.md), [03 — Services and API](03-services-and-api.md), and [04 — User interface](04-user-interface.md) first.
- Confirm the actual xUnit major, project paths, API contract, local admin setup, and SQLite path. The proposed independent Tree app is `MedicalCareer.Pathway`, with `MedicalCareer.Pathway.Tests`; port `5006` is a project-plan default, not evidence a server is running.
- The overall plan expects relevant career schema/content work from the Stack phase. Shared source material does **not** imply a shared database. Source/reviewer approval, final career content, inactive-node policy, the stale-write contract, and whether saved paths are ever desired remain open.
- The demo requires all nodes to be active. Before general use, decide and enforce public visibility for inactive nodes, inactive ancestors, and the root across overview, detail, and path.

## Proposed responsibilities and files

Application/test paths are under `PROJECT_ROOT/Tree - Medical Career Pathway System/`, where `PROJECT_ROOT` is the parent of `docs/`.

- `MedicalCareer.Pathway.Tests/Domain/CareerTreeTests.cs`: unit-level shape, traversal, path, and candidate-validation checks from Phase 01.
- `MedicalCareer.Pathway.Tests/Data/PathwayPersistenceTests.cs`: isolated SQLite, restart, transaction, ordering, and concurrency checks from Phase 02.
- `MedicalCareer.Pathway.Tests/Api/PathwayApiTests.cs`: route, authorization, antiforgery, and validation checks from Phase 03.
- Proposed app `README.md` or team handoff: actual setup/run commands, test evidence, limitations, and any safe demo reset instructions; do not claim such a file currently exists.
- Manual browser checklist below: desktop, narrow viewport, keyboard, and end-to-end demo. Use invented fixture data; never use a real person's records.

## Ordered verification checklist

1. [ ] Prepare an isolated test database. Confirm the demo contains **at least seven nodes across the whole tree**, not seven at every level, and that all are active whenever the demo is served. Do not reset an existing database without the owner's authorization.
2. [ ] Run the domain, persistence, and API test suites described in earlier phases. Capture the actual commands, results, date, and environment; rerun failed checks after fixing their cause.
3. [ ] Run the complete viewer and authorized admin flow below against the app. Verify changes in the UI and via a fresh API read; restart and check persistence.
4. [ ] Exercise invalid shapes, unauthorized/tampered requests, missing antiforgery, a forced pre-commit failure, and overlapping writes. Confirm failures do not create a partial change.
5. [ ] Check keyboard use, 320-pixel viewport, loading/error/retry states, safe text rendering, and source/review status.
6. [ ] Rehearse the structure explanation and boundary cases. Record any remaining open decision or limitation; use offline screenshots only as a fallback, not as proof that the live tests passed.

### Proposed commands, once projects actually exist

Run from `PROJECT_ROOT` and adjust to the real project locations and chosen configuration:

```powershell
dotnet restore "Tree - Medical Career Pathway System\MedicalCareer.Pathway.Tests\MedicalCareer.Pathway.Tests.csproj"
dotnet build "Tree - Medical Career Pathway System\MedicalCareer.Pathway.Tests\MedicalCareer.Pathway.Tests.csproj"
dotnet test "Tree - Medical Career Pathway System\MedicalCareer.Pathway.Tests\MedicalCareer.Pathway.Tests.csproj"
dotnet run --project "Tree - Medical Career Pathway System\MedicalCareer.Pathway\MedicalCareer.Pathway.csproj"
```

Expected after implementation: restore/build succeed; the test command reports all implemented tests passed; the app starts on its configured localhost endpoint. These are **expected outcomes**, not observed results. Record the real test count and failures rather than copying this expectation as evidence.

## End-to-end scenario with expected results

Use the seven-node illustrative fixture from Phase 01: root `1 Medical Careers`; `2 Doctor`, `5 Nursing`, and `6 Allied Health` under root; `3 General Practice` and `4 Specialties` under Doctor; `7 Diagnostics` under Allied Health. These labels are placeholders, not verified pathway claims.

1. **View:** Open the configured local app, expand root and Allied Health, select Diagnostics. Expect `Medical Careers → Allied Health → Diagnostics`, node details, and an explicit unreviewed/illustrative label where review is missing.
2. **Add:** Sign in as the authorized admin, obtain the antiforgery token, and add an illustrative child under Nursing. Expect a successful response, one new server-assigned ID, and that child under Nursing in deterministic order. Save the new ID for the remaining checks.
3. **Read through all layers:** Select that child. Expect a root-first path `[1, 5, newId]`; a fresh API read and UI show the same parent, title, source/review state, and child order.
4. **Reject bad actions:** Attempt to delete Allied Health while Diagnostics is attached. Expect `HAS_CHILDREN` and no change. Attempt to move Allied Health beneath Diagnostics. Expect `INVALID_TREE`, no change, and path to Diagnostics still `[1, 6, 7]`.
5. **Restart:** Stop and restart only the test app, preserving its database. Expect the new Nursing child, unchanged Diagnostics path, and the same sibling order. Sign in again if required by the configured session.
6. **Authorization and CSRF:** Signed-out edits fail; a signed-in edit without a valid token fails. Fresh GET and database reads show no unauthorized change.
7. **Rollback:** Force a known failure after a write but before commit in an isolated test environment. Expect a save error, no partial row, and the same tree after reload/restart.
8. **Concurrency:** Submit two valid additions under the same parent at once. If both report success, expect both distinct IDs exactly once after reload and in deterministic order; do not claim protection against other app processes or direct SQLite writers.
9. **Stale edit:** Two editors read the same node and expected version/ETag or equivalent. The first saves a change; the second submits its older token. Expect the agreed conflict response and no second write; a fresh GET and database read preserve the first edit. The UI retains the second draft and shows the current value.

## Other failure and boundary checks

- Unit-level invalid input: no root, two roots, duplicate ID, missing parent, self-parent, detached cycle/disconnected nodes, and a descendant-parent move are rejected; no traversal hangs.
- Root-only input is valid; selecting a missing node is not found; deleting the only root is rejected because the resulting candidate has zero roots.
- Equal-order siblings are sorted by ID before and after restart; a deep chain is traversed without recursion.
- Invalid or unreadable persisted data produces an unavailable/error state, not a partial or silently reseeded tree. Reload failure after a write does not leave a known-stale snapshot in service.
- With no general visibility policy, an inactive ancestor with an active child triggers the proposed unavailable response on public overview, detail, and path without exposing node content. Before general use, verify the selected policy for that case and an inactive root across all three routes.
- A malformed or script-containing title/description is displayed as text; an unsafe source URL is not executable. Missing source/review information stays visibly unverified.
- Two different authorized requests must not rely on a hidden UI button for access control; errors must not expose credentials, internal stack traces, or private data.

## Demo script and explanation

- **Normal flow:** Expand Medical Careers → Allied Health → Diagnostics and show its ordered path.
- **Structure proof:** Show the seven-node whole tree, then add a Nursing child and show it still present after restart.
- **Boundary proof:** Delete Allied Health with its child attached → blocked; move it beneath Diagnostics → rejected.
- **Say:** “This is an N-ary rooted tree: one root, one parent per other node, and no cycles. Search/traversal are O(n). Once a node is found, following parents and reversing takes O(h); finding it by DFS and building the path takes O(n+h) without a retained index. The displayed content is illustrative, not a licensing or admissions guarantee.”
- **Content:** An item must not be called verified without a real source and actual review; label missing source/review data and illustrative examples honestly. The baseline permits labelled placeholders and the reviewer remains undecided. **Proposed for user approval:** require a real source and review date for every node before release; this stronger gate is not an approved baseline decision.

## Phase completion criteria

- [ ] Actual domain, persistence, and API test results are recorded; the end-to-end and browser checks above have evidence.
- [ ] Restart preserves the accepted tree and order; unauthorized, stale, invalid, and known pre-commit-failure cases do not change it.
- [ ] At least seven nodes are visible in the initial whole-tree demo, and the structure plus both rejection cases can be explained.
- [ ] Open decisions and any unreviewed medical content are visible in the handoff; no simulated or expected result is represented as an observed pass.

## References

- [Tree system specification](../07-tree-medical-career-pathway.md)
- [Shared architecture](../01-architecture.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Whole-project demo script](../11-demo-script.md)
