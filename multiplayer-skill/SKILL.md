---
name: multiplayer-skill
description: Build or debug real-time multiplayer in Spacesheep Worker spaces. Use for room joins, independent player movement, shared interactions, late joins, reconnects and host changes across clients.
---
# Spacesheep multiplayer

Start with one interaction. Decide who may change it, who must see it and whether it survives the last player leaving. Keep local input independent of network round trips.

## Connect a match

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

## Recover current state

For a cooperative room, ask the current host for a versioned snapshot on welcome unless self is host. Have existing peers announce their own latest pose to newcomers. Buffer changes during sync, discard revisions covered by the snapshot and request another snapshot on a gap. If the host leaves mid-sync, retry against its successor. A new host lacking state should recover from a known checkpoint or explicitly reset the match.

Persist changes that must outlive the room in match-scoped storage. For example, commit a gate's desired state once per action ID against its expected revision. Broadcast the committed revision. Reload on rejoin and reconcile missed notifications. A relay alone supplies no history.

On close, clear stale peers, cancel old callbacks and reconnect with bounded backoff. Expect a fresh connection ID. Repeat synchronization before accepting shared actions.

## Prove it

Use independent clients A and B in one match and C in another. Verify both directions of motion and stopping, independent controls and zero cross-room updates. Join B after A changes an object. Disconnect A during sync and check host recovery. Reconnect A and verify one avatar. Race two changes against one revision and verify agreement. Empty and reopen the room to check the chosen persistence policy.

Report build, clients, observed latency or stalls, last agreed revision and any untested cases. Distinguish local simulation from a deployed relay test.
