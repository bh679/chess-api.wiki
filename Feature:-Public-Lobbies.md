[[Home]] · [[Features]] · Public Lobbies

# Feature: Public Lobbies

**Status:** Implemented | **Module:** `rooms.js`, `ws.js` | **Category:** Real-time Communication

## Overview

Server-side support for public lobby discovery. Room creators can toggle their waiting room's visibility. Other players can request a list of all public waiting rooms to join without needing a room code.

## WebSocket Messages

| Direction | Type | Payload | Description |
|-----------|------|---------|-------------|
| Client → Server | `set_public` | `{ isPublic: boolean }` | Toggle room visibility |
| Server → Client | `public_set` | `{ isPublic: boolean }` | Confirmation of visibility change |
| Client → Server | `list_public_rooms` | `{}` | Request public room list |
| Server → Client | `public_rooms_list` | `{ rooms: Room[] }` | Array of public waiting rooms |

### Public Room Object

```json
{
  "roomId": "abc123",
  "timeControl": "5+0",
  "chess960": false,
  "hostName": "Player",
  "createdAt": "2026-03-13T..."
}
```

## Technical Details

### File: `rooms.js`

- `isPublic: false` field added to room objects in `createRoom()`
- `setPublicRoom(sessionId, isPublic)` — validates that the caller is the room creator and the room is in `waiting` status; sets the `isPublic` flag
- `listPublicRooms(excludeSessionId)` — iterates all rooms, returns waiting rooms where `isPublic === true`, excluding the requester's own room

### File: `ws.js`

Two new message handlers in the WebSocket switch:
- `set_public` — calls `rooms.setPublicRoom()`, sends `public_set` or `error` response
- `list_public_rooms` — calls `rooms.listPublicRooms()`, sends `public_rooms_list` response

## Configuration

No environment variables or database changes required. Public visibility is stored in-memory on the room object and resets when the room is destroyed.

## Integration

- **rooms.js** — room state management (isPublic field)
- **ws.js** — message routing for the two new WebSocket message types
- **chess-client** — `multiplayer.js` sends the messages; `multiplayer-ui.js` and `new-game-menu.js` handle the UI
