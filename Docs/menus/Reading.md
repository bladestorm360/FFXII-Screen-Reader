# Native menu readers and screen adapters

Reviewed 2026-10-20 against `bc97ba7`. [Register](../FeatureIndex.md) rows M01–M12 describe status and limits. [MenuArchitecture.md](../MenuArchitecture.md) is the native dispatch/layout authority; [GameArchitecture.md](../GameArchitecture.md) has later per-screen corrections. This topic is the current mod flow and extension guide.

## Focus, paint and ownership

MenuReader centralizes native focus dispatch `FUN_00247510` (message 0x8000), store/gfx writes and focus-set replay. MenuState classifies owner/surface/current pane. A focused index alone is not enough: background panes paint too. Specialized owners claim their screen before the generic painted-cell fallback, preventing duplicate speech or a stale cache from substituting the wrong item. Keep the real dispatch order in MenuReader::OnFocus and HookedDispatch when adding an adapter.

TextCapture observes immediate/object text wrappers, list painter `FUN_002d28e0`, localized resolver and help/description producers. It records painted row text and description context; it is not a screen reader by itself. A focus event can precede the first paint. MenuReader's pending focus slot/replay waits for owned content with a wall-clock deadline rather than blindly speaking whatever a previous panel painted. Native pane SHOW is used for row-chain entry instead of speaking a constructor's incomplete contents. Changed values are announced after the native mutation.

The content is decoded while native objects are valid and routed through Speech. Some input-side getters use cached data plus guarded memory reads, and shared caches have locks; full ownership/contention bounds remain F04 audit work. Per-event focus/page guards are scoped to the live owner, not text equality. [Dialogue and buffers](DialogueAndBuffers.md) own repeat, details and static-screen review; they must not be replaced by a catch-all generic focus heuristic.

TextCapture's current ring limit is 256 and its owner-map cap is 64. These bound those containers, not every description/string or nested helper's work. Native list counts, paint replay deadlines, recycled owner addresses and cache eviction must remain part of extension/overload checks. Never turn the ring into a process-lifetime cache of borrowed native text pointers.

## Adapter contracts

Source locators below are relative to `src/ui/` unless stated. Named FUN values are decompiler addresses with base 0x120000, not direct RVAs. Each listed adapter has its Init/Shutdown or explicit central caller in MenuReader; passive adapters should not acquire redundant hooks merely to match other modules.

| Screen / files and significant entry | Native state and resulting output | Important invariant / remaining limit |
| --- | --- | --- |
| Title — title_reader, Hooked draw/focus path | Separate baked sprite menu; texture source rectangle selects Phrasebook label for focused title command | Does not use ordinary text list dispatch. English catalog fallback is current behavior; localization pending. |
| Config — config_reader, MenuState::ValueRow | Audio/display/game settings, graphics strings and control bindings from the appropriate row/value producer | Surface/class-to-value mapping belongs only in MenuState; accepted native values, not guessed key names. |
| Popups — popup_reader, SpeakBody; MessageReader::TakeConfirmPrompt | Prompt body then Yes/No native labels; constructor `00241d40` also covers no-list Game Over style prompts | MessageReader's confirm path stays muted and hands body to the focus owner, avoiding body/button interruption. |
| Party and battle commands — ingame_menu_reader, OnRowChainFocus / OnBattleCommandFocus | Native 0x20-byte rows carry label/description; owner-specific array offset. Field menu `00280de0`, command controller `002c2320`, related subpanels | One shared row-chain mechanism; deferred SHOW entry. BattleCommandActive revalidates its handler and clears with context. |
| Portrait chooser — char_select_reader | Shared `00285290` controller; Party command 0x4B3 gives membership, Status/Equipment/Gambits use the same chooser with different context | Read actual post-toggle membership even after refused changes; preserve guest and one-to-three active limits. |
| Inventory — inventory_reader, tabbed-list refresh `005655f0` | Items/Loot/Key Items/abilities/equipment category and owned quantities augment painted row text | Refresh invalidates live dialogue/repeat state. Primer's ownership gate precedes empty-list inference. |
| Shop — shop_reader, `0056e5d0` | Buy/Sell/Bazaar container `0056e140`, panel `0056d370`; highlighted item, price and inventory quantity | Native container handler covers Sell's sideways grid as well as Buy. Generic focus alone is insufficient. |
| Comparison — equip_compare, native refresh `002cc4f0`; equip_detail | Comparison panel `002cbf80`, menu context +0x2E0; per-character changes, cannot equip/already equipped and descriptive stats/affinities | Init before ShopReader; keys 4–9 read cached columns. Some equipment preview hooks are slot highlights rather than candidate-item highlights; that gap is not declared solved. |
| Purchase recipient — equip_target_reader | Post-purchase character cursor; current slot, eligibility and candidate details | Same native character selection does not mean every character can equip; don't invent a success. |
| Licenses — license_reader | Board/job/node selection; displayed names, LP/cost and acquisition/job state. Node flags supply speech; `00323600` remains a diagnostic cross-check | Native name getters on game thread; U reads current LP without a new scan. Board/character/job entry state must reset separately. |
| Gambits — gambit_reader | Panel `005691e0`, header/master plus condition/action rows, row On/Off and second column cursor | A toggle can change state without changing row; do not guard only by focused index. |
| Gambit picker — gambit_picker_reader, OnFocus | Panel `0056b4d0`, +0x588 chooses condition vs action list | Read native picker state, not an earlier paint-cache entry that may lag a column/list change. |
| Save/load — save_reader | Panel `0057fe80`; row location plus slot/playtime/leader/level/gil/clan points; keys 4–9 read highlighted save's six portraits | The icon-only slot has no fabricated row number. Portrait bars without numeric text are not converted into invented HP/MP numbers. |
| Strahl map — airship_reader | Panel `005528c0`, graph nodes and committed hover; nodes have names/links, not generic list focus | Names must pass runtime structural/printable/distinctness validation. Intermediate nameless nodes are silent. Confusing this with the old disproven battle reticle path loses both features. |
| Ability summary — ability_summary_reader, ability_entry | Shared detail controller and mode pick native Magicks/Technicks lists, learned/cost data and current row | Status Attributes is a separate static buffer; distinguish modes rather than swallowing native cursor changes. |

General menu state, text paint cache, native rows/IDs and feature-local focus guards must be invalidated on their real screen/lifetime events. They are not process-lifetime truth. Existing native-address/layout claims and historical test observations are in the linked registry and [debug.md](../debug.md); this pass reviewed source and did not open any game screen.

## Adding or diagnosing a screen

First establish whether the screen actually emits central focus, a private native cursor event, or a static page. Find its native text/value producer and owned context. Register classification in MenuState, reuse TextCapture/decoder where correct, and claim the specialized adapter before fallback. Add numbers/selected/disabled state only from that screen's producer. Keep prompt/title/initial focus ordering and allow a new user action to interrupt an old pending read.

Check cold entry before first paint, fast navigation, same-row mutation, child dialog return, tab/character change, empty list, repeated identical labels and teardown. Update [FeatureIndex](../FeatureIndex.md) and [source coverage](../coverage/feature_coverage.json). Known silent item-targeting shoulder panels and incomplete candidate comparison/buffer coverage remain tracked; no claim of complete native menu coverage follows from a generic focus hook.
