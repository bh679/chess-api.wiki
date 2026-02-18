[[Home]] · [[Features]] · Player Management

# Feature: Player Management

**Status:** Implemented | **Module:** `routes/games.js`, `db.js` | **Category:** Game Management API

## Overview

Player metadata storage and name update endpoint. Each game stores information about both players including name, AI status, and optional ELO rating.

## Endpoint

### Update Player Name

```
PATCH /api/games/:id/player
```

**Request body:**
```json
{
  "side": "white",
  "name": "New Player Name"
}
```

**Required fields:** `side` (must be `"white"` or `"black"`), `name`

**Response:** `204 No Content`

**Behaviour:** Updates the `white_name` or `black_name` column for the specified game.

## Player Data Model

Each game stores per-player metadata at creation time:

| Field | Type | Description |
|-------|------|-------------|
| `name` | String | Player display name |
| `isAI` | Boolean | Whether the player is an AI engine |
| `elo` | Integer (nullable) | Player's ELO rating (primarily for AI strength) |

### Storage in Database

Player data is stored as flat columns in the `games` table:

```
white_name   TEXT
white_is_ai  INTEGER (0 or 1)
white_elo    INTEGER (nullable)
black_name   TEXT
black_is_ai  INTEGER (0 or 1)
black_elo    INTEGER (nullable)
```

### API Response Format

Player data is nested in the API response:

```json
{
  "white": { "name": "Player 1", "isAI": false, "elo": null },
  "black": { "name": "Stockfish 17.1", "isAI": true, "elo": 1500 }
}
```

The `isAI` field is converted from integer (0/1) to boolean in the response.

## Use Cases

### Name Updates
- Player edits their name during a game → client syncs the change
- Name updates are not versioned — each update overwrites the previous name

### AI Player Names
- AI players typically use the engine name: "Stockfish 17.1 (1500)"
- The ELO in the name is the configured strength level
- `isAI: true` and `elo: 1500` are stored separately for structured queries

### Human Player Names
- Default: "Player 1" / "Player 2"
- Editable at any time during the game
- `isAI: false`, `elo: null`

## Integration

- **`db.js`** — `updatePlayerName(gameId, side, name)` and `createGame(metadata)` with player fields
- **Client (`js/database.js`)** — syncs name changes after user edits
- **Client (`js/app.js`)** — provides player metadata on game creation
