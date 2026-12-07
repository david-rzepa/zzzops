# G1053 adversary design re-review

Approved. Resolve `adversary_design:1:1`: the revised design explicitly requires an authenticated complete parent-state pass and consecutive child-pin ancestry checks before advancing the capture boundary. It no longer treats a clean endpoint as proof of safe intervening history.

I read the prior finding/response and interdiff first, then design blob `a31589fae6ecdb8da14b919831afa5c8e72b991d`, against integration source `d6dc3cabda1b289023c56798c22c9f3226a4f1af`. I read no other review.

## Prior finding resolved

The revised approach anchors the verification interval at existing recorded producer evidence, checks every traversed parent mapping/gitlink and every owned entry, and separately requires consecutive child targets to advance by supported descendant history. It prohibits picking a later matching snapshot that hides an earlier bad target. The conservative oldest-matching-state rule for legacy child-only blocked evidence preserves the complete suffix or refuses when its proof is unavailable. Together these requirements cover the concrete blocked implementation loophole from the first review.

I checked the bounded histories using real temporary Git repositories and the source CLI in `/tmp/zzzops-g1053-adversary/probe-revision.py`; results are `/tmp/zzzops-g1053-adversary/revision-probe-result.json`. The probe does not implement or claim to test a revised engine. It demonstrates that the predicates now expressly required by the design reject all three cases:

| History before producer lease | Endpoint-only verify | Revised required predicates |
| --- | --- | --- |
| Pin owned-helper mutation, then rewind to accepted child | Passes | Per-state owned entry mismatch; consecutive pin is not descendant |
| Pin owned-helper mutation, then clean sibling child | Passes | Per-state owned entry mismatch; consecutive pin is not descendant |
| Substitute parent mapping, then restore exact mapping | Passes | Intermediate mapping/identity mismatch |

Each journey publishes implementation as blocked and reopens/starts the producer through the supported CLI. The owned helper/probe keys remain in the prior evidence. These are implementation-gap checks; the design explicitly forbids adding those traversed paths to candidate tests and starts discovery at the current lease. Thus rejecting these histories does not reintroduce the original production-path overcapture.

The remainder of the design keeps parent ownership and child entry union, protects raw frozen gitlinks, allows genuine current-attempt child test changes, and preserves the exact five-path/empty-child consumer acceptance target and policy/cache limits. The design's verification table now includes the bad-pin rewind, clean sibling, and mapping-restoration CLI regressions. Actual implementation and acceptance checks remain assigned to the ordinary test and implementation phases.

No additional finding or owner decision is required.
