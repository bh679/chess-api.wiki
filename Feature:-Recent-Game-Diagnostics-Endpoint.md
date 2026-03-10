[[Home]] · [[Features]] · Recent Game Diagnostics Endpoint

# Feature: Recent Game Diagnostics Endpoint

**Status:** Implemented | **Module:** `routes/diagnostics.js`, `db.js` | **Category:** Observability

## Overview

Adds `GET /api/chess/diagnostics/recent` — returns diagnostic events for the most recently played game without needing to know the game ID upfront. Useful for quickly inspecting errors from the last game session during debugging.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/chess/diagnostics/recent` | Returns diagnostics for the game with the highest `game_id` |

### Query Parameters

| Param | Default | Description |
|-------|---------|-------------|
| `category` | — | Filter to a specific event category (e.g. `webrtc`, `game`, `network`) |
| `limit` | `500` | Max events to return (capped at 1000) |
| `offset` | `0` | Pagination offset |

### Response

```json
{
  "gameId": 42,
  "events": [ ... ],
  "count": 18
}
```

Returns `404` if no game diagnostics exist in the database.

## Database Schema

Uses the existing `diagnostic_events` table. No schema changes. Queries by `game_id` descending to find the most recent game.

## Technical Details

### File: `db.js`

`getDiagnosticsRecent({ category, limit, offset })` — finds the highest `game_id` in `diagnostic_events` with a single SQL query, then delegates to the existing `getDiagnosticsByGame()` function.

### File: `routes/diagnostics.js`

New route at `/diagnostics/recent`. Accepts `?category`, `?limit`, `?offset` query params. Returns `404` when no diagnostics exist.

## Integration

Builds on [[Feature: Game Error Reports]]. Uses the same event storage and query infrastructure — only the entry point is new (no game ID required).
