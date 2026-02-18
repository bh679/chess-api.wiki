[[Home]] · [[Features]] · Game Listing

# Feature: Game Listing

**Status:** Implemented | **Module:** `routes/games.js`, `db.js` | **Category:** Game Listing & Discovery

## Overview

Paginated endpoint for listing specific games by their IDs. Used by the client's "My Games" tab to display the user's game history.

## Endpoint

```
POST /api/games/list
```

**Request body:**
```json
{
  "ids": [1, 5, 12, 23, 42],
  "limit": 15,
  "offset": 0
}
```

**Required fields:** `ids` (array of integers)
**Optional fields:** `limit` (default: 15), `offset` (default: 0)

**Response:** `200 OK`
```json
{
  "games": [
    {
      "id": 42,
      "startTime": 1708300000000,
      "endTime": 1708300600000,
      "gameType": "standard",
      "timeControl": "3+2",
      "white": { "name": "Player 1", "isAI": false, "elo": null },
      "black": { "name": "Stockfish", "isAI": true, "elo": 1500 },
      "result": "1-0",
      "resultReason": "checkmate",
      "moveCount": 42
    }
  ],
  "total": 5
}
```

## Filtering & Sorting

### Minimum Move Filter

Only games with at least 1 move are returned:

```sql
WHERE (SELECT COUNT(*) FROM moves m WHERE m.game_id = g.id) >= 1
```

This filters out abandoned games that were created but never played.

### Sort Order

Games are sorted by `start_time DESC` (most recent first).

### ID Sanitisation

Input IDs are filtered to only allow positive integers:

```javascript
const cleanIds = ids.filter(id => Number.isInteger(id) && id > 0);
```

## Response Fields

The listing response includes summary data (not full move lists):

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Game identifier |
| `startTime` | Integer | When the game started (Unix ms) |
| `endTime` | Integer | When the game ended (nullable) |
| `gameType` | String | standard or chess960 |
| `timeControl` | String | Time control format |
| `white` | Object | White player info (name, isAI, elo) |
| `black` | Object | Black player info (name, isAI, elo) |
| `result` | String | Game outcome (nullable if ongoing) |
| `resultReason` | String | How game ended |
| `moveCount` | Integer | Total number of moves played |

The `total` field in the response indicates the total number of matching games (before pagination), enabling the client to render page controls.

## Integration

- **`db.js`** — `listGames(ids, limit, offset)` query helper
- **Client (`js/browser.js`)** — sends local game IDs for "My Games" tab
- **Client (`js/database.js`)** — provides the list of local game IDs (server IDs)
