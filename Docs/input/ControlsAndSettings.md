# Input, settings and accessible dialogs

Reviewed 2026-10-20 against `bc97ba7`. I01/I02/I03 in progress (~95%), I04 in progress (~90%); shipped paths exist, comment/ownership checks remain. The detailed player binding history is [Controls.md](../Controls.md); this record explains the current implementation. [Runtime threads](../runtime/Architecture.md) and [feature status](../FeatureIndex.md).

## Keyboard producer and dispatch

[dinput8_proxy.cpp](../../src/proxy/dinput8_proxy.cpp) wraps the game's device reads. InputTracker::FeedDInputKeyboard sees the original keyboard state **before** autowalk injection or mod-menu masking. This is the main hotkey producer: exclusive DirectInput can starve the low-level Windows hook, so observing OS key events alone does not cover gameplay. InputTracker also owns a WH_KEYBOARD_LL/message thread and dispatches controller actions through the same registered callbacks. New keys need one shared feature handler, not independent keyboard/pad behavior.

Standalone F4/F5/F6/F7/F8/F11 require no Shift/Ctrl/Alt/Windows modifier; preserve Alt+F4 and screen-reader chords. F9 is the game's on-screen-keyboard command and must not be reclaimed merely because the rebinding UI omits it. Focus gating and TextPrompt::Busy prevent ordinary mod hotkeys from firing into a native dialog. ModMenu gets first refusal; context-owned Status/Primer arrows precede the combat-log Home/End fallback.

Current mod-menu ownership includes InputTracker::MaskModMenuKeys and a release latch; the game keyboard buffer is suppressed while this surface owns input. Older comments asserting that keys always reach the game are stale. AutoWalk's approved W/A/S/D overlay is a separate, narrow writer with physical-input priority and stamped expiry. [Routing/movement](../navigation/RoutingAndMovement.md) owns that contract. Do not infer permission for arbitrary key injection from either exception.

## Controller state machine

[gamepad_sdl.cpp](../../src/input/gamepad_sdl.cpp) normalizes supported controllers on its input worker; [pad_hook.cpp](../../src/input/pad_hook.cpp) maps the resulting state into the game's actual XInput and DirectInput pad paths. PadRouter::OnPoll is the one router/consumption boundary; PadNormal contains normal-mode choices, not another implementation of navigation or speech. PadSurvey observes the same context/spellings for diagnostics.

PadRouter::OnGameFrame computes field/busy/battle context on the game thread and publishes a timestamped verdict. Device polls read it; stale/unknown context consumes nothing. Approximate 250 ms expiry protects map transitions/stalls when field ticks stop. Consumption is latched until physical release: an edge-only mask can disappear between the worker's faster polls and the game's frame poll. Passthrough starts empty and clears only claimed controls; keep both native device encoders consistent.

| Surface | Current controller behavior |
| --- | --- |
| Normal | Right stick describes/Libra or cycles category/object; L1 interaction/committed target, R1 selected route or battle-target route. Busy/target-list contexts retain native shoulders. |
| Party readout | D-pad on idle field or battle reads active party/guest, unless Normal D-pad returns it to the game. In native menus arrows remain available to native cursors and review buffers. |
| Camera option | Right stick camera On returns stick movement to the camera and moves field browsing to D-pad; battle D-pad retains party behavior. Normal D-pad overrides mod use and returns leader selection to the game. |
| Mod mode | Back arms one next action for 5 seconds. Start opens F8 menu, A cancels, B reads Esper, X gil, Y area/rescan, R1 toggles Normal D-pad. Back again passes the map action to the game. Other unsupported inputs cancel. |
| Thumb clicks | L3 availability filter, R3 beacon; L3+R3 toggles Right stick camera. Release-based singles/chord avoid competing press timers. |
| Mod menu | D-pad changes rows/values, A backs out/closes; Start has no additional job. Settings explain their values through the common output path. |

This is controller mod mode, not a new keyboard mode. There is no longer a Controller master switch. The keyboard retains commands deliberately absent from the current pad layout, including direct combat-log browsing and T; the broader baseline requires an explicit reachability/help audit, not a claim that every keyboard operation already has a pad button. No layout redesign is authorized in this documentation pass.

## Persistent settings and defaults

ModMenu's SettingId enum and kSettings table must stay in order; the table owns values, descriptions, key, default, context predicate and submenu. Adjust is the common mutation/persist/announce path. Storage is `%LOCALAPPDATA%\FFXII-Screen-Reader\mod_settings.txt`, separate from the RVA-validation configuration. Unknown/invalid stored keys are ignored; new rows must not reorder established controls unnecessarily.

| Setting family | Actual current default / effect |
| --- | --- |
| Combat verbosity | Normal; Verbose adds enemy/guest readying/casting. Damage remains history-only. F4 shortcut. |
| Route beacon / target beacon | Both On; each volume 100%. Route activation still requires a selected route. F11 changes route-beacon enable. This differs from newer default-off guidance and is an established shipped preference. |
| Auto-walk / Autodetail | Both Off; F7 changes Autodetail. Existing Autodetail covers comparison/Libra volunteering, not every informational screen. |
| Diacritics override | Standard, meaning automatic font detection; Polish forces the fan-patch glyph map. Not a Language setting. |
| Unreachable filter | Off; filters only targets with current requested-route evidence, not an automatic route search. F5 controls a different availability/story filter. |
| Puzzle guide / Instant success | Guide On, skip Off; visible/effective only during native shout sequence. |
| Sochen solve door puzzles | Off; visible/effective only with palace script context. |
| Soundscape submenu | Master Off; volume 100%; all ten sound categories On with individual volume 100%. Master Off preserves category choices. |
| Right stick camera / Normal D-pad | Both Off, retaining existing layout. |

Volumes have five nonzero steps; toggles provide silence, so a zero volume cannot strand a player in an apparently enabled but inaudible setting. Named binary rows wrap; volumes clamp at endpoints. A context-hidden row reads effectively Off while retaining its stored choice. Returning to the puzzle restores that choice. The current hierarchy is root plus soundscape, not the full future Speech/Navigation/Audio/Controls organization.

## Label dialogs and lifetime

TextPrompt creates real Win32 dialog/edit controls so screen readers receive native focus/title/field semantics. A separate prompt thread owns the modal loop; blocking the game or InputTracker thread would freeze unrelated work. Busy permits one prompt at a time and stands down game/mod input paths while typing. F6 asks for text on an unnamed selection; an existing player label first offers clear confirmation with default No. EntityLabels persists stable labels; exits are excluded.

Callbacks run on the prompt thread. The existing API permits entity-state locking and guarded memory reads; retained context/native-object identity and shutdown join/cancellation need review under the newer ownership rules. TextPrompt::Shutdown attempts to close an open dialog and briefly wait; this alone does not prove DLL unload safe. Do not move a modal loop or native pointers onto the game thread to avoid that audit.

## Extension and acceptance

Add settings through enum/table/phrase catalog together, persist through Adjust, and document default/context and all callers. Bind controller actions to InputTracker's shared action; preserve physical release latches, native cursor access and foreground checks. Test modifiers, controller reconnect/device paths, menu open/close held buttons, native map double-Back, camera/D-pad combinations, stale context, focus loss and input handback. These are future focused gameplay checks, not tests executed in this pass. F09/F10 record missing help/indexing/independent keyboard options; [diagnostics](../runtime/DiagnosticsAndRelease.md) separates offline from gameplay evidence.
