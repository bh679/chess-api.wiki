[[Home]] · [[Features]] · Public Games

# Feature: Public Games

**Status:** Implemented | **Module:** `routes/games.js`, `db.js` | **Category:** Game Listing & Discovery

## Overview

Unauthenticated endpoint for browsing all games stored on the server. Used by the client's "Public" tab in the Game Browser.

## Endpoint

```
POST /api/games/list-all
```

**Request body (optional):**
```json
{
  "limit": 15,
  "offset": 0
}
```

**Default values:** `limit: 15`, `offset: 0`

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
  "total": 156
}
```

## Behaviour

### No Authentication

This endpoint requires no authentication or identification. Any client can browse all games. There are no privacy controls — all games are public.

### Filtering

Same as the ID-based listing: only games with at least 1 move are returned.

### Sorting

Games sorted by `start_time DESC` — newest games appear first.

### Pagination

- `limit` controls games per page (default 15)
- `offset` skips that many games from the start
- `total` in the response enables page calculation: `totalPages = Math.ceil(total / limit)`

## Differences from Game Listing

| Aspect | POST /api/games/list | POST /api/games/list-all |
|--------|---------------------|-------------------------|
| Scope | Specific game IDs only | All games in database |
| Use case | "My Games" tab | "Public" tab |
| ID parameter | Required | Not used |
| Authentication | None | None |

## Integration

- **`db.js`** — `listAllGames(limit, offset)` query helper
- **Client (`js/browser.js`)** — calls endpoint for "Public" tab in Game Browser
