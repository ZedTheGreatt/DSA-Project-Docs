# System 5 — Medical Career Presentation System (Linked List)

**Folder:** `Linked List - Medical Career Presentation System/`
**Data structure:** Custom doubly linked list of `SlideNode`
**Original sketch:** `references/05-linked-list-medical-career-presentation.jpg`
**Status:** Spec drafted from docx (2 Dec 2026); no code yet

---

## 1. Purpose and scope

Users view medical career presentations. Administrators add, edit, reorder, and publish slides. Each slide is a node in a doubly linked list; users navigate the sequence in the app.

**In scope:** career chooser, slide viewer with Next/Previous, admin editor (add/edit/save/delete/reorder), preview.
**Proposed interpretation:** the sketch's "PPT" means a slide-style viewer. PowerPoint import/export is a separate feature, **not an MVP promise** (docx decision: excluded).
**Optional later:** images/rich media once storage + allowed file types are defined.
**Publish model:** order changes on publish; viewers see the last saved version.

## 2. Roles and workflow

| Role | Steps |
|------|-------|
| Administrator | Select/create a presentation → add/edit slides → arrange order → save → preview. Deleting a slide relinks neighbors |
| Viewer | Select a career → open presentation → read current slide → Next/Previous. Boundaries + empty state shown |

## 3. Data structure — doubly linked list

**Fields:** `SlideNode {id, title, content, previous, next}`, plus `head`, `tail`, `count`, and a per-viewer `current` node.

**Invariants**
- `head.previous` and `tail.next` are always null.
- An empty list has null head/tail and count 0.
- Walking forward and backward visits the same nodes in exact reverse order.
- Links, not a database sort, drive navigation.

| Operation | Time |
|-----------|------|
| Append (with tail) | O(1) |
| Insert after known node; delete known node | O(1) |
| Next, Previous | O(1) |
| Find by ID | O(n) |
| Display/save whole list | O(n) |

Space O(n).

**Example:** Overview → Education → Work setting. Insert Skills after Overview → Overview → Skills → Education → Work setting. Delete head → new head has no previous. Delete tail → new tail has no next.

## 4. Persistence and concurrent edits

- On load: query slides by position, build links. On save: walk head→tail, write positions + content in one transaction.
- Slide IDs stable; positions change.
- Rewriting unique `(presentation_id, position)` needs a safe strategy (temporary non-conflicting positions inside the transaction).
- Each presentation carries a **version**. Save with stale version is rejected → editor reloads (no silent overwrite).
- Newly opened viewers see the last published version. Draft edits stay in the editor until Save and Publish succeeds.

## 5. Data model (SQLite)

| Table | Columns |
|-------|---------|
| careers | id, title, active |
| presentations | id, career_id, title, status, updated_at, version |
| slides | id, presentation_id, title, body, position, source_url, last_reviewed |

## 6. API and screens

| Method + path | Purpose |
|---------------|---------|
| `GET /api/presentations?careerId=` | List |
| `GET /api/presentations/{id}` | Ordered slides |
| `POST /api/admin/presentations`, `PUT /api/admin/presentations/{id}` | Create/save (admin) |
| `DELETE /api/admin/slides/{id}` | Delete slide (admin) |

Save body: `{version, slides:[{id, title, body, sourceUrl}]}`. Validate unique IDs + authorization; persist ordered list in one transaction. **Render slide text as plain text, never raw HTML.**

Screens: career chooser, presentation player (current/total position), admin slide editor, reorder + preview, save confirmation.

## 7. Pseudocode summary

```
OpenPresentation(careerId, mode, actor):
    slides, version = load last published slides by position
    build previous/next links (head, tail, count)
    if Editor: check access; return draft copy + version
    if head is null → EMPTY_PRESENTATION
    current = head; show current + position

Navigate(direction):
    if current is null → EMPTY_PRESENTATION
    neighbor = current.next or current.previous
    if neighbor is null → BOUNDARY(current)
    current = neighbor; show

InsertAfter(anchor, node):
    successor = head if anchor null else anchor.next
    node.previous = anchor; node.next = successor
    anchor.next = node (or head = node); successor.previous = node (or tail = node)
    count++

Detach(node):
    relink left.next ↔ right.previous (or head/tail updates)
    if current == node: current = right or left
    node.previous = node.next = null; count--

SaveAndPublish(draft, baseVersion, editor):
    require access + unique slide IDs
    assign positions by traversal
    transaction: if published version != baseVersion → rollback CONFLICT
    persist content + sequence atomically; failure → rollback SAVE_ERROR
    return new published version
```

## 8. Acceptance tests

| Area | Test | Expected |
|------|------|----------|
| List | Empty, one-node, multi-node | Correct head, tail, count |
| Edits | Insert/delete at head, middle, tail; delete last slide | Links + count correct after each |
| Navigation | Next/Previous at boundaries | Stays put, boundary shown |
| Reorder | Move a node | No loss, no duplicate |
| Persistence | Save, restart, reload | Same order |
| Concurrency | Save with stale version; invalid slide ID | Rejected |
| Safety | Slide text containing HTML/script | Rendered as text |

## 9. Build steps

1. Implement insertion, deletion, navigation, relinking; unit-test all boundary cases.
2. Add ordered persistence with version checks.
3. Build viewer (position, boundaries, empty state).
4. Build slide editor (add/edit/delete/reorder/preview) + publish.

## 10. Open decisions

Who can edit/publish and which careers/slides are required for the demo.
Confirmed in docx: no PowerPoint import/export (MVP); publish-on-save model; viewers see last published version.
