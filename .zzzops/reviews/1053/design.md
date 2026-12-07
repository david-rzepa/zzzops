# G1053: Bound child-test capture to the producer attempt

## Outcome and scope

A reopened test producer must keep all earlier owned parent and child test paths, accept valid changes made by this producer attempt, and leave intervening implementation-only package changes outside the test scope. The evidenced Poker Duel G9 retry must submit through the supported CLI with its existing two-file test commit, exactly the five previously frozen parent paths, and no child package, `.gitmodules`, or production paths absorbed. The current policy and approval graph remain in force.

This is a bounded engine bugfix in `engine/child_scope.py` and its two producer call sites in `engine/verbs.py`, with focused real-Git CLI regression coverage. It changes no stored record shape, public CLI options, capability floor, workflow template, or consumer policy. Design approval, implementation, independent reviews, integration checks, and merge approval remain the ordinary goal gates.

## Evidence and root cause

Investigation used integration revision `d6dc3cabda1b289023c56798c22c9f3226a4f1af`, not the old primary checkout. `capture()` currently chooses `prior.child_scope.parent_start` ahead of `lease.work`. That first producer start is then reused as the discovery boundary on every retry. Consequently it walks accepted implementation commits as test-producing commits. Every changed child path in those commits can enter `entries`; before that happens, the whole `.gitmodules` blob comparison can reject an otherwise valid producer retry.

The local reproduction uses real temporary parent/child repositories, a bare Git remote, managed goal worktrees, and subprocess CLI `start`, `submit`, review, implementation, and reopen operations. It first accepts exactly five parent test paths with empty child evidence. Implementation then advances Cards production code and adds a real Views submodule. The new producer changes two parent tests only. On unchanged source, normal submission returns `validation: submodule mapping changed or is missing` for Cards. Blocked submission returns the existing inactive-`preserved_test_provenance` guard. The script and captured result are `/tmp/zzzops-g1053-design/reproduce.py` and `/tmp/zzzops-g1053-design/repro-result.json`; the fixture is `/tmp/zzzops-g1053-real-git-qsa6yw8n`.

The unchanged-source baseline also passes the two scaffold capability tests and all 17 real-Git `SubmoduleTestPreservation` cases. These remain regression obligations for the implementation.

The consumer has the same boundary error: accepted tests `7fdb613ba79427f606033f3848af5393740f3476`, old producer start `f8132358fae613f405e82da9a552b44da99bd1a2`, implementation `10216292fdafbee4ac8a15b38f8ff14bcc8f8f1d`, and parent-only retry `92bad7a141d8dfddd8767cf0153622b4a2b17a5b`. The implementation changes package mappings and pins; the retry changes only two OrderedDeal lifetimes. The blocked-submit refusal is a distinct intentional safeguard, not a second bug to bypass.

## Approach

Separate historical ownership from new candidate discovery. The prior record is the ownership manifest; the new lease's claimed work commit is the candidate-discovery boundary. Do not use the old first producer start to discover new child tests.

### 1. Prove that the boundary can advance

Pass the complete prior producer ownership context to capture, including its `frozen` paths, rather than deciding from `children == {}` alone. Keep the normal record provenance and schema validation. Every prior parent frozen path must remain in the frozen union; every prior child entry key, including an entry whose value is `null` for an accepted deletion, must remain in child ownership.

Before advancing an existing submodule capture boundary, require verifiable old-anchor/current-lease ancestry and available parent objects. Inspect gitlink entry types through that history as needed to establish whether any prior parent frozen path freezes a whole child gitlink. Such an entry is stronger ownership than a child path list and must never be removed by the existing `frozen - children` operation. Refuse an ambiguous/legacy whole-gitlink conversion with the existing validation error mechanism; do not silently reinterpret it as empty child ownership or partially frozen child files. The five Poker Duel frozen paths are ordinary parent files, so this proof does not need any consumer migration.

For prior child evidence, establish an authenticated parent-history interval ending at `lease.work`, then verify **every parent state and consecutive child-pin transition** in it. Prefer the prior producer's recorded checkpoint commit, or its authenticated pending producer-segment end when that is the latest captured position. Check the anchor's recorded child pins/mapping against saved evidence and require the anchor to be in the current parent ancestry. Do not use a later matching snapshot merely because it hides earlier bad pins. For an older blocked child-only record without an explicit parent end, the existing old parent anchor/history and saved accepted pins can establish a conservative boundary: use the earliest parent state containing the exact saved accepted child-pin/mapping vector, inspect all subsequent states, and refuse if that proof is unavailable or history is ambiguous. This retains existing child-only blocked retries without a new stored field. No anchor may skip unverified intervening implementation states.

