[[Home]] · [[Features]] · Game CRUD

# Feature: Game CRUD

**Status:** Implemented | **Module:** `routes/games.js`, `db.js` | **Category:** Game Management API

## Overview

RESTful endpoints for creating, reading, and deleting chess game records. Games store metadata including players, time control, starting position, and result.

## Endpoints

### Create Game

```
POST /api/games
```

Creates a new game record.

**Request body:**
```json
{
  "gameType": "standard",
  "timeControl": "3+2",
  "startingFen": "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1",
  "white": {
    "name": "Player 1",
    "isAI": false,
    "elo": null
  },
  "black": {
    "name": "Stockfish 17.1",
    "isAI": true,
    "elo": 1500
  }
}
```

**Required fields:** `startingFen`, `white`, `black`

**Response:** `201 Created`
```json
{ "id": 42 }
```

**Behaviour:** Inserts into `games` table with `start_time` set to `Date.now()`. Returns the auto-generated integer ID.

### Get Game

```
GET /api/games/:id
```

Retrieves a complete game with all moves.

**Response:** `200 OK`
```json
{
  "id": 42,
  "startTime": 1708300000000,
  "endTime": 1708300600000,
  "gameType": "standard",
  "timeControl": "3+2",
  "startingFen": "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1",
  "result": "1-0",
  "resultReason": "checkmate",
  "white": { "name": "Player 1", "isAI": false, "elo": null },
  "black": { "name": "Stockfish 17.1", "isAI": true, "elo": 1500 },
  "moves": [
    { "ply": 0, "san": "e4", "fen": "...", "timestamp": 1708300001000, "side": "white" },
    { "ply": 1, "san": "c5", "fen": "...", "timestamp": 1708300005000, "side": "black" }
  ]
}
```

**Error:** `404` if game not found, `400` if invalid ID format

**Behaviour:** Joins `games` and `moves` tables. Moves are ordered by `ply` ascending.

### Delete Game

```
DELETE /api/games/:id
```

Permanently removes a game and all its moves.

**Response:** `204 No Content`

**Behaviour:** Deletes from `games` table. Cascade delete automatically removes all associated moves.

## Data Model

### Game Lifecycle

```
Created (POST /api/games)
  → Moves added (POST /api/games/:id/moves)
  → Game ended (PATCH /api/games/:id/end)
  → Retrievable (GET /api/games/:id)
  → Listable (POST /api/games/list)
  → Deletable (DELETE /api/games/:id)
```

### Response Field Mapping

Database columns are camelCased in API responses:
- `start_time` → `startTime`
- `end_time` → `endTime`
- `game_type` → `gameType`
- `time_control` → `timeControl`
- `starting_fen` → `startingFen`
- `result_reason` → `resultReason`
- `white_name` → `white.name`
- `white_is_ai` → `white.isAI` (boolean conversion)
- `white_elo` → `white.elo`

## Integration

- **`db.js`** — `createGame()`, `getGame()`, `deleteGame()` query helpers
- **Client (`js/database.js`)** — creates games on new game start, fetches for replay
