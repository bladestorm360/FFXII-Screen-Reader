# Feature designs, implementation status and documentation index

Audited 2026-10-20 against source baseline `bc97ba780b7af095b6f33ef425d697b76d6267b8`. This is the current retrieval index; historical session plans are evidence, not the current implementation register. The documentation pass changes no source or behavior. Designs below reconstruct the shipped design from code and verified records; they are not purported original design documents.

The [mod architecture](runtime/Architecture.md), [game-system map](runtime/GameSystems.md) and [source coverage](coverage/README.md) complement this register. Every tracked source file maps to a topic in [feature coverage](coverage/feature_coverage.json). Exact build-specific native details remain in [GameArchitecture.md](GameArchitecture.md), [MenuArchitecture.md](MenuArchitecture.md) and [combat_system.md](combat_system.md); current topic records explain their consumers and limits.

`complete` means the listed existing scope is implemented and its explanatory record has been checked against source. It does not mean gameplay was newly tested, that every later template obligation is implemented, or that the whole subsystem is certified safe. `in progress (~N%)` is an engineering estimate with the remaining work stated explicitly. Existing features can work while their broader acceptance or required comment corrections remain pending. No new runtime confirmation was obtained in this pass.

## Existing feature register

The common execution, localization and verification contracts in the linked topics apply to each row. Detailed controls are in [Controls.md](Controls.md); the shorter current control/setting summary is in [input/ControlsAndSettings.md](input/ControlsAndSettings.md).

