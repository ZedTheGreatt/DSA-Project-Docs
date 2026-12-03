# Stack Phase 5 — Testing and Demo Implementation Plan

**Goal:** Prove the Stack system's data-structure behavior, session isolation, saved-snapshot recovery, security, accessibility, and educational-content boundaries in one reproducible handoff.

**Architecture:** Run automated structure, repository, service, and HTTP tests against isolated fixtures, then rehearse the browser flow against a disposable local database. Record evidence separately for unsaved in-memory state and durable, session-owned saved snapshots.

**Tech stack:** Proposed .NET 10, xUnit, SQLite, ASP.NET Core integration tests, and a current browser. Browser automation is optional; do not claim it exists until added.

> **Reading convention:** These five Stack phases subdivide **whole-project Phase 4 — Stack**; this is not whole-project Phase 5 (Linked List). All files, commands, fixture names, and expected results are proposed, not records of tests already run. Code paths are relative to the project workspace root, the parent of `docs/`; application repository scope remains open.
>
> The linked local source copies may be behind merged baseline `6b3d7d4`. From the `docs/` repository root, inspect every relevant source with `git show 6b3d7d4:<source-file>`, for example `git show 6b3d7d4:05-stack-medical-career-information.md`.

## Prerequisites and test ownership

- [Stack Phase 1](01-data-structure.md): tested array-backed stack and snapshot type.
- [Stack Phase 2](02-database-and-persistence.md): content and transactional saved-summary repositories.
- [Stack Phase 3](03-services-and-api.md): trusted cookie identity, per-session locking, protected endpoints, and confirmed API contracts.
- [Stack Phase 4](04-user-interface.md): working browser flows and a keyboard-accessible information window.
- Open choices must be resolved before testing the affected behavior: information-window close action, label format, empty-stack save behavior, xUnit major, and any proposed current-summary GET/load-preview contract. Browser-close/restart persistence and cookie lifetime remain open; this plan does not invent an expected result for them.
- Assign a qualified reviewer before releasing real medical content. Each real claim needs its source and review date; fixtures can be labelled placeholders, but are not evidence of medical accuracy.

## Proposed files and responsibilities

- `Stack - Medical Career Information System/MedicalCareer.Info.Tests/Domain/SummaryStackTests.cs`: stack invariants, ordering, duplicates, capacity, and copy behavior.
- `.../MedicalCareer.Info.Tests/Data/SummaryRepositoryTests.cs`: transactional save/rollback, ordering, snapshots, and owner-filtered queries.
- `.../MedicalCareer.Info.Tests/Services/SummaryServiceTests.cs`: same-session races, per-session isolation, and business-rule errors.
- `.../MedicalCareer.Info.Tests/Api/SessionApiTests.cs`: cookie identity, CSRF, admin authorization, restart recovery, and end-to-end HTTP flows.
- The app's eventual run/readme instructions: actual verified restore/build/test/run commands, fixture setup, expected output, limitations, and verification date. Their exact location is not decided here.

## Test setup and ordered checklist

- [ ] Use a fresh **disposable test database**, test-only protection key ring, and test-only admin credentials. Never reset or delete an existing user database. Ensure no database files, keys, credentials, or real personal data are committed.
- [ ] Prepare 21 distinct synthetic item IDs with non-medical fixture text; use A → B as an active Next link and one terminal item. Label these as test/demo placeholders. They exercise capacity without manufacturing medical citations or reviews.
- [ ] For any real demo content, record the actual source title/URL and actual review date on each item. Label unreviewed or placeholder material; a qualified review is a release gate, and the reviewer is still open.
- [ ] Run structure tests first, then repository tests, then service/API tests; investigate failures before proceeding. Keep test databases and cookie containers independent between cases.
- [ ] Run the complete Stack test project and capture its actual output and date. Repeat the server-only restart and two-session tests with the real app configuration, not only an in-memory fake.
- [ ] Perform the browser scenarios below with one normal browser session S1 and a separate browser profile/private session S2. Do not assume two tabs in one profile are different sessions.
- [ ] Rehearse the demo, including a boundary error, keyboard access, source/review-date display, and a clear explanation of what survives restart.
- [ ] Record actual commands, environment, pass/fail evidence, reviewer status, unresolved choices, and limitations in the eventual handoff. Do not report proposed tests as passed.

## Automated verification matrix

These are **expected results after implementation**:

