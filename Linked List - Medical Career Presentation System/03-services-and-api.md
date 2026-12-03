# Linked List — Phase 3: Services and API

**Status:** Implementation plan, not existing code or endpoints. This is
Phase 3 of the Linked List system; the whole-project build plan calls the
entire Linked List system **Phase 5**.

**Goal:** Expose published presentations and provide an authorized,
version-checked, atomic Save and Publish workflow.

**Architecture:** The endpoint checks the request and actor, a presentation
service applies the rules using the Phase 1 list, and the Phase 2 repository
performs the durable transaction. Public read endpoints return only
published content. Editor changes remain separate until an explicit publish
commits.

## Prerequisites and dependencies

- [Phase 1](01-data-structure.md) provides list operations and traversal;
  [Phase 2](02-database-and-persistence.md) provides ordered snapshot reads
  and conditional transactional publication.
- Whole-project setup supplies the app's cookie authentication,
  antiforgery, shared error-envelope conventions, and isolated SQLite
  connection. Which people can edit or publish is still open: do not turn the
  proposed “admin only” answer into a recorded decision.
- Settle the ID format, initial presentation status/version, and the exact
  save DTO before implementation. Draft storage, lifetime, isolation, and
  ownership across editor sessions are also open.
- The service must preserve the last published version regardless of the
  eventual draft-storage choice. PowerPoint import/export is outside MVP.
- Each medical content item needs a source and review date; the actual
  reviewer, sources, and dates are open. An unreviewed placeholder must not
  be represented as approved content.

## Proposed files and responsibilities

Paths are relative to the project root containing `docs/`; the files are
proposals.

- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Services/PresentationService.cs`:
  coordinate authorization-aware operations, list validation, and repository
  results; never replace transactional checks with an in-memory check.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Api/PresentationEndpoints.cs`:
  map public reads and protected administrative operations.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Api/PresentationDtos.cs`:
  request/response shapes, including version, stable slide IDs, and metadata.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/Api/PresentationValidation.cs`:
  validate request shape, IDs, and the agreed content/metadata rules.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation.Tests/PresentationServiceTests.cs`
  and `PresentationApiTests.cs`: service, authorization, CSRF, and API
  integration cases.

Proposed service operations are `ListPublished(careerId)`,
`GetPublished(presentationId)`, and
`SaveAndPublish(presentationId, baseVersion, slides, actor)`. They return
explicit success, validation, authorization, not-found, conflict, or storage
failure results as applicable; an unconfirmed commit has an unknown outcome,
not a confirmed storage failure. Exact C# signatures are not yet decisions.

## Proposed endpoint contract

The first group of methods and paths comes from the Linked List
specification. Response shapes and status choices are proposals to agree
and test, not implemented contracts.

- `GET /api/presentations?careerId=...`: list published presentations for
  the selected career; an existing career with none yields an empty list.
- `GET /api/presentations/{id}`: return that published version and its
  ordered slides; missing or unpublished content must not expose a draft.
- `POST /api/admin/presentations`: authorized creation. A proposed approach
  creates unpublished presentation metadata first and returns its ID and
  base version; the initial version and exact request/response need
  agreement. Creation alone must not publish unfinished slide content.
- `PUT /api/admin/presentations/{id}`: explicit Save and Publish. The source
  example is `{version, slides:[{id, title, body, sourceUrl}]}`. Add a
  `lastReviewed` mapping to the proposed DTO, or otherwise define how the
  stored review date is preserved; the source example does not specify it.
  The server assigns positions from the submitted order, not from a
  client-supplied position field.
- `DELETE /api/admin/slides/{id}`: this source-listed endpoint needs an
  explicit version/publish contract before it is exposed. One safe proposal
  is an intentional **publish of that deletion**, with a required
  `X-Base-Version` header, authorization, CSRF protection, and the same
  conditional transaction as `PUT`. It removes only that slide from the
  latest published presentation and atomically relinks/reorders the rest.
  This is not the editor's local “delete from draft” action. Alternatively,
  settle another contract with equivalent guarantees; a direct unversioned
  delete of published rows is not safe.

Additional endpoints, **proposed rather than specified**, close two workflow
gaps if the team uses this approach:

- `GET /api/careers`: return this app's selectable careers from its own
  database for the career chooser. Alternatively, agree another explicit
  source for the chooser; the presentation-list endpoint alone cannot
  supply all career choices.
- `GET /api/admin/presentations/{id}`: authorize an editor to read
  unpublished presentation metadata and its base version when reopening a
  created presentation. This does not imply that unfinished slide drafts
  are persisted. Check authorization on this read; an anonymous caller or a
  non-admin caller without the required permission must not receive the
  unpublished metadata or version. Public reads must still hide unpublished
  content; the broader editor-permission policy remains open.

Proposed HTTP outcomes: success `200` (or `201` for creation), invalid input
`400`, unauthenticated `401`, authenticated but unauthorized `403`,
missing/unpublished `404`, and stale version `409`. A confirmed pre-commit
database failure is an explicit failure; an uncertain commit is an unknown
outcome and must not be reported as confirmed rollback. A lost response may
leave the client uncertain even if the server committed. Keep the exact
error envelope consistent with the shared app conventions.

## Ordered implementation checklist

1. [ ] Write service tests for published-only reads, empty results, and
       missing/unpublished IDs. Implement reads using the repository's
       version-consistent snapshot and return slide DTOs in list traversal
       order. Provide the agreed career-chooser source.
2. [ ] Define create/save DTOs against the source example. Validate required
       request structure, unique IDs, accepted ID ownership, and the
       agreed field rules. Carry source and review metadata through the
       entire path; do not silently replace an existing review date.
3. [ ] Map the administrative endpoints. Check the actor's actual
       authorization on the server for administrative reads, creation,
       publication, and deletion; hiding an editor button is not access
       control.
4. [ ] Require the app's antiforgery token on every state-changing
       cookie-authenticated request. Use the shared token endpoint and
       `X-CSRF` header convention; do not rely only on `SameSite` cookies.
5. [ ] For `PUT`, construct/validate the draft list in submitted order and
       call the repository's conditional publish with the supplied version.
       The version comparison **and** all changes belong inside the database
       transaction; a prior service-side comparison alone has a race.
6. [ ] Implement the agreed safe contract for the source-listed `DELETE`.
       If using the proposal above, identify its presentation, build the
       remaining published sequence, and perform the conditional rewrite in
       one transaction. A missing or stale base version must not delete.
7. [ ] Return the new published version only after commit. Map stale,
       validation, authorization, confirmed pre-commit storage failure, and
       unknown outcome separately where the server can report them. A lost
       response may prevent any outcome reaching the client. Invalidate an
       affected cache and reconcile unknown outcomes with durable state; do
       not claim rollback or blindly retry.
8. [ ] Keep editor drafts separate from published reads. For a conflict,
       report that the base version is stale. Let the UI read the latest
       published snapshot for comparison without replacing its draft, and
       require an explicit warning and confirmation before any reload that
       discards unsaved edits. Do not silently force-save.

## Failure cases to handle

- Missing authentication, insufficient permission, or missing/invalid CSRF:
  reject the mutation on the server; persisted slides and version stay put.
- Duplicate IDs, a slide ID belonging to another presentation, malformed
  input, or an invalid agreed metadata value: reject before publication.
- A stale `PUT` or `DELETE`: report a conflict; no slide, order, metadata, or
  version is partially changed.
- A failure known to be before commit, with rollback/no commit confirmed:
  return failure and retain the previous published snapshot. Do not update
  a cache before commit.
- A commit/acknowledgement failure or lost response may mean the write
  committed. Preserve the open draft, compare a fresh published version and
  ordered content with the submitted snapshot, and leave the result unknown
  when evidence is inconclusive. An old version alone is inconclusive while
  the original request may still be in flight; never blindly retry.
- A new/unfinished editor draft is not visible through a public `GET`; no
  promise is made that an unfinished draft survives refresh or restart.

## Tests and expected results

Use an isolated test host and SQLite database, with test identities for an
authorized actor and an actor lacking the required permission.

- Public list/read: a published `[A,B,C]` returns that order and its version;
  an existing career without a presentation returns `[]`; an unpublished
  presentation's slides are not returned.
- Create an unpublished presentation as an authorized actor: return its ID
  and base version for an initially empty local draft. Public read must not
  expose it; any administrative metadata read requires authorization and
  does not claim an unfinished slide draft was persisted.
- For the proposed admin `GET` of an unpublished presentation, an anonymous
  caller receives proposed `401`; an authenticated non-admin test identity
  without the required editor/admin permission receives proposed `403`.
  Neither response contains the unpublished metadata or base version. This
  fixture does not decide the broader permission policy.
- Successful `PUT` from version `v` with `[C,A,B]`: response is success with
  `v+1`, and a subsequent public `GET` returns `[C,A,B]` and `v+1`.
- Submit a second edit from that returned base version `v+1` without reopening
  the editor: it succeeds with `v+2`; the second request must not reuse `v`.
- Start two editors at `v`; publish the first, then submit the second at `v`:
  second response is the proposed `409`; public content and version remain
  those of the first publish.
- Submit a malformed or missing ID, duplicate IDs, or an ID belonging to a
  different presentation: proposed `400`; existing slides, metadata, and
  version remain unchanged.
- Anonymous and authenticated-but-forbidden mutations: proposed `401` and
  `403`, respectively, with no write. A missing/invalid CSRF token also
  rejects a mutation without changing the database.
- Remove `B` locally from a draft but do not publish: public `GET` still
  returns `[A,B,C]`. Under the proposed explicit deletion endpoint, an
  authorized delete of `B` with current version returns success and the
  published result becomes `[A,C]` with one version increment; a stale or
  absent base version causes no delete.
- Force a repository failure before commit and confirm rollback: the API
  reports an error, and public `GET` still returns the complete previous
  version.
- Commit a publish from `v`, then simulate a dropped response. The client
  retains the draft and treats the result as unknown; a fresh public `GET`
  returns `v+1` with the submitted ordered content and metadata. Reconciliation
  recognizes the matching published snapshot without a blind retry or a
  claim that the write rolled back.
- Save and reload a slide with source and review metadata: the metadata is
  unchanged. Unknown or unreviewed medical information is not presented as
  an approved review.

After the proposed test project exists, from the project root run:

```powershell
dotnet test "Linked List - Medical Career Presentation System\MedicalCareer.Presentation.Tests\MedicalCareer.Presentation.Tests.csproj" --filter "FullyQualifiedName~PresentationServiceTests|FullyQualifiedName~PresentationApiTests"
```

Expected: all selected tests pass. This command describes future work; it
does not report an existing test run.

## Phase completion criteria

- [ ] Public reads expose only consistent published snapshots.
- [ ] The proposed administrative read rejects anonymous and unauthorized
      non-admin identities without disclosing unpublished metadata/version.
- [ ] Every protected mutation checks authorization and CSRF server-side.
- [ ] Every publication, including any exposed slide-delete operation, is
      atomic and version-checked; stale edits cannot overwrite newer work.
- [ ] Confirmed pre-commit failure is distinct from an unknown outcome, and
      the latter can be reconciled without silently losing the local draft.
- [ ] Metadata mapping and the delete contract are documented before release;
      the draft and medical-review decisions remain visibly open.

## References

These relative links point to local copies, which may be behind the
authoritative merged baseline `6b3d7d4`. From the `docs` repository root,
inspect an exact baseline file with `git show 6b3d7d4:<filename>`.

- [Linked List specification](../06-linked-list-medical-career-presentation.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
- Previous: [Phase 2 — Database and Persistence](02-database-and-persistence.md)
- Next: [Phase 4 — User Interface](04-user-interface.md)
