# System 4 — Medical Career Information System (Stack)

**Folder:** `Stack - Medical Career Information System/`
**Data structure:** Array-backed LIFO stack of confirmed `SummaryItem` records (one per session)
**Original sketch:** `references/04-stack-medical-career-information.jpg`
**Status:** Spec drafted from docx (2 Dec 2026); no code yet

---

## 1. Purpose and scope

Users explore medical careers and save summaries of the information they confirm. Administrators manage source content.

**In scope:** career browsing + search, information window with OK and Next, summary with Undo/Clear/Save, admin content editor.
**Educational content only.** Requirements vary by location and change over time. Every item stores a source + review date; a qualified source should check content before release.
**Capacity:** 20 items per session. A second OK on the same item is rejected.

## 2. Roles and workflow

| Role | Steps |
|------|-------|
| User | Pick a career → open information window → read → **OK** (push to summary) or **Next** (view another item) → review summary → optionally Save |
| Administrator | Sign in → create/edit careers, information items, sequence/links, sources |

**Next never adds an item. Only OK pushes.**

## 3. Data structure — array-backed stack

**Fields:** `SummaryItem[] selected`, `top` (starts at −1), capacity.

| Operation | Behavior | Time |
|-----------|----------|------|
| Push (OK) | Add snapshot at top+1; FULL at capacity | O(1) |
| Pop (Undo) | Remove + return last pushed; EMPTY if none | O(1) |
| Peek | Read latest item | O(1) |
| Display/save | Read bottom→top | O(n) |
| Clear | Reset, release references | O(n) |

Space O(K). Never overwrite earlier entries at capacity.

**Example:** OK on "Role overview", then OK on "Training overview" → top = "Training overview". Undo removes it, leaving "Role overview".

## 4. Session model

- One stack **per session**, never a shared global stack. Use a server-issued session ID in a protected cookie with a name unique to this app.
- Single-user local prototype may hold stacks in memory; they vanish on restart unless saved.
- Guard each session's mutations against overlapping requests (rapid repeated OK clicks).
- Save copies `selected[0..top]` under the session lock; writes snapshot + confirmation order in one transaction.
- A saved stack is rebuilt by pushing items in ascending `confirmed_order`. Later content edits never change a saved snapshot.
- Derive saved-summary ownership only from the validated server-issued ID in that cookie, never from a client-supplied owner. Constrain both list and load by that ID, including when a summary ID is known.
- Preserve the protection keys across server restarts so an otherwise valid cookie remains readable. A persistent browser cookie is not required for a server-only restart; browser-close/restart persistence and cookie lifetime remain open.

## 5. Data model (SQLite)

| Table | Columns |
|-------|---------|
| careers | id, title, category, active |
| information_items | id, career_id, title, body, source_title, source_url, last_reviewed, display_order, active |
| item_links | from_item_id, to_item_id, display_order |
| saved_summaries | id, session_key, label, created_at |
| summary_items | summary_id, item_id, confirmed_order, title_snapshot, body_snapshot |

Index `saved_summaries.session_key` for ownership lookup.

## 6. API and screens

| Method + path | Purpose |
|---------------|---------|
| `GET /api/careers?query=` | Browse and search |
| `GET /api/careers/{id}/items`, `GET /api/items/{id}` | Items |
| `POST /api/session/summary/items` | OK, body `{itemId}` |
| `DELETE /api/session/summary/last` | Undo |
| `DELETE /api/session/summary` | Clear |
| `POST /api/session/summary/save` | Save snapshot |
| `GET /api/session/summaries`, `GET /api/session/summaries/{id}` | List / load only summaries owned by the current session |
| CRUD `/api/admin/careers`, `/api/admin/items` | Admin (authorized) |

Return clear errors for full stack, empty stack, missing item.
Screens: career list, information modal, summary with Undo/Clear/Save, saved summaries, admin editor. A modal is fine if focus + keyboard controls stay accessible.

## 7. Pseudocode summary

```
OnOk(currentItem):
    lock session; if missing/inactive → MISSING_ITEM
    if ID already in selected[0..top] → DUPLICATE
    if top+1 == capacity → FULL
    top++; selected[top] = snapshot(currentItem)
    return refreshed summary in confirmation order

Next(currentItem):
    nextItem = next active related item
    if none: keep currentItem; return END_OF_SEQUENCE
    show nextItem without changing the stack

Undo(): lock; if top < 0 → EMPTY; pop and return removed item
Clear(): lock; clear selected[0..top]; top = -1
SaveSummary(): derive session key from protected cookie; copy under lock
    save owner and ordered snapshot in one transaction
    (failure → rollback SAVE_ERROR)
ListSummaries(): return summaries WHERE session_key = current session key
LoadSummary(id): return summary WHERE id = id AND session_key = current session key
```

## 8. Acceptance tests

| Area | Test | Expected |
|------|------|----------|
| Stack | A then B, then Undo | B returned, A remains |
| Next | Next without OK | Nothing added |
| Bounds | Undo when empty; OK when full | Explicit errors |
| Duplicates | Repeated OK clicks on one item | Handled per duplicate rule |
| Isolation | Two browser sessions | Separate stacks |
| Persistence | Save, restart server, reuse same valid cookie and load | Ordered snapshots preserved; protection keys remain available |
| Isolation | Another session lists summaries or requests a known summary ID | Neither list nor load exposes the first session's saved summary |
| Persistence | Force a failure during save | Transaction rolls back; no partial summary or items remain |
| Accessibility | Modal keyboard navigation | Works without a mouse |
| Content | Every career claim | Verified against cited source before release |

## 9. Build steps

1. Implement stack + boundaries; unit-test push/pop/peek, duplicate, full/empty.
2. Seed a few sourced career items; link Next navigation.
3. Connect session-based summary commands; save snapshots.
4. Build career list + info modal + summary panel; keyboard accessibility.

## 10. Open decisions

How the information window closes; saved-summary label format; who reviews source citations/dates; browser-close/restart persistence and cookie lifetime.
Confirmed in docx: 20 items; duplicate OK rejected; Next never pushes; summaries per browser session (no accounts).
