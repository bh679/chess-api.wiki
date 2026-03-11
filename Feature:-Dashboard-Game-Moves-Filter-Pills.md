[[Home]] · [[Features]] · Dashboard Game Moves Filter Pills

# Feature: Dashboard Game Moves Filter Pills

**Status:** Implemented | **Module:** `routes/diagnostics.js`, `routes/diagnostics-html.js` | **Category:** Observability

## Overview

Two improvements to the diagnostics HTML dashboard (`GET /api/chess/diagnostics`):

1. **Game Moves Panel** — a collapsible section showing the full move history for the current game, fetched from the `moves` table via `db.getGame()`.
2. **Interactive Category Filter Pills** — the static event category legend replaced with clickable pills that toggle event visibility by category.

## Game Moves Panel

Appears between the filter bar and the sessions list. Collapsed by default.

**Shows:**
- Move number, white SAN, black SAN (paired per turn)
- Timestamp for each individual move
- Player names (white/black), time control, and game result in a metadata row

Only rendered when the current game has recorded moves (`game.moves.length > 0`).

## Category Filter Pills

The "SHOW" bar above the sessions lists all event categories present in the current game's diagnostic events, with their counts (e.g. "4 lifecycle", "1 network", "2 error").

**Behavior:**
- All categories are active (visible) by default
- Clicking a pill hides all event rows of that category across every session
- The pill visually dims to indicate it's off
- Clicking again restores visibility

Category colors match the existing `CATEGORY_COLORS` map (`lifecycle` = blue, `error` = red, `move` = green, etc.).

## Implementation

### `routes/diagnostics.js`

Added `getGame` to the db imports. After resolving `result.gameId`, fetches the full game object and passes it as the fourth argument to `renderDiagnosticsHTML`:

```js
const game = result.gameId ? getGame(result.gameId) : null;
return res.send(renderDiagnosticsHTML(result, ..., recentGames, game));
```

### `routes/diagnostics-html.js`

- **`categoryFilterBar(events)`** — replaces `categoryLegend()`; renders `<button class="pill-filter active" data-cat="…">` for each category
- **`renderMovesSection(game)`** — renders the collapsible `<details class="moves-panel">` with metadata row and move table
- **Event rows** — now include `data-cat="${category}"` for JS targeting
- **Client JS** — `_hiddenCats` Set tracks toggled-off categories; pill clicks update `display:none` on matching rows and toggle `.active` class

## Related Features

- [[Feature: Game Error Reports]]
- [[Feature: Diagnostics HTML View]]
- [[Feature: Diagnostics Game Pill Colors]]
