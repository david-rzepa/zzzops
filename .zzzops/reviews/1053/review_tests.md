# G1053 independent test review

Approved. The test checkpoint exercises the changed provenance contract against real local Git and the supported CLI; no actionable test defect found.

Reviewed checkpoint `d834ff389890ac9a7c3dab418760c2a0968b417c` against integration `d6dc3cabda1b289023c56798c22c9f3226a4f1af`, the approved design blob `a31589fae6ecdb8da14b919831afa5c8e72b991d`, and measured cost context `363d33914324063ab889cd6288e83391bd9de54d`. Read the connected `SubmoduleTestPreservation` fixture and existing ownership/blocked/deletion/rename/history tests. Read no other review of this test subject.

The five-parent-path journey accepts genuine test ownership, approves it, completes a production package/mapping migration, and retries with only two test revisions. Equality with the original frozen list plus exactly empty child evidence prevents production pins, mappings or runtime paths being silently absorbed. The no-op and explicitly older checkpoint variants exercise the compatibility branch. A package created by implementation then receives genuine new child tests; exact child roots/entries and baseline/accepted assertions distinguish its runtime introduction from later test additions.

For an already-owned child, the tests assert exact entry equality across a runtime gap, then union old tests with new configuration and permit a legitimate current-attempt test revision without changing the original baseline. The accepted-deletion/rename journey preserves null entries. The older-policy whole-gitlink test creates its record through the real CLI and changes policy through the fixture integration branch; it never fabricates stored provenance.

The negative gap journeys publish blocked implementation work, reopen the producer, and assert refusal for mutation/rewind, mutation/clean sibling, mapping restoration, descendant mutation/restoration, and a clean pin rewind. Their endpoint `verify` call is an explanatory assertion against the actual engine, not a mocked substitute for the later submission. Normal and blocked submissions must both refuse, and goal commit, prior producer record and work ref must remain unchanged. These cases distinguish final-snapshot correctness from the complete parent-history requirement.

The existing child-only blocked transient path journey, missing-object, repository mapping, non-descendant, accepted deletion/rename, base-sync and final-integration pointer cases remain regression obligations; the test change does not weaken them.

Observed evidence is accurately scoped: author measured all 11 new cases at 20,879 ms (7 intentional red failures, 4 safety passes), plus 17 original real-Git cases and 2 capability cases at 26,228 ms (all passing). There are no sleeps, timing thresholds, network services, child-history mocks or replacement capture implementations. The real CLI journeys exercise publication/fencing behavior and justify this integration cost.

Independent local probe on the exact unchanged test/engine files ran the primary parent-only migration regression and the clean-sibling history safeguard: the first fails at the expected `submodule mapping changed or is missing` error, and the second passes. The two cases completed in 3.840s unittest runtime. This confirms the reported red-first behavior and a genuine negative history guard; it is not implementation-green evidence.

No test or implementation files were edited. The actual Poker Duel source-CLI pilot and broader product/platform checks remain later implementation/integration obligations as designed.
