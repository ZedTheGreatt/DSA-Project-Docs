# Linked List — Phase 2: Database and Persistence

**Status:** Implementation plan, not existing code or tests. This is Phase 2
of the Linked List system; the whole-project build plan calls the entire
Linked List system **Phase 5**.

**Goal:** Rebuild a published slide list from SQLite and publish an ordered
draft atomically without losing IDs or overwriting a newer version.

**Architecture:** SQLite is the durable record. Load published rows in
position order into the Phase 1 list; publish by traversing the draft and
writing all changes and a version increment in one transaction. Viewers read
the last durably committed published state, not an editor's unfinished work.

## Prerequisites and dependencies

- [Phase 1](01-data-structure.md) provides tested nodes, traversal, and stable
  IDs. Whole-project Phase 0 provides the app/test scaffold and database
  setup conventions.
- The Stack system's career content/schema is a dependency for the eventual
  seed. A shared career source or schema **does not mean a shared database**:
  this independently runnable app has its own SQLite database.
- Each medical content item needs a source and review date, but who reviews
  it, the actual sources/dates, and the demo careers are open. Use clearly
  labelled invented fixtures in tests; do not present a fabricated
  reviewer, source, or review date as a real approval. An unreviewed
  placeholder does not satisfy medical-content acceptance.
- Whether drafts persist across refresh/restart, where they live, and their
  isolation/ownership are unresolved. A temporary in-editor draft is a
  possible first implementation, not an approved persistence decision.
- PowerPoint import/export is outside the MVP; this phase persists the
  application's own slide data only.

## Proposed files and responsibilities

Paths are relative to the project root containing `docs/`; none is claimed
to exist.

- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Data/Db.cs`:
  open this app's database and configure each connection.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Data/Schema.sql`:
  create the career, presentation, and slide tables and constraints.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Data/PresentationRepository.cs`:
  load a consistent published snapshot and perform a version-checked publish.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Data/CareerSeed.cs`:
  seed only agreed career content into this app's database.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation.Tests/PresentationRepositoryTests.cs`:
  exercise real SQLite constraints, transactions, reloads, and conflicts.

Proposed repository contract: `LoadPublished(presentationId)` returns a
published version plus a linked list, or a not-found/error result;
`Publish(presentationId, expectedVersion, orderedSlides)` returns the new
version, a conflict, a validation failure, a confirmed storage failure, or an
unknown outcome when commit cannot be confirmed. A response can also be lost
after a known commit. Exact C# types and signatures are implementation
choices, not existing APIs.

## Ordered implementation checklist

1. [ ] Create `careers(id, title, active)`,
       `presentations(id, career_id, title, status, updated_at, version)`,
       and `slides(id, presentation_id, title, body, position, source_url,
       last_reviewed)` from the source model. Use a slide primary key,
       foreign keys, and a unique `(presentation_id, position)` constraint.
       Keep the career and slide IDs stable; positions may change.
2. [ ] Resolve the SQLite path from the app content root. Use parameterized
       SQL, enable `foreign_keys=ON` on **each** connection, configure WAL
       and `busy_timeout=5000`, and keep the database and secrets out of Git.
3. [ ] Read the published presentation's version and slides as one consistent
       snapshot; order rows by `position, id`, then append each row into the
       Phase 1 list. Rebuild links rather than persisting pointers. Detect
       invalid stored order/IDs instead of quietly producing a corrupt list.
4. [ ] Agree and document the initial version and status representation
       before implementing creation. An unpublished presentation must not be
       exposed as a published one. Existing published slides remain visible
       while an editor changes a separate draft.
5. [ ] Validate the draft's ordered IDs, content and metadata before writing.
       Reject duplicate IDs and IDs belonging to a different presentation;
       distinguish valid new IDs from existing IDs by the chosen ID
       contract. Do not let a client move another presentation's slide.
6. [ ] Start a transaction and conditionally increment the presentation
       version only when it equals the supplied base version. A zero-row
       update must become a conflict or not-found result, as appropriate,
       and must not write any slides. Recheck ID ownership as part of the
       transaction and rely on the database's keys/constraints as the final
       guard against concurrent ID collisions.
7. [ ] In that **same** transaction rewrite rows, positions, content,
       metadata, status, and update time as applicable. Delete removed slides
       and insert new ones without changing retained slide IDs. Commit only
       after every operation succeeds. For a pre-commit error, attempt
       rollback and report unchanged data only after confirming that no
       commit occurred or that rollback completed. A connection loss or
       error during commit may leave the outcome unknown; do not assert that
       it rolled back.
8. [ ] After commit, return the new version. If the implementation keeps an
       in-memory published cache, build a complete replacement and swap it
       only after commit; on confirmed rollback/conflict discard or reload
       stale state. On an unknown outcome, invalidate the affected cache and
       reconcile against a fresh consistent SQLite read; do not treat an
       earlier read as final if the write could still be in flight. If there
       is no cache, read from SQLite instead.
9. [ ] Preserve `source_url` and `last_reviewed` through load and save.
       The source's example save payload omits the review date, so agree the
       DTO mapping before implementation rather than silently erasing it.

### A safe position rewrite to test

One **proposed** SQLite strategy reserves negative positions only while the
transaction is uncommitted:

