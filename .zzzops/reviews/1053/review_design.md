# G1053 incremental independent design review

Approved. The revised design closes the parent-history gap and resolves `review_design:1:1`. No new findings.

Read the card's `previous.changed` diff first: design blob `8a18261e2cf8cafb7dd33d9bb110a43b547f8ae5` to current blob `a31589fae6ecdb8da14b919831afa5c8e72b991d`. The integration source remains `d6dc3cabda1b289023c56798c22c9f3226a4f1af`. I read no other review artifact. This is a review of the revised design; implementation correctness still belongs to later code and test review.

The revision explicitly rejects endpoint-only verification and requires an authenticated historical parent interval ending at the current lease. Its checkpoint/pending-segment anchors must match saved child pins and mappings; an older child-only blocked record may use only a conservative earliest exact-vector history proof, with ambiguity or unavailable evidence refused. It cannot choose a convenient later matching snapshot to skip earlier states.

Each parent state must now preserve the owned entries, including null/absent entries, and the exact recorded whole mapping and identity. Each encountered child target must be checked against saved accepted evidence, and each consecutive pin transition must be supported descendant history. Therefore both A→bad-B→A and A→bad-B→clean-sibling-C fail even though final-pin verification would pass; mapping substitution followed by restoration also fails. This directly closes the reproduced issue and the related restore variant without adding historical runtime paths to current producer candidates.

The original current-attempt boundary, frozen parent union, whole-gitlink protection, child key union, and blocked-parent capability guard remain unchanged. Complete gap verification precedes candidate collection and publication; it does not update saved entries to match implementation.

## Incremental lens passes

- Intent: the changes restore the spec's existing history/mapping protection while retaining the narrowly scoped Poker Duel fix and its exact frozen-path outcome.
- Simplicity: the required extra pass has a demonstrated failure to prevent; reuse of existing low-level verification avoids a schema or policy mechanism.
- Truth: the revised text accurately distinguishes final-pin reachability from complete parent-state verification. The prior counterexample is explicitly included in the required negative cases.
- Adversary: unpinned mutation, rewind, sibling switch and restored mapping are covered; authenticated anchors cannot discard their earlier states.
- Concurrency: existing lease/workspace/CAS publication gates remain; no new mutable source of truth is introduced.
- Rollout: no persistent record or CLI contract change; unsupported old evidence fails closed. The source pilot, installed cache boundary and normal release gates remain as reviewed.
- Experience: diagnostics and conservative refusal keep unsupported history visible. Added real-Git cases are concrete and directly test the revised guarantee.

No code, test assets, consumer state or installed files were edited for this re-review.
