[[Home]] · [[Features]] · Move Recording

# Feature: Move Recording

**Status:** Implemented | **Module:** `routes/games.js`, `db.js` | **Category:** Game Management API

## Overview

Idempotent move storage endpoint that records individual chess moves with SAN notation, FEN position snapshots, and timestamps. Designed for safe retry and partial sync recovery.

## Endpoint

```
POST /api/games/:id/moves
```

**Request body:**
```json
{
  "ply": 0,
  "san": "e4",
  "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1",
  "timestamp": 1708300001000,
  "side": "white"
}
```

**Required fields:** `san`, `fen`
**Optional fields:** `ply`, `timestamp`, `side`

**Responses:**
- `204 No Content` — move successfully inserted
- `409 Conflict` — duplicate move (same `game_id` + `ply` already exists)
- `400 Bad Request` — missing required fields or invalid game ID

## Idempotent Design

The move recording system is built for safe retries:

### Database Constraint

```sql
UNIQUE(game_id, ply)
```

A UNIQUE index on `(game_id, ply)` ensures only one move per half-move per game.

### Insert Strategy

```sql
INSERT OR IGNORE INTO moves (game_id, ply, san, fen, timestamp, side)
VALUES (?, ?, ?, ?, ?, ?)
```

`INSERT OR IGNORE` silently skips the insert if a duplicate exists, returning `changes = 0`.

### Response Logic

```javascript
const inserted = db.addMove(gameId, moveData);
res.status(inserted ? 204 : 409).end();
```

- New move inserted → `204`
- Duplicate move (already exists) → `409`

The client treats both as success — the move exists in the database either way.

## Data Stored Per Move

| Field | Type | Description |
|-------|------|-------------|
| `ply` | Integer | Half-move number (0 = white's first move, 1 = black's first move) |
| `san` | String | Standard Algebraic Notation (e.g., `e4`, `Nf3`, `O-O`, `Qxd7#`) |
| `fen` | String | Complete FEN position after this move |
| `timestamp` | Integer | Unix timestamp in milliseconds when the move was played |
| `side` | String | `'white'` or `'black'` |

### Why Store FEN?

Storing the FEN position after each move enables:
- Instant position reconstruction without replaying the entire game
- Jump-to-any-move in the replay viewer
- Position-based queries (future feature)

## Sync Recovery

The idempotent design supports the client's local-first sync model:

1. Client makes a move → saves to localStorage immediately
2. Background sync attempts `POST /api/games/:id/moves`
3. If sync fails (network error) → retries on next interval
4. If sync succeeds with `409` → move already synced (from a previous attempt)
5. Client advances `syncedMoves` counter only on `204` or `409`

This means:
- Moves are never lost (saved locally first)
- Duplicate syncs are harmless
- Partial sync recovery works automatically

## Integration

- **`db.js`** — `addMove()` query helper with `INSERT OR IGNORE`
- **Client (`js/database.js`)** — syncs moves on 10-second interval
