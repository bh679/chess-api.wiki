[[Home]] · [[Features]] · Odds TC Player-Relative Refactor

# Feature: Odds TC Player-Relative Refactor

**Status:** Implemented | **Module:** `rooms.js` | **Category:** Time Controls

## Overview

Refactored the server-side odds time control system from color-based naming to player-relative naming. Pre-game clocks now use `{creator, opponent}` keys instead of `{w, b}`, and are mapped to chess sides only at game start based on color assignment. This eliminates the fragile "swap hack" that previously reversed the TC string when the creator was assigned black.

## Technical Details

### File: `rooms.js`

**parseTimeControl():**
- Renamed return fields from `whiteMinutes`/`blackMinutes` to `creatorMinutes`/`opponentMinutes`
- TC string `"10/5+3"` means: creator 10 min, opponent 5 min, 3 sec increment

**createRoom():**
- Clock base variables renamed: `whiteMsBase`/`blackMsBase` to `creatorMsBase`/`opponentMsBase`
- Pre-game clocks stored as `{ creator, opponent, increment, lastMoveAt }` instead of `{ w, b }`

**startGameFromLobby():**
- **Swap hack removed** — no more TC string reversal
- Clocks mapped from creator/opponent to w/b based on actual color assignment:
  ```
  const creatorIsWhite = room.white.sessionId === room.creatorSessionId;
  room.clocks.w = creatorIsWhite ? room.clocks.creator : room.clocks.opponent;
  room.clocks.b = creatorIsWhite ? room.clocks.opponent : room.clocks.creator;
  ```

**handleSettingChange():**
- Updated clock creation to use creator/opponent keys

**Rematch clock reset:**
- Same creator/opponent to w/b mapping applied

**WebSocket payloads:**
- Added `isCreator` boolean flag to: `lobby_joined`, `game_start`, `rematch_start`, and reconnect messages
- Allows clients to correctly interpret which side of the odds TC string applies to them

## Wire Protocol

The TC string format `"10/5+3"` is unchanged. Its meaning is: first number = creator's time, second = opponent's time. No database migration needed.
