[[Home]] · [[Features]] · Rematch Fix

# Feature: Rematch Fix

**Status:** Implemented | **Module:** `rooms.js` | **Category:** Room Management

## Overview

`handleRematchResponse()` now creates a brand-new room for each rematch instead of resetting the existing room in place. This gives a clean slate with a new room ID, prevents state leaks between games, and pairs with a client-side fix that resets the rematch button text on every game-over.

## API Endpoints

No new endpoints. This changes the behaviour of the `rematch_respond` WebSocket message handler.

## Database Schema

No schema changes. A new game record is created in `games` (same as before) using the new room ID.

## Technical Details

### File: `rooms.js` — `handleRematchResponse()`

Previous approach: reset existing room fields in-place (same `roomId` for both games).

New approach:

| Step | Code |
|------|------|
| Clear cleanup timer | `clearTimeout(room.cleanupTimer)` |
| Generate new ID | `newRoom.id = generateRoomCode()` |
| Swap colors | oldBlack → white, oldWhite → black |
| Copy settings | `timeControl`, `chess960`, `camMode`, `videoEnabled`, `creatorSessionId`, `colorPreference` |
| Fresh chess instance | `new Chess()` or `new Chess(chess960FEN)` |
| Recalculate clocks | From `parseTimeControl(room.timeControl)` |
| Register new room | `rooms.set(newRoom.id, newRoom)` |
| Update session mapping | `sessionRooms.set(sessionId, newRoom.id)` for both players |
| Delete old room | `rooms.delete(room.id)` |
| Create DB record | `createGame({ ... })` with new room ID |
| Notify clients | `send(ws, 'rematch_start', { roomId: newRoom.id, ... })` |

### Client-side bug (fixed in chess-client)

`showRematchControls()` in `multiplayer-ui.js` was not resetting `rematchOfferBtn.textContent`. If Player B accepted a rematch (button → "Accept"), after the next game the button still read "Accept". Clicking it sent `rematch_respond {accept: true}` with no pending offer, which previously caused the server to start a new game unilaterally.

## Configuration

No configuration changes.

## Integration

- **Client (`multiplayer.js`)** — already updates `this.roomId` when it receives `rematch_start`, so the new-room approach required no client changes for the room ID handling
- **Client (`multiplayer-ui.js`)** — companion fix: `showRematchControls()` now resets button text to "Rematch"
- **`rooms.js` helpers used:** `generateRoomCode()`, `parseTimeControl()`, `generateChess960FEN()`, `createGame()`
