[[Home]] · [[Features]] · Name Change Relay

# Feature: Name Change Relay

**Status:** Implemented | **Module:** `ws.js` | **Category:** Real-time Communication

## Overview

Relays player name change messages between multiplayer opponents via WebSocket. When a player edits their display name during a game, the server forwards the new name to their opponent in real-time.

## WebSocket Messages

| Direction | Type | Payload | Description |
|-----------|------|---------|-------------|
| Client → Server | `name_change` | `{ name: string }` | Player changed their display name |
| Server → Client | `name_change` | `{ name: string }` | Opponent's new display name |

## Technical Details

### File: `ws.js`

The `name_change` message type is handled in the WebSocket message router (switch statement). It uses the existing `rooms.relaySignaling()` function to forward the message to the opponent — no new server functions were needed.

```
case 'name_change':
  rooms.relaySignaling(sessionId, 'name_change', { name: payload?.name });
  break;
```

## Integration

- **Client (`multiplayer.js`):** Sends `name_change` when the player edits their name; receives `name_change` to update the opponent's label
- **Rooms module (`rooms.js`):** `relaySignaling()` handles the actual WebSocket forwarding to the opponent in the same room
