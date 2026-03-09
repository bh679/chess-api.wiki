[[Home]] · [[Features]] · Random Color Assignment

# Feature: Random Color Assignment

**Status:** Implemented | **Module:** `rooms.js` | **Category:** Real-time Communication

## Overview

When a second player joins a private multiplayer room, colors (white/black) are now randomly assigned with equal probability (50/50). Previously the room creator was always white and the joiner always black. This brings private rooms into parity with quick match, which already had random color assignment.

## Technical Details

### File: `rooms.js`

In `joinRoom()`, just before the game starts, a coin flip determines which player gets white:

```js
// Randomly assign colors — 50/50 chance creator gets white or black
const joiner = { ws, sessionId, name, connected: true, videoReady: false };
const creator = room.white;
if (Math.random() < 0.5) {
  room.white = joiner;
  room.black = creator;
} else {
  room.black = joiner;
}
```

All downstream code (`game_start` messages, DB record creation, clock handling) already uses `room.white` and `room.black` correctly, so no other changes were needed.

## Integration

- **Client (`multiplayer.js`):** Color is received from the `game_start` WebSocket message — no client changes required.
- **Quick match (`matchmaking.js`):** Already had random color assignment; this feature brings private rooms into parity.