For each owned child at **each** traversed parent state, check its exact recorded whole `.gitmodules` blob, unique declaration, origin identity, local repository, available pinned objects, and unchanged owned entries (including absent entries). Verify supported child history from the saved accepted target to each target, and separately require consecutive encountered child pins to advance by supported descendant history. This catches an owned-test mutation at an intermediate pin followed by a parent rewind to the accepted pin, or by a sibling pin with clean final content; it also catches an intermediate mapping substitution later restored. Inspect any prior parent-frozen whole gitlink through the authenticated history as well and preserve/refuse its stronger ownership as described above. These verification reads must never add gap paths to candidate tests or update saved entry values to match implementation.

Existing `verify(..., lease.work, ...)` alone is insufficient: it sees only that parent's mapping and child history reachable from its final pin. A clean endpoint can exclude a bad earlier parent pin from that reachable history. Reuse its low-level checks or add a small internal gap-verification helper, but do not substitute endpoint verification for this complete parent-state pass.

An ordinary repository with no child gitlinks/evidence retains its existing rebase exemption. Submodule history without enough ownership/baseline proof remains fail-closed; this goal does not invent missing provenance or perform scope recovery.

### 2. Capture only the current producer interval

Use `lease.work` as the parent scan start, require its ancestry to the selected checkpoint for new candidate discovery, and inspect all parent states in that interval. Preserve the existing supported reuse of an older accepted checkpoint: when there is no new producer interval, retain its prior ownership evidence rather than fabricating a reverse range or adding implementation candidates; keep the existing checkpoint/work-branch checks. Candidate child roots are the union of existing owned child roots and roots whose gitlink changes **inside this interval**. A package added or advanced only during the preceding implementation is not a new child test merely because its pin differs from an old test checkpoint.

Retain the current full `.gitmodules` equality, declaration, origin identity, real local path, nested-submodule, child baseline, descendant, merge-parent, and missing-object defenses for this producer interval. This is not a per-path mapping relaxation. An old owned child still requires its recorded whole mapping to match; unrelated mapping edits remain unsupported when they invalidate that owned child's existing evidence.

For a previously owned child, preserve its original `baseline` and all owned entry keys, but initialize discovery from that child's gitlink at `lease.work`, after the complete parent-history verification above. Walk only the producer's child transitions from there, adding every changed path (including transient paths, deletions, rename old/new names, helpers and configuration). Do not enumerate the saved-accepted-to-lease-work implementation transition as test candidates. At the final producer target, record the union's exact entries and advance `accepted` to that target. Changes to old tests made inside this producer interval are legitimate proposed test revisions and proceed to independent test review.

For an unowned child first changed by this producer, require an existing declared child baseline at `lease.work`, and capture its current-interval changes with the same defenses. This supports a package introduced during implementation followed by a genuine later child-test addition, without freezing that package's earlier production changes. A package introduced/removed inside the producer interval without a verifiable baseline still fails.

Return the existing `{parent_start, children}` structure with `parent_start` set to this capture interval's start. The fields inside each child remain `{baseline, accepted, mapping, entries}`. Older readers can parse the record and still see every owned entry; no format or policy upgrade is needed.

### 3. Apply consistently to completed and blocked producers

Both `done_record()` and `blocked_record()` must use the same boundary/ownership logic. Keep the parent `frozen_paths()` union and its pending-segment validation intact. Avoid subtracting an earlier whole-gitlink parent freeze when adding child evidence; the ownership proof must reject that ambiguity first. Preserve the existing capability guard for blocked parent work and the existing ability to retain child-only blocked work. Multiple blocked attempts must carry prior child path keys, including paths later restored absent, while current producer discovery starts from each new lease boundary.

No producer refreeze, blocked record, work ref, or downstream review may be published on a failed ownership/provenance check. Keep existing CAS/workspace gates and review fingerprints unchanged.

## Alternatives rejected

- Relaxing `.gitmodules` equality per child path would obscure the incorrect history range and change repository-identity guarantees. Keep the existing whole-blob defense for owned children and actual producer changes.
- Resetting the start merely because `children` is empty overlooks parent-owned gitlinks and unverifiable legacy ownership. Advance only after inspecting the complete prior ownership manifest and proving the required history.
- Carrying old entry names but scanning from their old baseline still absorbs intervening runtime changes. Verify that interval, then begin candidate discovery from the current lease's child target.
- Replacing the prior scope with this attempt's diff loses earlier tests, accepted deletions, and blocked transient paths. Ownership is a union.
- Adding `preserved_test_provenance`, editing consumer state/history, absorbing package pins as tests, or patching the installed cache would mask the bug and expand the owner's authorization. None is needed.
- A new persistent boundary schema is unnecessary: the lease already fences the producer start, and the existing child entries retain ownership independently of the scan start. If implementation demonstrates a case that cannot be proved using those inputs, fail closed and bring a schema/policy proposal back through a separate owner decision; do not expand this goal silently.

## Verification

