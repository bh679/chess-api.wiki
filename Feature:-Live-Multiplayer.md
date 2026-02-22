[[Home]] · [[Features]] · Live Multiplayer

# Feature: Live Multiplayer

**Status:** Implemented | **Module:** `ws.js`, `rooms.js`, `matchmaking.js` | **Category:** Real-time Communication

## Overview

WebSocket server for real-time multiplayer chess. Manages game rooms, validates moves server-side, handles clocks with increment, and provides FIFO matchmaking queues. Rooms are stored in-memory with automatic cleanup.

## API Endpoints

This feature uses WebSocket messages rather than HTTP endpoints.

### WebSocket Protocol

Connect to `ws://host:port` (same port as HTTP server).

| Message Type | Direction | Payload | Description |
|-------------|-----------|---------|-------------|
| `auth` | Client → Server | `{ sessionId }` | Authenticate connection (required first message) |
| `create_room` | Client → Server | `{ timeControl, name }` | Create a private room |
| `join_room` | Client → Server | `{ roomId, name }` | Join an existing room |
| `quick_match` | Client → Server | `{ timeControl, name }` | Join matchmaking queue |
| `cancel_queue` | Client → Server | `{}` | Leave matchmaking queue |
| `move` | Client → Server | `{ san }` | Make a move (SAN notation) |
| `resign` | Client → Server | `{}` | Resign the game |
| `draw_offer` | Client → Server | `{}` | Offer a draw |
| `draw_respond` | Client → Server | `{ accept }` | Accept/decline draw |
| `rematch_offer` | Client → Server | `{}` | Offer a rematch |
| `rematch_respond` | Client → Server | `{ accept }` | Accept/decline rematch |
| `room_created` | Server → Client | `{ roomId, color }` | Room created successfully |
| `game_start` | Server → Client | `{ roomId, color, fen, opponentName, timeControl }` | Game has started |
| `move` | Server → Client | `{ san, fen, clocks }` | Opponent made a move |
| `move_ack` | Server → Client | `{ clocks }` | Your move was accepted |
| `clock_sync` | Server → Client | `{ w, b }` | Clock synchronization |
| `game_end` | Server → Client | `{ result, reason }` | Game has ended |
| `draw_offered` | Server → Client | `{}` | Opponent offered a draw |
| `draw_declined` | Server → Client | `{}` | Opponent declined draw |
| `queue_joined` | Server → Client | `{ timeControl, position }` | Joined matchmaking queue |
| `opponent_disconnected` | Server → Client | `{}` | Opponent lost connection |
| `opponent_reconnected` | Server → Client | `{}` | Opponent reconnected |
| `error` | Server → Client | `{ message }` | Error occurred |

## Database Schema

No database changes. Rooms are stored in-memory only. Game persistence is handled by the existing REST API.

## Technical Details

### File: `ws.js`

WebSocket server initialization and message routing.

| Function | Purpose |
|----------|---------|
| `initWebSocket(httpServer)` | Attach WebSocket server to existing HTTP server |

- First message must be `auth` with `sessionId`
- Auto-reconnects to existing room on auth
- 30-second keepalive ping interval
- Message routing switch for all game actions

### File: `rooms.js`

Room lifecycle management with server-authoritative game state.

| Function | Purpose |
|----------|---------|
| `createRoom(ws, sessionId, name, timeControl)` | Create a new room with 6-char code |
| `joinRoom(ws, sessionId, name, roomId)` | Join an existing room, starts game |
| `makeMove(sessionId, san)` | Validate and apply a move via chess.js |
| `handleResign(sessionId)` | Process resignation |
| `handleDrawOffer(sessionId)` | Send draw offer to opponent |
| `handleDrawResponse(sessionId, accept)` | Accept/decline draw |
| `handleRematchOffer(sessionId)` | Offer rematch (swaps colours) |
| `handleRematchResponse(sessionId, accept)` | Accept/decline rematch |
| `handleDisconnect(sessionId)` | Start 60s disconnect grace period |
| `attemptReconnect(ws, sessionId)` | Reconnect to room with full state |

Room structure:
- `chess`: Chess.js instance for server-side validation
- `clocks`: `{ w, b, increment, lastMoveAt }` — time in milliseconds
- `moves`: SAN array for state reconstruction
- 60-second disconnect grace period
- 5-minute room TTL after game ends

### File: `matchmaking.js`

FIFO matchmaking queue with "any" time control support.

| Function | Purpose |
|----------|---------|
| `joinQueue(ws, sessionId, name, timeControl)` | Add to queue or match with waiting player |
| `leaveQueue(sessionId)` | Remove from queue |

- One queue per time control (Map structure)
- "Any" TC: scans all queues for any waiting player
- Specific TC: checks own queue first, then "any" queue
- Random colour assignment on match

### File: `index.js` (modified)

Changed from `app.listen()` to `http.createServer(app)` + `server.listen()` to share the port between Express HTTP and WebSocket.

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| Port | `PORT` env var or 3000 | Shared HTTP + WebSocket port |
| Keepalive interval | 30 seconds | WebSocket ping frequency |
| Disconnect grace period | 60 seconds | Time before forfeiting disconnected player |
| Room TTL after game end | 5 minutes | Cleanup delay for finished rooms |

## Integration

- **chess-client** — connects via WebSocket, sends moves, receives game state updates
- **chess.js** — server-side move validation (same library the client uses)
- **Express HTTP server** — shares the same port via `http.createServer(app)`
