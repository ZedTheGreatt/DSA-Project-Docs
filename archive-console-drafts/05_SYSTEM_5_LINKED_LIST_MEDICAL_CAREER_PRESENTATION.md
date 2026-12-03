# System 5 — Linked List - Medical Career Presentation System

**DSA:** Linked List (nodes linked sequentially; Add/Edit/Save/Delete)  
**Folder:** `Linked List - Medical Career Presentation System\`  
**Source:** Image 5 (hand-drawn sketch)

---

## Purpose

A medical career presentation system. Admin puts info into the system and generates a presentation (PPT-like output). Records (e.g., Doctor → OBGYN → specializations) are stored in a linked list with Add, Edit, Save, Delete operations. Revised records tracked.

---

## Actors

- **Admin** — puts info into system, generates presentation, manages records.
- **User** — views presentation output.

---

## Data Model (Models)

```
CareerRecord / DoctorNode
  - Id: int
  - Name: string (e.g., "Doctor", "OBGYN")
  - Field/Specialization: string
  - Next: CareerRecord (link to next node)

LinkedList
  - Head: CareerRecord
  - Tail: CareerRecord
  - Count: int
```

**Linked list usage:** Sequential career records. Each node points to the next. Add/Edit/Save/Delete modify the list.

---

## Services (Logic)

- `LinkedListService` — add node, edit node by ID, delete node, traverse/print, save to file (text), load from file.
- `PresentationService` — generate PPT-style text output from list.
- `RevisionService` — track revised records.

---

## Entry Point (Thin)

`Program.cs` — menu: add record, edit record, delete record, view presentation, save/load.

---

## Key Screens / Flows (from sketch)

1. **Doctor → OBGYN → ...** — linked nodes showing career path/specialization
2. **Add / Edit / Save / Delete** — CRUD operations on nodes
3. **Revised Records** — list of modified records
4. **Admin → putting info → ppt** — admin generates presentation output

---

## Constraints & Edge Cases

- Empty list: cannot edit/delete/traverse.
- Node not found: edit/delete by invalid ID.
- Head/tail pointer updates on add/delete at ends.
- File save/load errors (if file persistence added).

---

## Trade-offs Considered

| Approach | Gain | Give Up | Verdict |
|----------|------|---------|---------|
| Singly linked list | Simple, teaches node linking | Can't traverse backward | ✅ Chosen |
| Doubly linked list | Backward traversal | More pointers, more code | Alternative |
| `List<T>` | Less code | Hides linked list mechanics | Rejected for DSA goal |

**Chosen:** Singly linked list. Matches sketch (linear Doctor → OBGYN → nodes).

---

## Approval Needed

Confirm: Is file-based Save/Load needed in v1, or in-memory only? Is PPT output text-based or actual .pptx?
