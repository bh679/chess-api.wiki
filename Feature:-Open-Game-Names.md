[[Home]] · [[Features]] · Open Game Names

# Feature: Open Game Names

**Status:** Implemented | **Module:** `rooms.js`, `ws.js` | **Category:** Multiplayer / Public Rooms

## Overview

When a host changes their name while their public room is waiting, the server now persists the name to the room's in-memory record and broadcasts an updated `public_rooms_list` to all connected clients. The `listPublicRooms()` response also now includes `camMode` so clients can display the camera mode in open game labels.

## Technical Details

### File: `rooms.js`

New exported function:

```js
function updatePlayerName(sessionId, name) {
  const roomId = sessionRooms.get(sessionId);
  if (!roomId) return { updated: false };
  const room = rooms.get(roomId);
  if (!room) return { updated: false };
  const side = getPlayerSide(room, sessionId);
  if (!side) return { updated: false };
  const player = getPlayerBySide(room, side);
  player.name = name || '';
  const isPublicWaiting = room.isPublic && room.status === 'waiting';
  return { updated: true, isPublicWaiting };
}
```

`listPublicRooms()` now includes `camMode`:

```js
result.push({
  roomId: room.id,
  timeControl: room.timeControl,
  chess960: room.chess960,
  hostName: room.white.name,
  camMode: room.camMode,
  createdAt: room.createdAt,
});
```

### File: `ws.js`

The `name_change` WebSocket handler now:
1. Calls `rooms.updatePlayerName()` to persist the new name to the room record
2. Still relays the `name_change` message to the opponent (existing behaviour)
3. If the room is public and waiting, broadcasts updated `public_rooms_list` to all connected clients

```js
case 'name_change': {
  const nameResult = rooms.updatePlayerName(sessionId, payload?.name);
  rooms.relaySignaling(sessionId, 'name_change', { name: payload?.name });
  if (nameResult.isPublicWaiting) {
    for (const [clientWs, clientSessionId] of connections) {
      send(clientWs, 'public_rooms_list', { rooms: rooms.listPublicRooms(clientSessionId) });
    }
  }
  break;
}
```

## Related Features

- [[Feature: Public Rooms]] — hosts make rooms discoverable; this feature improves room data accuracy