| ID | Player task / existing design | Implementation status | Current authoritative explanation; evidence / remaining limits |
| --- | --- | --- | --- |
| R01 | Load a dinput8 proxy and initialize accessibility services | in progress (~95%) | [Runtime](runtime/Architecture.md). Implemented; explicit DLL unload and detached-thread lifetime audit outstanding; misleading lifecycle comments held for source pass. |
| R02 | Diagnose installation, callbacks, stalls and regressions | complete | [Diagnostics](runtime/DiagnosticsAndRelease.md). Instrumentation and isolated tests exist; no new performance or runtime measurements. |
| T01 | Decode the game's codec, wide strings, macros and inline meanings | complete | [Core services](runtime/CoreServices.md). Bounded decoder and October 4 regression evidence; Western/Polish evidence does not verify all locale glyphs. |
| T02 | Deliver speech/braille and preserve producer intent | in progress (~95%) | [Speech](speech/SpeechAndLocalization.md). Tolk implemented and core tests pass; synchronous backend/lock/I/O paths require the priority-3 audit. |
| T03 | Centralize mod-owned vocabulary | in progress (~30%) | [Speech/localization](speech/SpeechAndLocalization.md). Twelve-column catalog exists, predominantly English; translations and Language Auto/manual setting absent. |
| I01 | Use standalone keyboard commands and contextual review | in progress (~95%) | [Input](input/ControlsAndSettings.md). DirectInput observation and dispatch implemented; stale read-only/menu comments pending. |
| I02 | Operate features with controller mod mode and normal-mode shortcuts | in progress (~95%) | [Input](input/ControlsAndSettings.md). SDL normalization and both native encoders implemented; ownership/overload acceptance audit remains. |
| I03 | Persist and navigate mod settings | in progress (~95%) | [Settings](input/ControlsAndSettings.md). Existing rows implemented; stale nonmodal/input commentary pending. Expanded baseline rows separately listed below. |
| I04 | Type custom labels and confirm clearing in accessible native dialogs | in progress (~90%) | [Input dialogs](input/ControlsAndSettings.md). Worker-owned Win32 dialogs implemented; callback/native-pointer and shutdown audit outstanding. |
| M01 | Hear native list focus, initial pane entry and accepted values | complete | [Menu reading](menus/Reading.md). Central dispatch/paint replay plus adapters; no blanket claim of all native screens. |
| M02 | Read title, configuration, sliders, bindings and confirm prompts | complete | [Menu reading](menus/Reading.md). Baked title labels and native values; title labels currently use English catalog fallback. |
| M03 | Navigate party/battle commands and character membership | complete | [Menu reading](menus/Reading.md). Row chains and shared portrait chooser; refused membership changes reannounce actual state. |
| M04 | Browse inventory categories and quantities | complete | [Menu reading](menus/Reading.md). Tab/list refresh is authoritative; empty-list and Primer ownership must stay distinct. |
| M05 | Buy/sell/bazaar with prices and owned quantities | complete | [Menu reading](menus/Reading.md). Container refresh covers Buy and Sell, not only generic focus. |
| M06 | Read equipment details, comparisons and post-purchase recipient | in progress (~90%) | [Menu reading](menus/Reading.md). Contextual keys 4–9 and Autodetail implemented; candidate-item preview gap and general reusable comparison buffer remain open. |
| M07 | Read licenses, job choices, state/cost and LP | complete | [Menu reading](menus/Reading.md). Native node flags/name resolvers; LP key U. |
| M08 | Configure gambit master/rows/columns and condition/action picker | complete | [Menu reading](menus/Reading.md). Native row/picker state, including same-row state changes. |
| M09 | Review Status Attributes and ability summary pages | complete | [Buffers](menus/DialogueAndBuffers.md). Status buffer and native cursor-driven ability adapters; not every mode is a static buffer. |
| M10 | Review Clan Primer prose, page changes and hunt details | in progress (~90%) | [Buffers](menus/DialogueAndBuffers.md). Text prose implemented; textless pictures and historically empty Den content not verified. |
| M11 | Select save/load slots and review their party | complete | [Menu reading](menus/Reading.md). Metadata plus highlighted-save portraits on 4–9; no fabricated numeric HP bars. |
| M12 | Choose a Strahl destination | complete | [Menu reading](menus/Reading.md). Native graph-hover events and validated names; nameless intermediate nodes silent. |
| M13 | Hear each actual dialogue page on either input device | complete | [Dialogue](menus/DialogueAndBuffers.md). Widget byte-offset event guard; explicit repeat preserved; native voice suppression separately pending. |
| M14 | Read dialogue options and editable numeric message fields | complete | [Dialogue](menus/DialogueAndBuffers.md). Native choice tick/codec and scoped live number; no inferred Confirm counting. |
| M15 | Hear obtained-item/system messages, rewards and current repeat | complete | [Dialogue](menus/DialogueAndBuffers.md). Surface-owned producers with current-surface lifetime; confirms handed to focus owner. |
| M16 | Request focused details and optionally volunteer comparisons/Libra | in progress (~65%) | [Buffers/details](menus/DialogueAndBuffers.md). Existing O/F7 behavior implemented; template-wide entry/page buffers and Autodetail coverage remain incomplete. |
| B01 | Read party, guest, Esper and gil on demand | complete | [Battle](battle/CombatAndStatus.md). BtlWork validation, distinct Esper field and silence for absent values. |
| B02 | Distinguish browsed/committed targets, target groups and Libra | in progress (~90%) | [Battle](battle/CombatAndStatus.md). Main paths implemented; two item-targeting shoulder panels remain reported silent. |
| B03 | Hear selected combat events and review action history | complete | [Battle](battle/CombatAndStatus.md). Three native hooks, action aggregation and 100-entry ring; not a new timing certification. |
| N01 | Browse live entities/categories, drops and collected treasure state | complete | [Entities/maps](navigation/EntitiesAndMaps.md). Native scans and award-event removal; approval now permits better undisplayed names, implementation still has older restrictions. |
| N02 | Identify exits, transition surfaces, doors and destinations | in progress (~90%) | [Entities/maps](navigation/EntitiesAndMaps.md). Script/seam/arrival join implemented; unresolved Exodus objective coverage included in audit. |
| N03 | Persist player-supplied entity labels | complete | [Entities/maps](navigation/EntitiesAndMaps.md). F6 dialogs and stable stored identity; labels do not reveal treasure contents. |
| N04 | Filter story-gated and proven-unreachable targets | complete | [Routing](navigation/RoutingAndMovement.md). Filters are separate; unreachable evidence comes only from requested routes and resets with world state. |
| N05 | Describe selected objects and camera-relative directions | complete | [Routing](navigation/RoutingAndMovement.md). Shared units/bearing; camera changes can change spoken direction. |
| N06 | Compute a route over the live native walkmesh | in progress (~80%) | [Routing](navigation/RoutingAndMovement.md), [deep audit](NavigationAudit.md). Implemented with known failures; replacement by baked maps selected. This row does not imply repairs are complete. |
| N07 | Follow a route automatically with approved input simulation | in progress (~80%) | [Routing](navigation/RoutingAndMovement.md). Foot behavior exists; mount failure, actor/class cache, stale comments and broader movement checks pending. |
| N08 | Follow route pings and locate committed combat target | complete | [Audio guidance](navigation/AudioGuidance.md). Separate toggles/volumes and shared audio channel; HRTF pending below. |
| N09 | Hear nearby entity types through spatial soundscape | complete | [Audio guidance](navigation/AudioGuidance.md). Independent category voices/settings and bounded starts; no end-to-end crowded-scene performance certification. |
| P01 | Read Bhujerba shout gauge/crowd and optionally complete minigame | complete | [Puzzles](navigation/PuzzlesAndAssists.md). Native visible-gauge gate; guide On, state-writing skip Off by default. |
| P02 | Traverse approved palace stealth sections with catch assistance | complete | [Puzzles](navigation/PuzzlesAndAssists.md). Automatic map-scoped exception; no general enemy-AI bypass. |
| P03 | Check Stilshrine statues | in progress (~90%) | [Puzzles](navigation/PuzzlesAndAssists.md). Native script/save descriptors; current-session room discovery limits unseen statues. |
| P04 | Follow Sochen puzzle sequences or explicitly solve their doors | complete | [Puzzles](navigation/PuzzlesAndAssists.md). B guide focuses next target; optional default-off save-bit solution. |
| P05 | Distinguish Pharos sacrifice sigil colors | complete | [Puzzles](navigation/PuzzlesAndAssists.md). Narrow script/effect mapping with recorded provenance; color authoring evidence has limits. |

