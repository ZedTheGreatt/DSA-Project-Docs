# Git & GitHub Workflow — Two-Person Team

**Team:** Zedrick + pair (2 people)  
**Applies to:** all six systems in this project  
**Status:** Ready to execute — both people do §1.1–1.3; the repo owner does §1.4–1.6 and §1.8–1.9; the pair does §1.7.  
**Rule:** This doc is the plan; the GitHub repository is the truth. If the UI differs from these steps, follow the UI.

---

## 0. Golden rules

1. **`main` is always demo-ready.** Nobody pushes to it directly — branch protection enforces this.
2. **One issue → one branch → one PR.** Keep branches alive under 2–3 days.
3. **Pull before you start working; push before you stop.** GitHub is your backup.
4. **Small commits, imperative messages.** A commit is a save point, not a milestone.
5. **Never commit** secrets, database files, or build output (`bin/`, `obj/`).
6. **Announce before touching shared files** (`.sln`, `.csproj`, `Program.cs`, shared CSS) — see §6.
7. **Never force-push a branch the other person might have.** Never rewrite `main`.
8. **Stuck on git for more than 30 minutes → stop and ask.** Destructive commands guessed wrong cost hours.

---

## 1. One-time setup

### 1.1 Install (both people)

- Git for Windows: <https://git-scm.com/download/win> (includes Git Bash + credential manager)
- A GitHub account each
- Optional: GitHub Desktop if you prefer a GUI — every command below still works in a terminal

Verify:

```powershell
git --version
```

### 1.2 Configure identity (both people)

```powershell
git config --global user.name "Your Full Name"
git config --global user.email "you@example.com"   # use the email on your GitHub account
git config --global init.defaultBranch main
git config --global core.autocrlf true             # Windows only: avoids CRLF noise
git config --global pull.rebase false              # plain merge on pull — simpler for beginners
```

> Use the **same email** as your GitHub account, otherwise commits will not link to your profile.

### 1.3 Authentication — SSH (both people, one time)

```powershell
ssh-keygen -t ed25519 -C "you@example.com"
# Press Enter 3× to accept defaults (empty passphrase is fine for a school PC)
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | Set-Clipboard
```

GitHub → **Settings → SSH and GPG keys → New SSH key** → paste → Add.

Test:

```powershell
ssh -T git@github.com
# Expected: "Hi <username>! You've successfully authenticated..."
```

**HTTPS alternative:** skip SSH and use the HTTPS clone URL; when Git asks for a password, paste a **Personal Access Token** (GitHub → Settings → Developer settings → Tokens (classic) → scope `repo`), never your account password.

### 1.4 Create the GitHub repository (owner only)

1. github.com → **New repository**
2. Name: `dsa6-systems` · Visibility: **Private**
3. **Do NOT** check "Add a README", ".gitignore", or license — an empty repo avoids a first-push conflict
4. Create, then copy the SSH URL: `git@github.com:<owner>/dsa6-systems.git`

> **Why one shared repo instead of forks?** With exactly two people and both having write access, forks add review steps for no benefit. Shared repo + protected `main` + PR branches is the simplest safe model.

### 1.5 Invite the pair (owner only)

Repo → **Settings → Collaborators → Add people** → enter the pair's GitHub username → they accept the email invite.

### 1.6 First commit and push (owner, on the machine with the project)

```powershell
cd "C:\Users\Zedrick\Desktop\CODE\DSA 6 Data Structures System Project"
git init
git branch -M main
dotnet new gitignore          # standard .NET ignores: bin/, obj/, .vs/, *.user
```

Append this block to the generated `.gitignore`:

```gitignore
# Project data — never commit
App_Data/
*.db
*.db-shm
*.db-wal
prototype/.playwright-mcp/
```

Then:

```powershell
git add .
git status                    # verify: no bin/, obj/, *.db, App_Data/ staged
git commit -m "chore: initial scaffold, docs, references"
git remote add origin git@github.com:<owner>/dsa6-systems.git
git push -u origin main
```

