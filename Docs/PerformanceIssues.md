# File-size audit & centralization ledger

## Documentation and current measurement — 2026-10-20

The [complete feature register](FeatureIndex.md), [mod architecture](runtime/Architecture.md) and [game-system map](runtime/GameSystems.md) now explain the implemented feature scopes and their native/shared-service relationships. [Coverage and source-comment work](coverage/README.md) maps all 257 source files and retains explicit limits. This was a documentation pass, not the requested full threading/physics correctness audit or a refactor.

Current measured files above the newer roughly 1,000-line general budget are entity_scan.cpp (1,083) and path_search.cpp (1,327). Retain the stricter historical local preferences and cohesive exceptions below as dated debt; do not treat old counts or compliance claims as current measurements. Logical seams and source ownership should drive any later split. No source files were changed.

Priority-3 work must check synchronous Tolk/logging/locks in native callbacks; game-thread route/validation cost; native-pointer/cache identity and generations; worker/prompt/controller ownership, overload/cancellation and loader-lock unload. Existing startup/dispatch/decoder/BattleState/NavCommon/output boundaries provide useful centralization. Preserve stable features and change only what evidence justifies. Whole-pipeline baseline/callback/usable/audible/age/tail evidence remains required; source documentation does not establish safety.

## Current audit request — 2026-10-15

