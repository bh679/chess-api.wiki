[[Home]] · [[Features]] · Pre-Game Settings Lobby

# Feature: Pre-Game Settings Lobby

**Status:** Implemented | **Module:** `rooms.js`, `ws.js` | **Category:** Real-time Communication

## Overview

Adds a lobby phase to the Friends (room code) game lifecycle. After the second player joins, the room enters the `lobby` state instead of starting immediately. Both players can change game settings; the game starts only when both send `player_ready`. Settings are applied immediately and broadcast to both clients with no approval round-trip.

## Room Lifecycle

```
waiting  →  lobby  →  playing  →  finished
```

| State | Description |
|-------|-------------|
| `waiting` | Creator joined, awaiting opponent |
| `lobby` | Both players connected; negotiating settings |
| `playing` | Both ready; game clocks running |
| `finished` | Game ended |

## WebSocket Messages

| Message | Direction | Payload | Description |
|---------|-----------|---------|-------------|
| `setting_change` | client → server | `{ field, value }` | Request a setting change |
| `setting_changed` | server → both | `{ field, value, settings }` | Confirm and broadcast change; resets ready state |
| `player_ready` | client → server | `{ ready: bool }` | Set player's ready flag |
| `ready_state` | server → both | `{ white: {ready}, black: {ready} }` | Broadcast current ready state |
| `game_start` | server → both | game config | Both players ready; game begins |

## Technical Details

### `rooms.js`

| Function | Purpose |
|----------|---------|
| `handleSettingChange(room, color, payload)` | Validates and applies the setting to `room.settings`, resets `room.ready = {w:false, b:false}`, broadcasts `setting_changed` to both players |
| `handlePlayerReady(room, color, payload)` | Sets `room.ready[color]`, broadcasts `ready_state`; if both ready calls `startGameFromLobby` |
| `startGameFromLobby(room)` | Reads `room.settings` (TC, Chess960, colorSwap), builds clock times (supports odds TC via `whiteMinutes`/`blackMinutes`), emits `game_start` to both players |
| `parseTimeControl(tcString)` | Parses `"W+inc"` or `"W/B+inc"` into `{ whiteMinutes, blackMinutes, increment }` |

### Supported Settings

| Field | Values | Notes |
|-------|--------|-------|
| `timeControl` | `"5+0"`, `"10/5+3"`, `"none"`, etc. | Symmetric or odds format |
| `chess960` | `true` / `false` | Randomises back rank if true |
| `colorSwap` | `"swap"` | Flips creator's color; toggle on each call |

### `ws.js`

Routes new socket message types to `rooms.js` handlers:
- `setting_change` → `handleSettingChange`
- `player_ready` → `handlePlayerReady`

## Database Schema

No schema changes — the lobby is entirely in-memory room state (`room.settings`, `room.ready`). The game is written to the database only after `startGameFromLobby` fires.

## Integration

- **Client** (`js/multiplayer-ui.js`, `js/app.js`) — renders lobby view, sends `setting_change` and `player_ready` messages, handles `setting_changed` and `ready_state` events
- Pairs with **[[Feature: Live Multiplayer]]** — extends the existing room and WebSocket infrastructure without modifying the core game-play path
