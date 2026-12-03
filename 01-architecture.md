# Shared Architecture & Developer Guide

Applies to all six systems. Source: spec "Developer Notes" + "Structured developer guide".

---

## 1. Typical request flow

```
Browser event → Fetch request → endpoint validation + authorization
→ service / custom data structure → SQLite transaction
→ JSON response → UI update
```

SQLite is the durable record. In-memory structures are rebuilt from it **at startup** in a fixed, deterministic order, and refreshed after any committed change or rollback.

For each structure decide up front:
- **Who owns it** (per-store, per-session, or global inside one app process).
- **How it is locked** (per-store lock for queues; session lock for stacks).
- **How it recovers** from a failed database write (reload from SQLite, never trust stale memory).

Per-user data must never leak between users or sessions.

## 2. Layers per app

Each system folder contains an app project subfolder (`<App>/`) plus `<App>.Tests/`:

| Folder | Responsibility |
|--------|----------------|
| `<App>/wwwroot/` | Browser files (HTML, CSS, JS) |
| `<App>/Api/` | Endpoints, request validation |
| `<App>/Domain/` | Entities + custom data structure |
| `<App>/Services/` | Business rules |
| `<App>/Data/` | SQLite repositories, migrations, seed data |
| `<App>.Tests/` | xUnit tests |

## 3. Setup (proposed commands — verify on the actual machine)

Prerequisites: .NET 10 SDK, Git, current browser, VS Code (C# extension) or Visual Studio Community.

```powershell
dotnet --version    # confirm .NET 10 SDK (10.0.404 / 10.0.115 or later)

dotnet new sln -n Dsa6
dotnet new gitignore
dotnet new web   -n TechnoHub.Array        -o "Array - Online TechnoHub System\TechnoHub.Array"
dotnet new xunit -n TechnoHub.Array.Tests  -o "Array - Online TechnoHub System\TechnoHub.Array.Tests"
dotnet add "Array - Online TechnoHub System\TechnoHub.Array" package Microsoft.AspNetCore.OpenApi
dotnet add "Array - Online TechnoHub System\TechnoHub.Array" package Microsoft.Data.Sqlite --version 10.0.15
dotnet sln add "Array - Online TechnoHub System\TechnoHub.Array" "Array - Online TechnoHub System\TechnoHub.Array.Tests"
dotnet add "Array - Online TechnoHub System\TechnoHub.Array.Tests" reference "Array - Online TechnoHub System\TechnoHub.Array"
dotnet run --project "Array - Online TechnoHub System\TechnoHub.Array"
```

**Verified toolchain notes (E.D.I.T.H., 3 Dec 2026):**
- .NET 10 LTS: Active support until **14 Nov 2028**; latest patch 10.0.15.
- `dotnet new web` (ASP.NET Core Empty) does **not** include OpenAPI — add `Microsoft.AspNetCore.OpenApi` manually or scaffold with `dotnet new webapi` and remove the sample endpoint.
- Pin `Microsoft.Data.Sqlite` **10.0.15** (latest stable 11.0.0 is a deliberate upgrade, not the default).
- `dotnet new xunit` in the .NET 10 SDK still scaffolds **xUnit v2** (2.9.3); current major is v3 (`xunit.v3` 4.0.3). Decide v2 vs v3 before writing tests.
- .NET 10 adds built-in validation (`AddValidation()` + DataAnnotations) and defaults OpenAPI to 3.1. `app.UseAntiforgery()` remains explicit opt-in.

Daily loop:

```powershell
dotnet restore
dotnet build
dotnet test
dotnet run --project <app-project-path>
```

Record the **actual tested commands** in the root README as the repo takes shape.

## 4. Security and data care

- Parameterized SQL everywhere; server-side validation and authorization on every admin/staff operation. Hiding a button is not access control.
- Hash passwords with the framework password hasher. Never store plaintext passwords or commit secrets.
- Configure cookie security for the deployment; add anti-forgery/CSRF protection to state-changing cookie-authenticated requests.
- Do not show phone numbers or addresses on public screens.
- Use invented demo data. Define retention/backups for any real customer records.
- Treat COD/GCash as **recorded selections** unless a real payment integration is designed and verified.
- Render user-entered slide/content text as plain text, never raw HTML.

## 5. Shared QA checklist (every app)

| Check | Pass when |
|-------|-----------|
| Normal path | One happy-path flow works end to end |
| Boundary | Empty, full, and missing-data cases give clear errors |
| Invalid action | Rejected with a meaningful message and no partial change |
| Structure | The assigned structure drives the real feature |
| Persistence | State matches after a restart |
| Authorization | Unauthorized users cannot run protected actions |
| Concurrency | Simultaneous requests / duplicate submissions behave safely |
| UI | Loading, empty, and error states shown; usable by keyboard |

Run `dotnet test` plus the browser scenarios listed in each system doc.

## 6. Two-developer split (if the team has 2)

| Developer 1 | Developer 2 |
|-------------|-------------|
| C# data structures, service logic, SQLite migrations, API, xUnit tests | Interface, sample fixtures, API integration, browser acceptance tests |

Coordination rules:
1. Agree on core flow, structure, seeded example, acceptance checks, and first API payloads **together**.
2. One issue per testable feature: owner + expected result.
3. Small branches; PRs state what changed, how to reproduce, expected result.
4. Integrate as soon as one flow works end-to-end.
5. Demo together: Dev 1 shows the structure before/after operations; Dev 2 runs the browser flow + one boundary case. Swap roles each system.

## 7. Decision log format

```
Date | System | Decision and reason | Owner | Status | Link/reference
```

Task tracking fields: `system | task | owner | status | dependency | test evidence`.
