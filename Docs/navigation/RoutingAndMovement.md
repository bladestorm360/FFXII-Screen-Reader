# Routing, reachability, directions and autowalk

Reviewed 2026-10-20 against `bc97ba7`. N04/N05 existing scope complete; N06/N07 in progress (~80%) because known routing/mount failures remain. F01/F02/F04 not started. [NavigationAudit.md](../NavigationAudit.md) is the required deep-audit/replacement design; [VoiceAndMounts.md](../VoiceAndMounts.md) owns mounted native investigation. No algorithm/refactor changes were made.

## Current architecture: computed routes, live data

The shipped mod has **no offline baked navigation package**. It computes routes with custom A* over the game's live SQEX walkmesh, native effective material flags and collision/body checks, then creates/repairs a corridor/polyline and validates legs. Native map data existing on disk is not the proposed mod-owned baked map architecture. PathPlanner's header still describes a retired lazily sampled grid; current PathSearch/NavMesh implementations and the audit are authoritative.

NavCommands → EntityList/RouteQuery capture the selected target, its transition group or interaction reach/band and map epoch → PathPlanner::Request posts one replaceable request with sequence identity. PathPlanner::OnGameFrame drains it on the game thread after IsFieldNavSafe, using settled prior-frame state before the original field tick. Unsafe field requests wait up to a wall-clock deadline (1,500 ms), then fail. Posted work is not background computation. Holding request state under a mutex and the synchronous search/validation cost remain F04 concerns.

| Source responsibility | Current role / decision |
| --- | --- |
| player_state, nav_hooks, bullet_query | Resolve controlled field actor/camera, capture native world at +0x60, enforce map/field lifetime and native query affinity. |
| map_query, nav_mesh, nav_footprint, nav_reach | Walkmesh polygons/adjacency/material overlays, body dimensions and connectivity; different queries have different height/ground meanings. |
| route_query, path_surface_goal | Build interaction or map-jump-surface goal; stop where interaction is actually possible, not necessarily at object center. |
| path_search, path_danger, map_route_rules | A* topology/costs and explicitly scoped mechanism rules. Static class-refused terrain is often priced; script-closed floors are cut; map-specific terrain refusal remains table-driven. |
| path_corridor, path_funnel, path_march | Corridor/portal traversal and smoothing while preserving native layer/topology semantics. A shortcut that changes floors is not a valid simplification. |
| path_validate, path_repair | Native body/leg checks and recovery attempts. Geometry-looking success is insufficient if the body cannot traverse it. |
| route_keep, nav_blocked | Preserve objective/recovery facts and physical failed-passage evidence; avoid repeatedly claiming the same false shortcut works. |
| path_directions, nav_common | Convert validated polyline to actionable spoken legs in shared units/reference frame. |

Current explicit search limits include four attempts, 40,000 total expansions and 1,600 probes; NavMesh enumeration has a 20,000-polygon ceiling. These are safety/work limits, **not proof of acceptable per-frame cost**. A count-bounded synchronous search can still stall a frame. Header claims that budgets guarantee no stall are unverified/stale. Record partial/frontier/budget outcomes honestly; do not substitute direct-line travel for a failed route. Slash remains the explicit direct description operation.

## Interaction, filters and generation

RouteQuery uses native vertical interaction bands and horizontal reach for objects; missing band/reach falls back to the target polygon. Transition groups represent a whole surface, including an “At the exit” condition. A routing failure that could not place the player is not evidence the target itself is unreachable.

ReachGate compares raw versus effective movement-class refusal to detect floors a script has closed. The route cuts those floors regardless of the optional Unreachable filter. The filter only hides targets after an explicit requested route reports NoPath/Frontier about that target. Its world identity includes map epoch, override-table contents and native reachable component; changing a bridge/door/lift can invalidate the old verdict. Enemies are not hidden by this rule. The revoked background reachability searches must not be restored on the game thread.

Teardown invalidates Bullet world and increments epoch before native objects are freed. Pending request/route/objective consumers discard old generations. The route beacon's objective is stored separately from the latest P target request: combat directions must not silently redirect an existing route to an enemy. Silent off-route replanning refreshes the same objective and does not volunteer a new route utterance.

## Coordinate and steering contract

World ground plane is X/Z with Y up; native north is -Z and east +X. NavCommon owns bearing, units/steps and relative octant math. The shipped spoken compass words are camera-relative: North means forward, East right, South behind. Camera reference uses current valid camera, last valid camera, then actor facing. This deliberate fallback avoids a fabricated zero heading. Camera movement can change direction words; the player explicitly accepted this to match camera-relative movement.

AudioBeacon publishes the current validated leg snapshot. AutoWalk consumes that snapshot directly, using the same relative octant as speech/audio; it has no independent route planner. With default-off Auto-walk enabled, a requested backslash route arms engagement only if a real route seeds the beacon. Device-poll injection ORs at most two W/A/S/D bits after the physical keyboard has been observed. It does not call gambit movement or directly reposition an actor.

Physical movement input wins immediately. Focus/menu/combat/route loss, map change, stale field heartbeat, excessive field gap and no progress stop steering. The published input mask expires at about 250 ms; field-gap handling uses 600 ms and no-progress handling 15 seconds. Expiry is passive if the game stops calling field code. Preserve exact cancellation semantics in auto_walk.cpp and dinput8_proxy.cpp; outdated “only input writer” comments do not cover later menu/controller ownership.

## Mount fix and baked-map replacement

The tester specifically reported mounted autowalk failure. Native chocobo state changes the controlled actor/rider relationship and movement class (foot 0, mounted 5). PartyMovementClass currently caches for 250 ms without an actor key, and the field-safe gate includes a slot-0 leader requirement. The offline unchanged-production fixture demonstrates cache retention and conditional rejection; it does not prove the actual gameplay cause. Input may reach the wrong control context, geometry may be rejected for the wrong class, or both may contribute.

F02 should verify actual controlled mount/actor, class freshness, native input acceptance and safe handback. Chocobos are the first scope; don't claim other vehicles exist or work without evidence. Native game-side pathing/movement is an optional investigation only if it improves correctness/efficiency over input simulation and fits safe ownership. The current code does not use gambit movement. [VoiceAndMounts.md](../VoiceAndMounts.md) preserves function/build/archive locators and unresolved facts.

F01 is the selected priority: replace the live search/repair architecture with baked layered maps. Routing can still compute a path over baked data; the distinction is authoritative offline topology/clearance/height and runtime state overlays. Extract real native semantics, preserve sources outside Git, prove coverage and dynamic doors/floatweed/mount rules, then compare known failures against deterministic fixtures. Baked maps alone cannot create an absent objective or ignore a shrine prerequisite. The Exodus case is required acceptance, not a proven diagnosis.

## Verification and safe extension

Before modifying, read Lessons routing tags for navigation/geometry/input, NavigationAudit and the native registry corrections. Audit floor/layer selection, coordinate transforms, collision masks/self exclusion, blocker meaning, agent clearance, slopes/steps, directed seams and actual native movement rather than tuning penalties until a case passes. Preserve known working maps and user input priority.

Required evidence includes baked connectivity/layer fixtures, native-query semantic checks, dynamic state changes, impossible destinations, stale cancellation, a foot route and mounted route, bridge crossing, collision stalls and full end-to-end response/callback costs. The existing core tests do not test routing. October 15 offline archives are useful partial evidence, not gameplay confirmation or a completed deep audit. No runtime launch/control was performed in this pass.
