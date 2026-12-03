# Stack Phase 2 — Database and Persistence Implementation Plan

**Goal:** Store career content and owner-scoped, ordered summary snapshots in SQLite without turning the unsaved session stack into shared or automatically durable state.

**Architecture:** A repository reads career items and saves a copied stack as a header plus ordered item snapshots in one transaction. A load queries by both summary ID and trusted session key, then rebuilds a separate stack in confirmation order. Session-cookie validation and request locking are integrated in Stack Phase 3.

**Tech stack:** Proposed .NET 10, `Microsoft.Data.Sqlite` 10.0.15, SQLite, and xUnit; the xUnit major is open.

> **Reading convention:** These five Stack phases subdivide **whole-project Phase 4 — Stack**. Proposed files, interfaces, commands, and tests are future work, not a claim of implementation or passing tests. Code paths are relative to the project workspace root, the parent of `docs/`; repository scope remains open.
>
> Local linked source copies may be behind merged baseline `6b3d7d4`. From the `docs/` repository root, inspect each authoritative file with `git show 6b3d7d4:<source-file>`, for example `git show 6b3d7d4:05-stack-medical-career-information.md`.

## Prerequisites and boundaries

- [Stack Phase 1](01-data-structure.md) provides the tested `SummaryItem`, 20-item stack, and ordered snapshot. Use its actual agreed names if the proposal changes.
- Decide the application code location and xUnit major before scaffolding. The database is proposed to belong to this app; sharing a database with the Linked List or Tree apps is **not** an approved assumption. Career content or seed data can be reused without sharing a database.
- The reviewer for medical content is still undecided. Every real career item needs a cited source and review date; qualified review is required before release. Mark placeholders as such, rather than presenting them as reviewed medical facts.
- Cookie lifetime, browser-close/restart persistence, saved-summary label format, and whether saving an empty stack is allowed remain open. A server-only restart with the same still-valid cookie is a separate required case.

## Proposed responsibilities and files

- `Stack - Medical Career Information System/MedicalCareer.Info/Data/Db.cs`: open the app's SQLite database using a path resolved from the content root; enable foreign keys for **every** connection, WAL, and a 5,000 ms busy timeout.
- `.../Data/Schema.sql`: create the five tables and session-key index below. Schema and migration mechanism are proposals; do not modify or delete an existing database without a migration/backup plan.
- `.../Data/CareerRepository.cs` and `.../Data/CareerSeed.cs`: parameterized career, item, link, source, and review-date access; idempotent, clearly labelled demo fixtures.
- `.../Data/SummaryRepository.cs`: transactional insert, owner-scoped list and load, and ordered reconstruction; it receives a **trusted** session key from the service, never from a request body.
- `Stack - Medical Career Information System/MedicalCareer.Info.Tests/Data/`: isolated, disposable SQLite repository and transaction tests.

## Tables and storage contract

Use the Stack specification's fields:

- `careers(id, title, category, active)`.
- `information_items(id, career_id, title, body, source_title, source_url, last_reviewed, display_order, active)`.
- `item_links(from_item_id, to_item_id, display_order)`.
- `saved_summaries(id, session_key, label, created_at)`, with an index on `session_key`.
- `summary_items(summary_id, item_id, confirmed_order, title_snapshot, body_snapshot)`.

Propose a unique `(summary_id, confirmed_order)` constraint and 1-based `confirmed_order` values; these are implementation choices, not a previously approved numbering convention. Always load with `ORDER BY confirmed_order, item_id` and use a stable ID tie-breaker for other display-order queries. Parameterize values; enable appropriate foreign keys without choosing a cascade that can erase a historical snapshot when source content changes. One possible policy is to deactivate source items instead of deleting their rows; confirm delete/retention behavior before implementing admin deletion.

The saved title and body come from the snapshots captured on OK, not from the current editable item at save or load time. The specified snapshot schema does **not** preserve historical source metadata: displaying the exact source/review date as it existed on OK would need a separate decision and schema change.

## Ordered implementation checklist

- [ ] Create an isolated temporary test database and failing tests for the schema, per-connection foreign keys, and deterministic item/link ordering.
- [ ] Implement schema initialization and the connection factory. Resolve the file location from the app content root, not the shell's current directory; keep database files and protection keys out of version control.
- [ ] Add repository tests for careers, active items, links, source title/URL, and review-date round trips. Use synthetic fixtures clearly marked as not real medical content; seed real claims only with actual sources and dates.
- [ ] Implement parameterized content reads and the minimal content writes required by the later admin service. Define the seed so re-running it does not duplicate records.
- [ ] Write the failing transactional save test: trusted owner S1 and snapshot `[A, B]` produce one header and two items ordered 1, 2. Insert the header and all items in one SQLite transaction; commit only if all succeed.
- [ ] Inject a failure after the header and at least one item insert. Verify rollback removes the entire attempted save and leaves the caller's in-memory stack unchanged.
- [ ] Implement list and load with `session_key = trustedOwner` in SQL; load must include both `id` and `session_key` in the predicate. Do not fetch by ID first and rely only on hiding it later in the UI.
- [ ] Agree whether an empty stack can be saved before implementing that case. Test the chosen contract: either one empty owned header is committed, or the request is rejected and no header is written.
- [ ] Load ordered snapshot rows into a **new** stack by pushing each item in ascending order. Reject a corrupt snapshot that exceeds 20 items or contains duplicate IDs; do not expose a partly rebuilt result.
- [ ] Test content edits after save, unauthorized owner access, and a reopened database. Defer protected-cookie restart verification to [Stack Phase 3](03-services-and-api.md).

## Failure cases and focused tests

These tests are **planned**. S1/S2 are trusted test identities; A/B are distinct, synthetic items.

1. **Save/load order:** save S1 `[A(title="Old A"), B]`; list S1 returns the new header, and load S1 returns `[Old A, B]`, with B at the top.
2. **Immutable snapshots:** after saving, change A's item title/body in `information_items`; loading the saved summary still returns the captured `"Old A"` and old body.
3. **Owner isolation:** after S1 saves ID X, S2's list excludes X and S2's load of known ID X returns not found/no data. S1 can still load X.
4. **Atomic failure:** fail after the first item insert; neither the attempted header nor any of its item rows remain, and the working stack is still `[A, B]`.
5. **Database reopen:** close the test connection, reopen the same isolated database, and load as S1: the same ordered title/body snapshots are returned.
6. **Invalid/corrupt data:** a missing owner/ID returns no result; a deliberately corrupted duplicate or 21-item snapshot is rejected without returning a partial stack. A database write/lock error is surfaced, never reported as a successful save.
7. **Content metadata:** a synthetic fixture's `source_title`, `source_url`, and `last_reviewed` round-trip unchanged; a missing referenced career/link fails according to the enabled foreign keys. A fixture citation is not proof of real-world medical review.

Run the Stack test project using the proposed command in [Stack Phase 1](01-data-structure.md). Expected after implementation: repository and existing structure tests pass; no command has been run for this plan.

## Completion criteria

- [ ] SQLite has the specified tables and indexed session ownership; initialization and all SQL behavior are tested.
- [ ] Save is all-or-nothing, preserves confirmation order and original title/body, and cannot be loaded or listed by another trusted owner.
- [ ] Real content is traceable to sources and review dates; reviewer assignment and any historical source-snapshot requirement remain visibly open.
- [ ] No assumption is made that unsaved stacks survive restart or that different apps share a database.

## References

- [Stack system specification](../05-stack-medical-career-information.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
