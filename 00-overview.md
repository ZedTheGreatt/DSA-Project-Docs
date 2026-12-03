# DSA 6 Systems — Project Overview

**Owner:** Zedrick Jerran Garcia  
**Draft basis:** "TechnoHub DSA Systems — Project Documentation" (docx, 2 Dec 2026) + original handwritten sketches  
**Status:** Planning stage — nothing is built yet

---

## 1. What this project is

Six standalone, independently runnable C#/.NET web applications, each built around one custom data structure. They are separate projects in one solution; that solution structure does not decide whether their code belongs in one repository or elsewhere. Every system demonstrates its assigned structure in a real user-facing feature — not as a toy console exercise.

| # | System | Structure | Core feature it powers | Key operations (time) |
|---|--------|-----------|------------------------|-----------------------|
| 1 | Online TechnoHub System | 2D array `Product?[,]` | Category catalog and checkout | slot access O(1), search O(C×P), remove-with-shift O(P) |
| 2 | TechnoHub Queuing System | Circular queue (one per store) | Waiting tickets, FIFO service | enqueue, dequeue, peek O(1) |
| 3 | Gadget Supplier Finder | Weighted adjacency-list graph | Buyer-to-supplier matching by route weight | Dijkstra O(V²+E) in the demo |
| 4 | Medical Career Information System | Array-backed stack | OK/Undo summary of confirmed items | push, pop, peek O(1) |
| 5 | Medical Career Presentation System | Doubly linked list | Ordered, editable slides with Next/Previous | insert/delete O(1) once located |
| 6 | Medical Career Pathway System | N-ary rooted tree | Root-to-node career path view | path O(h), search O(n) |

## 2. Purpose

- Fulfill the DSA course requirement: implement structures **explicitly in C#** and prove they drive a working feature.
- Practice the full pipeline: requirements → design → implementation → verification → demo.
- Keep each app independently runnable and independently gradeable.

## 3. Tech baseline (shared by all six apps)

| Layer | Choice |
|-------|--------|
| Language | C# |
| Runtime | .NET 10 LTS |
| Backend | ASP.NET Core Minimal API on Kestrel |
| Front end | HTML5, CSS3, vanilla JavaScript (ES6+) with Fetch; REST/JSON |
| Storage | SQLite via `Microsoft.Data.Sqlite` (no ORM) |
| Auth (admin/staff) | ASP.NET Core cookie authentication |
| API docs | OpenAPI |
| Testing | xUnit + browser manual tests |
| Deployment | Local PC, bound to localhost |
| Solution structure | One solution, six app projects + six test projects, separate SQLite DB + port per app |

## 4. Proposed project layout

This layout is a proposal, not a repository decision. The current Git repository contains this documentation; whether future application code belongs in it or elsewhere remains undecided.

```
DSA 6 Data Structures System Project/
├── docs/                           ← this documentation set
├── prototype/                      ← existing sketch prototypes (linked list, queue, stack)
├── Array - Online TechnoHub System/
├── Queue - TechnoHub Queuing System/
├── Graph - Gadget Supplier Finder/
├── Stack - Medical Career Information System/
├── Linked List - Medical Career Presentation System/
└── Tree - Medical Career Pathway System/
```

Inside each system folder (proposed — app project lives in a subfolder):

```
<System Folder>/
├── <App>/                  ← ASP.NET Core app project
│   ├── Api/                ← endpoints + validation
│   ├── Domain/             ← entities + custom data structure
│   ├── Services/           ← business rules
│   ├── Data/               ← SQLite repositories, schema, seed
│   └── wwwroot/            ← HTML/CSS/JS front end
└── <App>.Tests/            ← xUnit tests
```

## 5. Conventions used in all docs

- **Proposed, not built.** Table names, endpoint paths, and screens are proposals. Nothing here claims code or databases already exist.
- **Complexity symbols:** C = category capacity, P = slots per category, V = vertices, E = edges, n = items, h = tree depth, K = fixed capacity.
- **Money** is stored as integer centavos.
- **Demo data is invented.** No real names, numbers, or addresses.
- **SQLite is the source of truth.** In-memory structures are rebuilt from it at startup and after any rollback.

## 6. Document map

| File | Contents |
|------|----------|
| `README.md` | Folder index + reading order |
| `00-overview.md` | This file |
| `01-architecture.md` | Shared architecture, flow, security, conventions |
| `02-array-online-technohub.md` | System 1 spec + implementation guide |
| `03-queue-technohub-queuing.md` | System 2 spec + implementation guide |
| `04-graph-gadget-supplier-finder.md` | System 3 spec + implementation guide |
| `05-stack-medical-career-information.md` | System 4 spec + implementation guide |
| `06-linked-list-medical-career-presentation.md` | System 5 spec + implementation guide |
| `07-tree-medical-career-pathway.md` | System 6 spec + implementation guide |
| `08-build-plan.md` | Milestones, build order, workflow, QA |
| `09-decisions-log.md` | Decision log + decisions still open |
| `10-team-review.md` | Team analysis: architecture review, verification, inventory findings |
| `11-demo-script.md` | Per-system demo flow for the final presentation |
| `12-git-workflow.md` | Git/GitHub workflow for the two-person team: setup, daily loop, PRs, conflicts, recovery |
| `13-tools-setup.md` | Install and verify the toolchain: .NET 10 SDK, Git, VS Code, SQLite tools |
| `references/` | Source material: docx, markdown export, original sketches |
| `archive-console-drafts/` | **Superseded** earlier console-app drafts — do not build from |

> **Authoritative source:** the docx spec ("TechnoHub DSA Systems", 2 Dec 2026) supersedes the archived console drafts. Where this doc set and the archived files disagree, this set wins.
