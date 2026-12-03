# Linked List — Phase 5: Testing and Demo

**Status:** Verification and demo plan, not a report of tests already run.
This is Phase 5 of the Linked List system; the whole-project build plan also
calls the **entire Linked List system Phase 5**. These are different phase
numbering schemes.

**Goal:** Verify and demonstrate the complete viewer-to-editor-to-published
workflow, including failure, safety, persistence, and concurrency cases.

**Architecture:** Test the list in isolation, the repository against a
temporary SQLite database, the API with controlled identities, and the UI
through a browser. The final scenario crosses all layers and proves that a
published ordered list is rebuilt after a restart.

## Prerequisites and dependencies

- Implement [Phase 1](01-data-structure.md), [Phase 2](02-database-and-persistence.md),
  [Phase 3](03-services-and-api.md), and [Phase 4](04-user-interface.md).
- Have a .NET 10 SDK, the selected xUnit major, and a browser. Use the
  Linked List app's own database, not a shared medical-system database.
- Provide a **separate, disposable test database** and test identities; do
  not reset or delete a real database to prepare a test or demo. Obtain any
  admin seed password through the agreed secret mechanism, not source code.
- Who may publish, which careers/slides are in the demo, who reviews medical
  content, actual sources and review dates, and draft persistence/isolation
  are still open. Do not invent answers or present placeholders as reviewed.
- PowerPoint import/export is excluded from the MVP and from demo promises.

## Proposed files and responsibilities

Paths are relative to the project root containing `docs/`; names and test
files are proposed, not claims of completed implementation.

- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation.Tests/SlideListTests.cs`
  and `SlideCursorTests.cs`: link invariants, mutations, and navigation.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation.Tests/PresentationRepositoryTests.cs`:
  SQLite order, transactions, metadata, conflict, and restart behavior.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation.Tests/PresentationServiceTests.cs`
  and `PresentationApiTests.cs`: validation, published visibility,
  authentication, authorization, CSRF, and stale versions.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation.Tests/PresentationEndToEndTests.cs`:
  an isolated cross-layer publish/read/restart scenario if an automated
  integration host is chosen.
- Browser checks and the demo script below are manual until a browser-test
  tool is selected; no new framework or already-existing suite is assumed.

## Ordered verification checklist

1. [ ] Run the Phase 1 list/cursor tests: empty, one node, head/middle/tail
       insertions and deletions, reorder, per-viewer boundaries, invalid
       membership, and forward/reverse invariants.
2. [ ] Run Phase 2 repository tests against disposable SQLite: stable IDs,
       deterministic ordered load, safe temporary positions, transaction
       rollback, unknown commit/response outcomes, version conflict, metadata
       round trip, and restart.
3. [ ] Run Phase 3 service/API tests: published-only reads, validation,
       server-side authentication/authorization including the proposed admin
       read, CSRF, and all protected mutation paths including any exposed
       `DELETE`.
4. [ ] Run the browser scenarios from Phase 4: navigation by links,
       independent viewers, draft preview, explicit publication, text-only
       rendering, keyboard access, narrow layout, and visible error states.
5. [ ] Run the end-to-end scenario below with a fresh isolated fixture and
       record actual versions, statuses, observed output, and any deviations.
6. [ ] Restart the app against the **same test database**, reopen the
       presentation, and compare its version, IDs, metadata, order, and
       forward/backward traversal to the committed result.
7. [ ] Review medical content and demo scope. Factual medical content must
       not be treated as approved until the responsible reviewer, sources,
       and review dates are agreed and recorded for each item. Clearly
       label any placeholders; they can demonstrate the mechanics but do
       not satisfy medical-content acceptance, and unknown dates are not
       fabricated review dates.
8. [ ] Record actual commands and evidence; distinguish a manual browser
       check from an automated test and an unrun test from a passing test.

## End-to-end test and expected output

