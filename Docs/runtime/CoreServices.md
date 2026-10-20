# Core integration, text and diagnostic helpers

Reviewed 2026-10-20, baseline `bc97ba7`; T01 complete for the existing decoder scope. [Runtime lifecycle](Architecture.md) owns initialization and [speech/localization](../speech/SpeechAndLocalization.md) owns output policy. These helpers are shared services, not alternative per-feature implementations.

## Hooks and guarded access

[hooks.cpp](../../src/core/hooks.cpp) centralizes MinHook setup, typed registration, enable/remove and installation census. A typed wrapper preserves the declared function signature; it does not establish that an inferred native ABI is right. Before adding a hook, confirm the address convention, return type, argument interpretation, trampoline ordering and native object lifetime in [GameArchitecture.md](../GameArchitecture.md). A partial install must remain diagnosable; do not silently treat it as full feature availability.

[mem_read.h](../../src/core/mem_read.h) supplies small SEH-guarded reads used across UI/battle/navigation. [phyre_types.h](../../src/core/phyre_types.h) describes the recovered engine types. Fault tolerance is not a concurrency/lifetime contract. Readers must validate counts, state, screen/map identity and work limits before loops, pointer chains or allocations. Native getter calls remain on their proven thread; copying an address to a worker is not a snapshot.

## Text decoding and composition

[game_text.cpp](../../src/core/game_text.cpp), [game_text_ex.cpp](../../src/core/game_text_ex.cpp), [codec_tokens.h](../../src/core/codec_tokens.h), and the stock/Polish glyph tables own codec interpretation. Game text is not generally UTF-16. Decode bounds the byte walk (default 512 bytes), returns empty for null/faulting inputs, and stops on unknown token lengths rather than desynchronizing the remainder. LastDecodeBail exposes the stopping offset/reason for producer diagnostics. A maximum is a safety bound, not a guarantee every long message fits it; callers using longer bounds must retain their own justified limit.

DecodePages honors native page-break byte 0x03; newlines/layout controls are not pages. DecodeExString handles the engine's separate ex00 wide-string form and drops its formatting inserts. Shared-pool strings use SkipVariantPrefix; actor-bound strings already selected by the game must not be skipped twice. [MessageMacro](../../src/core/message_macro.h) supplies native message substitution context; ItemNames centralizes item/name lookup rather than storing English item names in feature code.

GameText's registered element-sprite resolver lets BattleState supply localized element names without making core depend on battle. NumericFieldScope carries the current widget's editable numeric value into a bounded decode, is consumed by the first matching numeric escape, and does not leak into nested element-name decoding. This matters for numeric destinations such as the Draklor lift: the escape contains formatting, not the current number.

The font atlas determines glyph meaning. Polish fan-patch detection fingerprints loaded font metrics; the persistent Diacritics override can force Polish. Standard means no force and rearms detection. It is not a UI Language choice. The [localization record](../speech/SpeechAndLocalization.md) separates actual evidence from the twelve-column catalog's capabilities.

## Logging and instrumentation

Logger owns shared output and flush policy. FrameProbe compares field-tick cadence with native render frames; StallProbe scopes and gap anchors distinguish callback work from time spent in the original game routine. Do not report a scope spanning the original as mod-only cost. NavTrace and subsystem diagnostic modules add producer-specific facts; hooks/census, timing and diagnostic speech must remain distinguishable from normal player output.

The allocator startup exception is [tkmalloc_fix.cpp](../../src/core/tkmalloc_fix.cpp), using the vendored attributed dlmalloc mspace implementation and verified low-address game-pool patches. It changes game allocation, not the mod's general allocator. Preserve its early installation and documented recovery constraints; do not generalize it into authorization for unrelated memory patches.

## Extension and verification

Keep token lengths, glyph tables, substitution scopes and caller bounds synchronized. Add a real-data/offline regression for a new codec case; avoid per-reader token parsers. Preserve punctuation and user-requested repeat semantics. The October 4 core review records three passing isolated decoder/logger/speech regressions and the full DLL build in [debug.md](../debug.md). Fake Tolk tests do not measure a real screen reader. This documentation pass neither rebuilt nor deployed the DLL. See [diagnostic and test limits](DiagnosticsAndRelease.md).
