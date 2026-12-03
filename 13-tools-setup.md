# Tools & Environment Setup Guide

**For:** both team members (Zedrick + pair)  
**Platform:** Windows 10 (22H2+) or Windows 11, 64-bit  
**Goal:** a fresh machine goes from zero to "all six apps build, test, and run" using only the commands in this file.  
**Related:** `12-git-workflow.md` (Git usage after install) · `01-architecture.md` (stack decisions)

> **Verified on this machine (3 Dec 2026):** .NET SDK **10.0.403**, Git **2.56.1**, VS Code **1.149.0**, winget **1.29.380**. winget currently offers SDK **10.0.404**, Git **2.56.1**, VS Code **1.149.0** — all package IDs below were checked against the live winget source.

---

## 1. What you need

### Required

| Tool | Version | Why it is needed |
|---|---|---|
| .NET 10 SDK | 10.0.4xx (or any 10.0.x) | Compiles and runs all six ASP.NET Core apps + xUnit tests |
| Git for Windows | 2.40+ | Version control, GitHub sync |
| Code editor | VS Code (recommended) or Visual Studio | Editing, debugging, solution view |
| Browser | Chrome or Edge | Running and testing the apps; DevTools (F12) |
| GitHub account | — | Hosting the repo, PRs, reviews |

### Optional

| Tool | Why |
|---|---|
| GitHub Desktop | GUI for Git if you dislike the terminal |
| GitHub CLI (`gh`) | Create PRs, issues, and clones from the terminal |
| DB Browser for SQLite | Inspect `App_Data/*.db` tables while debugging |
| REST Client (VS Code extension) or Postman | Call API endpoints without the UI |
| Windows Terminal | Better tabs than the default console |

### NOT needed — do not install these

| Tool | Why not |
|---|---|
| Node.js / npm | Front end is vanilla HTML/CSS/JS with Fetch — no build step |
| Python | Not used by any of the six apps |
| Docker | Local-first, single-machine deployment |
| SQL Server / MySQL / PostgreSQL | SQLite is embedded and file-based |
| Entity Framework Core | We use `Microsoft.Data.Sqlite` directly (per spec) |
| Java / JDK | Not used in this project |

---

## 2. Check what is already installed

Open **PowerShell** (Start → type `powershell` → Enter) and run:

```powershell
dotnet --version
dotnet --list-sdks
git --version
winget --version
code --version
```

| Output | Meaning |
|---|---|
| `10.0.4xx` from `dotnet --version` | .NET 10 SDK ready — skip §3 |
| `10.0.1xx` | Also valid .NET 10 SDK (Visual Studio band) — skip §3 |
| `9.x` or `8.x` only | Install .NET 10 SDK (§3) |
| `command not found` | Not installed, or terminal not reopened after install |
| `git version 2.x` | Git ready — skip §4 |
| `code 1.x` | VS Code ready — skip §5 |

---

## 3. Install the .NET 10 SDK

### 3.1 Install

```powershell
winget install --id Microsoft.DotNet.SDK.10 -e --accept-package-agreements --accept-source-agreements
```

Approve the UAC prompt if it appears, then **close and reopen PowerShell** (PATH changes only apply to new terminals).

Alternative without winget: download the **SDK** (not the runtime) from <https://dotnet.microsoft.com/download/dotnet/10.0>.

### 3.2 SDK vs Runtime — which one?

| Package | Contains | You need it? |
|---|---|---|
| **SDK** | Compiler, `dotnet` CLI, templates, ASP.NET Core runtime | **Yes** — install this |
| ASP.NET Core Runtime | Only runs published apps | No (comes inside the SDK) |
| .NET Runtime | Only runs console apps | No (comes inside the SDK) |

### 3.3 Verify

```powershell
dotnet --version          # expect 10.0.4xx
dotnet --list-sdks        # expect a 10.0.x line with a path
dotnet --list-runtimes    # expect Microsoft.AspNetCore.App 10.x
```

