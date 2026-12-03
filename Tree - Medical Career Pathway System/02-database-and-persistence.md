# Tree implementation phase 02 — Database and persistence

> **Planning, not implementation:** Paths, transaction steps, and tests below are proposals; no database, seed, or tests are claimed to exist.
>
> This is Tree-specific Phase 02 within **whole-project Phase 6 — Tree**, not whole-project Phase 2. The linked local source documents may be behind merged baseline `6b3d7d4`; inspect that revision with `git show 6b3d7d4:<source-file>`.

## Goal

Persist a Tree app's records in its own SQLite database, rebuild a complete ordered in-memory snapshot on startup, and make validated edits durable without exposing partial changes.

## Prerequisites and dependencies

- [Phase 01](01-data-structure.md) provides a tested builder and validation rules. Whole-project setup supplies the proposed .NET 10 app/test projects and SQLite package; verify actual installed versions when implementation starts.
- The build plan places shared career content/schema work in whole-project Phase 4. Reuse agreed source material and relevant schema concepts, not a live database: each application remains independently runnable with its own database. A single source list is still proposed, not approved.
- Content categories, reviewer/approver, and the meaning of the `active` flag are not settled. The demonstration requires **all** nodes to be active, not merely an all-active initial seed. Before general use, choose and enforce a public-visibility policy covering inactive nodes, inactive ancestors, and the root across overview, detail, and path; do not silently filter or expose them.
- Before full-node edits are implemented, agree on stale-write detection, such as an expected node version or ETag. The exact token and API contract are still proposed, not decided.

## Proposed responsibilities and files

All paths below are under `PROJECT_ROOT/Tree - Medical Career Pathway System/`, with `PROJECT_ROOT` the parent of `docs/`.

- `MedicalCareer.Pathway/Data/Db.cs`: resolve this app's database path from its content root; configure every connection.
- `MedicalCareer.Pathway/Data/Schema.sql` and `Data/PathwayRepository.cs`: create and access `career_nodes` using parameterized SQL; read records in deterministic order; carry out transactional changes.
- `MedicalCareer.Pathway/Data/PathwaySeed.cs`: seed the illustrative seven-node tree on a genuine first initialization, not on every startup.
- `MedicalCareer.Pathway/Services/PathwayStore.cs`: own the global in-process tree snapshot and serialize writes while coordinating repository and domain validation.
- `MedicalCareer.Pathway.Tests/Data/PathwayPersistenceTests.cs`: proposed SQLite integration tests using isolated temporary databases.

Proposed columns from the Tree spec: `id` (unique primary key), nullable `parent_id` (self-reference), `title`, `description`, `display_order`, `source_title`, `source_url`, `last_reviewed`, and `active`. A `NULL` `parent_id` denotes the root. A node-version column is one possible addition for stale-write detection, pending the agreed contract. Foreign keys and uniqueness help, but cannot replace whole-tree validation.

## Ordered implementation checklist

1. [ ] Configure an app-specific database path, not the Stack or Linked List database. Per connection enable `foreign_keys=ON` and a `busy_timeout` of 5000 ms; configure WAL for the file-backed database. Use parameterized SQL and keep database files and secrets out of version control.
2. [ ] Create the schema through the project's chosen initialization/migration approach. Enforce unique IDs and the parent foreign key; validate the one-root, connectivity, and cycle rules in the domain builder as well.
3. [ ] On first initialization, transactionally seed the seven-node fixture from Phase 01. Record that initialization so an existing empty or corrupt database is **not** silently replaced with demo data. A later startup must not duplicate or overwrite user edits.
4. [ ] Store source and review fields **per node**. Placeholders must be plainly labelled “illustrative / not reviewed”; an absent citation or review date must be displayed as unverified, not invented. Keep the fields nullable for such placeholders; do not claim an item is verified without a real source and an actual review. **Proposed for user approval:** require every node to have a real source and review date before release. This stronger release gate is not an approved baseline decision; the baseline permits labelled placeholders and the reviewer remains open.
5. [ ] Load all persisted records with `ORDER BY display_order, id`, build and validate the complete tree, then atomically publish the **internal** snapshot. Loading all records for validation does not determine public visibility. If existing records are invalid, report an initialization error and do not silently serve a partial tree or reseed.
6. [ ] For each edit, acquire one `SemaphoreSlim` for the Tree app's aggregate. Within a transaction read the current records; for a full-node edit, compare the submitted expected version/ETag or equivalent against the current node under the chosen contract and reject a missing or stale value without a write. Apply the change to candidate records, build/validate the candidate **before commit**, write the change and update its concurrency token atomically, commit, then atomically swap in the validated snapshot. If a generated ID requires an insert first, perform it inside the transaction and validate the resulting candidate before commit.
7. [ ] On a known pre-commit failure, roll back and reload the persisted state under the same lock. If the commit outcome is uncertain, reconcile from SQLite before reporting a definite outcome; if reload fails, make the service unavailable rather than serve a snapshot known to be stale. Never modify the published snapshot in place.
8. [ ] Release the lock in all paths. The lock coordinates one app process; do not claim multi-process or direct-database-writer safety without an additional concurrency design.

