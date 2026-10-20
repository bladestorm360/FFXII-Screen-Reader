# Route beacon, target beacon, soundscape and spatial playback

Reviewed 2026-10-20, baseline `bc97ba7`; N08/N09 complete for existing stereo scope; F06 not started. [Input/settings](../input/ControlsAndSettings.md) owns persistent choices; [routing](RoutingAndMovement.md) owns route validity. Source is `src/navigation/audio_beacon`, `soundscape`, and `src/audio/`.

## Beacon state and integration

AudioBeacon::OnGameFrame follows the current route, advances validated legs, detects arrival/off-route/stuck conditions and seeds silent replanning through PathPlanner's stored objective. It publishes the same-frame leg snapshot before AutoWalk runs. A running route is not implied by an enabled setting: backslash supplies the destination. Route beacon and committed combat-target ping have independent enable/volume settings; combat target guidance must not depend on having a route active. P gives directions to the target without overwriting/seeding the field-route objective.

Dialogue/native busy state suspends inappropriate cues; textless overlays must not count as dialogue. Map epoch, target/route loss and disable end or invalidate cues. Stalled field updates are handled through heartbeat/watchdog state so an old sound does not persist indefinitely; follow each owner before moving SDL access across threads. A Stop request touching atomics is not permission to mutate all game-thread track state from a watchdog.

NavCommon supplies the single relative bearing to words, steering and pan. AudioClips maps entity/arrival cue identities to embedded resources. AudioEngine's beacon stream retriggers rather than overlaps itself; arrival uses an altered playback rate. Native target position refresh differs from static field leg corners. Do not conflate these two tracking lifetimes.

## Entity soundscape

Soundscape's master is Off by default. When enabled, EntityList gathers audible types within 20 shared steps; ten category switches/volumes narrow the master without destroying stored choices. Traps have no authored sound and remain silent; All is only a filter category. This is a radius design, not nearest-N selection.

Tracks retain entity identity/type/clip and a per-category slot, giving stable pitch and period while nearby. Slot 0 is unshifted, then +5%, -5%, +10%, -10% up to ±30%; later slots share pitch extremes and differ by period. Base repeat spacing is 1,000 ms plus 100 ms per slot, floored by the clip's pitch-adjusted duration plus a 200 ms gap before adding the slot spacing. Initial phases are staggered by 70 ms over 16 positions. This prevents one entity's long/low-pitched clip retriggering over itself.

Membership refresh is 200 ms (five times a second; an existing “four times” comment is wrong). A lost/out-of-range track retains identity for a 1,500 ms grace but stays silent out of range; this reduces border/streaming pitch churn. Each ping resolves its current direction. Source bounds are 96 tracked entries and four new starts per field frame. These are real safety/overload limits, not a promise of unlimited scene capacity. If gathering clips, it logs the loss; delayed starts are deferred rather than silently calling every dropped entity unreachable.

## Audio backend and spatial contract

AudioEngine decodes embedded clips at initialization, owns a beacon channel and 16 soundscape streams bound to one SDL playback device. The soundscape chooses the least queued voice; saturation can cut an existing cue. SDL mixes its streams, while the mod still interleaves/spatializes each submitted clip on the caller (normally field) thread. Failed initialization sets Available false and playback functions quietly no-op; dependency-load failure before DLL initialization is a separate installation issue.

Current Render applies stereo left/right gains using pan, distance gain, rear attenuation/low-pass and rear pitch drop. Constants in audio_engine.cpp include behind gain 0.55 and pitch drop 0.20 ramped across 15 degrees past abeam. Thus directly behind can be distinguished from directly ahead, which pure stereo pan alone cannot do. Pitch also carries soundscape identity/arrival information, so future changes must consider cue ambiguity rather than globally replacing one rate.

HRTF processing is not implemented or packaged. There are no complete independent global Speech enabled/Sounds enabled/HRTF controls. F06 must preserve stereo/rear-180-degree pitch fallback, provide HRTF for every mod-owned sound, independent settings, correct orientation and required DLL/library/data distribution. Keep per-feature toggles/volumes and approved defaults; do not silently switch existing defaults during a documentation pass.

Embedded-resource declarations are beacon_assets.rc/.h and AudioClips; verify third-party sound provenance/licensing before release. The new source inventory excludes raw assets and is not an asset-license audit. Missing audio must remain distinguishable from no route/no target in diagnostics.

## Extension, bounds and acceptance

Adding a type requires clip/resource attribution, AudioClips identity, Soundscape::CategorySound, paired kind settings, phrase labels and documented cue meaning together. Reuse AudioEngine spatial rendering. Keep stopping one channel from silencing the other, retain master/category persistence and reset track generations on map change.

Measure collection, pending-track age, per-frame starts/conversion, stream queue duration, actual usable/audible onset and crowded-scene tail cost. A four-start valve/SDL mixing does not certify total field-callback performance. Test front/back/left/right, camera rotation, arrival, route/target independence, master/category off mid-cue, device loss, 96-entry clipping and field stalls. No audio listening, runtime timing or new device test occurred in this pass.
