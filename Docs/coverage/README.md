# Source coverage inventory

This catalog records 257 Git-tracked files under `src/` with extensions `.cpp`, `.h`, `.def`, and `.rc`, plus the source registrations found in the project `CMakeLists.txt`, including the explicit module definition file registration. Header files are inventoried but are not expected to be build-source entries. Repository HEAD during extraction: `bc97ba780b7af095b6f33ef425d697b76d6267b8`; requested baseline: `bc97ba780b7af095b6f33ef425d697b76d6267b8`.

Each file's SHA-256 is computed from its working-tree bytes at extraction time (the Git index was not used; modified tracked files are represented as they existed during extraction). Line counts are decoded-text line counts. Purpose-comment prose is a bounded extraction of a comment at the start of the file; namespace identifiers, header declaration names, and `InstallTyped` symbol/RVA-constant spellings are regex-based source locators. Declaration names are not a complete API inventory. Hook entries identify source spellings only and do not establish installation semantics or behavior.

This inventory is an indexing aid, not architectural proof, a feature map, implementation-status record, or gameplay validation. The `over_1000_lines` and `missing_leading_purpose_comment` fields are review signals only. No source bodies or code snippets are copied into this JSON. The inventory does not include tests, vendored `include/` dependencies, game/decompile material, assets, logs, build output, runtime observations, or network-derived information. Review and interpret every result against the primary source before using it as documentation evidence.

## Reviewed feature coverage — 2026-10-20

[FeatureIndex.md](../FeatureIndex.md) maps 42 existing feature scopes and ten open/newer-guidance designs to explanatory topics and implementation status. [Mod architecture](../runtime/Architecture.md) and [game-system architecture](../runtime/GameSystems.md) link the actual execution/native contracts. [feature_coverage.json](feature_coverage.json) assigns all 257 tracked source files to twelve primary subsystem topics; the game-system map is an additional cross-cutting entry. Related feature IDs describe the topic's scope, not a claim that every related source implements each listed feature.

Sol reviewed the inventory against Git's tracked paths, CMake registration, source hashes, public contracts, native registration/central dispatch, actual settings/defaults and the established architecture/research records. Sol authored the feature explanations and corrected misleading inherited assumptions, including retired grid routing, synchronous speech, source-comment/controller mismatches and soundscape's 200 ms refresh frequency. This is static documentation review; it is not a line-by-line correctness or performance audit of every implementation.

The two measured files above the newer general 1,000-line budget are entity_scan.cpp (1,083 lines) and path_search.cpp (1,327 lines). Historical local 500-line/150-line preferences and documented exceptions remain in [PerformanceIssues.md](../PerformanceIssues.md); no files were split. Inventory line counts describe current working-tree text, while hashes pin the bytes. A later source change requires refreshing affected inventory/coverage and feature records.

The leading-purpose-comment heuristic only checks the file start; includes or pragma directives before a valid explanatory comment can produce false missing flags. Regex namespace/declaration tokens also include false positives. Use those fields only as search hints, never as evidence that a file lacks documentation or that a token is a real API. Hook locators are spellings; native semantics were reconciled in the topic records and existing native registry.

## Source-comment correction work held by the user

The user has not authorized mod-side source changes yet. These concrete mismatches were found and explained in current docs; correcting their source comments is queued with the next authorized source pass. This is a remaining limit to full documentation/comment compliance, not a completed refactor.

| Source locator | Stale/missing contract to correct |
| --- | --- |
| navigation/navigation.h; player_state.h | Old announce-only/M0/unconfirmed position descriptions predate shipped routing, steering and valid position/camera reads. |
| navigation/path_planner.h | Retired sampled-grid description; count budgets do not prove synchronous search cannot stall. |
| ui/mod_menu.h; input/input_tracker.h; ui/text_prompt.h | Old claims that the mod never consumes keyboard input, supports no controller, or has no resource file conflict with implemented menu ownership/controller/audio resources. Keep narrow authorization categories. |
| navigation/auto_walk.h | “Only input writer” now needs qualification alongside mod-menu masking and native pad encoding; preserve movement's narrow write surface. |
| navigation/soundscape.cpp | 200 ms refresh is five times per second, not four; “no cap” prose needs the actual 96-track/16-stream/four-start limits. |
| audio/audio_engine.h | Header statements about bounds/nonblocking need whole-pipeline qualification; SDL buffering is not total callback proof. |
| proxy/dllmain.cpp | Old phase/announce-only notes and explicit-unload safety assertion need current lifecycle and loader-lock limits. |
| speech/phrasebook.h and future new code | Keep English-only status honest; newer localization requirement supersedes historical objections to filling translations. Extend purpose/ownership comments where the heuristic and direct review identify actual gaps. |

New topic files describe the current behavior and precise unresolved facts. Deep callback/pointer/physics correctness review, broad comment catch-up, new baseline implementations, asset ownership and source-free Git history are **not** certified by an inventory or snippet scan. The [external source/provenance audit](../../../../../codex/research/repository-source-audit-2026-10-20/README.md) records the separate historical limits.

## Delegation and validation

Luna (`gpt-6-luna`, medium) produced the bounded mechanical source/header/hook-spelling/CMake inventory only. Outcome: all 257 tracked sources indexed, all 126 production build registrations accounted for, no source edits or runtime/build work. Sol reviewed and independently checked source-path coverage/hashes and authored the feature mapping/interpretation. Heuristic comment/declaration accuracy remains deliberately limited as above; no Astra was used. See [verification.json](verification.json) for this pass's final structural checks.
