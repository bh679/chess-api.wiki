[[Home]] · [[Features]] · Active Games & Pending Challenges

# Feature: Active Games & Pending Challenges

**Status:** Implemented | **Module:** `rooms.js`, `ws.js` | **Category:** Real-time Communication

## Overview

Adds server-side support for tracking and managing active games and pending challenges per session. Players can query their active rooms via REST or WebSocket, cancel pending challenges, and reconnect across multiple tabs without losing their room state. A 30-minute grace period prevents premature cleanup of waiting rooms when a player temporarily disconnects.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/chess/rooms/active?sessionId=xxx` | Returns all rooms where the given session is a participant (pending and in-progress) |

## WebSocket Messages

### Client to Server

| Message Type | Payload | Description |
|-------------|---------|-------------|
| `list_rooms` | `{ sessionId }` | Request list of rooms where this session is a participant |
| `cancel_room` | `{ roomCode, sessionId }` | Cancel a waiting room owned by this session |

### Server to Client

| Message Type | Payload | Description |
|-------------|---------|-------------|
| `rooms_list` | `{ rooms: [...] }` | Response to `list_rooms` with array of active room objects |
| `room_cancelled` | `{ roomCode }` | Confirmation that a room was successfully cancelled |

## Technical Details

### File: `rooms.js`

- `listRoomsForSession(sessionId)` — returns all rooms where the given session ID is a participant (either as creator or opponent), including both pending (waiting) and in-progress rooms
- `cancelRoom(roomCode, sessionId)` — cancels a waiting room if it is owned by the requesting session; returns an error if the room is not found or the session is not the owner
- 30-minute grace period for waiting rooms — rooms are no longer immediately cleaned up when the creator disconnects; instead, they persist for 30 minutes to allow reconnection

### File: `ws.js`

- Multi-tab connection tracking per session ID — multiple WebSocket connections from the same session are tracked, so closing one tab does not terminate the session if another tab remains open
- `list_rooms` handler — processes incoming `list_rooms` messages and responds with the session's active rooms
- `cancel_room` handler — processes incoming `cancel_room` messages and removes the specified waiting room
- Auto-send rooms list on WebSocket auth — when a client authenticates (sends its session ID), the server automatically responds with the list of active rooms for that session

### File: `routes/rooms.js`

- `GET /api/chess/rooms/active` — REST endpoint that accepts a `sessionId` query parameter and returns the list of rooms associated with that session by delegating to `listRoomsForSession()`

### File: `index.js`

- Registers the new rooms REST route and integrates the updated WebSocket handlers

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| Room grace period | 30 minutes | How long a waiting room persists after the creator disconnects |

## Integration

- **[[Feature: Live Multiplayer]]** — extends the existing room management system with per-session room listing and cancellation
- **Chess client** — the client uses session ID persistence via `localStorage` and the new `list_rooms` / `cancel_room` messages to render the "YOUR ACTIVE ROOMS" panel (see [[Chess Wiki|https://github.com/bh679/chess-client/wiki/Feature:-Active-Games-&-Pending-Challenges]])
