---
name: multiplayer-skill
description: Build or debug real-time multiplayer in Spacesheep Worker spaces. Use for room joins, independent player movement, shared interactions, late joins, reconnects and host changes across clients.
license: MIT
---
# Spacesheep multiplayer

Start with one interaction. Decide who may change it, who must see it and whether it survives the last player leaving. Keep local input independent of network round trips.

## Connect a match

A random room per visit separates people who open the same link. Default plain links to one stable shared room per space. Reserve `?room=` for explicit private matches. Validate access independently of the selector.

An embedded frame can change its URL while the address bar stays unchanged. Build Invite from the canonical public page URL supplied by the host, preserving the space path. Set the private selector there when needed. Read the room from the game query. In a frame, use the referrer as the invite base only if it includes the full expected page path on a trusted origin. Fall back to the configured public URL if it is empty or origin-only. Show a copyable link and verify that reopening it in another browser joins the intended room. Check that the host forwards the selector to the game.

Check that the page's visibility supports rooms before deploying: Spacesheep doesn't run multiplayer on a Public page. The page's owner chooses where it goes; don't change an existing page's access without them. Once deployed, verify two authorized clients join on the deployed URL.

Check that the deployed worker has ROOM and SPACE_ID. In the existing fetch handler, route the WebSocket upgrade before static files. Authorize the viewer for the match and derive a canonical matchId before forwarding. Use the same key for every player in that match.

```js
if (url.pathname.endsWith("/api/ws")) {
  if (request.headers.get("Upgrade")?.toLowerCase() !== "websocket")
    return new Response("WebSocket only", {status: 426})
  const id = env.ROOM.idFromName(env.SPACE_ID + "/" + matchId)
  return env.ROOM.get(id).fetch(request)
}
```

Resolve api/ws relative to the deployed space root, preserving any path prefix. Switch HTTPS to WSS or HTTP to WS. Include the match selector expected by the worker. Keep the relay's server broadcast POST private.

Check asset delivery on the deployed Worker. A worker.js-only deployment can return 404 for adjacent models and lightmaps. When using a linked tar archive, pack the assets with an offset index and serve the requested byte ranges. Check a 206 response, Content-Range and a decoded model. Track link expiry and repack with a fresh link before expiry.

## Interpret the relay

- Wait for JSON `{sys:"welcome",id,host,peers}`. Seed the roster from peers. Track join and leave by id. The oldest connection starts as host. Follow `{sys:"host",id}` on handoff.
- Broadcast a JSON text payload. Others receive `{from,data}`. Apply local movement immediately because the sender receives no broadcast echo. Reserve top-level `to` for direct messages such as `{to:host,data:{kind:"sync"}}`.
- Use the envelope sender for connection identity. Validate message kinds, finite coordinates, bounds and sequence numbers per connection. A peer host suits trusted cooperative play. Have a trusted worker arbitrate contested actions and verify permissions before committing durable changes.
- Send the latest pose at a measured cadence, including a final stop. Coalesce obsolete poses under pressure. Smooth only remote poses and reset on teleports. Keep discrete actions separate so dropping a pose cannot lose an interaction.

Test the send rate at low and uneven frame rates. For a frame-driven sender, advance the deadline from the previous deadline. Resetting it from the current frame loses fractional time. After a stall, send one fresh pose and skip expired slots. With a monotonic clock and a positive period in the same units, use this pattern while moving.

```js
if (now >= next) {
  sendLatestPose()
  next += (1 + Math.floor((now - next) / period)) * period
}
```

Send the final stop even if the next regular slot is pending.

Regression check for a 15 Hz sender over ten seconds of motion at 19, 24, 30, 60 and 144 fps. Expect 150 ±1 sends before the stop. The old reset yielded only 95 at 19 fps. Base idle keepalives on the last successful send.

## Render remote players

