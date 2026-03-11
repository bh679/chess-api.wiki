[[Home]] · [[Features]] · Issue Reporting API

# Feature: Issue Reporting API

**Status:** Implemented | **Module:** `routes/issues.js`, `db.js` | **Category:** Observability

## Overview

Provides REST endpoints for storing and updating in-game issue reports submitted by players. Reports are linked to a game and session, tagged with categories and an auto-detected flag, and displayed in the diagnostics dashboard and JSON API responses.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/chess/issues` | Create a new issue report; returns `{id}` with 201 |
| `PATCH` | `/api/chess/issues/:id` | Update categories and/or description on an existing report |
| `GET` | `/api/chess/issues/game/:id` | Get all issue reports for a game |

### POST `/api/chess/issues`

**Body:**
```json
{
  "gameId": 42,
  "roomCode": "ABCD",
  "sessionId": "session-uuid",
  "autoDetected": false,
  "categories": ["connection_issue"],
  "description": "Lost connection twice",
  "deviceInfo": { "browser": "Chrome", "os": "macOS" }
}
```
Returns `{ "id": 7 }` with status 201.

### PATCH `/api/chess/issues/:id`

**Body:**
```json
{
  "categories": ["connection_issue", "gameplay_issue"],
  "description": "Updated description"
}
```
Returns 204 on success.

## Database Schema

### `issue_reports` table

| Column | Type | Notes |
|--------|------|-------|
| `id` | INTEGER PRIMARY KEY | Auto-increment |
| `game_id` | INTEGER | FK to `games.id` (nullable) |
| `room_code` | TEXT | Room code at time of report |
| `session_id` | TEXT | Client session UUID |
| `auto_detected` | INTEGER | 1 if client auto-detected an error |
| `categories` | TEXT | JSON array of category strings |
| `description` | TEXT | Free-text description (nullable) |
| `device_info` | TEXT | JSON object with browser/OS info |
| `created_at` | INTEGER | Unix timestamp (ms) |

Created with `IF NOT EXISTS` — backwards-compatible, no migration required.

## Technical Details

### File: `routes/issues.js`

| Route | Function |
|---|---|
| `POST /issues` | Calls `createIssueReport()`, returns 201 with `{id}` |
| `PATCH /issues/:id` | Calls `updateIssueReport()`, returns 204 |
| `GET /issues/game/:id` | Calls `getIssueReportsByGame()`, returns array |

### File: `db.js`

| Function | Purpose |
|---|---|
| `createIssueReport(data)` | INSERT into `issue_reports` |
| `updateIssueReport(id, data)` | UPDATE categories/description |
| `getIssueReportsByGame(gameId)` | SELECT all reports for a game (ASC order) |
| `getIssueReportByGame(gameId)` | SELECT most recent report for a game |
| `getIssueReportById(id)` | SELECT single report by ID |

All functions use `better-sqlite3` synchronous API. Category arrays are stored/retrieved as JSON strings.

### File: `routes/diagnostics.js`

- Imports `getIssueReportsByGame`
- HTML dashboard endpoint: fetches reports and passes to `renderDiagnosticsHTML`
- `/diagnostics/game/:id` JSON: includes `issueReports` array
- `/diagnostics/recent` JSON: includes `issueReports` array

### File: `routes/diagnostics-html.js`

- `renderIssueReportsSection(issueReports)` — renders report cards with: timestamp, auto-detected tag, session ID, device info, category badges, description
- Summary stats bar shows red "FLAGGED" count when reports exist
- `resultWithIssues` passes issue reports into the "Copy JSON" payload

## Integration

- **chess-client `js/issue-reporter.js`** — calls POST on flag, PATCH after modal submit
- **`routes/diagnostics.js`** — fetches and passes issue reports to HTML and JSON responses
- **`routes/diagnostics-html.js`** — renders issue report cards in the dashboard
