# Battle state, targets, vitals and action history

Reviewed 2026-10-20 against `bc97ba7`; B01/B03 complete for existing scope, B02 in progress (~90%) with silent shoulder-panel coverage unresolved. [combat_system.md](../combat_system.md) retains native reasoning/corrections; [GameArchitecture.md](../GameArchitecture.md) retains layouts. No battle was run for this documentation pass.

## State and names

BattleState is the shared native object model, split across battle_state, battle_state_names, battle_state_internal and diagnostic files. The global is a pointer to BtlWork, not the structure itself; Validate must check its native magic before roster/pool reads. Roster list 3 has nine slots: three active, guest, and reserves. The summoned Esper is not reserve slot 4: it uses BtlWork +0x5AD4, gated by summon state +0x5B04. LeaderBtlChr/LeaderActor resolve the actual leader rather than treating every roster character as leader.

DefName calls native `FUN_0035d330` and is game-thread-only; its resolver stages shared native arguments. CharacterName instead walks the master/string data through pure guarded reads for input-side party keys. This is a deliberate central thread distinction, not an invitation to call all resolvers from workers. Status/element/ability names stay native/localized; mod-only grammar and sprite outcome meanings use Phrasebook/CombatFormat.

PartyStatus::SpeakSlot supplies name, statuses, HP/MP with their allowed maxima for keys 4–7; SpeakEsper handles key 8 and the summon gauge. Empty/absent/unreadable slots are silent. GilReader::Announce supplies party gil on G with no party/title fallback. Contextual save/comparison handlers get keys 4–9 first, so they read the highlighted save/shop state rather than the live party. These are on-demand reads, not periodic speech polling.

## Target selection and Libra

BattleTargetReader follows the live battle selection state: highlighted handle at battle object +0x9FD8, gated by +0x10F78. Old claims about a reticle controller or acting-character +0xDE0 were disproven. BattleState separately resolves the committed combat target for semicolon, target status and continuous target beacon. A browsed cursor is useful for targeting and P routing but must not be announced as the committed attack victim. Out of combat semicolon uses the native interaction target instead.

TargetGroupReader observes native group switch `FUN_0027b430` and orders group title before the new row. Foes/Party/Reserve/Allies are native groups, not invented categories. Reserve reads roster slots 4–8 because these units lack normal on-field nameplates; other groups use existing target readers. Native shoulders must pass through while the target menu owns them. Two additional item-targeting shoulder screens reported in S183 remain unverified/silent; this adapter is not proof they are covered.

O routes to Libra only in the actual native enemy-target/battle-command context. It reports the allowed native HP/level/MP/status/element information and says Libra is inactive when appropriate. Native boss/mark withholding remains respected. Autodetail adds volunteering on target changes; manual O remains available in both states. Do not broaden the navigation-name exception into hidden combat statistics.

## Combat producers and formatting

CombatEvents initializes CombatLog, then installs three hooks last in startup. The source constants are RVAs: formatter 0x416410 (`FUN_00536410`), action apply 0x1F12F0 (`FUN_003112f0`), and reward/death batch 0x1F2280 (`FUN_00312280`). Keep ABI, pre/post-original placement, result lifetime and parsed message identity with those producers. Hook census diagnoses incomplete combat installation; no amount of changing realtime verbosity repairs a missing hook.

| Producer | Mod processing and output | Boundary |
| --- | --- | --- |
| Native codec formatter | Native battle sentence and ID → CombatFormat::ShouldSpeakNow → CombatLog append; Normal/Verbose determine realtime subset | Native messages and synthetic action lines serve different gaps; do not replace both with guessed English text. |
| Real action application | Read result outcome/valid/HP deltas and native attacker/target/action names during the call; associate results into action lines and multi-target aggregates | Forty-entry latch state bounds event association. Periodic status action ID 0xFFFF is rejected cheaply for log history. |
| Reward/death batch | Defeat and EXP/LP/reward interpretation, with native message interaction preserved | Use native attribution; do not fabricate a universal death event from HP polling. |
| Critical vitals watch | Real hits and periodic poison/doom ticks can trigger allowed low-HP/KO notices | Tick monitoring is not tick logging. Repeated poison/regen numbers must not fill the action log. |

CombatFormat owns outcome words, damage/defeat composition and the realtime policy. Damage/action history remains reviewable but is not automatically spoken in either verbosity. Normal speaks the selected critical/reward/event subset; Verbose adds enemy/guest readying and casting. Document new message IDs/policy at this central table, not per reader. Native strings retain codec substitutions through shared helpers.

## History, ownership and extension

CombatLog stores owned text in a mutex-protected 100-entry ring with monotonic sequence identity; oldest eviction must not silently move a review cursor onto a different event. Comma/period step older/newer, Home/End jump bounds after context buffers have first refusal. Following the tail and reviewing old entries are separate states. Append can request realtime output; manual review speaks the selected entry. Do not deduplicate identical combat text or add periodic status ticks to history.

Native event formatting/name resolution occurs in callbacks; the history mutex, Speech mutex, logging, allocation and Tolk are part of F04's pending whole-pipeline audit. A bounded entry count does not bound the cost of every native lookup/string. Native pointers must not escape their event without a proven owner/snapshot. Shutdown clears log/event state; scene changes/actor reuse require latch identity checks.

For changes, reuse BattleState names/target rules and CombatFormat policy; update all target consumers (selection speech, semicolon, P route, beacon, Libra). Verify real hit, miss/block/evade, area action, reward attribution, no guest/Esper, reserve targeting, repeated events, poison low HP, cursor eviction and battle exit. Existing native evidence is linked above; no isolated fixture presently proves the entire battle pipeline or audible latency. The user is not asked to inspect code to resolve these checks.