> `docs/references/` is ≈3.5 MB (docx + export + sketches). Fine for a private class repo; keep it — it is your source material.

### 1.7 Clone (pair, and owner on any second machine)

```powershell
cd "$env:USERPROFILE\Desktop"
git clone git@github.com:<owner>/dsa6-systems.git
cd dsa6-systems
git config user.name "Pair Full Name"
git config user.email "pair@example.com"
```

### 1.8 Protect `main` (owner only)

Repo → **Settings → Branches → Add branch protection rule** → Branch name pattern: `main`

- [x] Require a pull request before merging
- [x] Require approvals: **1**
- [x] Dismiss stale pull request approvals when new commits are pushed
- [x] Require conversation resolution before merging
- [ ] Require status checks — leave off until a CI workflow exists
- [x] Do not allow bypassing the above settings

> Admins can still emergency-merge when the pair is unreachable. Use that override only for the final demo, never for routine work.

### 1.9 Labels, issues, project board

**Labels to create** (Issues → Labels):

| Label | Meaning |
|---|---|
| `sys:array` `sys:queue` `sys:graph` `sys:stack` `sys:list` `sys:tree` | Which system |
| `owner:a` `owner:b` | Who is assigned |
| `blocked` | Cannot proceed (decision or dependency) |
| `contract` | Changes an API shape, schema, or shared file both people use |
| `docs` `test` | Docs-only / test-only work |

**Project board columns:** Backlog → Todo → In progress → In review → Done.

---

## 2. Repo conventions

### 2.1 Branch names — `<system>/<short-feature>`

```
array/checkout-atomicity
queue/ring-wraparound
graph/dijkstra-core
stack/session-isolation
list/publish-versioning
tree/delete-with-children
docs/git-workflow
infra/solution-scaffold
```

Rules:
- lowercase, hyphens, no spaces
- one system prefix per branch — never mix two systems in one PR
- delete the branch after merge

### 2.2 Commit messages — `[Scope] Imperative summary`

```
[Array] Add remove-with-shift to CatalogArray
[Queue] Fix empty/full ambiguity with count field
[Graph] Reject negative edge weight on load
[Tests] Cover stale version rejection on publish
[Docs] Add git workflow guide
```

Rules: ≤ 72 characters on the first line; start with a verb ("Add", not "Added"); scope = system name or `Docs` / `Tests` / `Infra`.

### 2.3 What is committed vs ignored

| Commit | Never commit |
|---|---|
| `Domain/`, `Services/`, `Data/`, `Api/`, `wwwroot/` source | `bin/`, `obj/`, `.vs/` |
| `.csproj`, `.sln`, `appsettings.json` (non-secret config) | `App_Data/`, `*.db`, `*.db-shm`, `*.db-wal` |
| `*.Tests/` projects | Secret values, tokens, passwords |
| `docs/` and `references/` | `prototype/.playwright-mcp/` |
| `.gitignore`, `README.md` | Real names, phone numbers, addresses |

**Secrets never enter the repo.** `dotnet user-secrets` stores them outside the project at `%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json`. `appsettings.json` holds only non-secret settings (capacities, ports).

---

## 3. The daily loop (both people)

### Step 1 — Sync your local `main` before doing anything

```powershell
git switch main
git pull origin main
```

**Why:** start from the same code as everyone else. Never branch from a stale `main`.

### Step 2 — Pick an issue and create a branch

```powershell
git switch -c array/checkout-atomicity
```

Branch from `main`, not from your previous feature branch. If GitHub shows **"Create a branch"** on the issue page, use it — the branch links to the issue automatically.

### Step 3 — Work in small commits

```powershell
git status                          # what changed
git diff                            # what exactly changed
git add "Array - Online TechnoHub System/TechnoHub.Array/Domain/CatalogArray.cs"
git commit -m "[Array] Add remove-with-shift to CatalogArray"
```

