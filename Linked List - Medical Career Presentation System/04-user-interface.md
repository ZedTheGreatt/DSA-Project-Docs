# Linked List — Phase 4: User Interface

**Status:** Implementation plan, not existing screens or tests. This is
Phase 4 of the Linked List system; the whole-project build plan calls the
entire Linked List system **Phase 5**.

**Goal:** Let viewers navigate published medical-career slides and let an
authorized editor change, preview, and explicitly publish a separate draft.

**Architecture:** The browser fetches a published snapshot from the Phase 3
API. As one proposed approach, it builds browser-side linked slide nodes and
uses a per-viewer cursor for navigation; the C# list remains responsible for
server-side validation and publication. This duplicates a small amount of
link logic but avoids inventing a server-side viewer session. An alternative
must still navigate by links, isolate viewers, and preserve the published
version contract.

## Prerequisites and dependencies

- [Phase 1](01-data-structure.md) defines list/cursor invariants;
  [Phase 2](02-database-and-persistence.md) supplies durable published
  snapshots; [Phase 3](03-services-and-api.md) supplies protected APIs.
- Agree the API DTO, ID format, editor permissions, initial
  presentation/version handling, and slide-delete contract before wiring
  the editor. The review-date DTO mapping is not yet settled.
- Draft lifetime, persistence, and cross-editor isolation remain open. The
  browser-memory draft below is a **proposal** for an initial workflow, not
  an approved persistence promise. Existing viewers' behavior after a
  publish is likewise not specified; a per-viewer snapshot is a proposal.
- Careers, approved medical sources, reviewer, and review dates are open.
  Each medical item needs a source and review date. Use labelled placeholders
  until factual content is reviewed, but do not count an unreviewed
  placeholder as satisfying medical-content acceptance. PowerPoint
  import/export is not part of the MVP.

## Proposed files and responsibilities

Paths are relative to the project root containing `docs/`; these are
proposed files, not a claim that the UI exists.

- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/wwwroot/index.html`:
  career chooser, viewer, and editor/preview containers.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/wwwroot/css/presentation.css`:
  responsive layout, visible focus, disabled controls, and status messages.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/wwwroot/js/api.js`:
  Fetch calls, response errors, version transport, and CSRF header handling.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/wwwroot/js/slide-list.js`:
  build links from a response, maintain a local draft, and implement
  boundary-aware cursors and moves using the Phase 1 rules.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/wwwroot/js/viewer.js`:
  select a presentation, render the current published node, and navigate.
- `Linked List - Medical Career Presentation System/MedicalCareer.Presentation/wwwroot/js/editor.js`:
  draft edits, local reorder/delete, preview, and explicit Save and Publish.

The browser node model is a proposed second implementation of the list
contract, not a replacement for the C# data structure. Reuse the same
observable cases from Phase 1 so the two implementations cannot quietly
disagree.

## Ordered implementation checklist

1. [ ] Build a career chooser with loading, no-careers/no-presentation, and
       request-error states. Obtain choices through the agreed source, such
       as the proposed `GET /api/careers`, then fetch the chosen career's
       published presentations. Do not infer that the career source is a
       shared database.
2. [ ] On open, fetch the published version and ordered DTOs. Construct
       `Previous`/`Next` links once and set a viewer-owned current node to
       the head. A different browser tab or viewer gets its own cursor.
3. [ ] Render title, body, source, review date, and `current/total`.
       Navigation must follow the current node's `Next`/`Previous` pointer,
       not increment an array index to choose the next slide. Disable or
       clearly mark boundary controls; show an empty state for zero slides.
4. [ ] Insert career, presentation, slide, and metadata text with
       `textContent` or an equivalent text-only API, never `innerHTML` or
       raw HTML. If sources are rendered as links,
       allow only validated `http`/`https` URLs; render other values as text
       rather than creating executable links. Label unknown/unreviewed
       metadata honestly and visibly label placeholder content.
5. [ ] For an authorized editor, construct a separate draft with the
       published base version. For a newly created unpublished presentation,
       start with an empty draft and the ID/base version returned by the
       create operation. Add, edit, delete, and move nodes locally; preserve
       IDs for existing slides and assign new IDs under the agreed ID
       contract. A proposed in-memory-only draft must not be advertised as
       durable.
6. [ ] Keep Delete in the editor as a draft-list operation: deleting the
       current node updates the editor/preview cursor using the Phase 1
       fallback. Do not call a server-side `DELETE` merely to remove a draft
       slide, because that endpoint's safe contract is an explicit publish.
7. [ ] Preview the draft without making a write request. On an explicit Save
       and Publish action, capture the submitted snapshot, traverse its
       slides from head to tail, submit the DTOs plus base version and CSRF
       token, and disable duplicate submissions while the request is in
       flight. Preserve any edits made after the snapshot was captured.
8. [ ] On confirmed success, set the open draft's base version to the
       server-returned published version, not merely the displayed label.
       Mark only the submitted snapshot as saved; any later edits stay
       unsaved. The next save from this editor uses the returned version.
9. [ ] On conflict, retain the local draft and explain that a newer version
       exists. On a timeout, lost response, or other ambiguous commit result,
       show **outcome unknown**, not a definite failure or rollback. Do not
       automatically retry. Fetch the published version and content into a
       separate comparison snapshot without replacing the draft.
10. [ ] Compare that snapshot with the captured submission, including
        version, ordered IDs, slide content, and metadata. If version `v+1`
        exactly matches the submitted snapshot based on `v`, report that
        matching content is published and update the draft's base to `v+1`;
        keep any later edits unsaved. This proves the published state matches,
        not which request caused it. If `v+1` has different content, or the
        version is later than `v+1`, retain the draft and handle it as a
        conflict. If the old version is still visible while the original
        request may be in flight, or the read fails, keep the outcome
        unresolved; do not infer rollback or blindly retry.
11. [ ] Before a reload or other action replaces an unsaved open draft, warn
        that its local edits will be discarded and require explicit
        confirmation. Cancel keeps the draft, its base version, and edits
        unchanged. A failed comparison/reload must also leave the draft
        intact; fetching a separate snapshot for comparison is not itself a
        draft-replacing reload.
12. [ ] Use labelled controls, keyboard-operable buttons/inputs, visible
       focus, and a status announcement for loading, boundaries, success,
       and errors. Check a narrow viewport as well as a desktop viewport.

## Failure cases to handle

- Empty published presentation, missing career/presentation, slow network,
  and failed requests: show distinct, usable empty/loading/error states.
- Next at the tail or Previous at the head: stay on the same node; do not
  wrap or accidentally select another slide.
- A confirmed failed or stale publish must not be shown as successful. An
  ambiguous response must not be labelled a confirmed failure or rollback.
  Keep the still-open local draft available and do not blindly retry.
- A non-destructive comparison read must not replace the draft. Before a
  user-requested reload discards unsaved edits, warn and confirm; cancellation
  leaves the local draft and its base version unchanged.
- A hidden editor control is not authorization; a direct forged request
  must still be rejected by the server.
- Treat title/body and source metadata as untrusted. Script-like text is
  displayed as text, and unsafe source URL schemes are not activated.
- A refresh or browser close may lose an in-memory draft; persistence and
  recovery remain unresolved and must not be implied by the UI.

## Tests and expected results

These are future browser checks; automate them when a browser-test tool is
selected, and record manual steps/results until then. Use an isolated test
database and labelled fictional content.

- Open published `[A,B,C]`: show `A`, `1/3`; Previous is unavailable.
  Next shows `B`, `2/3`, then `C`, `3/3`; further Next stays on `C`.
  Previous returns to `B`. The chosen node comes from its link.
- Open an empty published presentation: show an empty message, no current
  slide, and no usable Next/Previous. A failed request shows an error rather
  than masquerading as an empty presentation.
- Open the same published presentation in two tabs. Advance the first to
  `B`: the second remains on `A`; the first's cursor changes independently.
- Edit `[A,B,C]` to `[C,A,B]`, preview it, and do not publish: the preview
  shows `[C,A,B]`, while a newly opened public viewer still sees `[A,B,C]`.
  After successful publish, a newly opened viewer sees `[C,A,B]`.
- Delete the current `B` from draft `[A,B,C]`: preview moves to `C`; the
  public viewer remains on the published version until Save and Publish.
  Reorder preserves every retained slide ID and shows each slide once; if
  current `A` moves from first to last, its indicator changes from `1/3`
  to `3/3` while `A` remains current.
- Make a second editor publish first, then submit a stale draft: show a
  conflict, retain that draft in the open editor, and leave the newer
  published presentation unchanged.
- Starting at `v`, save once and receive `v+1`; without reopening, make
  another edit and save again. The second request sends base `v+1`, succeeds
  with `v+2`, and the published content contains the second edit.
- After the server commits a save from `v`, drop the response. Show outcome
  unknown, keep the local draft, and send no automatic retry. A separate
  read returning `v+1` with the submitted order/content/metadata establishes
  that matching content is published and updates the open draft's base to
  `v+1`; edits made after submission remain unsaved. If the read returns
  `v` while the original request may still be in flight, keep the outcome
  unresolved rather than asserting rollback.
- After making an unsaved edit and receiving a stale-save conflict, fetch
  the latest published snapshot for comparison without replacing the local
  draft. Choose reload, see a warning that unsaved changes will be discarded,
  and cancel: the draft contents, edits, and base version remain unchanged.
- Put `<img src=x onerror=alert(1)>` in a slide body: those exact characters
  appear as text; no image is created and no script/alert runs. A
  `javascript:` source is displayed as text, not as an active link.
- Navigate all controls with keyboard only; focus is visible, control names
  are understandable, statuses are announced, and the layout remains
  usable on a narrow screen.

## Phase completion criteria

- [ ] Viewers navigate via per-viewer links with correct boundaries and
      empty/error states; new viewers see the last published version.
- [ ] Editing and preview do not publish. Explicit publication handles
      success, confirmed failure, unknown outcomes, and stale versions
      without silent overwrites; consecutive saves use the updated base.
- [ ] A draft-replacing reload requires a discard warning and confirmation;
      cancelling or a failed comparison leaves the open draft intact.
- [ ] Slide text is rendered as text, source links are safe, and medical
      placeholders/review status are not misleading.
- [ ] Keyboard and narrow-screen checks pass. Draft persistence and
      post-publish behavior for an already-open viewer are not presented as
      settled requirements.

## References

These relative links point to local copies, which may be behind the
authoritative merged baseline `6b3d7d4`. From the `docs` repository root,
inspect an exact baseline file with `git show 6b3d7d4:<filename>`.

- [Linked List specification](../06-linked-list-medical-career-presentation.md)
- [Whole-project build plan](../08-build-plan.md)
- [Decision log](../09-decisions-log.md)
- [Shared architecture](../01-architecture.md)
- Previous: [Phase 3 — Services and API](03-services-and-api.md)
- Next: [Phase 5 — Testing and Demo](05-testing-and-demo.md)
