[[Home]] · [[Features]] · Reconnect Move Replay Fix

# Feature: Reconnect Move Replay Fix

**Status:** Implemented | **Module:** `rooms.js` | **Category:** Real-time Communication

## Overview

Fixed a bug where players reconnecting to an active multiplayer game received "Error: Invalid move: d4" and could not resume the game. The server now stores the starting FEN for each room and sends it in the reconnect payload, allowing the client to replay move history correctly.

## Technical Details

### File: `rooms.js`

| Change | Description |
|--------|-------------|
| `startingFen` field on room object | Stores the Chess960 starting FEN (or `null` for standard chess) when the room is created |
| `startingFen` in reconnect payload | Included in the WebSocket `reconnect` message sent to reconnecting players |

**Root cause of the bug:** The reconnect payload contained `fen` (the current board state after all moves) and `moves` (the full move history). The client loaded the current FEN into the chess instance, then tried to replay all moves on top of the already-advanced board — causing chess.js to throw `Error: Invalid move` on the first move.

**Fix:** The server now also sends `startingFen` (the FEN at game start). The client initialises the board from this starting position before replaying moves.

## Integration

- Client (`chess-client/js/app.js`) reads `payload.startingFen` in `onReconnect` to initialise the chess instance before replaying moves
- For standard games: `startingFen` is `null` — client uses the default starting position
- For Chess960 games: `startingFen` is the randomized back-rank FEN

## Related

- [[Feature: Multiplayer Reconnection]]
- [[Feature: Chess960 Multiplayer]]