Use labels `A`, `B`, `C`, and `D` for distinct fixture IDs; use actual IDs
accepted by the chosen ID contract. The example versions below are test
values, not a decision about the app's initial version.

1. **Seed and open.** Arrange one published presentation at version `3`
   with `[A,B,C]` and labelled fictional slide content. Opening it shows
   `A`, position `1/3`. Next shows `B` then `C`; Next at `C` stays at `C`.
   In a second viewer, current remains `A` until that viewer navigates.
2. **Edit without publishing.** Two authorized editors load version `3`.
   The first edits `B`, adds `D`, removes `A`, and reorders the draft to
   `[C,B,D]`; the second makes an unsaved edit to `C`. Preview shows the
   first draft as `[C,B,D]`; a newly opened public viewer still sees the
   complete version `3`, `[A,B,C]`.
3. **Publish.** The first editor submits version `3`. Expected: success,
   version `4`, and a newly opened public viewer sees `[C,B,D]` with the
   edited content. Retained `B` and `C` keep their IDs, `D` appears once,
   and `A` is absent. Read `4` together with exactly that slide set; the
   open editor's draft base is updated to the returned version `4`.
4. **Reject stale work.** The second editor submits its original version
   `3`. Expected: conflict, with the still-open local draft available to
   that editor. The public result remains version `4`, `[C,B,D]`, with no
   partial content or position change. A comparison read does not replace
   the draft; choosing reload warns about discarding edits, and cancel keeps
   the draft, the second editor's edit to `C`, and its original base `3`
   intact.
5. **Save again without reopening.** The first editor makes a second change
   to `B` and saves from the still-open draft. Expected: the request sends
   base `4`, succeeds with version `5`, and public content includes the
   second change with order `[C,B,D]`; no false stale conflict occurs.
6. **Restart.** Restart using the same isolated database. Expected: public
   version `5`, forward `[C,B,D]`, backward `[D,B,C]`, the same IDs and
   source/review metadata, and count `3`.

If the implementation deliberately uses other version values, substitute
the actual base `v` and assert the two confirmed increments to `v+1` and
`v+2`; do not weaken the stale-version assertion.

## Additional failure and safety tests

- **Unique-position rewrite:** Reorder `[A,B,C]` to `[C,A,B]` despite the
  unique `(presentation_id, position)` constraint. Expected: all rows
  commit once at distinct nonnegative final positions; no reader sees
  temporary positions.
- **Injected storage failure:** Cause a test-only failure after the version
  update and temporary position rewrite but before commit. Expected: after
  confirmed rollback, version, slide IDs, content, metadata, and positions
  all equal their old values; the API reports failure.
- **Lost response after commit:** Commit the submitted snapshot from `v`
  and drop the response. Expected: the open editor shows outcome unknown,
  retains its draft, and does not automatically retry or claim rollback.
  A separate read returning `v+1` with matching ordered content and metadata
  shows that snapshot is published; the editor adopts `v+1` as its base and
  keeps any edits made after submission unsaved. A read still showing `v`
  while the original request may be in flight leaves the outcome unknown.
- **Concurrent publishes:** Submit two drafts based on the same version.
  Expected: at most one commits. The other is a conflict or an explicit
  retryable database-busy failure only after confirming that no commit
  occurred or that rollback completed; otherwise its outcome is unknown.
  An explicit retry after the winner commits uses the original base and
  produces a conflict. No mixed published snapshot is visible.
- **Invalid input:** Submit a missing/malformed slide ID, duplicate slide IDs,
  or an ID belonging to another presentation. Expected: validation error and
  no change to either presentation. An absent presentation is not returned
  as an empty draft.
- **Authorization and CSRF:** Try create, publish, and any exposed delete
  without a valid authorized identity and with a missing/invalid CSRF token.
  Expected: each request is rejected server-side, and the stored version and
  slides remain unchanged. Hidden UI controls alone do not satisfy this.
