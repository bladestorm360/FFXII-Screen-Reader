# Dialogue, messages, details and virtual buffers

Reviewed 2026-10-20, baseline `bc97ba7`. [Feature register](../FeatureIndex.md) M09–M16/F03/F08 records current scope. Source directory is `src/ui/`; [speech policy](../speech/SpeechAndLocalization.md) owns backend/localization behavior.

## Native dialogue pages and choices

DialogueReader hooks `FUN_002a8c50`, RVA 0x188C50, the text-walk entry shared by plain and choice-capable message widgets. Widget +0x28 is text base, +0x8A the displayed page's byte offset, +0xA3 the dispatch type, +0xB0 mode, +0x54 the parked wait/numeric state and +0xC0 the consumed end latch. Page identity uses the native widget/offset and lifetime, not a count of Confirm presses. Confirm can finish typewriter reveal without changing pages; controller pagination must follow the same native producer as keyboard.

ChoiceReader owns the option-selection tick and decodes the message's choice block through choice_block.h. Its `002a9980` tick exists only for choice-capable widgets and cannot stand in for all dialogue pagination. Editable numeric fields are decoded using GameText::NumericFieldScope around that widget's current value/width; the message bytes alone cannot provide the live number.

The eight-slot live message-window registry establishes actual message ownership. IsBoxLive excludes textless shapewin overlays; Pharos floor art/gauges can remain registered for a whole map and must not suspend navigation/controller input forever. MenuState::IsAnyMenuOpen is not a replacement: the native global it observes historically fails to clear. ForgetLivePages is called on real end/list-refresh events, rearming pages for a new conversation even if addresses/text repeat. This is a named event guard, not text deduplication.

Voiced pages are currently spoken as text; F03 is planned. [VoiceAndMounts.md](../VoiceAndMounts.md) documents the missing audible-voice association. Keep page text available independently of automatic speech suppression.

## Toasts, panels, rewards and repeat

MessageReader owns nonpaginated obtained-item and system-panel producers. RewardPanelReader observes native reward construction `FUN_003f4330`, reads title and rows, and feeds the same repeat store. This is separate from the treasure/loot toast `FUN_0035e070`. Confirm bodies captured at construction pass to MenuReader through MessageReader::TakeConfirmPrompt; the message reader does not compete with the immediately following Yes/No focus.

MessageReader::NoteSpoken is the single T store for dialogue and these message surfaces. T answers only while a relevant live surface remains. ForgetLastLine is tied to end-of-message, list refresh and other established teardown events; a finished conversation must not remain repeatable indefinitely during roaming/battle. The stored line is owned text, but liveness comes from the native context. Explicit repeat must still speak identical content. Rewards, page changes and prompt bodies must not be discarded for matching earlier strings.

## Context-owned review

VirtualBuffer owns an ordered vector of entries and optional groups. Entries are callable text providers, not necessarily immutable snapshot strings; caller ownership and thread safety still matter. Next/Previous/group/Home/End implement the review cursor. There is no global buffer that can safely substitute for every screen without binding its content to that screen's lifetime.

| Surface / producer | Content, controls and lifecycle | Limit / extension check |
| --- | --- | --- |
| Status Attributes — StatusReader, `002c2320` | Controller at menu context +0x140; command +0x160 distinguishes Status 0x4B4 from Equipment 0x4B6. Mode +0xDE7 selects Attributes versus native ability pages. Game-thread build snapshots labels/name calls; input uses prepared text plus guarded liveness reads. Up/Down entries, Left/Right groups, Home/End bounds | Rebuild on native character/page return; clear invalid controller. Character headline must precede ailment focus replay. Do not apply buffer input to native cursor pages. |
| Clan Primer — PrimerReader, set-page `00573be0` | Native page count/pointer array supplies actual current prose. Resolver `002f9920` differs from ordinary menu book. Up/Down/Home/End review text; Left/Right stay native page controls. O reads current body | Page events work for keyboard/controller; OwnsSurface blocks inventory empty-list misclassification. Textless illustrations remain uncovered. |
| Hunts — PrimerReader, hunt paint `00577c30` | Join native hunt row/detail record for mark/status/petitioner; complete icon meaning handled separately | Preserve page/entry identity; do not declare all historically empty Den content decoded. |
| Ability pages — AbilitySummaryReader | Native mode/cursor produces learned ability rows/cost; shared controller but separate adapter | Not a single static Attributes buffer. General job/ability full-buffer obligation is not met merely by speaking focus. |

Generic buffer callbacks can read live data and may be invoked off the producer thread. F04 must verify each provider's ownership and cost, not infer safety from the VirtualBuffer type. Context generation, child-return cursor retention, rebuilding, cancellation of stale output and reset at teardown need explicit checks as buffers expand.

## Details and Autodetail

O is the contextual manual detail operation: current tooltip/item/equipment description, Primer body, or Libra when the native targeting/command context supports it. Context priority must not let a stale battle flag swallow a menu tooltip. Current Autodetail (F7/persistent default Off) adds shop comparison and Libra volunteering. It does not currently mean full automatic Status/Primer/results/tutorial buffer speech after every ready native phase.

F08 must extend context-owned buffers to applicable equipment/job/result/control/tutorial information and make Autodetail read ready current content after its title/headline, with manual O/review preserved in both states. Preserve native page/selection controls and no fabricated values. Do not auto-advance game screens. The October 4 saved narration/tutorial plan and unresolved viewer/clock/prompt mapping facts are linked from [diagnostics](../runtime/DiagnosticsAndRelease.md).

## Verification and safe extension

Observe the actual widget/page/cursor producer, own the decoded text, register the surface's detail/repeat/review lifetime and reset from native context changes. Reuse existing decoder and shared output. Check first page, typewriter skip without page advance, consecutive identical pages, shop exit/reentry, controller paging, choices/numeric input, textless overlays, final box close, native page Left/Right and child return. Source review confirms the current design; historical gameplay results remain in [debug.md](../debug.md)/sessions, and none were rerun here. Incomplete image/buffer/Autodetail scope remains explicit in the register.