1. Require all existing committed positions for this presentation to be
   nonnegative and represent the final draft as positions `0..n-1`.
   Reject unexpected negative committed values; do not guess at a repair.
2. After the conditional version update, move each existing row to a distinct
   temporary position `-1`, `-2`, and so on. These values do not overlap the
   old or final nonnegative positions.
3. Delete rows omitted from the draft, then insert new rows and give retained
   rows their distinct final positions. No two incoming slides may receive
   the same final position.
4. Commit the whole operation. A confirmed pre-commit rollback restores the
   old positions, content, and version. If commit or its acknowledgement is
   uncertain, reconcile the durable result instead of assuming rollback.
   Normal readers on other connections must never observe temporary positions.

The schema for this strategy must permit temporary negative positions inside
the transaction; a `CHECK(position >= 0)` would reject the rewrite. Enforce
nonnegative **committed** positions in the publish/load logic and verify them
in tests. A different strategy is acceptable only if it also avoids every
unique-position collision and preserves atomic visibility.

## Failure cases to handle

- Stale base version or a duplicate/cross-presentation ID: reject the entire
  publish; the stored version, order, and content do not change.
- A database constraint or other failure known to occur before commit:
  attempt rollback; once rollback/no commit is confirmed, report a storage
  error and retain the old snapshot. Do not claim rollback on that basis
  alone if the transaction outcome cannot be confirmed.
- Connection loss during commit, or a lost response after commit, leaves
  the caller uncertain. Preserve the open draft; fetch the published
  version and ordered content separately and compare them to the submitted
  snapshot. Do not claim success, failure, or rollback without evidence, and
  do not blindly retry. A read of the old version alone is inconclusive if
  the original request could still commit.
- A concurrent writer may encounter a lock/timeout. Report a retryable
  storage failure only after confirming that no commit occurred or that
  rollback completed; otherwise report an unknown outcome. A later explicit
  retry still uses the version check, so a now-stale base must be rejected.
- Missing/unpublished presentation, invalid committed positions, and foreign
  key violations must be explicit errors, not fabricated empty data.
- Do not expose another editor's unfinished draft, and do not claim a draft
  survives a refresh or restart until that policy is decided and implemented.

## Tests and expected results

Use an isolated temporary SQLite database per test; these are proposed tests,
not results from an existing suite.

- Load rows saved as `A@0`, `B@1`, `C@2`: list traversal is `[A,B,C]`,
  reverse traversal is `[C,B,A]`, and the returned version is the one stored
  with that snapshot.
- Publish `[C,A,B]` from version `v`: success returns `v+1`; reload produces
  `[C,A,B]` at positions `0,1,2`, with the same IDs and metadata. A separate
  database connection never observes negative positions.
- Publish a draft adding `D`, editing `A`, and removing `B`: all three
  changes appear together after commit; `A`, `C`, and `D` have unique IDs
  and positions; `B` is absent.
- Inject a failure after temporary positions and the version update but
  before commit, using a test-only fault or trigger. After confirmed
  rollback, the stored version, rows, contents, and order are exactly their
  pre-test values, with no negative committed positions.
- Commit `[C,A,B]` from `v`, then simulate loss of the result before the
  caller receives it. The caller treats the outcome as unknown and retains
  its draft; a fresh read shows the complete version `v+1` and `[C,A,B]`.
  No automatic retry or assertion of rollback occurs. If a read still shows
  `v` while the request might be in flight, the outcome stays unresolved.
- Two drafts read `v`: publish the first; publishing the second with `v`
  returns conflict and leaves the first publish unchanged. Also exercise two
  concurrent attempts: at most one succeeds; a busy result is not success
  and a later stale retry conflicts.
- Duplicate ID, an ID owned by another presentation, or a deliberately
  corrupt committed negative position: reject with no partial mutation.
- Reopen the database after a successful publish: the same IDs, content,
  source/review metadata, version, and forward/backward order are restored.
- Read while another connection is publishing: each complete result is the
  old version with old slides or the new version with new slides, never a
  mixture. Missing and unpublished presentations do not leak draft slides.

After the proposed project exists, run from the project root:

```powershell
dotnet test "Linked List - Medical Career Presentation System\MedicalCareer.Presentation.Tests\MedicalCareer.Presentation.Tests.csproj" --filter "FullyQualifiedName~PresentationRepositoryTests"
```

Expected: all selected repository tests pass. The command is a future check;
it has not been run against an implementation.

## Phase completion criteria

- [ ] Ordered load, stable IDs, restart, and metadata round trips pass.
- [ ] Reorder/add/edit/delete and version increment commit together or not
      at all; the unique-position and concurrent-writer cases pass.
- [ ] Confirmed rollback and unknown commit/response outcomes are handled
      separately, with reconciliation against the durable version and data.
- [ ] Published reads cannot see uncommitted work, and draft persistence and
      ownership are still labelled open rather than presented as decisions.

## References

These relative links point to local copies, which may be behind the
authoritative merged baseline `6b3d7d4`. From the `docs` repository root,
inspect an exact baseline file with `git show 6b3d7d4:<filename>`.

- [Linked List specification](../06-linked-list-medical-career-presentation.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
- Previous: [Phase 1 — Data Structure](01-data-structure.md)
- Next: [Phase 3 — Services and API](03-services-and-api.md)
