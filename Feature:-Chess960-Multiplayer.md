[[Home]] · [[Features]] · Chess960 Multiplayer

# Feature: Chess960 Multiplayer

**Status:** Implemented | **Module:** `ws.js`, `rooms.js`, `matchmaking.js` | **Category:** Multiplayer

## Overview

Adds Chess960 (Fischer Random Chess) support to online and friend multiplayer games. The server generates a randomized starting position and sends the same FEN to both players, ensuring consistent board state. Matchmaking only pairs players with the same chess960 preference.

## API Endpoints

No new REST endpoints. Changes are WebSocket-only.

## WebSocket Messages

| Message | Direction | Chess960 Field |
|---------|-----------|---------------|
| `create_room` | Client → Server | `payload.chess960` (boolean) |
| `quick_match` | Client → Server | `payload.chess960` (boolean) |
| `game_start` | Server → Client | `payload.chess960` (boolean) |
| `rematch_start` | Server → Client | `payload.chess960` (boolean) |
| `reconnect` | Server → Client | `payload.chess960` (boolean) |

## Technical Details

### File: `rooms.js`

| Function | Purpose |
|----------|---------|
| `generateChess960FEN()` | Fisher-Yates shuffle with validation: bishops on opposite colors, king between rooks |
| `createRoom(ws, sessionId, name, timeControl, videoEnabled, chess960)` | Stores `chess960` on room, generates 960 FEN if enabled |

Room object includes `chess960: boolean`. On rematch, a new 960 FEN is generated if chess960 is enabled.

### File: `matchmaking.js`

Players in the queue include a `chess960` preference. The `findMatch()` function matches players with identical video AND chess960 preferences using `preferencesMatch()`.

### File: `ws.js`

Routes `payload?.chess960` from `create_room` and `quick_match` messages to `rooms.createRoom` and `matchmaking.joinQueue`.

## Integration

- **chess-client** — sends `chess960` flag in WebSocket messages, uses server-provided FEN without regenerating
- **chess.js** — server creates `new Chess(fen)` with the 960 FEN for move validation
