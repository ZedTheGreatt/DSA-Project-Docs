# Archived — Console-App Drafts (Superseded)

**Do not build from these files.**

These are earlier planning documents from a previous session, written before the official docx spec ("TechnoHub DSA Systems", 2 Dec 2026) was provided.

## Why they are archived

| Topic | These drafts | Official spec (current) |
|-------|--------------|-------------------------|
| App type | Console/desktop | ASP.NET Core web apps |
| Persistence | In-memory only (DB declared non-goal) | SQLite via Microsoft.Data.Sqlite |
| API | None | REST/JSON Minimal API |
| Auth | Simple admin/user flag | Cookie authentication |
| Tests | Not required | xUnit + browser tests |
| Layout | `Program.cs` + `src/models`, `src/services` | `Api/`, `Domain/`, `Services/`, `Data/`, `wwwroot/`, tests project |

The active plan is one level up in `docs/` — start with `README.md` and `00-overview.md`.

## Files kept for history

- `00_PROJECT_CHARTER.md`
- `01_SYSTEM_1_ARRAY_ONLINE_TECHNOHUB.md`
- `02_SYSTEM_2_QUEUE_TECHNOHUB_QUEUING.md`
- `03_SYSTEM_3_GRAPH_GADGET_SUPPLIER_FINDER.md`
- `04_SYSTEM_4_STACK_MEDICAL_CAREER_INFO.md`
- `05_SYSTEM_5_LINKED_LIST_MEDICAL_CAREER_PRESENTATION.md`
- `06_SYSTEM_6_TREE_MEDICAL_CAREER_PATHWAY.md`
- `07_IMPLEMENTATION_PLAN.md`
- `08_TEAM_ALLOCATION.md`
