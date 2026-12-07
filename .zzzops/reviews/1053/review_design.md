# G1053 independent design review

Changes requested: the ownership/candidate separation is sound, but the proposed preflight checks only the final parent pin and would discard an existing history safeguard for an owned child.

Reviewed design blob `8a18261e2cf8cafb7dd33d9bb110a43b547f8ae5`, spec blob `99d1735fdea7e64988175954ab37c793f1d15f3f`, and the actual integration source at `d6dc3cabda1b289023c56798c22c9f3226a4f1af`. I read no other reviews. The relevant connected code is `engine/child_scope.py` plus `done_record`, `blocked_record`, `frozen_paths`, and the real-Git `SubmoduleTestPreservation` fixture.

## Material finding — truth: verify parent history in the implementation gap

Step 1 says calling existing strict verification against `lease.work` verifies the intervening interval and rejects a transient old-test mutation followed by restoration. The actual `verify()` checks the mapping and gitlink only in its supplied parent commit, then traverses child history reachable from that one target. It does not inspect earlier parent commits or child commits which were pinned there and later unpinned.

A concrete counterexample uses an owned child test at accepted child A. During the gap, parent P1 pins child B (a descendant of A that changes the owned helper). Parent P2 then pins child C (a different descendant of A with only legitimate runtime changes); B is not an ancestor of C. At the retry's `lease.work = P2`, existing `verify()` passes because B is not reachable from C. Resetting candidate discovery to P2 also removes the old capture traversal that currently rejects B→C as non-descendant history. An intermediate mapping edit followed by restoration has the same parent-history visibility problem.

I reproduced this against the unchanged integration source, real Git objects, the existing fixture, and actual `child_scope.verify`/`capture` functions. Commands and results are retained at `/tmp/zzzops-g1053-review-design/verify_gap.py` and `/tmp/zzzops-g1053-review-design/verify-gap-result.json`. Result: verification of P1 refuses for the owned helper; verification of P2 succeeds; existing capture refuses `submodule test history is not a descendant`. No engine or consumer code was edited.

Require a bounded verification pass over every relevant parent state/transition in the historical ownership interval before advancing its discovery boundary. Validate recorded mapping/identity, availability, pinned child history and unchanged owned entries there, without adding the interval's runtime paths to candidates. Establish the prior accepted parent position from verifiable existing record/history evidence; fail closed if it cannot be established. Add a real-Git negative regression for the P1/P2 journey and a restored intermediate mapping edit. This does not require a format, capability or policy change.

Impact: a retry could accept history that the current engine rejects, and refreeze a snapshot after an owned child test mutation or mapping substitution hidden by a later parent pin. This contradicts the spec's fail-closed child history/mapping requirements and the design's explicit transient-mutation promise.

## Lens passes

- Intent: the design addresses the precise Poker Duel boundary regression, preserves the five-path parent union and prior child keys including absent entries, leaves the blocked parent capability guard intact, and keeps the approved scope. No new owner choice is introduced.
- Simplicity: using the lease as discovery boundary and existing ownership evidence avoids new state/schema. Both producer call sites need the same logic. The additional verification in the finding is necessary to retain existing checks, rather than a new feature.
- Truth: the material finding above is the one unsupported claim found. The reproduced mapping failure and the `frozen - children` whole-gitlink risk agree with current source.
- Adversary: checked raw parent gitlinks, absent child entries, origin/mapping substitution, unavailable objects, and attempts to hide intermediate state. The same parent-history omission is covered by the truth finding; no duplicate finding.
- Concurrency: retaining existing lease/CAS/workspace/publication order is sufficient for this bounded capture change. Failed provenance checks must precede publication; the design states this explicitly.
- Rollout: no record shape or public option changes. The source-CLI pilot records a full revision and keeps the installed cache and release gates intact. Older engine overcapture remains a known behavior, not a data compatibility break.
- Experience: existing diagnostics and local real-Git regression first are appropriate. The source pilot and unchanged consumer checkpoint make the outcome reviewable. No optional process requests.

No additional material findings or preference notes.