The user sets this [open-issues priority order](plan.md#current-maintenance-requests--2026-10-15):

1. Replace the current pathfinding system with baked maps, including physics/blocker/elevation correctness.
2. Fix mounted autowalk and add voiced-dialogue suppression. Assess native pathing/movement only if
   it offers an efficiency/correctness benefit over input simulation.
3. Audit broader threading and centralization of mod calls, game-state tracking and utilities.
   Little instability is reported; preserve stable systems and refactor where evidence justifies it.

The user requests the audits against the current template and persistent guidance.
The [deep navigation audit](NavigationAudit.md) is explicitly required: native physics/blockers,
mounted input/identity, Exodus objective/floatweed connectivity, search/validation correctness,
whole-pipeline performance and the selected offline-baked replacement with live state reconciliation.
**Pending, documentation only:** this session did not perform the full audit or change source.
The [current maintenance plan](plan.md#current-maintenance-requests--2026-10-15) records scope,
source-backed starting points, ownership/nonblocking and whole-pipeline acceptance requirements,
plus the separately requested voiced-dialogue suppression and mounted autowalk fixes.
Retain the historical ledger below as dated evidence; it is not a current compliance certificate.

`CLAUDE.md` has always named this file as the home for the file-size audit and centralization debt.
It did not exist until Session 51; the debt it was meant to track accumulated unrecorded, which is
how three `.cpp` files passed the 500-line rule and four copies of the actor-pool offsets appeared.

Last audited: **2026-07-21 (Session 51)**.

## The rules being tracked

From `CLAUDE.md`:
- **No `.cpp` over 500 lines.** At 400, plan a split.
- **Headers under 150 lines.**
- **Always centralize** — shared helpers, never duplicated logic.

## Current state

> **CORRECTED (Session 93).** This section said "**Every `.cpp` is under 500**" and listed four files in
> the 400-500 band. That was false when written and had drifted further since: `battle_state.cpp` was 584
> and absent from the table entirely, `path_search.cpp` had reached 667, and two UI readers were over.
> **An audit that reports a rule as satisfied is worse than no audit** -- it is the thing a later session
> greps to find out whether it may add lines, and this one licensed 700-line files. The numbers below are
> measured, not remembered; re-measure them rather than editing them by hand.

**Four `.cpp` files are OVER the 500 cap**, all pre-existing and none of them touched by the Session 93
pathfinder work:

| File | Lines | Note |
|---|---|---|
| `ui/ingame_menu_reader.cpp` | 648 | Was 739; the character chooser moved out to `char_select_reader.cpp` in S93. Still over -- the clean remaining seam is the battle-command half (`RVA_BCMD_*`), which would land both halves near 320. S94 added only a comment. |
| `navigation/entity_scan.cpp` | 583 | Scan + classify + the handle-table walk |
| `ui/menu_reader.cpp` | 570 | Hooks + speech decisions; grew past its S51 split |
| `navigation/entity_postscan.cpp` | 546 | Sign/doorway tagging + the twin filter |

**Session 119 grew two of the debtors during the live 569 defect chase** — recorded here rather than
split mid-firefight, because both changes had to land at existing choke points and a motion-only
refactor under an unconfirmed fix would have doubled the risk:

| File | Lines | Note |
|---|---|---|
| `navigation/entity_postscan.cpp` | 667 | +event-door pass (S119) on top of the twin filter. Clean seam when paid: the sign/doorway/twin block vs the label/numbering passes. |
| `navigation/sneak_assist.cpp` | 651 | Was 292 in S116; +event-fire hook (S117/118) + trigger census/skip (S119). Clean seam: the script-native clamps vs the engine-trigger machinery — but split only after 569 is play-confirmed, not before. |

**Session 182 (2026-09-17), measured:** `navigation/path_search.cpp` **1210** (was 1149; over the cap long
before this session -- it grew by the script-closed CUT, its `closed-floor:` evidence line and the `terrain
paid:` instrument, all of which belong inside the A* loop they describe). `navigation/path_planner.cpp`
**538** (was 569: the "At the exit" test and the seam-set + search moved out to the new
`navigation/route_query.cpp`, 160). `navigation/reach_gate.cpp` **146** (was 302: S179's flood and verdict
deleted; the filter now only records the route key's own answers). Split candidate when `path_search.cpp` is
next opened for a feature: the post-search outcome block (histogram, surface goal, oracle, frontier -- ~220
lines) is a clean seam.

**Session 183 (2026-09-17), measured:** `navigation/path_search.cpp` **1253** (+43: the per-map terrain cut and
its `map-rule:` logger, which live inside the A* loop they describe; the outcome-block seam above still
stands). `navigation/path_planner.cpp` **581** (+43: keep-the-live-route wiring; the policy itself went to
the new `navigation/route_keep.cpp`, 90, precisely so the planner would not take it). `navigation/
audio_beacon.cpp` **569** (was 525 -- NEWLY OVER: the re-plan hold. Seam when paid: the stuck/off-route
detectors, ~130 lines, are separable from the ping and leg-advance core). `navigation/entity_scan.cpp`
**1083** (+4). New files, all small: `map_route_rules.cpp` 26, `route_keep.cpp` 90, `sigil_colours.cpp` 67.

Re-measured **2026-07-30 (Session 94)**. The same four files are over, and none of them grew materially:
`menu_reader.cpp` took the two-line gambit dispatch branch and `ingame_menu_reader.cpp` a corrected
comment, both of which had to land in those files -- the dispatch is the one choke point for `0x8000`,
and the mislabel was in the row-chain table. The gambit reader itself went into a **new** file
(`ui/gambit_reader.cpp`, 190) rather than into either of them, which is what kept this table from
drifting again.

**Paid off in Session 93** (each split on a seam the file already had, no logic change):

| File | Before | After | Split into |
|---|---|---|---|
| `navigation/path_search.cpp` | 667 | 499 | `path_funnel.{h,cpp}` (string-pull, corner inset), `path_validate.{h,cpp}` (leg validation) |
| `battle/battle_state.cpp` | 584 | 468 | `battle_state_diag.cpp`, `battle_state_names.cpp`, `battle_state_internal.h` |
| `navigation/map_query.cpp` | 499 | 402 | `map_seams.{h,cpp}` (the map-jump sweep + its cache) |

Revisit the four over-cap files when one of them next needs new behaviour -- splitting for its own sake
has broken working readers here before (S31's chooser consolidation silenced board navigation).

**Session 95** split `path_search.cpp` again, and this one was forced rather than tidy: the file sat at
499 of 500 and the frontier fix needed real code. `path_corridor.{h,cpp}` (83 + 107) took corridor
reconstruction from A*'s parent links plus the frontier route built on one -- a genuine seam, since the
frontier's whole defect was that it reused the corridor built for a *different* end poly. `path_search.cpp`
came out at **495** with more behaviour than it went in with (the banked proven prefix, the two-candidate
frontier choice). `path_validate.cpp` 71 -> 74, `path_planner.cpp` 453 -> 488 (the beacon's objective
snapshot); `path_planner.cpp` is the one to watch -- the next feature it takes needs a split first.

### Header exceptions (deliberate, not oversight)

| File | Lines | Why it stays over 150 |
|---|---|---|
| `navigation/nav_rva.h` | 572 | ~80% provenance comments. Was recorded as 279; it is the registry every RE finding lands in, so it grows with the project. |
| `navigation/map_rva.h` | 273 | same, split out of nav_rva.h in Session 51 (recorded as 221) |
| `navigation/entity_scan.h` | 203 | struct layouts + their derivation (S94 added `Entity::factionVerdict` and the reason it has to exist) |
| `navigation/player_state.h` | 155 | the nav-safe gate's contract, corrected in S93 |
| `battle/battle_state.h` | 160 | was exactly 150 after the S93 diag/name split; S94's `CharacterName` and the thread-safety note that explains why it exists beside `DefName` push it over. The next addition here should take the split. |
| `navigation/map_query.h` | 146 | under, listed to be watched |
| `navigation/nav_mesh.h` | 145 | under, listed to be watched |

Both are RVA-documentation headers: for each address they record which reading was **STRUCK**, what
the evidence was, and what replaced it. That commentary is precisely what stopped past sessions
re-deriving and re-shipping the same wrong addresses (the `FUN_00353490` / `+0x70` / `mapData+0x54`
cycle). **Do not trim comments to hit 150** — the line count is not the goal, the not-repeating-a-
three-session-mistake is. If the limit is enforced mechanically some day, exempt `*_rva.h`.

## Centralization ledger — what is single-source now

| Concern | Owner | Was |
|---|---|---|
| SEH-guarded memory reads | `core/mem_read.h` | + private copies in `title_reader.cpp`, `menu_observer.cpp` |
| Wide→UTF-8 + log lines | `Log::WriteW` / `Log::ToUtf8` (`core/logger.h`) | `LogLine` written out 3× verbatim; 6 more open-coded `WideCharToMultiByte` |
| Actor pool / BtlChr / scene-kind offsets | `core/phyre_types.h` | 4 copies: `nav_rva.h`, `battle_target_reader.cpp`, `battle_state.cpp`, `party_status.cpp`, `combat_events.cpp` |
| BtlWork pointer, master-data reloc base | `core/phyre_types.h` | 3 and 2 names respectively (see below) |
| Menu surface identity / focused pane / row class | `ui/menu_state.h` | private to `menu_reader.cpp`'s anonymous namespace |
| Config row values | `ui/config_reader.h` | inline in `menu_reader.cpp` |
| Field liveness | `navigation/player_state.h` | (already single-source) |
| Battle state, names, factions | `battle/battle_state.h` | (already single-source) |
| Field-object scanning | `navigation/entity_scan.h` | inline in `entity_list.cpp` |
| Map names / map exits / walkmap geometry | `map_names.h` / `map_exits.h` / `map_query.h` | one 747-line `map_query.cpp` |

The three state modules are now symmetric: **`PlayerState`** (field) · **`BattleState`** (battle) ·
**`MenuState`** (menu). All three are read-only, SEH-guarded, and call no game function.

## How the duplicates were found

Grepping duplicate constant **names** finds the easy half. The valuable pass was grepping duplicate
**values** — the same RVA under different names, which no name-based check catches:

To audit duplicated constant values, find the named 32-bit hexadecimal RVA constants in C++ headers/sources, normalize whitespace and hexadecimal case, sort by numeric value and report values used by multiple names. This catches aliases that a name-only search misses. Reference: the `constexpr uint32_t` declarations and the three names for RVA `0x2D9F190` listed below; this is an offline source-review procedure.

That turned up `0x2D9F190` under **three** names (`RVA_BTLWORK`, `PARTY_MGR_PTR`,
`FIELD_STATE_BLOCK`) — and that global is the one whose pointer-vs-struct confusion made the 4/5/6
party keys silent for two sessions. Re-run this after adding addresses.

## Open debt

1. ~~The `0x2D9F190 + 0x5A7E` contradiction.~~ **RESOLVED** — it is roster list 3; the "field-sign
   category tables" were the party roster misread. Same base/offset/stride/width as
   `BtlChrForSlot`, and `0x5A7E + 9*2 == 0x5A90` makes "table B" the next roster list. Struck in
   `nav_rva.h`, documented on `BTLWORK_PTR` in `core/phyre_types.h`.
2. ~~`ui/menu_observer.cpp` is dormant.~~ **RESOLVED — deleted (Session 51).** Phase-0 scaffolding
   that inferred menu focus from cursor X/Y. Only `Init`/`Shutdown` were ever called;
   `SetFocusChangeCallback`, `LatestSnapshot`, `ReadRegistry` and `RegisterController` had **zero**
   call sites, so it ran a detour on `FUN_00241d40` and dispatched to a callback that never existed.
   Superseded by `menu_reader`'s `FUN_00247510` msg-`0x8000` path, which reads the focus INDEX
   directly instead of inferring it from pixel coordinates. In git if ever needed.
3. **Composite `__try` blocks stay as they are.** `ingame_menu_reader.cpp` (`ReadStatusSlot`,
   `ReadBcmdDraw`) and `map_query.cpp` keep multi-step pointer walks inside a single guard. That is
   a correctness constraint, not duplication — a walk split across guards can fault between them.
   Do not "centralize" these into `MemRead` calls.
4. **`map_query.h` is 157 lines, over the 150 header ceiling (Session 74).** Introduced by the
   map-jump vertex list, `NearestPointOnSurface` and `CachedMapJumpSurfaces`. Phase 1 of the
   pathfinder rebuild moves the floor-span reader out into `nav_voxel`, which takes this back under
   on its own — do not restructure it separately in the meantime.
5. **~1,000 lines of exit/entity diagnostics are now unreachable (Session 74).** Stripping the `'`
   key left `EntityList::LogDiagnostic` / `EntityDiag::DumpLocked`, `ExitDiag::DumpCoverage` (and
   through it `MapScript::DumpCaptureDiag`), `MapExits::DiagScanScriptMapjumps` and
   `PlayerState::ReadMoveFrame` with **zero call sites**. They still compile and still link.
   **Deliberately not deleted:** they are the instrument trail for how the exit mechanism was pinned
   down across Sessions 46-64, and the exit saga cost six sessions of wrong models before that. If
   they are to go, that is a decision to take on its own, not a side effect of a key being re-keyed.
   The cheaper alternative is to re-key them onto a second diagnostic key.

6. **The grid pathfinder is gone (Session 75).** `nav_grid.h/.cpp` deleted; `path_search.cpp` fell from
   ~700 lines to 201 and `path_planner.cpp` from 482 to 322 once the grid-era diagnostics went with
   it (the direct-line step probe, the 33x33 terrain field and the per-leg step profile all measured
   `kMaxStep` / `kStepDiscont`, gates that no longer exist). Routing now costs ONE short raycast per
   expanded edge instead of thousands per route -- the failed Highhall route logged `rays=2985`.
7. **`map_query.h` is 157 lines, over the 150 header ceiling.** Carried from Session 74. The navmesh
   reader went into its own `nav_mesh.h` rather than growing this further; trimming it is still open.

8. **`entity_scan.cpp` split (Session 77).** It passed the 500-line ceiling at 545. The passes that
   run over the FINISHED list -- `ObjectHandle`, `LogObjectDump`, `TagDoorwaysAndDropSignTwins`,
   `ApplyPlayerLabels`, `NumberDuplicateLabels` -- moved to `entity_postscan.cpp` (327 / 251 lines).
   Signatures live in `entity_scan.h` so the two units cannot drift apart.

## Session 81 — file-size debt (logged, not paid)

| file | lines | limit | note |
|---|---|---|---|
| `src\navigation\nav_rva.h` | **541** | 150 (header rule) | Pre-existing 3.5x breach, +15 this session for the scene-category constants. It is the canonical offset registry, so the constants belong here; the file needs its own split (by subsystem: scene object / walkmap / actor pool / map jump). |
| `src\navigation\entity_scan.cpp` | **457** | 500 (hard), 400 (plan a split) | Past the planning mark. Obvious seam: the diagnostic/tally block (`s_*` counters, `LogPartyBodyOnce`, the `inclusion:` line) into `entity_scan_diag.cpp`. Deliberately not done in a bug-fix change. |

`entity_labels.cpp` shrank (273 -> 264) and `entity_labels.h` (75 -> 88, prose rewritten). Everything
else is comfortably inside the limits.

## Session 96 — file-size debt (logged, not paid)

| file | lines | limit | note |
|---|---|---|---|
| `src\navigation\path_search.cpp` | **749** | 500 (hard), 400 (plan a split) | Session 93 split this file at 667 and it has grown again. Obvious seam: the ATTEMPT LOOP body (funnel → validate → repair ladder → re-cost) is self-contained and reads as one unit — it belongs beside `path_corridor` as `path_attempt.cpp`, leaving `Run` as the A* pass plus the outcome block. Deliberately not done inside a regression fix, and after this session that restraint is the point: three global changes in one build is what caused the damage being undone here. |
| `src\navigation\nav_rva.h` | **~555** | 150 (header rule) | Unchanged debt from Session 81, plus prose this session for the struck bit-23 note. Still wants a split by subsystem. |

`path_validate.cpp` (307), `path_funnel.cpp` (283) and `nav_mesh.cpp` (478) are inside the limit;
`nav_mesh.cpp` is close enough to watch.

## Session 97 — file-size debt (PARTLY PAID)

**`path_search.cpp` 749 → 805 → 711**, split on the seam Session 96 named. The repair ladder came out
whole as `path_repair.{h,cpp}` (112 + 76 lines), and it is a real seam rather than a line-count trick:
it answers one question — *"the chord across this corridor did not walk; is there another polyline
through the SAME corridor that does?"* — and needs **none** of `Run`'s search state to answer it. No
A*, no ban list, no centroid cache, no frontier. Its whole input is the corridor, the polyline drawn
across it, and the validator's verdict on that polyline.

The extraction is behaviour-identical by construction: same rungs in the same order, same guards, same
`InsetCorners` call, same log format, and the probe budget still decrements between rungs (a local that
the caller subtracts once). `Run` keeps only what is its business — spending the budget and adopting
the result.

| file | lines | limit | note |
|---|---|---|---|
| `src\navigation\path_search.cpp` | **711** (was 749) | 500 (hard), 400 (plan a split) | Still over, and **the next cut is not a good one yet.** What remains is essentially one 600-line function, and its bulk is the A* pass: the edge loop and its lambdas (`Centroid`, `IsGoal`, `NoteFallback`, the refusal tally) close over a dozen of `Run`'s locals, so lifting them means inventing a context struct — moving code for line count rather than on a seam. Two candidates, both weaker than the one just taken: the FRONTIER + outcome tail (~100 lines, but it needs `PassResult` promoted to a header for 13 inputs) and the refusal DIAGNOSTICS (`refNoPoly`/`refUnwalkable`/`refEdge`/`refBanned`/`refBlocked` + the `costed:` histogram) into a `Refusals` struct with `Note`/`Format` — cohesive and matching the project's `*_diag.cpp` pattern, but only ~45 lines. Take the diagnostics one next time this file is open for a reason. |
| `src\navigation\path_validate.h` | **173** (was 144) | 150 (header rule) | Newly over. All of the growth is the struck-premise note on the volume test and the `volHit`/`volWalked` contract — load-bearing prose, not declarations. Pay it off with `path_search.cpp`: the S96 premise note belongs in `GameArchitecture.md` (where it now also lives) and can be cut to a pointer once the finding has been play-confirmed. |
| `src\navigation\nav_rva.h` | **~555** | 150 (header rule) | Unchanged debt from Session 81. Still wants a split by subsystem. |

`path_validate.cpp` (333), `path_funnel.cpp` (312), `path_funnel.h` (135) and `nav_mesh.cpp` (495) are
inside their limits. **`nav_mesh.cpp` is now 5 lines from the hard cap** — it was "close enough to
watch" last session and is now the next one to trip. Watch it, or take the `BodyFitsAt`/`EdgePassable`/
`EdgeClearSpan` block out to `nav_edges.cpp` at the next opportunity that is not a regression fix.

## Session 116 — `path_search.cpp` breaks 1000 lines, and the named seam is now overdue

The corridor-march change added ~145 lines to `path_search.cpp` and the file is now **1108**. That is
more than twice the hard cap, and the seam Session 96 named is still the right one and is now the
only sensible cut:

> the ATTEMPT LOOP body (funnel → validate → **corridor march** → repair ladder → re-cost) is
> self-contained and reads as one unit — it belongs beside `path_corridor` as `path_attempt.cpp`,
> leaving `Run` as the A* pass plus the outcome block.

| file | lines | limit | note |
|---|---|---|---|
| `src\navigation\path_search.cpp` | **1108** (was 711) | 500 (hard), 400 (plan a split) | The attempt loop is now ~330 lines on its own and has grown a second decision point (which SOURCE names the crossing to price). Take `path_attempt.cpp` at the next opportunity that is **not** a regression fix — the restraint is the same one recorded in S96 and S100, and this change is unconfirmed in play, so it must stay revertable as one commit against one file. |
| `src\navigation\path_corridor.h` | **130** (was 83) | 150 (header rule) | Inside the limit but the growth is all `CorridorMarch`'s reasoning. Once the finding is play-confirmed, the "A\* certifies crossings, never the travel between them" paragraph belongs in `GameArchitecture.md` and this can be cut to a pointer — the same trade `path_validate.h` already owes. |
| `src\navigation\path_corridor.cpp` | 149 | 500 | Fine. |

Everything else is unchanged from Session 100's table; `nav_mesh.cpp` is still 5 lines from the cap
and still wants `nav_edges.cpp`.

## Re-measured 2026-08-10 (Session 148)

| File | Lines | Delta this session | Note |
|---|---|---|---|
| `ui/menu_reader.cpp` | 713 | +5 | One claim line (`StatusReader::TryFocus`) plus its comment. The claim block is a single documented choke point — a second one elsewhere is exactly the bug it exists to prevent — so this had to land here. |
| `navigation/entity_list.cpp` | 610 | +32 | The grace-window counters and the rewritten `RefreshPositionsLocked` header. Both belong to the merge, which is this file's job. |
| `battle/battle_state.cpp` | 507 | +35 | `EsperBtlChr` / `EsperGauge` beside `BtlChrForSlot`, which is where every other BtlWork accessor lives. Just over the cap now; the next addition here should take `battle_state_esper.cpp` rather than push further. |
| `ui/status_reader.cpp` | 407 | +34 | `TryFocus` and its latch. Under the cap. |
| `battle/party_status.cpp` | 176 | +52 | The `ReadBtlChr` split and the shared `SpeakVitals`. Net well under; the refactor removed a duplicate wording path rather than adding one. |

`navigation/entity_scan.cpp` and `navigation/entity_postscan.cpp` were touched for comment
corrections only and did not change length materially.

**Nothing was split this session, deliberately.** All three changes are single-choke-point edits in
files that already own the behaviour, and none of the new code is a candidate to move on its own. The
one to watch is `battle_state.cpp`, which crossed 500 with the Esper accessors.

## Per-frame work — see `Docs\PerFrameAudit.md` (Session 149)

This file tracks file size and centralization debt. **Frame-rate coupling has its own ledger**:
`Docs\PerFrameAudit.md` inventories every per-frame/per-draw hook, sorts them into notification
(safe), wall-clock (safe) and **frame-counted (broken at any rate but 60 fps)**, and names the three
live offenders — `path_planner.cpp` and `nav_probe.cpp` `kWaitFrames = 90`, and `audio_beacon.cpp`
`kStrayFrames = 45`. Written after testers reported problems at higher game speeds and frame rates.

## Session 175 - debt PAID as a side effect, on a real seam

`src\ui\choice_reader.cpp` was **597** lines (over the 500 cap; it had never been listed here).
It is now **470**, and neither number came from moving code around for the count:

| file | lines | note |
|---|---|---|
| `src\ui\choice_reader.cpp` | **470** (was 597) | Under the cap. ~90 lines went with the deleted second detector (`OnFocus`, the cached message, the arbitration flag, `AbsoluteIndex`, `OptionSlotCount`); the rest moved to the new header below. |
| `src\ui\choice_block.h` *(new)* | 87 | The `0x0E` option-block walk. Pure - no Windows, no `GameText` - which is the point: it is what lets the parse be regression-tested offline, and the 24-check harness that verified S175 includes it directly. |
| `src\ui\choice_reader.h` | 104 | Under the 150 header cap. |

**The seam was testability, not line count.** That is the only reason this split is worth copying:
a reader's *parse* is usually pure and its *reads* are not, and cutting there gives a unit you can
assert against without the game running. `src\ui\menu_reader.cpp` (900) remains the next candidate
in this directory, and still should not be cut during a bug fix.

## Session 179 - three new files, and path_search.cpp grew again

| file | lines | note |
|---|---|---|
| `src\navigation\reach_gate.cpp` *(new)* | 306 | The unreachable filter's flood + verdicts. Its own state on purpose: NavReach and the exit filter built on it stay untouched. |
| `src\navigation\door_binding.cpp` *(new)* | 183 | Object -> routine -> Door. Per-map cache keyed on the script fingerprint, not the map id. |
| `src\navigation\map_script_routines.cpp` *(new)* | 107 | Per-routine facts. It repeats ReadExitDests' code-span rule (~15 lines) rather than refactoring a play-confirmed reader inside a feature change. Fold the two onto one span helper the next time `map_script.cpp` (671) is split. |
| `src\navigation\path_search.cpp` | **1149** (was 1111) | +38 for the toggle-gated closed-floor price and its log line. Still the largest debt in the tree; the `Refusals` diagnostics struct named in S96 is still the right first cut. |
| `src\battle\battle_state.cpp` | **546** (was 537) | +9 for `EscapeModeOn`. Already over; kept beside `PartyEngagement` because the beacon asks both questions together. |
| `src\navigation\audio_beacon.cpp` | **525** (was 506) | +19 for the escape-mode gate and its edge log. The combat branch (target ping) is the natural seam if this file is split. |

## Session 184 - the target-group reader, and three files already over the cap grew

| file | lines | note |
|---|---|---|
| `src\ui\target_group_reader.cpp` *(new)* | 267 | The group title + Reserve rows. Its own file on purpose: both readers it touches were already far over. |
| `src\core\game_text_ex.cpp` *(new)* | 73 | The engine's `ex00` + UTF-16 string format. Split out because `game_text.cpp` is over; `Decode` gained a 5-line dispatch. |
| `src\ui\ingame_menu_reader.cpp` | **829** | +18: the controller before/after calls, the panel-focus claim, `BattleListDrawCallback`, and the corrected `RVA_DRAW_ITEM` label. The table above (648) was stale; this is measured. The battle-command half is still the seam. |
| `src\ui\battle_target_reader.cpp` | **862** | +20: `AllyHpClause`, `ReannounceQueued`, the queue deadline. |
| `src\ui\menu_reader.cpp` | 906 | +3 (include, Init, Shutdown). |
| `src\core\game_text.cpp` | 743 | +5 (the `ex00` dispatch). |

Centralization kept: the Reserve row's HP comes from the target reader's own `HpClause` (exported, not copied),
the name from `BattleState::CharacterName`, the title from `TextCapture::ResolveStringById`, and the draw-callback
read from `IngameMenuReader::BattleListDrawCallback` (exported, not re-read).

## Session 194 — one split paid, one debt logged

| file | lines | status |
|---|---|---|
| `src\input\pad_router.cpp` | **492** (was 571) | **PAID.** Normal mode's right-stick / shoulder / D-pad bindings moved to `pad_normal.cpp` (137) on the seam the file already had: the router is the state machine, the bindings are what a control means in a context. The right-stick camera row would have taken it past 600. |
| `src\ui\mod_menu.cpp` | **675** after S195's row (687 at S194, 679 before it) | **OVER, not paid.** It was already over the cap. Obvious seam: the `kSettings` table and its row structs (~150 lines of data) into `mod_menu_rows.cpp`, leaving the cursor, persistence and speech. Not done inside a feature change. |
