[[Home]] · [[Features]] · White Pills for Issue Reports

# Feature: White Pills for Issue Reports

**Status:** Implemented | **Module:** `db.js`, `routes/diagnostics-html.js` | **Category:** Observability

## Overview

Game pills in the diagnostics sidebar navigation render in white when the game has one or more user-submitted issue reports. This makes flagged games immediately identifiable at a glance, without needing to open each game individually.

## Technical Details

### File: `db.js`

`getDiagnosticsRecentGames` now includes an `issue_count` subquery:

```sql
(SELECT COUNT(*) FROM issue_reports ir WHERE ir.game_id = d.game_id) as issue_count
```

Mapped to `issueCount` in the returned game object.

### File: `routes/diagnostics-html.js`

A new `has_issues` entry was added to `PILL_COLORS`:

```js
has_issues: { border: '#ffffff', bg: '#2d2d2d', activeBg: '#3d3d3d', text: '#ffffff' },
```

In `renderGamesNav`, the status is overridden to `has_issues` when `g.issueCount > 0`, taking priority over the normal game status color:

```js
const status = g.issueCount > 0 ? 'has_issues' : computePillStatus(g);
```

## Integration

Works in conjunction with [[Feature: Issue Reporting API]] and [[Feature: Diagnostics Game Pill Colors]].
