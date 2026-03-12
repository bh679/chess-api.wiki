[[Home]] · [[Features]] · Lobby Diagnostics Report

# Feature: Lobby Diagnostics Report

**Status:** Implemented | **Module:** `db.js`, `routes/diagnostics.js`, `routes/diagnostics-html.js` | **Category:** Observability

## Overview

Lobby-only sessions (where a room was created or joined but no game ever started) now appear in the diagnostics dashboard nav and can display their issue reports. Previously, the dashboard only showed sessions associated with a `game_id`; lobby sessions had no game ID and were silently dropped.

## Technical Details

### File: `db.js`

Two new query functions:

| Function | Purpose |
|----------|---------|
| `getDiagnosticsLobbyOnlyRooms({ limit })` | Returns recent rooms with diagnostic events where `game_id IS NULL AND room_code IS NOT NULL`, grouped by room code, with issue counts via session join |
| `getIssueReportsByRoomCode(roomCode)` | Returns issue reports for a room by joining `issue_reports.session_id` against `diagnostic_events WHERE room_code = ?` |

### File: `routes/diagnostics.js`

- `GET /diagnostics` now accepts a `?roomCode=` query param in addition to `?gameId=`
- When `?roomCode=` is present, returns a room-scoped HTML view with events and issue reports
- Lobby-only rooms from `getDiagnosticsLobbyOnlyRooms()` are merged into the nav on every dashboard response

### File: `routes/diagnostics-html.js`

- `renderGamesNav` now accepts a `currentRoomCode` parameter
- Room-only nav entries (no `gameId`) link to `?roomCode=XXXX` and are labelled `Room XXXX`
- `isCurrent` detection matches on `roomCode` when no `gameId` is present