**Why small commits:** if something breaks, you can revert one commit instead of a day of work. Commit every time a unit works (structure compiles, one endpoint returns data, one screen renders).

Quote paths — the six system folders contain spaces.

### Step 4 — Push at the end of every session

```powershell
git push -u origin array/checkout-atomicity
```

The first push with `-u` sets the upstream; after that plain `git push` works.

**Why:** GitHub is your backup and your pair's visibility. Unpushed work is invisible and unprotected.

### Step 5 — Keep your branch current (daily, or when `main` moves)

```powershell
git fetch origin
git merge origin/main
```

Resolve conflicts if any (§5), then commit and push. Merging `main` into your branch is safer than rebasing — no history rewrite.

### Step 6 — Open a pull request

Push the branch, then GitHub shows **"Compare & pull request"**. Or: **Pull requests → New pull request** → base `main` ← compare your branch.

- Title = the issue title: `[Array] Checkout rejects mixed out-of-stock cart`
- Description: fill the template (§4.1)
- Reference the issue: `Closes #12`
- Open as **Draft** until the feature actually works, then **Ready for review**

### Step 7 — Review (the other person)

Within 24 hours: read the diff, pull the branch locally, run:

```powershell
git switch array/checkout-atomicity
git pull
dotnet build
dotnet test
```

Then **Approve** or **Request changes** with a specific comment. Never approve without reading the diff.

### Step 8 — Merge (author, after approval)

On GitHub: **Squash and merge** → edit the squash message to `[Array] Checkout rejects mixed out-of-stock cart (#12)` → **Delete branch**.

**Why squash:** one feature = one commit on `main`; history stays readable and bisectable.

### Step 9 — Clean up and resync

```powershell
git switch main
git pull origin main
git branch -d array/checkout-atomicity
```

`-d` refuses if the branch is unmerged — that is a safety feature. If GitHub already deleted the remote branch, `git branch -d` still works locally.

---

## 4. Pull requests and reviews

### 4.1 PR template

Copy this into `.github/pull_request_template.md` in the repo (one person creates it):

```markdown
## What
<!-- One or two sentences describing the change -->

## Issue
Closes #

## How tested
- [ ] `dotnet build` passes
- [ ] `dotnet test` passes
- [ ] Manual browser flow: <describe>

## Checklist
- [ ] The assigned data structure drives this feature (state shown before/after)
- [ ] No `bin/`, `obj/`, `App_Data/`, `*.db`, or secrets committed
- [ ] API/schema change recorded in `docs/09-decisions-log.md`
- [ ] Boundary case covered: empty / full / invalid / duplicate
- [ ] Reviewed by the other developer
```

### 4.2 Review rules for two people

| Rule | Why |
|---|---|
| Reviewer responds within 24 h | Nobody sits blocked for days |
| One approval required before merge (enforced) | Two pairs of eyes on every change |
| Author merges their own PR after approval | Keeps ownership clear |
| Request-changes comments must name the file and line | "Looks wrong" is not reviewable |
| No self-approval, no admin bypass except demo emergencies | Trust, but verify |

### 4.3 PR size target

Aim for **≤ 400 changed lines** per PR. If a feature is bigger, split it vertically: structure + tests first, endpoint second, UI third. Each PR must leave `main` building and tests passing.

---

## 5. Merge conflicts — resolve, don't panic

### 5.1 Prevent them

- Pull `main` every morning and before every push.
- Keep branches short-lived (< 2–3 days).
- Respect the file ownership matrix (§6.1).
- Announce `contract` changes before starting them.

### 5.2 Resolve a conflict step by step

```powershell
git switch main
git pull origin main
git switch array/checkout-atomicity
git merge main
# → "CONFLICT (content): Merge conflict in <file>"
git status                       # lists conflicted files
```

Open each conflicted file. Git wraps both versions in markers:

```
<<<<<<< HEAD
// your branch version
=======
// main version
>>>>>>> main
```

