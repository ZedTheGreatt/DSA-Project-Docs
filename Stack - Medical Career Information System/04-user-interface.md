# Stack Phase 4 — User Interface Implementation Plan

**Goal:** Let a user browse sourced career information, confirm items into a session summary, and manage saved summaries through an accessible browser interface.

**Architecture:** Static HTML/CSS and vanilla JavaScript call the Stack API; the server remains authoritative for the session stack, duplicate checks, ownership, and persistence. The interface displays confirmed snapshots in order and never treats Next as a push.

**Tech stack:** Proposed HTML, CSS, vanilla JavaScript with Fetch, and the ASP.NET Core API from Stack Phase 3.

> **Reading convention:** These five Stack phases subdivide **whole-project Phase 4 — Stack**; this document is not whole-project Phase 4 itself. The files, UI arrangement, API additions, commands, and tests are proposed, not proof of an existing interface or passing tests. Code paths are relative to the project workspace root, the parent of `docs/`; repository scope remains open.
>
> Local linked source copies may be behind merged baseline `6b3d7d4`. From the `docs/` repository root use `git show 6b3d7d4:<source-file>` for each authoritative source, for example `git show 6b3d7d4:05-stack-medical-career-information.md`.

## Prerequisites and open choices

- [Stack Phase 3](03-services-and-api.md) supplies the confirmed endpoint contracts, CSRF token handling, session identity, admin authorization, and errors.
- Agree on how the information window closes, saved-summary label format, and whether an empty summary can be saved. Do not assume OK, Next, Escape, or clicking outside closes the window; whichever behavior is chosen must provide a keyboard-accessible way to leave.
- The current-stack GET and saved-summary preview behavior are proposals in Phase 3, not already-approved API contracts. Agree on them before depending on them.
- Browser-close/restart persistence and cookie lifetime remain open. Server-only restart with the same valid cookie does not require a persistent browser cookie.
- The medical-content reviewer is not yet assigned. Show real source citations and review dates; label placeholders and do not present them as reviewed medical facts.

## Proposed responsibilities and files

- `Stack - Medical Career Information System/MedicalCareer.Info/wwwroot/index.html`: career search/list, information window, current summary, and saved-summary region.
- `.../wwwroot/css/site.css`: readable layout, responsive sizing, visible focus indicators, and loading/empty/error styling.
- `.../wwwroot/js/api.js`: same-origin Fetch wrapper, session bootstrap, CSRF token acquisition, JSON/error handling; send `X-CSRF` on each non-GET mutation.
- `.../wwwroot/js/careers.js`: search, career items, source details, and OK/Next modal behavior.
- `.../wwwroot/js/summary.js`: render server-authoritative confirmation order, Undo/Clear/Save, and owner-filtered saved previews.
- `.../wwwroot/admin.html` and `.../wwwroot/js/admin.js`: admin sign-in/sign-out and authorized career/item/link editing, including sources and review dates.
- `Stack - Medical Career Information System/MedicalCareer.Info.Tests/`: integration tests where practical; manual keyboard and browser cases below complement them.

The files and division are suggested, not a requirement to create extra frameworks or a shared database. Linked List/Tree can reuse sourced content separately; this plan assumes no shared database.

## Ordered implementation checklist

- [ ] Agree the API payloads and the open window/label choices needed for this phase. Keep any undecided behavior explicitly marked; don't invent a default and call it approved.
- [ ] Establish the protected session cookie and obtain a CSRF token before issuing parallel session requests; obtain a new token after admin authentication changes.
- [ ] Build the career list/search using active career data. Provide loading, no-results, and request-error states, with a clear way to retry.
- [ ] Open an information window showing title, body, source title/link, last review date, and an educational-information notice that requirements may vary by location and change over time.
- [ ] Wire OK to the server's push endpoint and show the returned result. A duplicate, full stack, or missing/inactive item must show a meaningful message and leave the visible summary consistent with server state.
- [ ] Wire Next to obtain and show the next active related item without calling the push endpoint. At `END_OF_SEQUENCE`, keep the current item visible and explain that there is no next item.
- [ ] Render current summary snapshots bottom-to-top with a count out of 20. Implement Undo, Clear, and Save; reconcile from a server response or the agreed current-summary GET rather than trusting an optimistic browser-only stack.
- [ ] List only the session's saved summaries and show a saved snapshot preview. Since the specified saved rows contain title/body but not historical source metadata, do not imply that a newly edited current citation is the saved snapshot's original citation.
- [ ] Build the admin editor for careers, items, links/order, source title/URL, and review date. Use server authorization; a hidden admin button is not protection. Label unreviewed placeholders, and do not claim a reviewer has been assigned.
- [ ] Render titles, bodies, labels, and errors as text, not raw HTML; allow only safe HTTP(S) source URLs before creating links. Keep external link behavior and opening targets explicit and accessible.
- [ ] Test keyboard-only use, focus placement/return, visible focus, and a narrow screen. The dialog must keep keyboard navigation usable and provide an accessible exit using the agreed close behavior.

## Failure cases and focused tests

These are **planned** browser/integration scenarios using synthetic items A and B, not medical claims.

1. **Browse/search:** with matching fixtures, search for A → A appears; a query with no match → explicit empty state. A failed fetch → visible error/retry, not a falsely empty list.
2. **OK vs Next:** open A and choose Next to B without OK → summary remains empty. OK B → summary shows B once; a second OK B → duplicate message, still one B.
3. **Undo/Clear/full:** OK A then B → summary `[A, B]`; Undo → `[A]`; Clear → empty. After 20 distinct OKs, another distinct OK shows the full message and the original 20 remain.
4. **Saved preview and ownership:** save `[A, B]` and open it → preview shows `[A, B]` in order. A different browser session's saved list does not show it; attempting the known ID gives no content.
5. **Accessible window:** using keyboard only, open the window, reach/read its controls and source, use OK/Next, and leave via the agreed close action; focus returns to a sensible invoking control and remains visible. No mouse is required.
6. **Safe content:** an item title such as `<script>alert(1)</script>` is displayed as literal text and does not execute; an unsafe source-link scheme is not rendered as a clickable link.
7. **Authorization/CSRF:** unauthenticated admin edit and a mutation without a valid token are rejected; the UI reports failure and does not falsely show a saved edit. Valid admin sign-in allows an authorized edit; sign-out removes that access.
8. **Citation display:** a real released item displays its actual source title/URL and review date; a synthetic or unreviewed placeholder is visibly identified as such. Saved title/body previews do not claim historical citations that were never saved.

Run the Stack test project as in [Stack Phase 1](01-data-structure.md), then run the app using its actual scaffolded project path and perform the scenarios with a current browser. Expected after implementation: automated tests pass and every browser outcome above is observed; neither has been run for this plan.

## Completion criteria

- [ ] Career browsing, cited item viewing, OK/Next, ordered summary, Undo/Clear/Save, and owner-scoped saved preview work end to end.
- [ ] Keyboard-only, responsive, loading, empty, error, and untrusted-text scenarios have recorded evidence.
- [ ] Admin edits require server authorization and CSRF protection; medical source/review fields are visible and placeholders are labelled.
- [ ] Any still-open close behavior, label format, empty-save rule, reviewer, and browser-cookie lifetime are not silently represented as approved.

## References

- [Stack system specification](../05-stack-medical-career-information.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
