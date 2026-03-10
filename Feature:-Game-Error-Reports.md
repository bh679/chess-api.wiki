[[Home]] · [[Features]] · Game Error Reports

# Feature: Game Error Reports

**Status:** Implemented | **Module:** `routes/diagnostics.js`, `db.js` | **Category:** Observability

## Overview

Server-side storage and query API for client diagnostic events. Captures WebRTC states, JS errors, connection lifecycle, and device info per game session. Designed to debug production issues (e.g., video call failures between mobile devices) without requiring physical device access.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/chess/diagnostics` | Receive batched diagnostic events (max 100/request) |
| GET | `/api/chess/diagnostics/game/:id` | Query events by game ID |
| GET | `/api/chess/diagnostics/room/:code` | Query events by room code |
| GET | `/api/chess/diagnostics/session/:id` | Query events by client session UUID |

All GET endpoints support query parameters:
- `category` — filter by event category (e.g., `webrtc`, `error`, `lifecycle`)
- `limit` — max results (default 500)
- `offset` — pagination offset

## Database Schema

```sql
CREATE TABLE diagnostic_events (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  game_id         INTEGER REFERENCES games(id) ON DELETE SET NULL,
  room_code       TEXT,
  session_id      TEXT NOT NULL,
  timestamp       INTEGER NOT NULL,
  category        TEXT NOT NULL,
  event_type      TEXT NOT NULL,
  data            TEXT NOT NULL DEFAULT '{}',
  device_info     TEXT NOT NULL DEFAULT '{}',
  created_at      INTEGER NOT NULL
);
```

Indexes on: `game_id`, `room_code`, `session_id`, `category`, `created_at`.

30-day automatic cleanup runs daily on startup.

## Technical Details

### File: `db.js`

| Function | Purpose |
|----------|---------|
| `insertDiagnosticEvents(payload)` | Batch insert events using `db.transaction()` |
| `getDiagnosticsByGame(gameId, opts)` | Query by game ID with category/limit/offset |
| `getDiagnosticsByRoom(roomCode, opts)` | Query by room code |
| `getDiagnosticsBySession(sessionId, opts)` | Query by session UUID |
| `cleanupOldDiagnostics()` | Delete events older than 30 days |
| `formatDiagnosticEvent(row)` | Parse JSON fields for API response |

### File: `routes/diagnostics.js`

POST validates: `sessionId` required, `events` array (max 100), each event needs `timestamp`, `category`, `eventType`. Returns 204 on success.

### File: `rooms.js`

Added `dbGameId` to `game_start`, `rematch_start`, and `reconnect` WebSocket payloads so the client can associate diagnostics with the correct server-side game ID.

## Configuration

| Setting | Value | Notes |
|---------|-------|-------|
| Retention | 30 days | Auto-cleanup on startup + daily interval |
| Max batch size | 100 events | Per POST request |
| Default query limit | 500 | Configurable via `?limit=` param |

## Integration

- **Client** (`chess-client/js/diagnostics.js`) — sends batched events every 15s + on move + on page close
- **WebSocket** (`rooms.js`) — provides `dbGameId` in game payloads for client correlation
- **Database** (`db.js`) — shared SQLite database with WAL mode
