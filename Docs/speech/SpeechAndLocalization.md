# Speech, braille and localization

Reviewed 2026-10-20 against `bc97ba7`. T02 in progress (~95%): existing Tolk output works, but the new callback/performance contract needs an audit. T03 in progress (~30%): catalog infrastructure exists, broad localization does not. F03/F05 are not started. [Feature register](../FeatureIndex.md).

## Output ownership and semantics

[speech.cpp](../../src/speech/speech.cpp) loads Tolk dynamically, resolves its exported functions, enables the available SAPI fallback, and records backend availability. Speech::Output is the common speech-plus-braille entry; Speak/Queue/Raw ultimately share Dispatch. Queue submits without interruption; it is **not** a background processing queue. Raw bypasses the mute gate for its intended diagnostic/control use. Do not create a second speech backend or reader-specific IPC route.

Dispatch serializes backend use with a mutex and calls Tolk on the calling thread. Logging and backend interaction can therefore occur in native UI/battle/field hooks as well as input dispatch. Shutdown uses the same serialization to prevent concurrent backend unloading, but mutex correctness is not proof of bounded game-thread latency. Backend calls, log flushes, helper locks, allocations, teardown and first audible output need whole-pipeline evidence in F04. An async queue, if later justified, must define bounded ownership, replacement/cancellation, overload, age and shutdown rather than merely relocate the call.

Producers own what happened and whether output interrupts. CombatLog distinguishes realtime from review; DialogueReader owns actual page events; MenuReader owns focus and title/body ordering. Fix repeated or missing speech at that producer. No text-content deduplication is authorized. Named per-draw/per-frame event guards remain documented locally; explicit repeat and identical pages in different events must still work. Silence for absent/unreadable values is deliberate; diagnostics go to the log.

## Game text versus mod vocabulary

GameText decodes native names, labels and prose in the language supplied by the game; [core services](../runtime/CoreServices.md) owns the codec. Phrasebook owns mod phrases and meanings represented only by approved sprite/icon state: direction/category words, settings, combat outcome words, title sprite labels and gambit On/Off. PhraseFormat composes numbered/formatted phrases. Do not copy localized native names into the mod catalog when a verified resolver already owns them.

[phrasebook.h](../../src/speech/phrasebook.h) and [phrasebook.cpp](../../src/speech/phrasebook.cpp) have twelve locale slots and atomic locale selection with English fallback. The current table is predominantly English-only. A twelve-slot table is not twelve translated mod interfaces. No persistent Auto/manual Language menu exists. Existing atlas/name evidence must not be promoted to verified Japanese/Chinese/Korean decoder coverage or all-locale mod UI support without checking real data.

F05 must verify the target's actual supported locale set/native text-language mapping, populate every mod-owned user-facing phrase where possible, support Auto plus persistent manual selection, check missing/empty keys and formatting, and cover title/settings/dialogs/directions/results/help together. Follow the FFPR catalog pattern without assuming FFPR's locale identifiers match FFXII. The Polish fan translation is a separately detected/forced decoding variant; it neither establishes official Polish support nor translates the mod UI. Current English source-comments that rule out later translation are historical implementation rationale, not a veto on the newer user instruction.

## Voiced-dialogue suppression design

F03 is unimplemented. The intended persistent toggle suppresses automatic speech only for dialogue associated with genuinely audible native voice, keeping the page available for explicit repeat/review and braille policy. The exact page/event association, missing/skipped/stopped voice behavior and timing are unresolved. Do not suppress every cutscene, every voiced actor, or every script containing a voice ID. [VoiceAndMounts.md](../VoiceAndMounts.md) records the exact native/archive evidence and rejected registry shortcut; the 1,115-script census is research, not a completed runtime voice gate.

Accept with voiced and unvoiced pages, repeated identical pages, disabled/unavailable voice, interrupted/skipped playback, choices, next-page timing, repeat and toggle persistence. No new runtime probe is authorized by this document. Later independent Speech enabled/Sounds enabled/HRTF switches are also missing; preserve the current working output while those designs are scoped.
