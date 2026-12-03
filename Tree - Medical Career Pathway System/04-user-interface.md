# Tree implementation phase 04 — User interface

> **Planning, not implementation:** Screen structure, paths, and tests below are proposed. No interface or browser test is claimed to exist.
>
> This is Tree-specific Phase 04 within **whole-project Phase 6 — Tree**, not whole-project Phase 4. Linked local sources may be older than merged baseline `6b3d7d4`; read the baseline with `git show 6b3d7d4:<source-file>`.

## Goal

Let a viewer explore the ordered pathway, select a node, and understand its details and root-to-node path; let an authorized administrator edit nodes with clear server-validated feedback.

## Prerequisites and dependencies

- [Phase 03](03-services-and-api.md) provides agreed read/edit payloads, authentication, antiforgery, and meaningful errors. [Phases 01–02](01-data-structure.md) supply the validated, ordered tree and durable state.
- Use the proposed HTML/CSS/vanilla JavaScript and Fetch baseline. Coordinate any project-wide shared styles and Fetch conventions as they become available rather than introducing a new framework.
- Treat sample medical labels and descriptions as educational, illustrative material—not professional guidance, an admissions route, or a licensing guarantee. Reviewer/approver and final content remain open.
- The demo requires every node to be active; its public API must fail closed if that precondition is not met and no visibility policy exists. General use requires an agreed policy for inactive nodes and ancestors across overview, detail, and path.

## Proposed responsibilities and files

Paths are under `PROJECT_ROOT/Tree - Medical Career Pathway System/`.

- `MedicalCareer.Pathway/wwwroot/index.html`: explorer, node detail, selected path, status regions, and an admin entry point.
- `MedicalCareer.Pathway/wwwroot/css/pathway.css`: hierarchy, readable focus states, responsive list layout, and error/status presentation.
- `MedicalCareer.Pathway/wwwroot/js/pathway.js`: fetch and render the tree, select nodes, and show path/detail; treat server content as data.
- `MedicalCareer.Pathway/wwwroot/js/pathway-admin.js`: admin form, token-aware writes, validation feedback, and refresh after confirmed saves.
- Proposed browser checks are documented here and expanded in [Phase 05](05-testing-and-demo.md); no browser-test framework is assumed.

## Proposed interaction and data flow

1. Page loads → GET pathway → show a loading message, then the ordered expandable hierarchy.
2. Viewer expands `Medical Careers`, expands `Allied Health`, and selects `Diagnostics` → fetch detail and path → show `Medical Careers → Allied Health → Diagnostics`.
3. Show each selected item's source title/link and review date if genuinely present; otherwise show “Source unverified” and “Not reviewed.” Mark the example pathway as illustrative even when a source field exists unless the actual review has occurred.
4. Administrator signs in through the agreed app flow → adds/edits a node or requests deletion → UI sends the antiforgery token and, for a full edit, the expected version/ETag or equivalent from the agreed contract → displays the server result and refreshes confirmed data.

For the hierarchy, a practical proposal is nested lists with native `<details>/<summary>` controls for expandable branches and separate node-selection buttons. This supports Tab plus Enter/Space without pretending to implement a full ARIA tree keyboard model. On narrow screens, provide a readable list fallback that keeps each item's ancestry understandable and allows the same selection/path flow.

## Ordered implementation checklist

1. [ ] Agree the screen copy and API field names with the service owner. Build an explorer, details region, path summary, and admin editor; do not include a saved-path feature unless separately decided.
2. [ ] Render root and siblings in server order; preserve parent/child hierarchy. Provide clear expanded/collapsed controls and a selection action for both branches and leaves.
3. [ ] Display a selected node's description, source, actual review date or unreviewed state, and the ordered path returned by the server. If selection disappears after a refresh, clear stale details and explain the change.
4. [ ] Add loading, request failure/retry, unavailable/invalid-tree, and root-only states. An empty valid tree is impossible under the invariant, so do not present corrupt/empty data as an ordinary successful empty pathway.
5. [ ] Implement the responsive list fallback, keyboard navigation, visible focus, meaningful button names, and status/error announcements. Ensure hidden alternate layouts are not also focusable.
6. [ ] Add admin create/edit/move/delete controls using the agreed routes. Do not offer a second parent or cross-link. Leave inactive-node controls out until their behavior is decided. On a stale-edit conflict, keep the unsaved draft, show the current server value, and let the administrator decide how to proceed rather than silently retrying.
7. [ ] Acquire the agreed antiforgery token and send `X-CSRF` on non-GET requests. Treat server validation and authorization as authoritative; a disabled/hidden control is only a convenience.
8. [ ] Insert user-managed titles/descriptions via text-safe DOM APIs, not `innerHTML`. Render source links only for safe `http`/`https` URLs, as text when unsafe; avoid executing supplied markup or script.
9. [ ] Test the actual page with keyboard, narrow viewport, request failures, and a real authorized session once the app exists. Record what was run.

## Failure cases to handle

- An API request fails or the tree is invalid: show an actionable error/retry state, not a fabricated example or stale success message.
- A node disappears while its detail is open: handle `404` by clearing its stale detail/path and offering a refreshed tree.
- A delete-with-children or invalid move is rejected: show the server's useful error, leave the visible confirmed tree unchanged, and allow correction.
- A stale full edit is rejected: show the conflict and current server value, preserve the unsaved draft, and do not automatically overwrite the newer edit.
- Source data contains markup, a `javascript:` URL, or an unreviewed claim: show safe text/unverified status; never execute content or imply it is approved.
- A narrow screen or keyboard-only session must still expose expansion, selection, details, and admin errors.

## Proposed focused tests and expected results

- On the seven-node fixture, expand root and Allied Health, select Diagnostics: visible path is exactly `Medical Careers → Allied Health → Diagnostics`; description and review status match the response.
- On a root-only fixture, the root can be selected and the path contains only `Medical Careers`; no child controls are falsely displayed.
- With only a keyboard, Tab reaches the branch control and selection button; Enter/Space expands or selects as appropriate; focus remains visible and error text is announced.
- At a narrow viewport such as 320 CSS pixels, the list fallback lets the user select Diagnostics and see the complete ordered path without a clipped, unusable control.
- Simulate failed pathway GET: an error and retry control appear. Retry after a successful response shows the tree; an invalid/empty response is not shown as a valid empty tree.
- Submit delete for Allied Health while Diagnostics is attached: show the `HAS_CHILDREN` message and retain the same hierarchy. Send a request without a token: show a failure, not a success notification.
- Open the same node in two editors; save the first, then submit the second's stale version/ETag or equivalent. Show a conflict and the first saved value, keep the second draft, and make no automatic overwrite.
- With no general visibility policy, make an ancestor inactive: the API's proposed unavailable response produces an error state, not a display of inactive node or path content.
- Put `<script>alert(1)</script>` in a test description and `javascript:alert(1)` in a test source URL: display the text safely, provide no executable unsafe link, and run no script.

## Phase completion criteria

- [ ] Explorer, details, path, and admin feedback work with the agreed API on desktop and narrow screens.
- [ ] Keyboard-only use, visible focus, safe content rendering, and loading/error/retry states are checked.
- [ ] Every selected node exposes source/review status, and unverified educational content is not presented as reviewed.
- [ ] Rejected edits preserve the last confirmed display; the final end-to-end tests remain for Phase 05.

## References and next phase

- [Tree system specification](../07-tree-medical-career-pathway.md)
- [Shared architecture](../01-architecture.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- Next: [05 — Testing and demo](05-testing-and-demo.md)
