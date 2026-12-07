# G1053 independent implementation review

Changes requested: one material compatibility regression in selection of the prior child-evidence anchor. The core current-attempt discovery and historical protection changes otherwise match the approved design.

Reviewed exact source checkpoint `7ea63bf75166b0cc3be173e6a9484ead1c074e64`, integration baseline `d6dc3cabda1b289023c56798c22c9f3226a4f1af`, approved design blob `a31589fae6ecdb8da14b919831afa5c8e72b991d`, frozen test checkpoint `d834ff389890ac9a7c3dab418760c2a0968b417c`, and formal checks blob `3c0f395b3b9f291fad2cb594c8b629ef4a46be3f`. Read no other implementation review. The frozen test file is unchanged between its checkpoint and reviewed source.

## Material finding — correctness: stale checkpoint is not the captured child position

Location: `plugins/zzzops/zzzops/engine/child_scope.py:99-105`, with the fallback restriction at line 114 and rejection at 125-127.

`record.output`/`record.last_output` is treated as the parent position corresponding to the current child evidence. This is false for a supported blocked child-only producer with `blocked_findings` enabled: `blocked_record()` retains the last completed output checkpoint but captures newer child pins into `child_scope`. Without `preserved_test_provenance`, a child-only blocked producer is explicitly supported and has no pending segment. On the next attempt the code chooses that old `last_output` checkpoint, disables the existing conservative saved-vector fallback because `checkpoint` is truthy, and refuses the legitimate newer child pins as unavailable provenance.

This is a demonstrated regression, not hypothetical malformed state. I ran the existing real-Git/CLI `test_blocked_retry_preserves_child_path_even_after_it_is_restored_absent` journey with only the existing `blocked_findings` capability enabled through the fixture integration policy. It passes on the unchanged integration baseline and fails on the reviewed implementation during the resumed test producer's normal submit with `validation: submodule test checkpoint provenance is unavailable`. No stored record was fabricated and no frozen test or repository implementation was edited.

Reproduction: `/tmp/zzzops-g1053-review-impl/blocked_last_output.py`.

- `/usr/bin/python3 -B /tmp/zzzops-g1053-review-impl/blocked_last_output.py /home/dave/Work/dev/zzzops/.git/zzzops/coordinator` — PASS, integration baseline above.
- `/usr/bin/python3 -B /tmp/zzzops-g1053-review-impl/blocked_last_output.py` — fails, managed G1053 worktree engine/test files exactly matching the reviewed checkpoint.

The same checkpoint/evidence assumption also breaks a subsequent no-op after valid older-checkpoint reuse with an owned child. Repro `/tmp/zzzops-g1053-review-impl/reused_child_checkpoint.py` accepts child tests, advances runtime, performs a no-op producer (evidence advances to the runtime pin), successfully reuses the older accepted test checkpoint, then rejects the next no-op because output checkpoint and retained child evidence now identify different parent positions. The first successful reuse publishes a combination the next capture cannot consume.

Bounded correction: distinguish an output checkpoint from a proven parent position for the saved child evidence. Use a checkpoint/pending end only when its pins/mapping match that evidence; otherwise establish the approved conservative complete interval from authenticated existing parent history. In particular do not treat a historical `last_output` as the newer blocked capture end. Retain earliest-match and complete-history validation, every owned key including null entries, whole-gitlink guards and all transient mapping/rewind/sibling refusal cases. Do not solve this by accepting arbitrary endpoints or changing schema, capabilities or policy. A committed real-Git regression should enable `blocked_findings` for the existing child-only blocked journey and check successful retry with preserved ownership; older-checkpoint reuse must remain consumable by a following attempt.

Impact: valid supported repositories using `blocked_findings` become unable to finish child-only blocked test retries, and an accepted reused checkpoint can make the following no-op retry unusable. This violates the approved legacy child-only blocked retry and reused-checkpoint compatibility requirements.

## Lens passes and connected code

- Compliance: the implementation is restricted to child capture plus both producer call sites; full prior records and actual graph checkpoint keys reach it. It keeps record/CLI formats and consumer policy unchanged. Current discovery starts at `lease.work`, while prior ownership remains a union. The finding is a dropped compatibility requirement, not a new design choice.
- Correctness: traced empty prior scope, no-op/older checkpoint returns, existing owned child revisions, null/deletion keys, raw parent-frozen gitlinks, failed publication, and blocked record creation. Per-state `verify` plus consecutive pin ancestry preserves the previously identified rewind/sibling/mapping safeguards when an anchor is valid. The stale output anchor case above is the sole material defect found.
- Missing: searched the subject's tree for all `child_scope.capture` callers and checkpoint/evidence consumers. Both changed producer call sites pass the new record context. Existing base and integrate calls to `verify` remain strict and consume the unchanged schema; checkpoint scope/fingerprint behavior remains intact.
- Tests: the 11 frozen real-Git cases and 19 focused baseline/capability cases passed formally, and the Linux product inventory completed all 1267 tests with zero failures/errors on the rerun. These default-policy tests do not enable `blocked_findings`, which is why the concrete compatibility regression escapes them. The earlier concurrent lease test failure had no retained trace and passed 40 isolated repetitions plus the unchanged-source full rerun; its cause remains unconfirmed, and this change does not claim to fix it.
- Craft: the patch reuses existing local Git and verification helpers and avoids persistent state changes. The extra history pass is justified by real provenance failures; no unrelated cleanup request.

Measured verification: formal goal commands total 86,289ms (45,923ms new cases plus 40,366ms focused existing cases); full local product validation 367,697ms; total 453,988ms. Baseline command/allocation comparability is unavailable; the reported verification-only delta is informational under concurrent machine load. I did not repeat the full suite. The local targeted regression probes complete in a few seconds.

The actual Poker Duel source-CLI pilot receipt identifies engine source `597191cb5cb2c6ec9738fc0bfc39cc511f1fed85`, unchanged consumer test commit, exactly five original frozen parent paths, empty children, and current-attempt parent_start `10216292fdafbee4ac8a15b38f8ff14bcc8f8f1d`. It demonstrates the intended consumer fix but does not cover the capability combination in the finding; the later compatibility-default-only source change is separately recorded. Normal integration, CI and merge approvals remain with the root.

No code, frozen tests, consumer state or installed cache was edited by this review.
