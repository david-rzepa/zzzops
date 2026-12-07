# G1053 adversary design review

Changes requested: the proposed lease-only verification misses an intervening parent gitlink rewrite, so moving discovery to the producer lease would weaken the current fail-closed history check.

Reviewed design blob `8a18261e2cf8cafb7dd33d9bb110a43b547f8ae5` against integration source `d6dc3cabda1b289023c56798c22c9f3226a4f1af`. I read no other review. No product, frozen test, policy, or installed-cache files were changed.

## Material finding: verify prior-owned children across parent states before advancing

Design step 1 relies on `child_scope.verify(..., lease.work, prior_evidence)` to verify the implementation gap. Current `verify()` reads only the parent mapping/gitlink at its one `commit` argument, then traverses `saved.accepted..that_final_child_target`. It does not inspect intermediate parent gitlinks or mappings. If the parent points at an altered child commit and then restores its old child pointer, that altered child commit is outside the final descendant range and verification succeeds.

A deterministic real-Git/CLI probe is `/tmp/zzzops-g1053-adversary/probe.py`; captured results are `/tmp/zzzops-g1053-adversary/result.json`, with fixture `/tmp/tmp_ahb1zy_`. The journey uses existing fixtures and the actual source CLI:

1. Accept and independently review child tests, including owned `Tests/helper.py`.
2. Start implementation; commit a child helper mutation and a parent pin to that commit.
3. Check out the original accepted child commit, then commit a second parent pin restoring it.
4. Submit implementation as blocked through the supported CLI, reopen `test_design`, and start a fresh producer attempt. These operations all succeed.
5. At that producer lease boundary, existing `verify()` succeeds. Existing `capture()` rejects `submodule test history is not a descendant` when it encounters the intervening rewind.

The recorded accepted child is `cd0323107d2f4e0d02151026a40b920e74d4b4c8`, the modified child is `e5eea20266fb04014a40aa1e9104dda0387a526b`, and the fresh parent boundary is `4da94535de58a82065d631e99a900eccd85825bc`. This is an unsupported parent pin history, even though its final child tree is restored. It is a direct regression of a current capture refusal, distinct from the legitimate current-producer test revisions the design intends to allow.

Before advancing the boundary, inspect authenticated intervening parent states for each previously owned child and retain the existing mapping, gitlink presence, descendant/history, and owned-entry checks at their encountered targets. Keep that proof separate from candidate discovery, which should still begin at `lease.work` and must not absorb earlier runtime paths. A single endpoint verification cannot supply this proof. If the existing prior record does not establish a trustworthy parent interval, refuse rather than inferring safety from its restored endpoint. Add a real-Git regression for the blocked-implementation mutation/pin-restore journey, and the corresponding mapping-restore boundary case.

Impact: an implementer can hide an unsupported child history and an old-test mutation behind a restored parent gitlink, publish blocked work, and have the next producer normalize it into fresh accepted provenance. This weakens the explicitly retained history protection while the separate current-attempt scan appears empty. Material: true; target: design.

## Remaining design assessment

The main proposed split is appropriate: retain ownership and verify the gap separately, then discover only current-attempt paths. The design otherwise covers the evidenced five-parent/empty-child Poker retry, new child tests after package migration, old owned child-entry union including null entries, raw frozen gitlinks, blocked retries, ordinary repository rebase exemptions, and unchanged policy/cache boundaries. No additional material issue or owner decision was identified.
