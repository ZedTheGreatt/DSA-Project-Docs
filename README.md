# Documentation — DSA 6 Systems

**Project:** DSA 6 Data Structures System Project  
**Owner:** Zedrick Jerran Garcia  
**Status:** Planning complete — awaiting decision sign-off before build  
**Last updated:** 3 Dec 2026

---

## What this folder is

The single authoritative plan set for six C#/.NET web apps, each built around one custom data structure. System docs cover scope, roles, data-structure invariants, SQLite model, API, pseudocode, acceptance tests, and build steps; rules appear in their applicable sections.

## Reading order

| Step | File | Why |
|------|------|-----|
| 1 | `00-overview.md` | The six systems, tech baseline, conventions |
| 2 | `01-architecture.md` | Shared architecture, setup commands, security |
| 3 | `13-tools-setup.md` | Install and verify .NET, Git, VS Code, SQLite tools |
| 4 | `12-git-workflow.md` | Git/GitHub setup, daily loop, PRs, conflicts, two-person plan |
| 5 | `08-build-plan.md` | Build order, phases, workflow, QA |
| 6 | `09-decisions-log.md` | What's settled, what still needs your call |
| 7 | `02`–`07` system docs | Deep spec per system |
| 8 | `10-team-review.md` | Team findings: risks, verification, inconsistencies |
| 9 | `11-demo-script.md` | Final presentation flows |

## System docs

| # | File | Structure | System |
|---|------|-----------|--------|
| 1 | `02-array-online-technohub.md` | 2D array | Online TechnoHub |
| 2 | `03-queue-technohub-queuing.md` | Circular queue | TechnoHub Queuing |
| 3 | `04-graph-gadget-supplier-finder.md` | Weighted graph | Gadget Supplier Finder |
| 4 | `05-stack-medical-career-information.md` | Stack | Medical Career Information |
| 5 | `06-linked-list-medical-career-presentation.md` | Doubly linked list | Medical Career Presentation |
| 6 | `07-tree-medical-career-pathway.md` | N-ary tree | Medical Career Pathway |

## Before building

**Machines:** both people complete the checklist in `13-tools-setup.md` §12.

**Git/GitHub:** the documentation repository already exists. Decide the application repository scope before setting it up; then follow `12-git-workflow.md` §1 for the applicable setup.

**Blocking decisions** — resolve the list in `09-decisions-log.md` §2:

1. Medical content reviewer
2. Queue business-day cutoff and timezone
3. Deadline, rubric, and demo format

See the decision log for other open choices, including repository scope. Phase 0 remains open until its blockers and setup prerequisites are resolved.

## Folder contents

```
docs/
├── README.md                  ← this index
├── 00-overview.md
├── 01-architecture.md
├── 02-array-online-technohub.md
├── 03-queue-technohub-queuing.md
├── 04-graph-gadget-supplier-finder.md
├── 05-stack-medical-career-information.md
├── 06-linked-list-medical-career-presentation.md
├── 07-tree-medical-career-pathway.md
├── 08-build-plan.md
├── 09-decisions-log.md
├── 10-team-review.md
├── 11-demo-script.md
├── 12-git-workflow.md
├── 13-tools-setup.md
├── references/                ← source material (docx, export, sketches)
└── archive-console-drafts/    ← superseded; do not build from
```

## References

`references/` holds the original source material this plan is based on:

| File | Contents |
|------|----------|
| `DSA 6 Systems.docx` | Original spec document (2 Dec 2026) |
| `DSA 6 Systems.md` | Exported markdown of the same document |
| `01-array-online-technohub.jpg` | Array — Online TechnoHub sketch |
| `02-queue-technohub-queuing.jpg` | Queue — TechnoHub Queuing sketch |
| `03-graph-gadget-supplier-finder.jpg` | Graph — Gadget Supplier Finder sketch |
| `04-stack-medical-career-information.jpg` | Stack — Medical Career Information sketch |
| `05-linked-list-medical-career-presentation.jpg` | Linked List — Medical Career Presentation sketch |
| `06-tree-medical-career-pathway.jpg` | Tree — Medical Career Pathway sketch |

> **Rule:** nothing in these docs claims code, databases, or deployments already exist. All endpoints, tables, and screens are proposals until built and verified.
