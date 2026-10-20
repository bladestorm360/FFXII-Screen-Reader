# Mod architecture and lifecycle

Reviewed 2026-10-20, source baseline `bc97ba7`; status R01 in progress (~95%), F04 not started. This records the existing implementation. The requested refactor is on hold. [Feature register](../FeatureIndex.md), [game-system map](GameSystems.md), [centralization debt](../PerformanceIssues.md).

## Startup and dependencies

[dllmain.cpp](../../src/proxy/dllmain.cpp) owns startup ordering. On process attach, TkmallocFix installs before the game creates its memory pools; DInput8Proxy loads the real system dinput8 and exports its forwards. A deferred initialization thread performs the delayed setup. The brief startup delay is on that worker, not evidence that later callbacks are nonblocking.

Deferred initialization resolves the mod directory, opens logging, reports allocator setup and initializes Tolk. InputTracker starts its keyboard/message thread. ModMenu loads settings; GamepadSDL starts normalized controller input and PadHook installs native encoders. AudioEngine initializes SDL playback. These services are not contingent on every MinHook hook succeeding.

After Hooks initialization, FrameProbe is registered, the decoder gets BattleState's element-name resolver, and TextCapture is installed before MenuReader. MenuReader registers the screen adapters and contextual readers. TitleReader is independent of native text lists. MessageReader precedes DialogueReader so the common repeat store exists first. PrimerReader installs its native page producer and buffer callback. Navigation installs field/map/input integration and shared navigation/status/history key dispatch. CombatEvents initializes CombatLog and installs its hooks last; the hook census exposes partial installation rather than assuming that compilation implies every hook is active.

The [CMake file](../../CMakeLists.txt) registers all build modules. Dependencies are MinHook, dlmalloc's mspace API, SDL3, Tolk loaded at runtime, Win32/DirectInput/XInput support and embedded audio resources. SDL3 is an import dependency: a missing SDL3.dll can prevent the whole proxy from loading. Keep this distinct from an initialized mod whose audio device fails and whose audio calls quietly no-op. See [build/release](DiagnosticsAndRelease.md).

## Module and output flow

| Responsibility | Owned entry / flow | Shared consumers and boundary |
| --- | --- | --- |
| Native integration | Hooks::InstallTyped, proxy device wrappers | ABI/address ownership stays with the observing feature; common installation/log census in core. |
| Text | TextCapture render/resolver hooks → GameText/MessageMacro | Menu adapters use native focus and surface identity; the decoder does not select a screen. |
| Speech | Readers/formatters → Speech::Output/Queue → Tolk | Queue means noninterrupting backend submission, not a mod-owned worker queue. |
| Input | Native pre-injection keyboard / SDL pad → InputTracker dispatch → existing feature callback | PadRouter chooses context and consumed controls; it does not duplicate feature behavior. |
| Battle | Native event/target hooks → BattleState/CombatFormat → CombatLog/Speech | BtlWork/name resolution central; combat and navigation share target interpretation. |
| Field world | NavHooks capture native world → EntityList / PathPlanner → AudioBeacon → AutoWalk | World/actor native calls remain game-affine; poll-side movement only reads stamped output. |
| Audio | Beacon / Soundscape → AudioEngine → SDL streams | Shared sample spatialization; separate channel silence and per-category policy. |
| Script puzzles | Native script/gauge observations → guide requests drained at field tick | Optional writes remain in explicitly approved puzzle/movement/allocator categories. |

No PRISM conversion is implied by this maintenance pass. Preserve the established working Tolk/SDL routes while auditing their contracts. Centralization is a responsibility and call-site rule, not a requirement for a new class or process per row.

## Actual threads and ownership

| Execution context | Work currently performed | Ownership / unresolved audit |
| --- | --- | --- |
| Game native UI/battle hooks | Surface reads, text decode/format, state guards, synchronous output and logging | Native pointers are borrowed during callbacks. Some work allocates, takes locks or calls Tolk; current code is not certified to the new bounded-callback contract. |
| Field-frame hook | Entity refresh, route processing, cue/movement updates, pad context, puzzle reads | Ordered below. Searches and collision queries are game-thread work today, despite the request being posted from another thread. |
| InputTracker message thread | Keyboard/action dispatch, on-demand reads, mod menu, speech requests | Some paths use guarded native-memory reads. A guarded read is not proof of coherent lifetime or thread ownership. |
| SDL input worker / native device polls | Normalized buttons/axes, router consumption, native pad encoding; keyboard overlay of movement | Published context and movement expire after about 250 ms. Cross-thread state and device reentrancy still require an audit. |
| TextPrompt dialog thread | Accessible Win32 modal UI and completion callback | One prompt at a time; callback may reach entity state. Retained native identity/lifetime and unload behavior are open audit items. |
| SDL audio internals | Stream conversion/mixing/device playback | Game-thread Render still converts/enqueues clips; SDL placement alone does not establish total cost or audible response. |
| Deferred initializer / diagnostic watchdogs | Service startup, monitoring and stalled-audio handling | Background lifetime must be included in unload/shutdown review. |

NavHooks::HookedFieldFrame, at entry to native `FUN_0022a770`, runs EntityList, PathPlanner, AudioBeacon, AutoWalk, Soundscape, PadRouter, NavProbe, ShoutMeter, StatueDiag, StatueGuide, SochenDoors and SochenGuide, then the original field tick. **Planner → beacon → autowalk ordering is functional:** a newly seeded/advanced leg must be available before steering. Do not insert unrelated work between beacon and autowalk. Native context capture also uses world build, raycast, character-ground and world-step observations; loading into an already-built map must not depend solely on the one-shot build hook.

Native field teardown `FUN_002695a0` invalidates Bullet context and advances the map epoch before the original frees map state. Route objectives, reachability, soundscape and script modules must not outlive that generation. Existing expiry and epoch guards are useful mechanisms, not a complete proof that every cache is keyed correctly; the actor-independent movement-class cache is an outstanding mounted-movement question.

## Shutdown and source-comment limits

Process termination deliberately avoids extensive teardown under loader lock. Explicit FreeLibrary follows service Shutdown paths from DllMain; this still executes under loader lock. Existing comments claiming this is automatically legal/safe are not sufficient evidence. Detached initialization, message threads, prompts, hooks, SDL and Tolk must be accounted for before unload can be called safe. Do not run an unload experiment without authorized runtime scope.

The source-comment correction ledger is in [coverage notes](../coverage/README.md). In particular, navigation/player headers still describe an old diagnostic milestone, input comments deny implemented controller support, and settings/dialog commentary predates keyboard consumption and audio resources. Documentation has been corrected; source comments remain unchanged under the source-edit hold.

## Safe changes and evidence

Add a feature under its existing subsystem; use shared input dispatch, native-state/text helpers, phrase catalog, speech and audio boundaries. Register startup/shutdown in dependency order and document pointer/thread/lifetime rules before moving processing off-thread. Workers may receive owned bounded data, never borrowed engine pointers for later calls. Do not replace synchronous native work by unbounded queues or make a game callback wait for the worker.

The newer general file budget is roughly 1,000 lines. Preserve documented stricter local constraints and cohesive exceptions; remeasure current files rather than treating historical size tables as current. [Coverage](../coverage/README.md) provides current counts; [PerformanceIssues.md](../PerformanceIssues.md) remains the refactor ledger. Whole-pipeline baselines, aggregate callback cost, usable/audible delay, age, cancellation, overload and shutdown checks are still required for any performance claim. This pass ran documentation/inventory checks only.
