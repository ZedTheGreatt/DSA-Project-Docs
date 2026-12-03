# DSA 6 Systems — Project Charter

**Project:** DSA 6 Data Structures System Project  
**Location:** `C:\Users\Zedrick\Desktop\CODE\DSA 6 Data Structures System Project\`  
**Prepared by:** J.A.R.V.I.S. (STARK AI central coordinator)  
**Status:** Design phase — awaiting approval  
**Date:** Thu Dec 03 2026

---

## 1. Intent & Why

Six standalone console/desktop systems, each built around one core DSA (Data Structures & Algorithms) structure. Each system is a course project for a BSIT 2nd year student learning modular architecture in C# (primary), Python, and SQL.

**Goal:** Build 6 working systems that demonstrate correct use of one DSA structure each, with clean modular code, separation of concerns, and no hardcoded secrets.

**Why now:** Coursework in C# OOP, DSA, Information Management (SQL), and Networking 1. The student needs working examples to learn from — not just code that passes, but code they can understand and extend.

---

## 2. The Six Systems (DSA → Folder Mapping)

| # | Folder | DSA Structure | System | Source |
|---|--------|--------------|--------|--------|
| 1 | `Array - Online TechnoHub System` | Array | Online TechnoHub System | Image 3 |
| 2 | `Queue - TechnoHub Queuing System` | Queue | TechnoHub Queuing System | Image 2 |
| 3 | `Graph - Gadget Supplier Finder` | Graph | Gadget Supplier Finder | Image 4 |
| 4 | `Stack - Medical Career Information System` | Stack | Medical Career Information System | Image 1 |
| 5 | `Linked List - Medical Career Presentation System` | Linked List | Medical Career Presentation System | Image 5 |
| 6 | `Tree - Medical Career Pathway System` | Tree | Medical Career Pathway System | Image 6 |

---

## 3. Goals, Non-Goals, Anti-Goals

### Goals
- Each system correctly implements its assigned DSA structure as the primary data container.
- Modular architecture: models, services, utilities, thin entry point (per student's AGENTS.md).
- Working happy path plus basic error handling (invalid input, missing data, empty states).
- No hardcoded credentials or secrets.
- C# as primary language (student's current OOP focus).

### Non-Goals (out of scope for v1)
- Database persistence (SQL is a course but systems are DSA exercises; in-memory structures first).
- Web frontend, mobile app, or API.
- Authentication/authorization beyond a simple admin/user flag.
- Multi-user concurrency, networking, or deployment.
- Unit test suite (nice-to-have, not required for v1).

### Anti-Goals (would make this a failure even if it works)
- Tight coupling: UI logic mixed with DSA logic in one file.
- Hardcoded values where configuration or user input should be.
- Silent failures: exceptions swallowed, no feedback to user.
- One giant `Program.cs` doing everything (violates modular architecture rule).

---

## 4. Constraints

- **Language:** C# (primary), Python acceptable for prototypes/spikes.
- **Structure:** `src/` with `models/`, `services/`, `utilities/`, entry point (adapted to project size).
- **No new dependencies** unless a system genuinely justifies them (keep it simple).
- **One implementer per file/module** to avoid overlapping write ownership.
- **No building** (product code, scaffolding, dependencies) until this design doc is approved.

---

## 5. Team (J.A.R.V.I.S. STARK AI)

| Agent | Role |
|-------|------|
| J.A.R.V.I.S. | Coordinator — planning, delegation, synthesis, verification |
| ULTRON | Implementation, coding, execution |
| VISION | Architecture review, code review, verification (read-only) |
| FRIDAY | Project continuity, workflow management, technical context |
| E.D.I.T.H. | Browser automation, integrations, tool operations |
| DUM-E & U | Repetitive, low-risk utility tasks |

---

## 6. What's Left to the Builder (you)

- Choose language per system (C# recommended for all; Python OK for spikes).
- Confirm scope per system (core features vs. stretch goals).
- Approve this design doc before any code is written.

---

**Next step:** Review the per-system design docs in this folder. If anything needs changing, say so. Once approved, I'll produce the implementation plan (per-system file list, responsibilities, data flow) and we can build one file at a time.