## Failure cases to handle

- Missing parent or duplicate ID: database constraints or the candidate builder reject the edit; neither a partial row nor a new snapshot is published.
- Existing rows with multiple roots, a detached cycle, or other invalid shape: startup/load fails clearly, even if the database accepted the rows.
- Attempt to delete a parent: reject while **any** child remains, including records whose `active` handling is not yet decided.
- Write/commit/reload failure: do not acknowledge an uncommitted save or continue knowingly with stale memory. Do not tell the user a possibly committed change definitely failed before reconciliation.
- Serialization protects the in-process read–validate–commit–swap sequence, but alone cannot stop a stale full `PUT` from overwriting a prior edit. Require the agreed expected-version/ETag or equivalent check; reject a mismatch rather than silently replacing the newer node.
- Until a general visibility policy is selected, the proposed demo guard rejects public reads if any stored node is inactive; it must not leak an inactive ancestor through a detail or path response.

## Proposed focused tests and expected results

- First initialization produces the seven nodes in Phase 01; initializing again leaves exactly those seven and preserves a later edit.
- After editing a leaf title and restarting with the same temporary database, loading returns the new title and the same root, parents, and sibling order.
- Insert same-parent IDs `8` and `9` with equal order in reverse insertion order: before and after restart, their order is `8, 9`.
- A foreign-key violation or duplicate primary key in an isolated test database fails and leaves the row count unchanged. Feed duplicate/missing-parent records from a test repository into the builder as well; do not disable production foreign keys to make a test pass.
- Given invalid persisted input from a test repository—one root plus a detached `2 ↔ 3` cycle—load returns an error and publishes no tree.
- Force an exception after a database write but before commit: the transaction rolls back; both a fresh database read and the reloaded snapshot equal the pre-edit state.
- Start two valid, overlapping additions under Nursing: both successful responses correspond to persisted nodes and the final snapshot contains both in deterministic order. Inject reload failure separately: reads/writes report unavailable rather than returning a known-stale tree.
- Two editors read the same node and concurrency token. The first full edit succeeds and receives a new token; the second submits the old token and is rejected as stale under the agreed contract. A fresh database read and snapshot retain the first edit.
- With no visibility policy selected, an inactive ancestor and active descendant make the proposed all-active demo guard reject public overview, detail, and path reads without returning node content. Before general use, test those same cases against the explicitly chosen policy.
- Inspect an unreviewed sample node: source/review fields are present in the record contract and the missing review is represented as unverified, not as a fabricated date.

## Phase completion criteria

- [ ] A valid tree survives restart with the same structure and sibling order.
- [ ] Candidates are validated before commit; transaction and failure-injection tests show no partial pre-commit writes.
- [ ] Invalid existing data blocks publication; the chosen stale-write check rejects an old full edit and preserves the first edit.
- [ ] The all-active demo guard is enforced; public visibility, including inactive ancestors, is decided and tested before general use.
- [ ] Demo content is explicitly illustrative, and genuine sources/review dates are not invented.
- [ ] Record the actual test command and result only after the proposed projects exist.

## References and next phase

- [Tree system specification](../07-tree-medical-career-pathway.md)
- [Shared architecture](../01-architecture.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- Next: [03 — Services and API](03-services-and-api.md)