Decide the correct final code, then **delete all three marker lines**. Keep both sides when both are wanted (e.g., two new endpoints).

```powershell
git add <resolved-file>          # mark resolved
dotnet build                     # must compile before committing
dotnet test
git commit                       # merge commit — default message is fine
git push
```

**Abort if it gets messy:**

```powershell
git merge --abort                # returns to pre-merge state, nothing lost
```

### 5.3 Special conflict cases

| File | What to do |
|---|---|
| `Dsa6.sln` | Keep **both** project blocks. Easiest fix: delete the conflict markers, keep every `Project(...)` and `GlobalSection` entry from both sides, then run `dotnet sln list` to verify |
| `.csproj` | Keep both `<PackageReference>` / `<Compile>` items; remove only duplicates |
| `Program.cs` | Keep both endpoint registrations. Better: avoid editing it — put endpoints in `Api/<System>Endpoints.cs` and register one call (§6.2) |
| `appsettings.json` | Keep both config sections; JSON must stay valid — check trailing commas |

---

## 6. Two-person split and conflict avoidance

### 6.1 Roles (from `08-build-plan.md`)

| Developer A (you) | Developer B (pair) |
|---|---|
| Data structures (`Domain/`), services, SQLite schema/repositories, API endpoints, xUnit tests | UI (`wwwroot/`), sample fixtures, API integration in JS, browser acceptance checks |

**Swap roles for at least one system** (e.g., B takes the Tree structure, A takes its UI) so both learn both sides.

### 6.2 Ownership matrix (per app)

| Path | Owner | Rule |
|---|---|---|
| `Domain/`, `Services/`, `Data/`, `*.Tests/` | A | B reads, never edits — request changes in review |
| `Api/*Endpoints.cs` | A | One file per system keeps `Program.cs` untouched |
| `wwwroot/` (HTML/CSS/JS) | B | A does not restyle |
| `Program.cs` | A | B requests a one-line registration if needed |
| `.sln`, `.csproj` | whoever scaffolds | Any later edit gets a `contract` label + same-day merge |
| `appsettings.json` | A | B announces needed keys first |
| `docs/` | both | Pull before editing; one file per PR |

### 6.3 Same-day rule for shared files

If both people need to edit the same file on the same day:
1. Split by section (A takes top half, B bottom), **or**
2. One person makes all edits while the other reviews, **or**
3. Pair-program it and commit once.

Never let two branches edit the same file for days — the conflict compounds.

---

## 7. Fixing mistakes

Ordered from safe to risky. **Read the "when" column before running anything.**

| Situation | Command | When it is safe |
|---|---|---|
| Staged the wrong file | `git restore --staged <file>` | Always |
| Discard local edits to one file | `git restore <file>` | Only if you want the changes gone |
| Fix the last commit message / add a forgotten file | `git add <file>` then `git commit --amend --no-edit` | Only if **not pushed**, or the branch is yours alone |
| Undo last local commit, keep changes staged | `git reset --soft HEAD~1` | Only local, unpushed |
| Undo a pushed commit on `main` | `git revert <sha>` then push via PR | Always — revert creates a new commit, never rewrites history |
| Lost a branch or commit | `git reflog` → `git branch rescue <sha>` | Always — reflog keeps ~90 days |
| Need to switch branches mid-work | `git stash push -m "wip"` → `git stash pop` | Always |
| Accidentally committed a secret | **Rotate the secret first**, then remove it from history with `git filter-repo` (or BFG), force-push, tell your pair | Rotate before cleaning — assume it is leaked |
| Accidentally pushed to `main` | `git revert` + open a PR with the fix | Never `git reset`/force-push `main` |

> **Destructive commands to avoid entirely:** `git reset --hard` on anything unpushed you care about, `git push --force` (use `--force-with-lease` only on your own feature branch), `git clean -fdx` (deletes ignored DB/data files too).

---

## 8. Plan — six weeks mapped to Git milestones