If `dotnet` is still not recognized: confirm `C:\Program Files\dotnet\dotnet.exe` exists, reopen the terminal, or reboot.

### 3.4 Optional — pin the SDK for the repo

Only needed if the two machines have different SDK feature bands (e.g. one 10.0.1xx, one 10.0.4xx). Create `global.json` at the repo root:

```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature"
  }
}
```

This accepts any installed 10.0.x SDK at or above 10.0.100. Do not set `"rollForward": "disable"` — that breaks the moment one machine updates.

---

## 4. Install Git for Windows

```powershell
winget install --id Git.Git -e --accept-package-agreements --accept-source-agreements
```

Reopen PowerShell, then:

```powershell
git --version    # expect 2.5x
```

**Installer options that matter** (if using the .exe instead of winget):

| Screen | Choose |
|---|---|
| Adjusting your PATH | "Git from the command line and also from 3rd-party software" |
| Line endings | "Checkout Windows-style, commit Unix-style" (`core.autocrlf=true`) |
| Credential helper | Git Credential Manager (default) |
| Everything else | Defaults |

Then configure identity and SSH — follow `12-git-workflow.md` §1.2–1.3. Do not skip this: commits with the wrong email do not link to your GitHub profile.

---

## 5. Install the editor — VS Code (recommended)

```powershell
winget install --id Microsoft.VisualStudioCode -e --accept-package-agreements --accept-source-agreements
```

Reopen PowerShell, then confirm `code --version` works. If the `code` command is missing: open VS Code → `Ctrl+Shift+P` → **Shell Command: Install 'code' command in PATH**.

### 5.1 Required extension

```powershell
code --install-extension ms-dotnettools.csdevkit
```

**C# Dev Kit** (`ms-dotnettools.csdevkit`) brings the C# language service, solution explorer, test explorer, and debugging. It pulls in the base C# extension automatically. Without it you get no IntelliSense and no test runner.

### 5.2 Recommended extensions

```powershell
code --install-extension qwtel.sqlite-viewer
code --install-extension humao.rest-client
code --install-extension EditorConfig.EditorConfig
code --install-extension eamodio.gitlens
```

| Extension | Use |
|---|---|
| SQLite Viewer | Click a `.db` file and see tables without extra tools |
| REST Client | Write `.http` files to call endpoints (`GET http://localhost:5001/api/categories`) |
| EditorConfig | Consistent indentation across both machines |
| GitLens | Blame/history inside the editor |

### 5.3 Visual Studio alternative

Visual Studio 2022/2026 Community also works. Install the **"ASP.NET and web development"** workload. Do not install both editors and switch mid-project — pick one per person; the CLI commands in this guide are editor-independent.

### 5.4 Opening the project

```powershell
cd "C:\Users\Zedrick\Desktop\CODE\DSA 6 Data Structures System Project"
code .
```

VS Code detects `Dsa6.sln` and C# Dev Kit offers **"Open solution"**. Use that instead of opening individual `.cs` files — it gives you project references and the test explorer.

---

## 6. Optional tools

```powershell
# GitHub CLI — create PRs/issues from the terminal
winget install --id GitHub.cli -e --accept-package-agreements --accept-source-agreements
gh auth login

# GitHub Desktop — GUI for Git
winget install --id GitHub.GitHubDesktop -e --accept-package-agreements --accept-source-agreements

# DB Browser for SQLite — inspect App_Data/*.db
winget install --id DBBrowserForSQLite.DBBrowserForSQLite -e --accept-package-agreements --accept-source-agreements
```

All four IDs above (`GitHub.cli` 2.106.0, `GitHub.GitHubDesktop` 3.7.1, `DBBrowserForSQLite.DBBrowserForSQLite` 3.13.1) were verified against winget on 3 Dec 2026.

**API testing without extra tools:**

```powershell
curl.exe http://localhost:5001/api/categories
```

Use `curl.exe`, not `curl` — in Windows PowerShell 5.1, `curl` is an alias for `Invoke-WebRequest` and behaves differently. PowerShell-native alternative:

```powershell
Invoke-RestMethod http://localhost:5001/api/categories
```

---

## 7. Verify the whole toolchain (end-to-end test)

Run this once after installing. It creates a throwaway Minimal API app, builds it, and starts it:

```powershell
cd $env:TEMP
dotnet new web -n ToolCheck -o ToolCheck
cd ToolCheck
dotnet build
dotnet run
```

Expected: `Now listening on: http://localhost:5xxx` (the port is chosen automatically). Open that URL — you should see `Hello World!`. Press `Ctrl+C` to stop, then clean up:

```powershell
cd $env:TEMP
Remove-Item -Recurse -Force ToolCheck
```

If this works, the SDK, templates, ASP.NET Core runtime, and your terminal PATH are all correct. Git is verified separately with `git --version` and `ssh -T git@github.com` (see `12-git-workflow.md`).

---

## 8. `dotnet` CLI survival guide

| Command | What it does |
|---|---|
| `dotnet --info` | Full environment report (SDK, runtime, OS, RID) |
| `dotnet new list` | List installed project templates |
| `dotnet new sln -n Dsa6` | Create a solution file |
| `dotnet new web -n <Name> -o <path>` | Create an empty ASP.NET Core app |
| `dotnet new xunit -n <Name> -o <path>` | Create an xUnit test project |
| `dotnet sln add <project>` | Add a project to the solution |
| `dotnet add <project> reference <other>` | Project reference (tests → app) |
| `dotnet add <project> package <id> [--version <v>]` | Add a NuGet package |
| `dotnet restore` | Download packages |
| `dotnet build` | Compile the solution |
| `dotnet test` | Build + run all tests |
| `dotnet run --project <path>` | Start one app |
| `dotnet watch run --project <path>` | Restart on file save (dev convenience) |
| `dotnet clean` | Delete build output |
| `dotnet nuget locals all --clear` | Clear the package cache (fixes odd restore errors) |

### Project-specific examples

```powershell
# solution + first app (Phase 0)
dotnet new sln -n Dsa6
dotnet new web   -n TechnoHub.Array       -o "Array - Online TechnoHub System\TechnoHub.Array"
dotnet new xunit -n TechnoHub.Array.Tests -o "Array - Online TechnoHub System\TechnoHub.Array.Tests"
dotnet sln add "Array - Online TechnoHub System\TechnoHub.Array" "Array - Online TechnoHub System\TechnoHub.Array.Tests"
dotnet add "Array - Online TechnoHub System\TechnoHub.Array.Tests" reference "Array - Online TechnoHub System\TechnoHub.Array"
dotnet add "Array - Online TechnoHub System\TechnoHub.Array" package Microsoft.Data.Sqlite --version 10.0.15

# daily
dotnet build
dotnet test
dotnet run --project "Array - Online TechnoHub System\TechnoHub.Array"
```

Always quote paths — every system folder name contains spaces.

### Secrets (never in the repo)

```powershell
cd "Array - Online TechnoHub System\TechnoHub.Array"
dotnet user-secrets init                       # once per project (owner, committed)
dotnet user-secrets set "Admin:Password" "<strong-password>"
dotnet user-secrets list
```

`user-secrets` stores values in `%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json` — outside the repo. Each developer runs `set` on their own machine; only the `UserSecretsId` in the `.csproj` is committed.

---

## 9. Running the six apps

| System | Project | Port |
|---|---|---|
| Array | `TechnoHub.Array` | 5001 |
| Queue | `TechnoHub.Queue` | 5002 |
| Graph | `SupplierFinder.Graph` | 5003 |
| Stack | `MedicalCareer.Info` | 5004 |
| Linked List | `MedicalCareer.Presentation` | 5005 |
| Tree | `MedicalCareer.Pathway` | 5006 |

Run one app per terminal so all six can stay up during the demo:

