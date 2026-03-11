[[Home]] · [[Features]] · Asymmetric Time Controls

# Feature: Asymmetric Time Controls

**Status:** Implemented | **Module:** `rooms.js` | **Category:** Real-time Communication

## Overview

Extends the server's time control handling to support asymmetric ("odds") time controls where white and black start with different amounts of time. A new `"W/B+inc"` format (e.g. `"10/5+3"`) is parsed alongside the existing symmetric `"X+Y"` format. Because friend game colors are assigned randomly, the server swaps clocks after the color flip to ensure the room creator's chosen time always follows them regardless of which color they receive.

## Technical Details

### File: `rooms.js`

#### `parseTimeControl(tc)`

Extended to handle two formats:

| Format | Example | Returns |
|---|---|---|
| `"X+Y"` (symmetric) | `"5+3"` | `{ whiteMinutes: 5, blackMinutes: 5, increment: 3 }` |
| `"W/B+inc"` (asymmetric) | `"10/5+3"` | `{ whiteMinutes: 10, blackMinutes: 5, increment: 3 }` |

Returns `null` for `tc === 'none'` or unparseable input.

#### `createRoom()`

- Computes `whiteMsBase = tc.whiteMinutes * 60 * 1000` and `blackMsBase = tc.blackMinutes * 60 * 1000` separately
- Stores `creatorSessionId` on the room object to track which player chose the TC
- Room `clocks` initialised as `{ w: whiteMsBase, b: blackMsBase, increment: tc.increment * 1000, lastMoveAt: null }`

#### `joinRoom()` — clock swap logic

After the random color flip (creator becomes white or black 50/50):

1. If the TC is asymmetric (`oddsMatch`) and the creator ended up as **black**:
   - Swap `room.clocks.w` and `room.clocks.b`
   - Reverse the TC string (e.g. `"10/5+3"` → `"5/10+3"`)
2. This ensures `game_start` always sends correct per-color initial times

#### Rematch path

Updated clock reset to use `tc.whiteMinutes`/`tc.blackMinutes` (previously referenced the removed `tc.minutes` property).

## New TC Format

| Format | Example | Meaning |
|---|---|---|
| `"X+Y"` | `"10+0"` | Both players get X min, Y sec increment |
| `"W/B+inc"` | `"10/5+3"` | White W min, Black B min, inc sec increment |

## Integration

- **Client:** Sends `"W/B+inc"` TC string in `create_room` message; reads initial clocks from `game_start` payload; uses `tcOddsMatch` regex in multiplayer timer setup to configure `timer.configure(wMin*60, inc, bMin*60)`
- **Clock sync:** `clock_update` messages (sent on each move) already broadcast `{ w, b }` ms values, so the client timer corrects itself on the first move regardless of any initial configuration mismatch
- **Wiki (client):** [[Feature: Custom Time Controls for Friend Games]]