| Week | Build focus | Git events |
|---|---|---|
| 0 | Repo setup | Owner: §1.4–1.6, 1.8, 1.9. Both: §1.1–1.3, 1.7. **Practice loop:** each person opens one tiny PR (e.g., fix a typo in `docs/README.md`) and reviews the other's — proves the workflow before real code |
| 1 | Baseline + Array | 2–3 PRs: `infra/solution-scaffold` (one person), then `array/catalog-array`, `array/checkout-api`, `array/storefront-ui` (split A/B) |
| 2 | Queue | `queue/ring-structure`, `queue/intake-api`, `queue/board-ui` |
| 3 | Graph | `graph/weighted-graph`, `graph/dijkstra`, `graph/search-ui` |
| 4 | Stack | `stack/summary-stack`, `stack/session-api`, `stack/summary-ui` |
| 5 | Linked List | `list/slide-list`, `list/publish-api`, `list/viewer-editor-ui` |
| 6 | Tree + hardening | `tree/career-tree`, `tree/pathway-api`, `tree/explorer-ui`, then `docs/demo-notes` |

**Milestones on GitHub:** create one milestone per week, assign each issue to it.

**Definition of done for every PR:** builds, tests pass, issue closed, reviewed, `main` demo-runnable.

### Freeze and release

Two days before the demo:

```powershell
git switch main
git pull origin main
git tag -a v1.0-demo -m "Demo build — six systems"
git push origin v1.0-demo
```

After tagging: **no feature merges**, only demo-blocking fixes via PR.

---

## 9. Demo day checklist

- [ ] `git status` clean on the demo machine; `git pull origin main`
- [ ] `dotnet build` and `dotnet test` pass from a fresh clone
- [ ] Reset + seed script run on an empty database
- [ ] All six apps start on ports 5001–5006
- [ ] Tag `v1.0-demo` pushed
- [ ] Known limitations listed in the README (`docs/09-decisions-log.md` + system docs)
- [ ] Both team members can explain who wrote what and why (review the PR history together)

---

## 10. Command cheat sheet

| Goal | Command |
|---|---|
| Check state | `git status` |
| See changes | `git diff` / `git diff --staged` |
| See history | `git log --oneline --graph --all -20` |
| New branch from `main` | `git switch main` → `git pull` → `git switch -c <system>/<feature>` |
| Switch branches | `git switch <branch>` |
| List branches | `git branch` (local) / `git branch -r` (remote) |
| Stage one file | `git add "<path>"` |
| Commit | `git commit -m "[Scope] Summary"` |
| Push new branch | `git push -u origin <branch>` |
| Push existing branch | `git push` |
| Update from remote | `git pull origin main` (or `git fetch` + `git merge origin/main`) |
| Delete local branch | `git branch -d <branch>` |
| Delete remote branch | `git push origin --delete <branch>` (or GitHub button) |
| Stash / restore work | `git stash push -m "wip"` / `git stash pop` |
| Undo a pushed commit | `git revert <sha>` |
| Rescue lost work | `git reflog` → `git branch rescue <sha>` |
| Remote URL | `git remote -v` |
| Verify auth | `ssh -T git@github.com` |

---

## 11. Do / Don't

**Do**
- Branch from fresh `main`, one branch per issue
- Commit and push at the end of every session
- Review the pair's PR within 24 hours
- Run `dotnet build` + `dotnet test` before marking a PR ready
- Quote paths containing spaces
- Ask the pair before changing anything marked `contract`

**Don't**
- Push directly to `main`
- Commit `bin/`, `obj/`, `App_Data/`, `*.db`, or secrets
- Leave a branch open for a week
- Approve a PR you did not read
- Force-push a shared branch
- Rewrite `main` history — ever
- Guess at a destructive command while blocked

---

*Related docs: `08-build-plan.md` (phases and task ownership) · `09-decisions-log.md` (what still needs sign-off) · `11-demo-script.md` (presentation flows).*
