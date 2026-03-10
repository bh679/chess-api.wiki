[[Home]] · [[Features]] · Result Format Standardization

# Feature: Result Format Standardization

**Status:** Implemented | **Module:** `db.js` | **Category:** Bug Fix / Refactor

## Overview

Standardized database queries and added a migration to ensure all game results use chess notation (`'1-0'`, `'0-1'`, `'1/2-1/2'`) consistently. Old word-format records (`'white'`, `'black'`, `'draw'`) are normalized on startup.

## Database Schema

The `games` table `result` column now exclusively stores chess notation values:

| Value | Meaning |
|-------|---------|
| `'1-0'` | White wins |
| `'0-1'` | Black wins |
| `'1/2-1/2'` | Draw |
| `'abandoned'` | Game abandoned |
| `NULL` | Ongoing |

## Technical Details

### File: `db.js`

| Function | Change |
|----------|--------|
| `initDb()` | Added migration: `UPDATE games SET result = '1-0' WHERE result = 'white'` (and corresponding updates for `'black'` → `'0-1'`, `'draw'` → `'1/2-1/2'`) |
| `listGamesByUser()` | Simplified result filter queries to use chess notation only (removed dual-format `IN(...)` checks) |

## Integration

- **chess-client** — companion client change standardizes all result producers and consumers to chess notation (see Chess Wiki)
- **rooms.js** — already produced chess notation via WebSocket; no change needed
- **routes/games.js** — stores results as-is from the client; now always receives chess notation
