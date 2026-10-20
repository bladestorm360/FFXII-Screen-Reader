# Puzzle guides and narrowly scoped assists

Reviewed 2026-10-20 against `bc97ba7`; P01/P02/P04/P05 existing scope complete; P03 in progress (~90%) due undiscovered statue state. [Game-system map](../runtime/GameSystems.md), [native registry](../GameArchitecture.md), [Controls](../Controls.md). Script implementations/assets remain outside repositories.

## Shared request and lifetime rules

B can request the shout meter, statue state or Sochen guide; each drains its own flag on the game-thread field tick and tests its native script context. Their different maps prevent simultaneous ownership. N requests shout crowd/guard information. These handlers do not perform native script scans directly on the input thread. MapScript's module/routine/variable descriptors are shared helpers; each feature invalidates map-owned module pointers at teardown. Unknown/unreadable state is silent with diagnostics rather than fabricated puzzle progress.

Guidance is observational. Instant success, Sochen solving and palace sneak assistance are existing explicitly authorized exceptions with different gates; none authorizes general quest-state writes. All new skip categories would need their own scope. Navigation-name approval permits useful target identifiers; it does not itself authorize automatic puzzle solving.

## Bhujerba shout sequence

ShoutTable/ShoutScript identify supported native scripts, ShoutGauge observes the gauge, ShoutMeter owns burst speech and B/N requests, and ShoutFill owns the optional completion. The gauge-shown bit at gauge +0xD8 bit 2 is written by native show/hide routines `00408360`/`00408190`; script residency in Bhujerba alone is insufficient. Both menu visibility and effective setting read use PuzzleActive so hidden rows cannot act outside the actual sequence.

Gauge updates can arrive as one increment per frame, including a thirty-step Imperial penalty. The meter coalesces a native change burst and speaks the settled percentage, once per event, in either direction. It does not filter repeated strings. B reads current percentage; N reads relevant nearby crowd/guard names, direction and distance. Guide defaults On. Instant success defaults Off and remains an explicit persistent opt-in that completes a shout sequence through the narrowly scoped game state path. Existing source/native details and ShoutDiag distinguish variable-resolution failure from a silent key.

## Palace sneak assistance

PathDanger's mechanism table currently identifies palace maps 568 and 569. SneakAssist is automatic there; F10 and its old setting were removed after user approval and historical play confirmation. Script-return overrides neutralize the authorized guard catch condition without writing persistent save state. Engine-trigger handling is separately gated by its mechanism flag and trigger scope; it declines the identified capture routine only when started by the actual trigger update, not when a map script legitimately invokes setup.

The native trigger fire uses an object-local event table/routine name; an earlier global routine-index assumption was disproven. Keep that evidence in GameArchitecture/Lessons. Old route danger-disc penalties were reverted because they made a working palace route fail; do not reintroduce them as a harmless optimization. Per-map routing rules and stealth table membership are different mechanisms, even if a room occurs in both discussions. On other maps behavior must fall through, and teardown clears transient map state.

## Stilshrine statue readout

StatueDiag/StatueTable recover descriptor/storage relationships; StatueGuide drains B on live `mrm_` scripts. It reports three guardian directions/completion using the game's own save/script variables. Descriptor-derived offsets learned while visiting a room can persist across map teardown for the session, while live module pointers and per-visit state cannot. An unseen statue whose descriptor has never resolved may remain unavailable until that room is visited. The guide does not reach into an invented offset or say all statues are solved because the current room is known.

The [native registry's statue sections](../GameArchitecture.md) record why map 603's target differs and how completion is read. Acceptance must include fresh session, visiting the rooms in different orders, rotating each statue, B from another Stilshrine room and reload. Existing implementation is not proof of complete unseen-room coverage.

## Sochen Cave Palace

SochenGuide reads the live `rui_` script/cross-script counters and focuses the next existing EntityList target; it does not implement a second router. Backslash then uses ordinary routing. The waterfall sequence tracks four prescribed leave/return pairs; a wrong arrival resets its cross-script steps. The door/clock sequence tracks eight specific door sides in order; an out-of-order door can stall progress until leave/reentry. B states actual counter progress and necessary restart, or points toward the relevant puzzle room when elsewhere in the palace.

SochenDoors is the alternative default-off Solve door puzzles setting, gated to the palace. It marks the known save-block puzzle completion bits (class0 +0x918) at most once per visit while enabled. Keep this separate from the manual guide: turning on the guide must not silently apply the skip. The existing Falls of Time terrain-refusal rule is map-specific under MapRouteRules; it does not authorize changing water navigation globally.

## Pharos sigil colors

SigilColours::Apply annotates otherwise identical Sigils of Sacrifice. It is gated by `s_warp_` routine identity and the narrow background-glow effect range. The fourteen effects 0x2F–0x3C are mapped to White/Yellow/Pink/Purple using script altar/save-bit relationships and documented walkthrough corroboration; black/green/red/plain stones are excluded. This joins the native displayed effect meaning to a useful label, not the hidden warp destination/solution. Color provenance and inferred portions are detailed in the native registry's Pharos section; source review is not a new visual verification.

## Safe extension and checks

Extend the appropriate script/mechanism table with exact evidence, keep guide focus using shared navigation, and give each optional write a narrow native-context/setting/lifetime gate. Read counters after their native mutations and do not mistake an authored routine name for universal state. Verify wrong-context no-op, disabled skip, persistence on/off, map teardown, repeated B/N, state changes without map change and routing to the selected next target. Historical play results are dated records in debug/sessions; no puzzle was played or skipped in this documentation pass.
