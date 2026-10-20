# Diagnostics, verification, build and release boundaries

Reviewed 2026-10-20 against `bc97ba7`; R02 complete for existing instrumentation. This pass performs documentation/source inventory checks only. No build, DLL deployment, game launch/control, live probe, tester-log access or save inspection occurred. [Feature register](../FeatureIndex.md), [runtime architecture](Architecture.md).

## Diagnostic ownership

Hooks::LogInstallCensus records actual install success/failure. Logger and StallProbe are common services; FrameProbe compares native render-frame/field-tick cadence. NavProbe, NavTrace, EntityDiag, ExitDiag, MapScriptDiag/Census, BattleStateDiag, ShoutDiag, StatueDiag and PadSurvey provide subsystem facts. These are diagnostic consumers, not new authoritative sources of game state. The public quote-key nav probe is unbound; an unbound source branch is not a player control.

[Lessons.md](../Lessons.md) routes prior failures by tags; [debug.md](../debug.md) is the defect/evidence journal; [PerFrameAudit.md](../PerFrameAudit.md) preserves the game-speed/frame-cadence dispute and scope corrections. Keep mod-only scopes outside original native calls; a gap anchor measures time between observations, not exclusively mod cost. Existing state/count caps and asynchronous placement do not prove end-to-end response. Record comparable baseline/changed scenarios, aggregate callback cost, helper/queue wait, first usable/audible output, age, cancellation and tail/overload behavior for future claims.

Dev logs are in the game x64 directory: `FFXII-Screen-Reader-Latest.log` and `logs/FFXII-Screen-Reader-*.log`. Tester Logs and named third-party saves need explicit request; they are not interchangeable with dev logs. A targeted capture requires its known native target, precise missing fact, decisive observation and why static/real-data harness evidence cannot settle it. Author/register Frida/Ghidra scripts for user execution; do not start a broad capture or launch the game by inference.

## Existing offline evidence

The October 4 review recorded three passing isolated decoder/logger/speech regressions and a full DLL build in debug.md. [tests/run_tests.bat](../../tests/run_tests.bat), invoked from the source directory with `cmd.exe /d /c tests\run_tests.bat`, configures/builds its isolated test directory and writes configure/build/result logs under build. The fake Tolk DLL exercises interface/loading/concurrency behavior without a real screen reader. These tests neither validate game hooks nor demonstrate audible response, routes, controllers or native voice suppression. They were not rerun for prose-only edits.

[VoiceAndMounts.md](../VoiceAndMounts.md) links the October 15 source-free summary of external native archives, exact executable hash, unchanged-production mount fixture and 1,115-script voice census. That evidence demonstrates particular native/cache/gate facts, not the tester's mounted failure mechanism or a working suppression feature. Commercial bodies, extracted data and source-bearing harness inputs must remain outside every Git tree. Do not copy them into tests simply because the repository is private.

Future cutscene/image/tutorial work remains in the saved October 4 design at `D:\Games\Dev\codex\FFXII-accessibility-draft-2026-10-04.txt`. Current viewer identity, playback clock and active prompt mapping still require evidence; authored descriptions need actual visual review. The existing Primer text decoder does not describe textless tutorial pictures. No such descriptions were implemented here.

## Build, deploy and provenance

Use the local ignored `build_and_deploy.bat`: `build` is build-only; no argument builds and deploys. Inspect it before use. Routine deploy writes only dinput8.dll; do not copy/rebuild Tolk or screen-reader DLLs as a side effect. Source CMake uses local dev dependency routing with DEV_ROOT override. Release packaging is distinct: README identifies dinput8.dll, SDL3.dll, Tolk.dll and nvdaControllerClient64.dll, plus their licensing/runtime requirements. Future HRTF needs its own libraries/data and checks; it is not shipped by merely naming an option.

This documentation pass neither prepares nor publishes a release, rewrites Git history nor certifies all asset licenses. The concurrent October 20 snippet cleanup is preserved in the existing docs. Its [external provenance report](../../../../../codex/research/repository-source-audit-2026-10-20/README.md) identifies syntax/provenance review limits: source-free current prose is not proof of source-free historical commits/tags/remotes. Keep attribution and history. Any later remediation of old game snippets/history requires a separate scoped decision; do not erase history or publish forbidden content by treating a cleanup report as blanket clearance.

## Accumulated acceptance scenarios

These checks are queued for the relevant implementation pass. Engineering owns fixtures/native correctness; the user confirms gameplay when progression permits. Do not ask for all scenarios now or block documentation on gameplay.

| Priority / feature | Offline prerequisite | Short nonvisual gameplay check / expected result / useful failure symptom |
| --- | --- | --- |
| 1 — baked navigation / Exodus | Real native map extraction, layered topology and dynamic shrine/floatweed rules; known-good and impossible route fixtures | In the relevant Exodus approach, select the next available target and request a route; follow it across the enabled passage. Missing target, No path, wrong elevation or collision stop are distinct symptoms. Requires quest access and correct bridge state. |
| 2 — mounted autowalk | Controlled-actor/class/input semantics and stale cancellation fixtures | Enable autowalk, mount a chocobo and request a nearby reachable route. Mount moves; manual input/focus loss stops assistance. Repeat after dismount/remount. No movement despite an active route distinguishes input/gate work from topology. |
| 2 — native voice suppression | Proven page-to-audible-event association and speech-policy tests | Toggle suppression and hear a voiced page once; an unvoiced page still speaks. T/review still reads current text. Test voice disabled/skipped and toggle persistence. |
| 3 — callback/centralization audit | Owned snapshot/count bounds, cancellation/overload/unload review and comparable timing evidence | Use busy menus and crowded field; new actions respond, old speech/routes do not leak after close/map change, game remains responsive. Audible latency is separate from backend acceptance. |
| Input/settings | Both pad encoders, held-button/release/context expiry checks | Open/close menu with keyboard/pad; game receives controls after closing. Double-Back opens map; camera/D-pad settings retain native controls. Requires a connected supported pad. |
| Menus/buffers | Native mode/row/page ownership and decoder fixtures | Open Status/Primer, review entries, change character/page, return from child. Current text stays with current screen; no stale row or lost native page input. |
| Battle | Native event/target association and ring cursor/eviction checks | Browse and commit different targets; semicolon names committed unit, group titles precede rows; repeated actions stay in history and ticks do not flood it. Guest/Esper absent remains silent. |
| Audio/localization | Catalog/default/missing-key checks; spatial orientation, packaged resources and device/queue bounds | Test front/back and independent route/target/category toggles, then native language/override after implemented. Missing translations/HRTF currently remain expected gaps. |
| Puzzles | Descriptor/counter/gate fixtures and permitted-write bounds | B/N answer only in their puzzle; guide follows actual state. Default-off skips stay off. Statue unknown-room limitation and Sochen wrong-order reset remain observable. |

## This pass's evidence and remaining work

[Coverage](../coverage/README.md) records the source inventory, CMake registration, source-to-topic map, current documentation validation and delegation review. Source behavior is unchanged. Comment correction, deep threading/physics audit, native suppression ownership, mounted runtime cause, newer baseline gaps and source/history provenance limits remain explicitly open; a complete topic index does not mark those implementations complete.
