[[Home]] · [[Features]] · Diagnostics HTML View

# Feature: Diagnostics HTML View

**Status:** Implemented | **Module:** `routes/diagnostics-html.js`, `routes/diagnostics.js` | **Category:** Observability

## Overview

When a browser visits any diagnostics endpoint, it receives a styled HTML report instead of raw JSON. The report breaks data into per-session sections for easy reading. API clients (curl, fetch with `Accept: application/json`) continue to receive JSON unchanged — content negotiation via Express's `req.accepts('html')`.

## API Endpoints

All 4 diagnostics GET endpoints now support HTML responses:

| Method | Path | HTML context label |
|--------|------|--------------------|
| GET | `/api/chess/diagnostics/recent` | `Recent game (ID <N>)` |
| GET | `/api/chess/diagnostics/game/:id` | `Game <id>` |
| GET | `/api/chess/diagnostics/room/:code` | `Room <code>` |
| GET | `/api/chess/diagnostics/session/:id` | `Session <id>…` |

## Report Layout

1. **Header** — title, context label, Refresh button
2. **Summary bar** — Game ID, Room code, Event count, Session count, Time range
3. **Navigation** — quick links to the other endpoint formats
4. **Category legend** — colour key (lifecycle=blue, error=red, move=green, connection=amber, sync=purple)
5. **Per-session sections** — one collapsible `<details>` block per unique `sessionId`:
   - Header: device type, browser + version, OS + version, screen resolution, truncated session ID
   - Per-category event count badges
   - Chronological event rows: absolute timestamp, relative time from session start (+Xs), category badge, event type, expandable data JSON
6. **Copy JSON button** — copies full raw JSON to clipboard; briefly shows "✓ Copied!"

## Technical Details

### File: `routes/diagnostics-html.js`

- `renderDiagnosticsHTML(result, context)` — pure function, returns HTML string
- `groupBySession(events)` — groups events by `sessionId`, sorted by first event timestamp
- `renderSessionSection(sessionId, events)` — builds a `<details>` block for one session
- `renderEventRow(event, baseTs)` — builds one event row with relative timestamp
- No external dependencies — inline CSS, vanilla JS for copy button
- `escapeHtml()` used throughout to prevent XSS from event data

### File: `routes/diagnostics.js`

Added to each GET handler after fetching the result:

```js
if (req.accepts('html')) return res.send(renderDiagnosticsHTML(result, 'Game <id>'));
res.json(result);
```

## Integration

- No database changes
- No client changes
- Works alongside the existing JSON API — fully backwards compatible
