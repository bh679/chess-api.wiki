[[Home]] · [[Features]] · Multiplayer Reconnection

# Feature: Multiplayer Reconnection

**Status:** Implemented | **Module:** `ws.js` | **Category:** Real-time Communication

## Overview

Server-side enhancements for reliable multiplayer reconnection. The `auth_ok` response now includes room membership status so clients can distinguish between a fresh connection and a reconnection into an active game. An application-level heartbeat keeps connections alive through proxies and load balancers.

## API Endpoints

No new REST endpoints. Changes are WebSocket-only.

## WebSocket Messages

| Direction | Type | Payload Change |
|-----------|------|---------------|
| Server → Client | `auth_ok` | Now includes `{ inRoom: boolean, roomId: string\|null }` |
| Client → Server | `ping` | `{ ts: number }` — application-level heartbeat |
| Server → Client | `pong` | `{ ts: number }` — echoes the timestamp back |

## Technical Details

### File: `ws.js`

On authentication, the server checks whether the session has an existing room. It first tries `rooms.getRoomForSession(sessionId)` (O(1) map lookup). If that returns null, it falls back to `rooms.findRoomBySession(sessionId)` which scans all active rooms. This fallback handles edge cases where the `sessionRooms` mapping is transiently lost (e.g., WS lifecycle event ordering on mobile Safari). If a room is found and is in `playing` or `waiting` status, it rejoins via `rooms.joinRoom()`. The `auth_ok` response includes `inRoom: true/false` and the `roomId`.

The `ping` message handler echoes back a `pong` with the same timestamp, allowing the client to measure round-trip time and detect stale connections.

### File: `rooms.js`

**`findRoomBySession(sessionId)`** — fallback room lookup that iterates all active rooms checking `room.white?.sessionId` and `room.black?.sessionId`. Also restores the `sessionRooms` mapping when found, preventing future lookup failures.

**`attemptReconnect()`** — also calls `sessionRooms.set(sessionId, room.id)` as a defensive restore after reconnecting a player, ensuring subsequent move validation works correctly.

## Resilience Against sessionRooms Loss

The `sessionRooms` Map is the primary session→room index. In rare cases (observed in Game 630: iPhone Safari WS dropout for 1.1s), this mapping may be missing despite the room still being active. The fix adds two layers of resilience:

1. **Fallback scan** (`findRoomBySession`) — guarantees the player is found even if the fast lookup fails
2. **Defensive restore** — `sessionRooms.set()` in both `findRoomBySession` and `attemptReconnect` repairs the mapping for future use

## Configuration

No new environment variables or configuration options.

## Integration

- **Client `multiplayer.js`** — reads `auth_ok.inRoom` to determine reconnection success; sends `ping` every 15 seconds for keepalive.
- **Client `app.js`** — when `inRoom: false` during an active game, tries `mp.joinRoom(mp.roomId)` as a last resort before showing "connection lost".
- **`rooms.js`** — `attemptReconnect()`, `getRoomForSession()`, and `findRoomBySession()` functions handle server-side room state restoration.