- An unlit avatar can glow across a dark scene. Use scene lighting, fog and depth testing. Check near and far with both torches off, then light the remote torch. Its beam should be visible farther away than the body.
- Adding a light on join can trigger shader compilation. For two players, allocate the remote light at load with zero intensity. Update its pose and intensity in place. Zero it on leave. Inspect first join and rejoin for frame spikes.
- Distant labels give positions away. Start with one tunable name range of 5 m. Check just inside and outside the cutoff and behind a wall.

## Measure two-player frame time

Photo mode can silently disable networking. Keep solo captures reproducible and provide an explicit override such as `?photo=1&duo=1`. Confirm a second player appears in a still from the measured build and pose before collecting timings. Discard solo runs mislabeled as multiplayer.

A second rendering tab competes for the same GPU. For timing, run one renderer and a pose-only socket client such as `ghost.mjs` in the same room. Verify fresh peer updates throughout. Alternate solo and paired runs with identical camera, scene, resolution and warm-up. Report p99 frame time for each and the difference. Use two real clients separately for gameplay checks.

## Recover current state

For a cooperative room, ask the current host for a versioned snapshot on welcome unless self is host. Have existing peers announce their own latest pose to newcomers. Buffer changes during sync, discard revisions covered by the snapshot and request another snapshot on a gap. If the host leaves mid-sync, retry against its successor. A new host lacking state should recover from a known checkpoint or explicitly reset the match.

Persist changes that must outlive the room in match-scoped storage. For example, commit a gate's desired state once per action ID against its expected revision. Broadcast the committed revision. Reload on rejoin and reconcile missed notifications. A relay alone supplies no history.

On close, clear stale peers, cancel old callbacks and reconnect with bounded backoff. Expect a fresh connection ID. Repeat synchronization before accepting shared actions.

## Prove it

Two browser processes sharing a GPU can lose their WebGL contexts. For local functional checks use two windows in one browser with distinct connections. Confirm both render while moving. At roughly 1 fps, SwiftShader can exercise room membership, gates and host transfer. Use a hardware GPU for live pose rates and walking tests.

Use independent clients A and B in one match and C in another. Verify both directions of motion and stopping, independent controls and zero cross-room updates. Join B after A changes an object. Disconnect A during sync and check host recovery. Reconnect A and verify one avatar. Race two changes against one revision and verify agreement. Empty and reopen the room to check the chosen persistence policy.

Report build, clients, observed latency or stalls, last agreed revision and any untested cases. Distinguish local simulation from a deployed relay test.

## Reproduce a remote flashlight failure

Run tests from the current checkout, never a copy in /tmp (a stale copy gave false results), and record the served build. Open the plain URL twice to test the default room (for example, `station`). Confirm that debug, photo and scripted walk modes reach the multiplayer startup path with the explicit opt-in. Assert that the peer exists, its pose changes and its torch switch reaches the observer. At software-renderer speeds around 1 fps, walking, pose rate and torch-switch checks fail for speed alone: run the pass/fail suite on a hardware GPU.

Use a pose-only peer to hold the light in clear view. On the target GPU, capture identical frames while disabling the remote light, beam volume and glare separately (for example, `?rlight=0`, `?rbeam=0`, `?rglare=0`). A finite-value check alone missed a black disc visible end-on on RTX. Compare signed brightness changes against the beam-off frame. Keep the camera outside walls and include a side view that proves the beam renders.

For a cone test use the angle between the normalized beam axis and the normalized vector from source to camera. Recompute it after moving either endpoint. Clamp the dot product before acos and handle a coincident camera. Sweep through the inner and outer angles in both directions. Fade the volume when looking into the beam and let glare carry the head-on highlight. Check for a dark disc, grey wash or abrupt transition. For the station, an unshadowed remote light around one third of local intensity was a starting point. Check for spill through walls.

Before deployment compare the candidate against the live build over at least three alternating pairs with the same workload. Report median per-run p99 against the chosen budget (under 16.7 ms for this 60 Hz target). Record a regression case for every confirmed failure, including the original trigger, fix and hardware retest.
