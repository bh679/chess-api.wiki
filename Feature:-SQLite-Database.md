[[Home]] · [[Features]] · SQLite Database

# Feature: SQLite Database

**Status:** Implemented | **Module:** `db.js` | **Category:** Server Infrastructure

## Overview

SQLite database using `better-sqlite3` for persistent game storage. Configured with WAL mode for concurrent read/write performance and includes automatic migration for data integrity.

## Database Configuration

| Setting | Value | Purpose |
|---------|-------|---------|
| Engine | better-sqlite3 | Synchronous SQLite bindings for Node.js |
| Location | `data/chess.db` | Auto-created on first run |
| Journal mode | WAL | Write-Ahead Logging for concurrent access |
| Foreign keys | Enabled | Enforces referential integrity |

## Schema

### Table: `games`

Stores game metadata and player information.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, auto-increment | Unique game identifier |
| `start_time` | INTEGER | NOT NULL | Unix timestamp (ms) when game was created |
| `end_time` | INTEGER | nullable | Unix timestamp (ms) when game ended |
| `game_type` | TEXT | DEFAULT 'standard' | Game variant (standard, chess960) |
| `time_control` | TEXT | DEFAULT 'none' | Time control format (e.g., '3+2', '10+0') |
| `starting_fen` | TEXT | NOT NULL | FEN string of the starting position |
| `result` | TEXT | nullable | Game outcome: '1-0', '0-1', '1/2-1/2' |
| `result_reason` | TEXT | DEFAULT '' | How the game ended (checkmate, timeout, etc.) |
| `white_name` | TEXT | NOT NULL | White player's display name |
| `white_is_ai` | INTEGER | DEFAULT 0 | Boolean: 1 if white is AI |
| `white_elo` | INTEGER | nullable | White player's rating |
| `black_name` | TEXT | NOT NULL | Black player's display name |
| `black_is_ai` | INTEGER | DEFAULT 0 | Boolean: 1 if black is AI |
| `black_elo` | INTEGER | nullable | Black player's rating |

**Indexes:**
- `idx_games_start_time` on `start_time` — for sorting by date

### Table: `moves`

Stores individual moves in Standard Algebraic Notation with position snapshots.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, auto-increment | Unique move identifier |
| `game_id` | INTEGER | FK → games(id) ON DELETE CASCADE | Parent game |
| `ply` | INTEGER | NOT NULL | Half-move number (0-indexed) |
| `san` | TEXT | NOT NULL | Move in SAN (e.g., 'e4', 'Nf3', 'O-O') |
| `fen` | TEXT | NOT NULL | Position after this move (FEN string) |
| `timestamp` | INTEGER | | Unix timestamp (ms) when move was played |
| `side` | TEXT | | 'white' or 'black' |

**Indexes:**
- `idx_moves_game_id` on `game_id` — for move lookups by game
- `idx_moves_game_ply` (UNIQUE) on `(game_id, ply)` — enforces one move per ply per game

**Constraints:**
- UNIQUE on `(game_id, ply)` — enables idempotent `INSERT OR IGNORE`
- CASCADE DELETE — deleting a game removes all its moves

## Migration

On database initialisation, the following migration runs automatically:

1. **Deduplicate moves:** Remove any duplicate `(game_id, ply)` entries, keeping the earliest
2. **Create unique index:** `CREATE UNIQUE INDEX IF NOT EXISTS idx_moves_game_ply`

This ensures data integrity for existing databases that may have been created before the UNIQUE constraint was added.

## Query Helpers

### Exported Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `initDb()` | `() → db` | Create tables, run migrations, return db instance |
| `getDb()` | `() → db` | Return the initialised db instance |
| `createGame(metadata)` | `(obj) → rowid` | Insert game record, return auto-generated ID |
| `addMove(gameId, moveData)` | `(int, obj) → boolean` | Insert move (returns false if duplicate) |
| `endGame(gameId, result, reason)` | `(int, string, string)` | Set result, reason, and end_time |
| `updatePlayerName(gameId, side, name)` | `(int, string, string)` | Update white_name or black_name |
| `getGame(gameId)` | `(int) → obj\|null` | Full game with all moves ordered by ply |
| `listGames(ids, limit, offset)` | `(int[], int, int) → {games, total}` | Paginated list of specific games |
| `listAllGames(limit, offset)` | `(int, int) → {games, total}` | Paginated list of all games |
| `deleteGame(gameId)` | `(int)` | Delete game and cascade-delete moves |

### Query Patterns

**Idempotent move insert:**
```sql
INSERT OR IGNORE INTO moves (game_id, ply, san, fen, timestamp, side)
VALUES (?, ?, ?, ?, ?, ?)
```

**Games with moves (for listing):**
```sql
SELECT g.*, (SELECT COUNT(*) FROM moves m WHERE m.game_id = g.id) as move_count
FROM games g
WHERE (SELECT COUNT(*) FROM moves m WHERE m.game_id = g.id) >= 1
ORDER BY g.start_time DESC
LIMIT ? OFFSET ?
```

## Integration

- **`index.js`** — calls `initDb()` on server startup
- **`routes/games.js`** — imports all query helpers for endpoint handlers
