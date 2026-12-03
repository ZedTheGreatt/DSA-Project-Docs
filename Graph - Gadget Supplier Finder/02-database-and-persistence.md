# Graph implementation phase 2 — Database and persistence

**Goal:** Make SQLite the durable source of locations, connections and supplier offerings, and rebuild a validated graph safely after startup and changes.

**Numbering:** This is the Graph system's phase 2 of 5, not whole-project phase 2; the complete Graph system belongs to **whole-project phase 3**.

**Baseline:** This plan uses merged documentation commit `6b3d7d4`. Linked local source copies may be behind it; the references give commands for the baseline contents. All application files, schemas and tests below are **proposed**, not already implemented.

## Prerequisites and dependencies

- Complete [Graph phase 1](01-data-structure.md), including the approved duplicate/direction policy and its tests. Use its invented A–E fixture for tests, not as real geography.
- The shared app scaffold uses .NET 10, `Microsoft.Data.Sqlite` **10.0.15**, and the chosen xUnit major. The project root is the parent of `docs/`; application repository boundaries are still open.
- The final demo needs about eight locations with edge weights in kilometers. **P12 remains open:** obtain the demo area and edge-weight sources before presenting a final seed; development and integration tests can use clearly fictional data meanwhile.
- The Graph spec says to load “active locations,” but its `locations` table lists no active field. Decide and document how a location qualifies for loading before finalizing the schema and graph-loading query; do not silently assume an approved soft-delete policy.

## Proposed responsibilities and data flow

Paths below are relative to the project root, under `Graph - Gadget Supplier Finder/`:

- `SupplierFinder.Graph/Data/Db.cs` — open the app-specific database relative to `ContentRootPath`, enable foreign keys on **each** connection, and configure the documented WAL/busy-timeout settings.
- `SupplierFinder.Graph/Data/Schema.sql` and `Data/Seed.cs` — create/version the schema and seed invented, repeatable demo data without overwriting existing user data.
- `SupplierFinder.Graph/Data/GraphRepository.cs` — parameterized location/connection reads and writes inside transactions.
- `SupplierFinder.Graph/Data/SupplierRepository.cs` — parameterized supplier, gadget and offering persistence; never return contacts to a public caller by default.
- `SupplierFinder.Graph/Services/GraphStore.cs` — own the in-memory graph snapshot, synchronization and reload/recovery; the database, not this cache, is authoritative.
- `SupplierFinder.Graph.Tests/GraphPersistenceTests.cs` — use a separate temporary test database, never a real or shared demo database.

The proposed tables follow the source: `locations(id, label, latitude, longitude)`, `graph_edges(id, from_location_id, to_location_id, weight, unit, directed)`, `suppliers(id, business_name, contact, address, location_id, active)`, `gadgets(id, name)`, and `supplier_gadgets(supplier_id, gadget_id)`. `searches` is optional; do not add buyer-contact retention without a demonstrated need and a policy.

The source proposes an explicit `directed` flag. Its exact persisted direction convention and duplicate-edge behavior remain part of open decision P4. Once agreed, a loader must reproduce the intended one-way versus two-way adjacency entries and reject invalid or inconsistent rows.

## Ordered implementation checklist

