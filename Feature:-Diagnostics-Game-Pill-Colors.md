[[Home]] · [[Features]] · Diagnostics Game Pill Colors

# Feature: Diagnostics Game Pill Colors

**Status:** Implemented | **Module:** `routes/diagnostics-html.js`, `db.js`, `routes/diagnostics.js` | **Category:** Observability

## Overview

Color-codes the game selection pills in the diagnostics dashboard games nav strip. Each pill's color reflects the game's outcome at a glance — green for healthy completions, yellow for aborted/resigned games, red for connection failures, and blue for live ongoing games. Blue pills also show two small connection-status dots (one per player) indicating each player's current WebRTC state.

## Status Classification

| Color | Status | Logic |
|-------|--------|-------|
| Green | Complete | `result` is set, `result_reason` is not `'abandoned'`, `move_count >= 3` |
| Yellow | Abandoned / short | `result` is set AND (`result_reason = 'resignation'` OR `move_count <= 2`) |
| Red | Connection failure | `result_reason = 'abandoned'` (disconnect timeout), OR `result IS NULL` and last event > 2 hours ago |
| Blue | Ongoing | `result IS NULL` and last diagnostic event within 2 hours |

## Connection Dots (Blue Pills Only)

For ongoing games, two colored dots appear in the pill showing each player's WebRTC connection health:

| Dot Color | Meaning | Logic |
|-----------|---------|-------|
| Green | Actively connected | Last state `connected`/`completed`, event < 5 min ago |
| Yellow | Grace period | Last state was connected but event is 5–30 min old, or no state but event is recent |
| Red | Disconnected | Last state `disconnected`/`failed`/`closed`, or no event in > 30 min |

## Technical Details

### File: `db.js`

**`getDiagnosticsRecentGames({ limit })`** — enhanced with a LEFT JOIN to the `games` table:

```sql
SELECT d.game_id, COUNT(d.id) as event_count,
       MIN(d.timestamp) as first_ts, MAX(d.timestamp) as last_ts,
       g.result, g.result_reason, g.end_time,
       (SELECT COUNT(*) FROM moves m WHERE m.game_id = d.game_id) as move_count
FROM diagnostic_events d
LEFT JOIN games g ON g.id = d.game_id
WHERE d.game_id IS NOT NULL
GROUP BY d.game_id ORDER BY d.game_id DESC LIMIT ?
```

Returns new fields: `result`, `resultReason`, `endTime`, `moveCount`.

**`getGameSessionStates(gameId)`** — new function. Returns the last WebRTC connection state per session (top 2 most-recently-active) by querying `connection_state_change` and `ice_state_change` events from `diagnostic_events`.

### File: `routes/diagnostics.js`

The `GET /api/chess/diagnostics` route enriches `recentGames` with `sessionStates` for any game where `result === null` (ongoing), by calling `getGameSessionStates(g.gameId)`.

### File: `routes/diagnostics-html.js`

- `computePillStatus(game)` — determines the color category from game fields
- `computeDotColor(sessionState)` — determines green/yellow/red dot from connection state and event age
- `renderConnectionDots(sessionStates)` — renders HTML dot spans for ongoing games
- `renderGamesNav(recentGames, currentGameId)` — updated to apply inline border/background/text colors and dots; adds a pill legend row below the strip

## Configuration

| Constant | Value | Meaning |
|----------|-------|---------|
| `ONGOING_THRESHOLD_MS` | 2 hours | Max age for a result-less game to be classified as "ongoing" |
| `DOT_RECENT_MS` | 5 minutes | Max age for a green connection dot |
| `DOT_GRACE_MS` | 30 minutes | Max age for a yellow connection dot |

## Integration

- Reads from the existing `games` and `moves` tables — no schema changes
- Server-side HTML renderer only — no client changes
- Backwards-compatible: games with no `games` table row (rare) are treated as stale/red via LEFT JOIN