## Open designs and newer guidance gaps

The [user-ordered work list](plan.md#current-maintenance-requests--2026-10-15) remains binding: **baked navigation first; mounted autowalk and voiced-dialogue suppression second; justified broader refactor third**. This documentation assignment does not authorize implementation. Later baseline gaps are recorded for planning, not inserted ahead of that order.

| ID | Intended design / integration | Implementation status | Remaining work and acceptance |
| --- | --- | --- | --- |
| F01 | Replace live search/repair architecture with offline baked, layered maps and native dynamic-state overlays | not started | [NavigationAudit.md](NavigationAudit.md): extraction/provenance, map/layer coverage, floatweed/shrine/mount rules, deterministic route fixtures, no invalid geometry shortcuts; current calculated router still shipped. |
| F02 | Autowalk follows the actual controlled mount, chocobo first | not started | [VoiceAndMounts.md](VoiceAndMounts.md): tester failure acknowledged; verify native actor ownership/class freshness and keyboard path. Native pathing/movement only if better than input simulation. |
| F03 | Persistent toggle suppresses automatic screen-reader dialogue when that page is actually voiced | not started | [VoiceAndMounts.md](VoiceAndMounts.md): authoritative page-to-audible-voice join missing; retain repeat/buffer and unvoiced text, handle disabled/missing/stopped voice. |
| F04 | Audit/refactor threading, game state, helper reuse and shared call sites where justified | not started | [Refactor ledger](PerformanceIssues.md), [runtime](runtime/Architecture.md). Preserve reported stability; bounded observation, owned work, cancellation, unload and whole-pipeline evidence required before declaring compliance. |
| F05 | Translate mod-owned UI and offer Auto/native language plus persistent manual override | not started | [Speech/localization](speech/SpeechAndLocalization.md). Catalog foundation exists under T03; full locales, detection tests, fallbacks, formatting and retained English game names require checks. Polish codec override stays separate. |
| F06 | HRTF for every mod sound, independent speech/sound/HRTF switches and packaged runtime/data | not started | [Audio guidance](navigation/AudioGuidance.md). Stereo/rear-pitch fallback already exists; HRTF and global independent controls do not. Verify required libraries/data and orientation. |
| F07 | Describe cutscenes, meaningful pictures and textless tutorial pages | not started | [Diagnostics/future evidence](runtime/DiagnosticsAndRelease.md). Saved October 4 design; inspect real assets and gate on actual viewer/page/clock before output. No authored descriptions claimed. |
| F08 | Complete context-owned review buffers, full entry/page Autodetail and native phase ordering | in progress (~40%) | [Buffers](menus/DialogueAndBuffers.md). Status/Primer primitives exist; equipment, job, result, tutorial/control information need explicit coverage and child-return/cancellation checks. |
| F09 | Menu-position toggle, accessible control help and grouped settings | not started | [Input](input/ControlsAndSettings.md). Current menu has root plus soundscape submenu; new index/help rows, remembered parents and complete controller access need design/verification. |
| F10 | Independent keyboard settings and required navigation/audio options | not started | [Input](input/ControlsAndSettings.md), [Audio guidance](navigation/AudioGuidance.md). No keyboard mod-mode redesign authorized; assess keyboard enable controls, speak-autowalk-path, wall cues, sound previews and missing independent switches against actual tasks. |

## Maintenance discipline

Update the feature row, linked explanation and source comments together when implementation resumes. Follow actual event producers rather than adding content deduplication or speculative per-frame scans. The October 18 name-identification exception applies to navigation names; it does not authorize new hidden quest solutions or treasure contents. [Coverage notes](coverage/README.md) record remaining source-comment and repository-history limits. Use [verification scenarios](runtime/DiagnosticsAndRelease.md) for engineering acceptance; the user confirms gameplay and is not asked to review code.
