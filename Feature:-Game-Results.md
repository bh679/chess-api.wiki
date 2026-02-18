[[Home]] · [[Features]] · Game Results

# Feature: Game Results

**Status:** Implemented | **Module:** `routes/games.js`, `db.js` | **Category:** Game Management API

## Overview

Endpoint for recording game outcomes. Stores the result (who won or draw) and the reason (how the game ended).

## Endpoint

```
PATCH /api/games/:id/end
```

**Request body:**
```json
{
  "result": "1-0",
  "resultReason": "checkmate"
}
```

**Response:** `204 No Content`

**Behaviour:** Updates the game record with:
- `result` — the game outcome
- `result_reason` — how it ended
- `end_time` — set to `Date.now()`

## Result Values

| Result | Meaning |
|--------|---------|
| `1-0` | White wins |
| `0-1` | Black wins |
| `1/2-1/2` | Draw |

## Result Reason Values

| Reason | Description |
|--------|-------------|
| `checkmate` | King is in checkmate |
| `timeout` | Player ran out of time |
| `resignation` | Player resigned |
| `stalemate` | No legal moves, not in check |
| `insufficient_material` | Neither side can force checkmate |
| `threefold_repetition` | Same position occurred three times |
| `fifty_move_rule` | 50 moves without capture or pawn advance |
| `draw_agreement` | Players agreed to draw |

## Technical Details

### Database Update

```sql
UPDATE games SET result = ?, result_reason = ?, end_time = ? WHERE id = ?
```

The `end_time` is always set to the current timestamp when this endpoint is called, regardless of when the game actually ended on the client. For precise timing, the client's move timestamps are more accurate.

### Idempotency

This endpoint is NOT idempotent — calling it multiple times will update the `end_time` each time. However, since a game can only end once, this is acceptable.

## Integration

- **`db.js`** — `endGame(gameId, result, resultReason)` query helper
- **Client (`js/database.js`)** — calls endpoint after game-over is detected
- **Client (`js/browser.js`)** — displays result in game listings
- **Client (`js/replay.js`)** — displays result in replay viewer
