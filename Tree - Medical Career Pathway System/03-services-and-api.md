# Tree implementation phase 03 — Services and API

> **Planning, not implementation:** The contracts, file names, status mappings, and tests here are proposed and must be agreed with the UI implementer; they are not existing endpoints.
>
> Tree-specific Phase 03 is part of **whole-project Phase 6 — Tree**, not whole-project Phase 3. Relative source links may open local copies older than merged baseline `6b3d7d4`; inspect it with `git show 6b3d7d4:<source-file>`.

## Goal

Expose the validated tree, node details, and root-to-node paths to viewers, and allow only authorized, CSRF-protected administrators to submit validated edits.

## Prerequisites and dependencies

- [Phase 01](01-data-structure.md) supplies iterative traversal, lookup, path building, and invalid-tree detection; [Phase 02](02-database-and-persistence.md) supplies transactional persistence and atomic snapshots.
- The project-wide cookie authentication, password hashing, CSRF token/header, and error-envelope approach must be available. Create any local admin seed password through user secrets, never a committed credential.
- Career source/reviewer decisions and `active` visibility behavior remain open. The proposed demo requires all records to be active and illustrative; it does not add saving a selected pathway as a v1 feature. Before general use, choose and enforce visibility for inactive nodes, inactive ancestors, and the root.
- Agree on a stale-write contract before full-node `PUT` is enabled: an expected node version, ETag, or equivalent must prevent a stale editor from silently overwriting a newer edit.

## Proposed responsibilities and files

Paths are under `PROJECT_ROOT/Tree - Medical Career Pathway System/`, not the `docs` folder.

- `MedicalCareer.Pathway/Services/PathwayService.cs`: orchestrate lookup and candidate edits through the domain tree and the Phase 02 store; translate domain failures into application results.
- `MedicalCareer.Pathway/Api/PathwayEndpoints.cs`: public read routes and protected admin write routes; authentication, authorization, request validation, and response mapping.
- `MedicalCareer.Pathway/Api/PathwayDtos.cs`: request/response shapes that expose IDs and values, not cyclic C# object references.
- `MedicalCareer.Pathway/Program.cs` and proposed copies of the shared security helpers: register services, cookie auth, antiforgery, and routes.
- `MedicalCareer.Pathway.Tests/Api/PathwayApiTests.cs`: proposed HTTP-level integration tests against an isolated database and test host.

## Proposed contract to agree before implementation

These payloads choose the flat-list option allowed by the spec. Child order is `displayOrder`, then `id`; the UI can reconstruct nesting without introducing extra parent links. The public-read examples below apply only when the **all-active demo precondition** holds. Proposed interim safeguard: if any node is inactive and no general visibility policy has been chosen, return an unavailable/configuration error for all public overview, detail, and path reads without exposing node content. A general policy must define and enforce consistent behavior for inactive ancestors and the root across all three routes.

- `GET /api/pathway` → `200` with `{ rootId, nodes }`. Each node exposes `id`, `parentId`, `title`, `description`, `displayOrder`, `sourceTitle`, `sourceUrl`, `lastReviewed`, and `active`. Produce a deterministic root-first list from the validated in-memory tree, not an unvalidated database dump.
- `GET /api/pathway/nodes/{id}` → `200` with that node's detail; an unknown ID gives `404` and a `NOT_FOUND` error. Make the current concurrency token available to the editor by the agreed contract.
- `GET /api/pathway/nodes/{id}/path` → `200` with an array of `{ id, title }` in root-first order. Fixture `7` produces IDs `[1, 6, 7]`; an unknown ID gives `404`. Parent walking and reversal are O(h) once the node is located; DFS lookup by ID plus path is O(n+h) without a retained index.
- `POST /api/admin/pathway/nodes` → propose `201` with the created node; the server allocates its ID. `PUT /api/admin/pathway/nodes/{id}` → propose `200` with the updated node. The request supplies `parentId`, `title`, `description`, `displayOrder`, `sourceTitle`, `sourceUrl`, and `lastReviewed`, plus the expected node version/ETag or equivalent required by the agreed stale-write contract; preserve the current `active` value on edits until its semantics are decided. A new demo node is active.
- `DELETE /api/admin/pathway/nodes/{id}` → propose `204` only after a valid deletion is committed and published. A non-leaf returns `409` with `HAS_CHILDREN`; the only root cannot be removed because its candidate has no root.

Proposed error mapping, subject to the shared envelope: bad parent/self-parent/cycle/root move → `400 INVALID_TREE`; nonexistent target → `404 NOT_FOUND`; conflicting duplicate ID or a parent with children → `409` with an explanatory code; confirmed pre-commit persistence failure → `500 SAVE_ERROR`. A stale expected token must produce a conflict response without a write, and a missing token must also be rejected without a write; their exact status and error shapes, such as `409` or `412` for a stale token, remain to be agreed. If commit outcome cannot be determined, report uncertainty and reconcile; do not claim that no change occurred.