Start with the reproduced failure on unchanged code; turn it into a deterministic focused regression using existing repository fixtures and real Git/CLI calls, with no mocking of capture, Git objects, ancestry, mappings, or submission. Confirm that failed submission has not published a done record or changed its existing accepted scope.

Cover these additional distinctions with the smallest real-Git journeys or focused capture checks that exercise the real implementation:

| Case | Required result |
| --- | --- |
| Empty prior children, five parent tests, intervening pin + mapping migration, parent-only retry | Succeeds; identical five-path frozen set, no children, no production path absorbed |
| Same retry with no new test commit | Succeeds with the existing owned scope only |
| Same empty prior, then genuine new child tests after the migration | Adds only current producer child paths; earlier runtime changes stay unowned |
| Prior owned child tests, stable mapping, intervening runtime advance, no-op or parent-only retry | Preserves old child entries; runtime paths stay unowned |
| Prior owned child followed by genuine later child-test additions | Union of old and new child paths; original baseline retained |
| Old helper/test/config mutation, deletion, rename, or transient mutation during implementation gap | Refuses even if final content is restored |
| Accepted child A; parent pins owned-test mutation B, then rewinds to A or switches to clean sibling C; implementation publishes blocked; producer reopens | Refuses the historical mutation and unsupported transition even though endpoint verification passes |
| Intermediate parent mapping substitution followed by exact restoration before the new lease | Refuses for an owned child; no clean-endpoint shortcut |
| Blocked child-only prior evidence has no explicit parent checkpoint | Conservatively proves a complete parent interval from existing history/pins, or refuses; never selects a later matching state to skip bad history |
| Mapping/origin substitution, missing child DB/object/baseline/gitlink, non-descendant or unsupported merge history | Refuses with a provenance diagnostic |
| Prior parent-owned whole gitlink, incomplete ownership, or unavailable old anchor | Never converts or drops the stronger frozen ownership; refuses unsupported boundary reset |
| Blocked child-only retries and capability-enabled mixed producer retries | Preserve transient paths and existing parent pending-segment guarantees |
| Parent test add/remove, child add/remove without baseline, ordinary rebased repository | Existing protections/exemptions stay intact |

Run focused scaffold/provenance tests first, then the affected suites (`test_engine_scaffold_routes`, `test_engine_scaffold_capability`, `test_engine_blocked_scope`, `test_engine_scope_fences`, `test_engine_scope_recovery`, conventional checkpoint/freeze coverage). Run the repository's required Linux product validation locally via `.github/scripts/run_product_validation.py --platform linux --local` with an inventory report, and retain normal required CI/platform/installed-package checks for integration. Any unavailable runtime is reported with the available checks; no remote workflow is used to diagnose a locally reproducible failure.

The follow-through verification uses the fixed source CLI at an explicitly recorded full engine revision: `/usr/bin/python3 <goal-worktree>/plugins/zzzops/zzzops/zzzops.py ... --repo /home/dave/Work/dev/poker-duel`. Do not overwrite or repoint the installed cache. Reclaim G9's abandoned test-design attempt normally, submit its unchanged existing output and checkpoint through that CLI, inspect the resulting exact frozen paths and empty child evidence, then resume independent test review and the normal G9/G10 flow. Preserve the four campaign PlayMode/five EditMode evidence and rerun the relevant consumer checks if code or runtime inputs change. A successful G9 submit alone does not authorize ZzzOps merge, release, plugin publication, or external package merges.

## Risks and limits

The main risk is weakening old ownership while fixing overcapture; explicit parent-gitlink guards, prior-entry union, verification of the implementation gap, and negative real-Git cases address it. A second risk is accidentally verifying legitimate proposed test changes as implementation; verification starts at the prior captured ownership position and ends at the claimed start, while new test discovery begins there. The anchor must come from existing recorded evidence or a conservative history proof, not from an endpoint match that discards intermediate states. Reading parent history for ownership proof may add bounded local Git work; reuse snapshots and collect paths once rather than introducing network fetches. Existing historical overcapture/lost scope, arbitrary remapping, recovery policy upgrades, and unsupported history remain outside this fix.

## Owner decisions

No new owner decision is required for this design. It follows the recorded authorization to fix ZzzOps separately and resume Poker Duel; it does not change installed policy, public contracts, persistent formats, releases, or external systems.

## Revision responses

- `review_design:1:1`: fixed: replaced endpoint-only preflight with authenticated complete parent-state verification, per-state mapping/entry checks, and consecutive child-pin ancestry checks; added unpinned owned-test/sibling and mapping-restoration regressions. Gap verification remains separate from current-attempt candidate discovery.
- `adversary_design:1:1`: fixed: explicitly covers blocked implementation that pins an owned-test mutation and restores the original child pin before reopening the producer; no later matching anchor may hide that state. The design adds the pointer-restore and mapping-restore negative CLI cases and requires fail-closed anchor proof.
