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

On authentication, the server checks whether the session has an existing room (via `rooms.getRoomForSession(sessionId)`). If a room exists and is in `playing` or `waiting` status, it attempts to rejoin via `rooms.joinRoom()`. The `auth_ok` response includes `inRoom: true/false` and the `roomId` if applicable.

The `ping` message handler echoes back a `pong` with the same timestamp, allowing the client to measure round-trip time and detect stale connections.

## Configuration

No new environment variables or configuration options.

## Integration

- **Client `multiplayer.js`** — reads `auth_ok.inRoom` to determine reconnection success; sends `ping` every 15 seconds for keepalive.
- **`rooms.js`** — existing `attemptReconnect()` and `getRoomForSession()` functions handle the server-side room state restoration.