1. [ ] Write temporary-database tests for schema creation and foreign-key enforcement. Configure every opened connection with `foreign_keys=ON`; add keys, required-field checks and non-negative-weight checks as supported, while still validating at the application boundary.
2. [ ] Define coordinate validation: finite latitude in `[-90, 90]` and longitude in `[-180, 180]`. Validate existing endpoint IDs, finite non-negative weights, the chosen direction convention, and the one-unit-per-graph rule before loading or saving edges.
3. [ ] Implement deterministic reads, ordered by stable IDs, and build a **new** graph using phase 1. If stored data is invalid, fail visibly rather than publishing a partial graph.
4. [ ] Save related changes in a SQLite transaction. For example, supplier registration that creates a location and offerings must commit all of them or none. Use parameterized SQL.
5. [ ] Coordinate every relevant graph/catalog write with snapshot capture for searches. A simple **proposed** approach is one app-level `SemaphoreSlim`: hold it through the DB transaction and reload, and briefly acquire it when capturing the supplier data and matching immutable graph snapshot. Never hold a C# `lock` across `await`.
6. [ ] After a commit or rollback, rebuild from SQLite while coordinated, then atomically publish the fully validated snapshot. Do not mutate a graph already being read. If reload fails, mark graph-backed operations unavailable until a successful rebuild; do not serve the old snapshot as current.
7. [ ] If the DB commit succeeded but rebuilding failed, distinguish “saved; graph temporarily unavailable” from “not saved.” Avoid encouraging a blind retry that could duplicate a registration.
8. [ ] Write an idempotent seed for the eventual approved ~8-location demo; use invented supplier/contact data. Until P12 is settled, keep test data clearly labelled and do not claim a real area or road-distance source. Never reset a real database as a test shortcut.
9. [ ] Test restart, failed writes, reload failure and concurrent access. Record the actual database path and verified commands without committing database files or secrets.

**Trade-off:** one app-level gate is simple for this small local demo, but serializes writes and brief snapshot captures. It is a proposal, not a claim that SQLite and memory share one atomic transaction.

**Scope:** This proposal assumes a single app process and that all graph and related supplier/catalog writes go through that process and its gate. `SemaphoreSlim` is process-local: direct SQLite edits, other-process writers, and additional app instances require a separate cross-process coordination and snapshot-invalidation/reload design. The consistency and recovery guarantees below do not cover such external writes.

## Specific tests and expected results

- Insert the phase 1 fixture into a fresh temporary database, close and reopen it, and rebuild: A→C is still `[101, 102, 103]`, `5 km`; A→E remains unreachable; E→A remains `1 km`. If two-way connections are stored once, the four logical fixture connections produce seven adjacency entries.
- Check `PRAGMA foreign_keys` on each of two independently opened connections: both report `1`. An edge to nonexistent location `999` is rejected; no edge row is committed.
- Attempt a transaction containing one valid edge followed by a negative or missing-endpoint edge: the whole transaction rolls back and a fresh reload equals the pre-write graph.
- Invalid/mixed-unit, non-finite, invalid-coordinate or invalid-direction rows are rejected with a clear startup/edit error; no partial snapshot is exposed.
- Propose a safe deletion behavior: reject deletion of a location still referenced by an edge or supplier, with no partial change. Test the finally agreed behavior; do not rely on an accidental cascade.
- Pause a writer between database commit and snapshot publication and start a search snapshot capture: the capture waits, then sees the new DB-backed state and graph together. A forced rebuild failure makes graph-backed reads unavailable until recovery, not silently stale.
- Simulate a commit followed by a failed rebuild: persisted rows exist, the operation reports that saving succeeded but the graph is temporarily unavailable, and recovery reloads exactly those rows.
- Once P4 is resolved, repeat a duplicate/overlapping-edge write according to that policy and verify that reload preserves the same result; no duplicate outcome is assumed in advance.

## Failure cases and completion

- A missing or locked DB, failed commit, invalid persisted row, or reload failure must produce a visible error and never a half-published graph. Check rollback and reload separately.
- An empty database/graph is a valid starting condition if the selected seed has not been applied; it must not invent vertices or suppliers.
- **Complete when:** the test fixture round-trips across restart, transaction and recovery tests pass, the location-loading rule and P4 are documented, and all access uses the agreed synchronization strategy. The final demo seed can remain blocked on P12 until phase 5, with that limitation recorded.
- Next: [Graph phase 3 — services and API](03-services-and-api.md).

## References

- [Graph specification](../04-graph-gadget-supplier-finder.md) — `git show 6b3d7d4:04-graph-gadget-supplier-finder.md`
- [Whole-project build plan](../08-build-plan.md) — `git show 6b3d7d4:08-build-plan.md`
- [Decisions log](../09-decisions-log.md) — `git show 6b3d7d4:09-decisions-log.md`
- [Shared architecture](../01-architecture.md) — `git show 6b3d7d4:01-architecture.md`
