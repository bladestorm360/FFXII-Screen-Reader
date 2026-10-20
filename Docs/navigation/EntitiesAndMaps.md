# Field entities, maps, names and destinations

Reviewed 2026-10-20 against `bc97ba7`; N01/N03 complete for existing scope, N02 in progress (~90%). [Native registry](../GameArchitecture.md), [navigation audit](../NavigationAudit.md), [feature register](../FeatureIndex.md). Source paths below are under `src/navigation/`.

## Discovery and selection pipeline

EntityList owns selection/category/availability state and list locking. EntityScan builds field candidates from five scene-handle containers (`DAT_02098e10`), native interaction flags/npcdic data and valid transforms. EntityClassify/EntityPostscan add classification/labels and binding passes; battle enemies use BattleState, ItemScan observes dropped-item state, and visible traps use their separate native table rather than pretending they are scene objects. The field streaming-edge watcher rescans when containers become available after save/load; a transient empty read must not erase a populated list while containers remain live.

The resulting category order is All, Exit, Door, Shop, Save Crystal, Gate Crystal, Treasure, NPC, Interactables/Object, Enemy, Items, Trap. Exit/Door/Shop adjacency and Enemy/Items adjacency are deliberate player navigation choices. Traps are listed only while native presentation permits them and have no soundscape clip. Leader/self is excluded. Scene pointer identity is useful within a live map but is not a persistent name key.

Bracket keys select, minus/equal change category, backtick rescans/speaks area, slash describes, backslash requests a route. EntityCommands and NavCommands funnel keyboard/pad actions into the same selection/route callbacks. Semicolon uses InteractTarget to say who Confirm would address; reach and vertical band matter, not merely nearest horizontal distance. Every source of entities must provide a usable identity, type, world position and validity/reset rule before being added to list/audio/routing consumers.

## Naming and persistent labels

Native name pools, actor metadata, map names and script/routine facts support labels. Repeated ordinary labels receive within-scan disambiguation; treasure remains a type label and never reveals rolled contents. Some existing code still limits native NPC naming until interaction; **that is current behavior, not the current permission boundary**. The user's 2026-10-18 exception explicitly permits reliable HUD/map/code/developer identifiers for navigation identification before display. Use such sources when improving target coverage without asking again for name-reveal approval; do not invent a name when none is reliable.

EntityLabels persists F6 player text to `%LOCALAPPDATA%\FFXII-Screen-Reader\entity_labels.txt`, current format version 3. Identity uses map ID, base native label and name index; position is a tie-break anchor only when that key repeats. Runtime container/slot indices are diagnostic, not stable saved identity. A per-scan claim prevents one record being applied to two similar objects. Number suffixes are regenerated per scan, not persisted. Exits cannot be manually labelled through this path.

TextPrompt owns actual editing/clear confirmation; [input dialogs](../input/ControlsAndSettings.md) records thread/lifetime concerns. Preserve a label's intended identity across streaming, moving NPCs and save reload; do not “fix” a mismatch by persisting an unstable scene address. Missing LOCALAPPDATA disables persistence rather than writing into the game install.

## Exits, doors and script mechanisms

MapQuery/MapNames read native area/map text and metadata. ExitScan, MapExits, DoorBinding, ExitEventBind and MapSeams combine several distinct mechanisms. MapScript, its routine/census/diagnostic splits and map_rva own the live bytecode/module facts; exact script bytes/decompile bodies remain outside Git.

| Native mechanism | Interpretation / route target | Failure to avoid |
| --- | --- | --- |
| Walk-onto map-jump surface | Exit category, native walkmap seam/group and destination join; arriving means crossing surface | Do not turn it into an Enter interaction point or infer direction from a wrong edge endpoint. |
| Press-confirm doorway/shop | Interactive scene object and door-binding relation; Shop includes a native name sign | Do not classify every interactable as a transition or every transition as a doorway. |
| Script/event-fired transition | Routine facts from appropriate live script container; no requirement to arm a walk-onto group | Searching only one container or only __MJ_CTRL routines misses real transition types. |
| Destination identity | Native arrival relation/map text and script evidence | Local event numbers do not automatically name a destination; placeholders are not real map names. |

MapSeams has a gated cache writer; readers must not trigger speculative geometry sweeps on the input thread. Script container/module identity belongs to a map epoch; on unload it is invalid. Current native source records contain disproven early edge/destination theories; use the later correction rather than an attractive older formula. See the registry sections “Exit mechanism”, “MAP TRANSITIONS”, “engine has FIVE script containers”, “arrival relation” and “seam cache”.

## Collected state and filters

TreasureState observes the actual award `FUN_002fafd0` (RVA 0x1DAFD0) and identifies the removed entry from the awarded definition's placement coordinates. The generic present flag cannot remove treasure: even unplaced/collected treasure objects can carry it. This hook removes only on a real award; failure leaves the former stale-entry bug rather than hiding live treasure. Historical collected-treasure removal was play-confirmed August 11; that does not verify every current map.

F5 availability is All versus story-gated interactables; default All intentionally shows blocked things that help explain where progress is needed. ModMenu's Unreachable filter is separate and defaults Off. ReachGate only records a requested route's actual target verdict under a particular world state; [routing](RoutingAndMovement.md) explains its expiry. Neither filter should silently hide a newly discoverable quest objective because a prior route failed before the player was placed on the mesh.

## Unresolved Exodus case and safe extensions

The tester could not navigate to the Exodus sidequest's chocobo/floatweed approach. [NavigationAudit.md](../NavigationAudit.md) preserves the exact report and distinguishes absent objective/name, wrong filter, prerequisites, disconnected geometry and failed mounted input. No tester logs/saves were read. No exact native target or runtime quest state was captured, so there is no demonstrated single cause.

Add reliable target/name sources through EntityScan/MapScript/classification rather than per-command fallback scans. Update category/label consumers, audio mapping and route goal semantics together. Validate actual scene/map lifetime, counts, vertical placement, streamed-in objects, collected removal and dynamic puzzle state. Baked maps may fix geometry/connectivity while still requiring these native entity/quest-state joins. Native game getters remain on their proven thread; a list mutex or SEH read does not make all callbacks worker-safe. [Architecture](../runtime/Architecture.md) tracks that audit.
