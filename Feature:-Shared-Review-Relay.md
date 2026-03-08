[[Home]] · [[Features]] · Shared Review Relay

# Feature: Shared Review Relay

**Status:** Implemented | **Module:** `rooms.js`, `ws.js` | **Category:** Real-time Communication

## Overview

Server-side relay for post-game shared review sessions. After a multiplayer game finishes, both players can enter a synchronized review mode where navigation, annotation arrows, and analysis results are relayed between them via WebSocket.

## WebSocket Messages

| Client Sends | Server Relays | Description |
|-------------|---------------|-------------|
| `review_enter` | `review_entered` | Player entered review mode |
| `review_navigate` | `review_navigated` | Player navigated to a specific ply |
| `review_arrow` | `review_arrow` | Player drew or removed an annotation arrow |
| `review_clear_arrows` | `review_clear_arrows` | Player cleared all their arrows |
| `review_analysis_started` | `review_analysis_started` | Player started engine analysis |
| `review_analysis` | `review_analysis` | Player sharing analysis results |
| `review_exit` | `review_exited` | Player left review mode |
| `video_end` | `video_ended` | Player's video call ended |

## Technical Details

### File: `rooms.js`

Review state is initialized when a game finishes via `finishGame()`:

```
room.review = { players: new Set(), currentPly: -1, analysisProvider: null }
```

Seven handler functions manage the review lifecycle:
- `handleReviewEnter` — adds player to review set, broadcasts entry
- `handleReviewNavigate` — updates `currentPly`, relays to peer
- `handleReviewArrow` — attaches player side (w/b) and relays arrow data
- `handleReviewClearArrows` — relays clear command with player side
- `handleReviewAnalysisStarted` — sets `analysisProvider`, relays to peer
- `handleReviewAnalysis` — relays analysis data from provider to peer
- `handleReviewExit` — removes player from review set, resets state if empty

Review state is cleared on rematch (`room.review = null`).

### File: `ws.js`

Routes incoming `video_end` and all `review_*` message types to their corresponding handler functions in `rooms.js`.

## Database Schema

No database changes. Review state is ephemeral (in-memory only, tied to the room lifecycle).

## Configuration

No new configuration. Uses existing WebSocket server and room infrastructure.

## Integration

- **chess-client** `js/app.js` — client-side review state management and UI (see Chess Wiki: [[Feature: Post-Game Shared Review]])
- **Live Multiplayer** — uses existing room infrastructure; review is an additional state after game finish
- **Active Games & Pending Challenges** — review does not affect room TTL or cleanup