For a signed-out admin request, return `401` rather than redirecting an API call to an HTML login page; for a signed-in user lacking permission, return `403 FORBIDDEN`. A missing/invalid antiforgery token on a state-changing request should return a clear `400` and perform no edit. These exact HTTP choices are proposals; preserve the shared contract if the team selects a different explicit mapping.

## Ordered implementation checklist

1. [ ] Agree on the JSON names, error envelope, status mapping, antiforgery-token endpoint, login mechanism, and expected-version/ETag or equivalent stale-write contract with the UI owner. Keep each unresolved choice labelled until the team settles it.
2. [ ] Implement the three GET routes using the current validated tree snapshot, enforcing the all-active demo precondition or an agreed general visibility policy on every route. Search uses iterative DFS and the path uses parent links; neither relies on a client-supplied path.
3. [ ] Validate route IDs and request fields on the server. Keep IDs stable on updates; reject nonexistent parents, self-parenting, moving the root under another node, descendant reparenting, and deletion with children.
4. [ ] Route each edit through the Phase 02 lock and transaction. Check the full `PUT`'s expected token against the current node atomically; reject stale edits without writing. Validate the complete candidate before commit, not just the edited row; publish only the committed snapshot.
5. [ ] Protect every admin mutation server-side with cookie authentication and authorization. Obtain a token and send `X-CSRF` on every non-GET request, including sign-in where applicable; configure unique app cookie/data-protection settings according to the shared build plan.
6. [ ] Return useful, non-sensitive errors and a clear unavailable response if a valid snapshot cannot be loaded. Do not expose internal stack traces or silently fall back to stale/corrupt data.
7. [ ] Add HTTP integration tests and run them after the proposed test host exists; record actual results.

## Failure cases to handle

- A browser hides an admin button but an unauthenticated caller sends the request anyway: server rejects it without a write.
- A valid admin tampers with `parentId` or tries to delete an ancestor: full server-side validation rejects the candidate; UI validation alone is not trusted.
- Missing CSRF token, malformed JSON, unknown ID, missing parent, database error, and snapshot-reload error produce distinguishable failures and do not expose a partial tree.
- Simultaneous valid edits follow the Phase 02 single-process lock, but serialization alone does not prevent stale full updates; enforce the agreed token check. Multiple processes or out-of-band database edits require a separate design.
- If any stored node is inactive before a general visibility policy exists, the proposed demo safeguard returns unavailable for public overview, node detail, and path rather than exposing inactive nodes or ancestors.

## Proposed focused tests and expected results

- With the seven-node fixture, public GET for node `7` returns `Diagnostics`; its path returns IDs `[1, 6, 7]`. GET for `99` returns `404 NOT_FOUND`.
- Signed-out `POST`, `PUT`, and `DELETE` with otherwise valid payloads and antiforgery tokens each return `401`; an authenticated but unauthorized user receives `403`. Neither the database nor the snapshot changes.
- An authorized write without a valid `X-CSRF` token returns `400`; with a token, adding a draft child under Nursing returns `201` and makes that child visible on the next GET.
- `DELETE` node `6` returns `409 HAS_CHILDREN`; a complete, otherwise valid `PUT` payload with a current concurrency token for node `6` with parent `7`, or root `1` with parent `2`, returns `400 INVALID_TREE`. Path to `7` remains `[1, 6, 7]`.
- Add with nonexistent parent `99` returns `400 INVALID_TREE`; deleting leaf `7` with valid auth/token returns `204`, and a later GET for `7` returns `404`.
- Force a known pre-commit database failure: response is `500 SAVE_ERROR`, and both the database and the public tree still show the pre-edit state.
- Send two valid additions concurrently with distinct server-assigned IDs: both successful results appear once in the later GET. For every response, apply the agreed error envelope consistently.
- Two editors read the same node and token; the first full `PUT` succeeds, then the second sends its stale token and receives the agreed conflict response. A fresh GET and database read retain the first edit; the second does not mutate either state.
- An otherwise valid full `PUT` with a valid antiforgery token but no expected concurrency token is rejected under the agreed contract; the node remains unchanged.
- With no general visibility policy, mark an ancestor inactive while its child remains active: public overview, node-detail, and path requests return the proposed unavailable response without node content. Once a policy is selected, test the active child, inactive ancestor, and root against that policy on all three routes.

## Phase completion criteria

- [ ] The documented route and payload decisions are agreed and match the implemented API.
- [ ] Read operations use the custom tree; protected mutations pass authorization, CSRF, stale-write, candidate-validation, and rollback tests.
- [ ] Error responses distinguish user-correctable input, authorization, missing IDs, and persistence failures without leaking secrets.
- [ ] The demo's all-active precondition is enforced, and inactive-node/ancestor visibility is decided and tested before general use. No saved-path feature, cross-link, or multiple-parent relationship is silently introduced.

## References and next phase

- [Tree system specification](../07-tree-medical-career-pathway.md)
- [Shared architecture](../01-architecture.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- Next: [04 — User interface](04-user-interface.md)
