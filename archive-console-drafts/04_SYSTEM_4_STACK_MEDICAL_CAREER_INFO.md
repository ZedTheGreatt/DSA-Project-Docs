# System 4 — Stack - Medical Career Information System

**DSA:** Stack (LIFO — last in, first out)  
**Folder:** `Stack - Medical Career Information System\`  
**Source:** Image 1 (hand-drawn sketch)

---

## Purpose

A medical career information system. Admin puts doctor/medical career information into the system. Users can open/view a summary. Uses stack behavior for recent-entry-first access (e.g., most recently added info shown first).

---

## Actors

- **Admin** — puts information into the system (adds doctor/career records).
- **User** — opens and views summary of medical career info.

---

## Data Model (Models)

```
MedicalRecord / Doctor
  - Id: int
  - Name: string
  - Specialization: string
  - LicenseNumber: string?
  - Contact: string?

StackEntry
  - Record: MedicalRecord
  - PushedAt: DateTime
```

**Stack usage:** LIFO container of medical records. Most recently added is on top (viewed first).

---

## Services (Logic)

- `StackService` — push record, pop record, peek at top, isEmpty, size.
- `RecordService` — validate and create medical records.
- `SummaryService` — format summary for display.

---

## Entry Point (Thin)

`Program.cs` — menu: admin adds info, user opens summary, view top record, pop record.

---

## Key Screens / Flows (from sketch)

1. **Admin → put information to the system** — add doctor record
2. **Medical Doctor** section — doctor info blocks
3. **Summary** — user opens summary view
4. **Next → Next input** — navigate through records

---

## Constraints & Edge Cases

- Empty stack: cannot pop/peek when no records.
- Stack overflow (if fixed capacity): cannot push beyond limit.
- Invalid record data (empty name, etc.).

---

## Trade-offs Considered

| Approach | Gain | Give Up | Verdict |
|----------|------|---------|---------|
| Custom Stack (array-backed) | Teaches LIFO, array as storage | Fixed capacity unless resized | ✅ Chosen |
| `Stack<T>` (built-in) | Less code | Hides stack mechanics | Alternative |
| Linked-list stack | No capacity limit | More pointer logic | Alternative |

**Chosen:** Custom array-backed stack. Simple, visible LIFO behavior.

---

## Approval Needed

Confirm: Should users be able to pop (remove) records, or just view? Is there a fixed capacity limit?