- **Administrative read:** For the proposed admin `GET` of an unpublished
  presentation, an anonymous caller receives proposed `401` and an
  authenticated non-admin test identity without editor/admin permission
  receives proposed `403`. Neither response discloses unpublished metadata
  or its version; the broader editor-permission policy remains open.
- **Explicit delete contract:** If the proposed versioned delete endpoint is
  used, delete `B` from published `[A,B,C]` with the current version.
  Expected: `[A,C]` and one version increment; repeat with the stale version
  and confirm no further change. Removing `B` only from a local draft does
  not call that endpoint or change the public result.
- **Text safety:** Publish a test body containing
  `<img src=x onerror=alert(1)>`. Expected: the exact text is visible, no
  image element is created from it, and no script or alert executes. A
  `javascript:` source is not an active link.
- **UI recovery:** Simulate offline/error, an empty presentation, and a
  stale save. Expected: distinct messages, usable controls, and no false
  success or rollback claim. Read the latest published state separately;
  choosing a draft-replacing reload warns that unsaved edits will be
  discarded. Cancel leaves the draft contents and base version unchanged;
  persistence after refresh is not assumed.

## Demo sequence

1. Show the career chooser and open a labelled, reviewed presentation or a
   clearly labelled placeholder fixture; explain which it is.
2. Show `Head → ... → Tail`, slide IDs, and count for `[A,B,C]`. Navigate
   Next/Previous and demonstrate the first/last boundary.
3. In the editor, add, edit, move, and delete a slide. Show the relinked
   forward/backward sequence and unchanged IDs, then preview without
   publishing. Open a public viewer and show the previously published order.
4. Save and Publish; open a new viewer and show the new order. Explain that
   ordered positions are persisted, but links drive navigation.
5. Show a stale version being rejected and, if prepared in the test
   environment, one rollback or text-as-text safety case.
6. Restart against the same test database and show that the published
   sequence is restored. State known limitations and the open draft and
   medical-review decisions; do not claim PowerPoint support.

## Commands and evidence

Once the proposed projects exist, run from the project root:

```powershell
dotnet test "Linked List - Medical Career Presentation System\MedicalCareer.Presentation.Tests\MedicalCareer.Presentation.Tests.csproj"
dotnet run --project "Linked List - Medical Career Presentation System\MedicalCareer.Presentation\MedicalCareer.Presentation.csproj"
```

Expected: all implemented tests pass; the app starts on its configured local
endpoint. Port `5005` is a proposed project default, not a verified runtime
result. Run the browser checks against the isolated test configuration.

Record, without exposing passwords or tokens:

```text
Date / environment:
Commands actually run:
Automated test counts and failures:
Browser scenarios / observed result:
Test database and restart evidence:
Known limitations / open decisions:
```

## Phase completion criteria

- [ ] Automated list, persistence, service, and API tests pass; browser
      checks and the end-to-end scenario have recorded evidence.
- [ ] A confirmed pre-commit failure or stale rejection does not change the
      published snapshot; an unknown outcome is reconciled without assuming
      rollback or blindly retrying. Confirmed publication survives restart
      with the same order and IDs.
- [ ] Unauthorized changes and script execution are blocked; navigation,
      empty/error states, keyboard use, and narrow layout are verified.
- [ ] Each medical content item has an agreed reviewer, source, and review
      date. If a technical demo uses unreviewed placeholders, label them and
      leave this medical-content criterion unchecked. Report open ownership,
      permissions, demo-career, and draft-persistence decisions rather than
      inventing them.

## References

These relative links point to local copies, which may be behind the
authoritative merged baseline `6b3d7d4`. From the `docs` repository root,
inspect an exact baseline file with `git show 6b3d7d4:<filename>`.

- [Linked List specification](../06-linked-list-medical-career-presentation.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
- Previous: [Phase 4 — User Interface](04-user-interface.md)