```powershell
dotnet run --project "Array - Online TechnoHub System\TechnoHub.Array"
# new terminal:
dotnet run --project "Queue - TechnoHub Queuing System\TechnoHub.Queue"
```

Ports are fixed in `appsettings.json` (`Kestrel:Endpoints`) so they never drift between machines. If a port is busy:

```powershell
Get-NetTCPConnection -LocalPort 5001 -State Listen
Stop-Process -Id <OwningProcess>
```

---

## 10. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `dotnet` is not recognized | PATH not refreshed | Close/reopen terminal; verify `C:\Program Files\dotnet\dotnet.exe`; reinstall if missing |
| `NETSDK1045: The current .NET SDK does not support targeting .NET 10.0` | Only an older SDK installed | Install .NET 10 SDK (§3) |
| `dotnet new web` fails: template not found | Corrupted SDK install | `dotnet new list`; if empty, repair/reinstall the SDK |
| NuGet restore fails / hangs | Network, proxy, or stale cache | `dotnet nuget locals all --clear`, retry; check connection |
| `git` is not recognized | PATH option not selected during install | Reinstall Git with "Git from the command line…" |
| `winget` is not recognized | App Installer missing | Install "App Installer" from Microsoft Store, or use direct installers |
| `code` is not recognized | VS Code not on PATH | VS Code → `Ctrl+Shift+P` → "Shell Command: Install 'code' command in PATH" |
| No IntelliSense / red squiggles everywhere | C# Dev Kit missing or solution not opened | `code --install-extension ms-dotnettools.csdevkit`, open the `.sln` |
| Port already in use | Previous run still alive | `Get-NetTCPConnection -LocalPort <port> -State Listen` → `Stop-Process -Id <pid>` |
| `database is locked` | Another process holds the DB (DB Browser, second instance) | Close other connections; the app sets `busy_timeout` + WAL, but two writers still conflict |
| Git asks for password on every push | HTTPS without credential manager | Use SSH (`12-git-workflow.md` §1.3) or a Personal Access Token |
| `curl` behaves oddly | PowerShell alias | Use `curl.exe` explicitly |
| Long path errors | Deep folders + Windows MAX_PATH | Enable long paths in Windows, or keep the repo path short |
| Builds very slow | Antivirus scanning `bin/`, `obj/`, NuGet cache | Optional: exclude the repo folder and `%USERPROFILE%\.nuget` from real-time scanning |
| HTTPS dev-cert warning | Only if you enable HTTPS | `dotnet dev-certs https --trust` (optional — the project runs on HTTP localhost) |

---

## 11. Keep tools current (but freeze before the demo)

```powershell
winget upgrade                 # list available updates
winget upgrade --all           # update everything
dotnet --list-sdks             # check SDK versions
```

Rules:
- Update **during setup or between systems**, never the week of the demo.
- If an update breaks the build, you can roll back: `winget install --id <id> --version <older>`.
- Both people should be on the **same SDK feature band** (10.0.4xx or 10.0.1xx) to avoid "works on my machine" noise. `global.json` (§3.4) is the safety net.

---

## 12. Machine checklist — both people, before Phase 0

- [ ] `dotnet --list-sdks` shows a 10.0.x SDK
- [ ] `git --version` works and `git config --global user.name` / `user.email` are set
- [ ] SSH key added to GitHub and `ssh -T git@github.com` greets you
- [ ] VS Code installed, `code --version` works, C# Dev Kit installed
- [ ] Repo cloned (`12-git-workflow.md` §1.7)
- [ ] `dotnet build` succeeds on the cloned repo
- [ ] `dotnet test` runs (zero tests is fine before Phase 1)
- [ ] One app starts and responds on its port (`dotnet run --project …`)
- [ ] SQLite file appears under `App_Data/` after first run and is **not** shown by `git status`
- [ ] Both people can name the six ports without looking them up

---

*Related docs: `12-git-workflow.md` (branches, commits, PRs) · `08-build-plan.md` (what to build first) · `01-architecture.md` (why this stack).*
