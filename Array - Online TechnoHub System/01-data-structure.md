# Array — Online TechnoHub: Phase 1 Data Structure

**Status: proposed guide; implementation and tests are not complete.** This is
the first guide for the Array system, not the build plan's complete Array
milestone. Build only the in-memory catalog here; SQLite, endpoints, checkout,
and screens belong to later work.

## Goal

Build and test a custom `Product?[,]` catalog independently of the database.
Each row represents one category, keeps its products packed from the left,
and uses stable product IDs even when products move between slots.

## Prerequisites and decisions

- [ ] Complete the applicable Phase 0 setup and blockers in the
  [build plan](../08-build-plan.md) and [decision log](../09-decisions-log.md).
  Phase 0 is not yet signed off.
- [ ] Confirm the product fields (P1), xUnit major version (P9), and application
  repository scope (P11) before the affected work. The scaffold/OpenAPI choice
  (P10) is also open if creating the app scaffold.
- The sources list **6 categories × 10 product slots** as approved,
  configuration-driven defaults. The decision log cautions that source
  approvals are not necessarily new team sign-off.
- **Proposed for discussion:** reject duplicate product IDs across all rows;
  do not reject duplicate names unless the team chooses that rule. The source
  requires a `DUPLICATE` result but does not define the duplicate key.
  Confirm name-search matching and how a product changes categories too.
- Use invented product fixtures. Do not assume the guide folders determine
  where application code will live; repository scope is still open.

## Proposed files and dependencies

Paths below are relative to the **future application solution root**, not
claims that these files already exist in this documentation repository.

```text
Array - Online TechnoHub System/
├── TechnoHub.Array/
│   ├── Domain/Product.cs
│   ├── Domain/CatalogArray.cs
│   ├── appsettings.json
│   └── Program.cs
└── TechnoHub.Array.Tests/
    └── Domain/CatalogArrayTests.cs
```

- `Product.cs`: product identity and fields. The source model includes category,
  name, description, price in centavos, stock, and active status; confirm the
  final fields. Keep an ID stable and prevent callers from silently changing
  the identity or category behind the catalog's back.
- `CatalogArray.cs`: owns the 2D array, category-to-row mapping, per-row counts,
  and catalog operations. It uses `Product`, not SQLite or configuration APIs.
- `appsettings.json` and `Program.cs`: **later scaffold/wiring** reads
  `Catalog:Rows` and `Catalog:Slots`, then supplies validated limits and
  category assignments to the catalog. The domain class does not read config
  itself.
- `CatalogArrayTests.cs`: xUnit tests referencing the app project. It exercises
  the catalog with small, explicit limits and sample products.

Dependency direction: `Program/config → CatalogArray → Product`;
`CatalogArrayTests → CatalogArray + Product`. Persistence will depend on the
catalog contract later, not the other way around.

## Implementation checklist

Work in small file-level steps with a check-in after each. Write targeted tests
before each catalog behavior, then implement enough to make those tests pass.

1. **Prepare the model**
   - [ ] Agree on `Product` fields and ID type. Use integer centavos for price;
     do not use the array position as the ID.
   - [ ] Define how invalid product fields are rejected. Keep category and ID
     consistent with the row containing the product.
2. **Create the structure**
   - [ ] Pass positive row/slot limits and category-to-row assignments into
     `CatalogArray`. Reject duplicate, invalid, or excess assignments rather
     than silently dropping categories.
   - [ ] Allocate `Product?[,]`, a parallel category-ID mapping, and an integer
     count for each row. An unknown category must be rejected clearly.
   - [ ] Maintain: for row `r`, slots `0..count[r]-1` contain products and
     every slot from `count[r]` onward is `null`. The mapping must be restored
     consistently across reloads; how to persist it is a Phase 2 decision.
3. **Implement operations**
   - [ ] Add to `catalog[row, count[row]]`, then increment the count. A full
     row returns `CATEGORY_FULL`; apply the agreed duplicate rule and return
     `DUPLICATE` when appropriate. The source pseudocode checks full first.
   - [ ] Find by stable ID or name by scanning; return a clear not-found result
     when needed. Traverse a category without returning mutable internal storage.
   - [ ] Update a found product in its existing slot while preserving its ID.
     Do not silently move it to another category; agree on that policy first.
   - [ ] Remove by shifting later products one slot left, clearing the old last
     slot, and decrementing the count. A missing ID must not change the array.
   - [ ] On any rejected operation, preserve the previous counts and contents.

## Behavior and complexity

Let `C` be configured rows and `P` slots per row; database work is separate.

- Access a **known slot**: O(1). Insert at a known row's end: O(1) **after**
  category lookup and duplicate validation.
- Search all rows by ID or name: O(C × P). A linear category-ID lookup costs
  O(C). With the proposed global duplicate-ID scan, a complete add can
  therefore cost O(C × P), even though placing the item is O(1).
- Update: O(1) **once found**. Remove: O(P) **once found**, due to shifting.
  Display one known category: O(P).
- Array space: O(C × P). An optional ID-to-slot index is not required; if
  added later, rebuild the affected row's entries after shifts.

## Targeted tests

- [ ] Empty catalog/category: display is empty; search, update, and remove of a
  missing ID report not found without changing state.
- [ ] Use non-sequential category IDs and small custom capacities; verify each
  maps to the intended row and invalid limits/assignments are rejected.
- [ ] Fill a row exactly, then add one more product: `CATEGORY_FULL` and no
  state change. With the proposed duplicate-ID rule, test duplicates both
  within and across categories; a full row takes precedence as in the source.
- [ ] Test ID/name search, an in-slot update, unchanged stable ID, and rejection
  of an unsupported category change. Decide duplicate-name behavior first.
- [ ] Remove the first, middle, last, and only product; verify order, count,
  and cleared trailing slots. Add again and verify the newly freed slot is used.
- [ ] Run a sequence of adds, updates, failed operations, and removals; check
  the packed-row invariant after each. Inspect via read-only or test-only
  access, not a publicly mutable array.

## Phase completion evidence

- [ ] Record the actual build and xUnit test commands, date, and passing output
  from the chosen app solution. `dotnet build` and `dotnet test` are proposed
  commands, not results from this guide.
- [ ] Show an actual test or trace such as `[A, B, C, null]` → remove `B` →
  `[A, C, null, null]` → add `D` → `[A, C, D, null]`; identify `A`–`D`
  by stable product ID and explain the count after each operation.
- [ ] Record the approved decisions and explain the complexity distinction
  between finding/validating a product and changing a known slot. Do not claim
  database, restart, API, or UI verification from these in-memory tests.

## Connection to the next Array guide

**Proposed Array guide Phase 2:** add the SQLite schema and repositories, then
load the catalog in deterministic category/product order with `display_order`
and ID tie-breaks. Preserve the category-ID-to-row mapping across reloads;
sorting alone does not guarantee the same row after category changes. Explicitly
report data exceeding configured capacity rather than silently truncating it.
After a committed catalog change, refresh the affected catalog state; handle
failed writes/reloads explicitly. Follow the build plan's catalog lock and
build-then-swap rules so readers do not see a partial rebuild.

This guide's Phase 2 is **not** the overall build plan's Phase 2, which is the
separate Queue system. Neither phase has been implemented by this document.

## Sources

- [Array system specification](../02-array-online-technohub.md)
- [Build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)

These relative links open local files, which may be behind GitHub. This guide
was based on the locally available `origin/main` versions; inspect those with
`git show origin/main:<filename>` when the checkout is behind.