1. **Structure:** new stack → empty; push A, B → snapshot `[A, B]`, peek B, pop returns B and leaves `[A]`. A second A → `DUPLICATE`; after clearing, 20 distinct items fit; the 21st distinct item → `FULL` and leaves the first 20 unchanged. Clear empties and permits reuse.
2. **Navigation:** Next from A to B without OK changes the displayed item but not the stack; Next from the terminal item reports `END_OF_SEQUENCE` and leaves both current item and summary unchanged.
3. **Persistence:** save S1 `[A, B]`, then edit the current source record for A → loaded saved title/body remain the original `[A, B]`. The ordered rows rebuild a new stack with B at the top.
4. **Ownership:** S1's save appears in S1's list/load; S2's list omits it and S2's request for its known ID returns the same not-found outcome as an absent ID. A forged owner field does not change this.
5. **Atomic failure:** inject a failure after the header and first item insert → `SAVE_ERROR`, no header or items committed, and the working stack is unchanged.
6. **Concurrency:** two simultaneous OK requests for the same item → one success and one duplicate; at 19 distinct entries two different simultaneous OKs → one success, one full, exactly 20 entries. Concurrent Save/OK yields a complete before-or-after snapshot, never partial contents.
7. **Server restart:** save `[A, B]`, stop/start the server against the same database and persisted Data Protection keys, and replay S1's same still-valid cookie → S1 can list/load `[A, B]`; S2 remains denied. No browser restart is needed, and unsaved in-memory state may be gone.
8. **Security and corruption:** tampered cookie, missing/invalid CSRF token on non-GET mutations including DELETE, and unauthenticated admin write → denied without a state change. A corrupted saved stack with duplicate IDs or over 20 entries → explicit failure, not a partial preview.
9. **Content:** source title/URL and review date round-trip for items; real release content has an actual citation and qualified review. HTML-like item text renders as text and unsafe link schemes are not clickable.

After the projects exist, from the project workspace root the proposed commands are:

```powershell
dotnet restore "Stack - Medical Career Information System/MedicalCareer.Info.Tests/MedicalCareer.Info.Tests.csproj"
dotnet build "Stack - Medical Career Information System/MedicalCareer.Info/MedicalCareer.Info.csproj"
dotnet test "Stack - Medical Career Information System/MedicalCareer.Info.Tests/MedicalCareer.Info.Tests.csproj"
dotnet run --project "Stack - Medical Career Information System/MedicalCareer.Info/MedicalCareer.Info.csproj"
```

Expected: restore/build/test succeed and the app starts using its configured local endpoint. These are proposed commands, not results; capture the real URL and output when they are actually run.

## End-to-end demo script

Use only the disposable demo dataset. Show placeholder labels if using synthetic content; do not describe a placeholder as a medical fact.

1. In S1 open A; point out its source/review-date fields and the educational notice. Choose **OK** → summary `[A]`.
2. If the agreed OK behavior closed the window, reopen A; if it stayed open, continue there. Choose **Next** to B → B appears, summary stays `[A]`. Choose **OK** → `[A, B]`; if the window closed, reopen or navigate to B, then OK B again → duplicate message and still `[A, B]`.
3. If the window is still open, close it using the agreed accessible action. Choose **Undo** → B disappears, leaving `[A]`; reopen or navigate to B, then OK B again → `[A, B]`. If the window remains open, close it before Save. Save using the agreed label behavior. The saved list contains the new summary.
4. Using the authorized editor and test data, edit A's current body; open the saved preview → it still shows the original A snapshot followed by B. Show the source/review fields without implying they were historically snapshotted.
5. In separate session S2, open saved summaries → S1's save is absent. A direct request for its known ID also returns no content. S2's own current stack remains separate.
6. Leave S1's browser session open, restart only the server with the same SQLite file and protection keys, and reuse its still-valid cookie → S1 can list/load the ordered saved preview. Explain that the unsaved in-memory stack is not promised to survive.
7. Clear the current working stack, OK 20 distinct labelled fixtures, then OK a 21st distinct item. Expected: full message and no overwritten entry. Clear and Undo → explicit empty message. Verify the chosen accessible dialog close action and show keyboard-only operation.

## Failure cases and recovery notes

- Database unavailable or write fails: display `SAVE_ERROR`; no partial save or claim of success. Keep the user's working stack unchanged.
- Protection keys lost or cookie invalid: old saved data must not become accessible to a different session; the same-cookie recovery requirement depends on retaining the keys and cookie validity.
- Source missing, stale, or unreviewed: label or withhold the material as appropriate; do not represent it as reviewed or release real claims without qualified review.
- Current content is edited after a save: show the saved title/body snapshot, not a silently updated version. Historical citations are not included in the specified snapshot schema.
- Restart, session expiry, and other sessions are distinct cases. Browser-close/restart behavior and cookie lifetime remain open; do not promise either persistence or loss.

## Completion criteria

- [ ] Automated structure, persistence, concurrency, ownership, security, and restart cases have actual passing output recorded.
- [ ] The end-to-end flow is observed in two separate sessions, including source display, Next without push, duplicate rejection, Undo, Save, restart, and access denial.
- [ ] Full/empty, rollback, keyboard, narrow-screen, loading/error, and safe-rendering scenarios are demonstrated with evidence.
- [ ] The handoff distinguishes implemented features from proposals, labels synthetic fixtures, lists all unresolved choices, and identifies the real-content reviewer as open until assigned.

## References

- [Stack system specification](../05-stack-medical-career-information.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
- [Stack Phase 1 — Data structure](01-data-structure.md)
- [Stack Phase 2 — Database and persistence](02-database-and-persistence.md)
- [Stack Phase 3 — Services and API](03-services-and-api.md)
- [Stack Phase 4 — User interface](04-user-interface.md)
