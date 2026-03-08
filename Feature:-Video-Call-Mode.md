[[Home]] · [[Features]] · Video Call Mode

# Feature: Video Call Mode

**Status:** Implemented | **Module:** `rooms.js`, `ws.js`, `matchmaking.js` | **Category:** Real-time Communication

## Overview

Server-side support for live video calls during chess matches. The server relays WebRTC signaling messages (SDP offers/answers, ICE candidates) between peers via WebSocket. It never inspects media content — all video flows peer-to-peer.

## Technical Details

### File: `rooms.js`

| Function | Purpose |
|----------|---------|
| `createRoom(sessionId, tc, name, videoEnabled)` | Creates room with `videoEnabled` flag |
| `relaySignaling(sessionId, type, payload)` | Forwards WebRTC signaling message to opponent |
| `handleVideoReady(sessionId)` | Tracks per-player video readiness; sends `video_start` when both ready (white = initiator) |

The `game_start` and `reconnect` payloads now include `videoEnabled: true/false`.

### File: `ws.js`

Four new WebSocket message handlers:

| Message Type | Handler |
|-------------|---------|
| `rtc_offer` | `rooms.relaySignaling(sessionId, 'rtc_offer', payload)` |
| `rtc_answer` | `rooms.relaySignaling(sessionId, 'rtc_answer', payload)` |
| `rtc_ice` | `rooms.relaySignaling(sessionId, 'rtc_ice', payload)` |
| `video_ready` | `rooms.handleVideoReady(sessionId)` |

### File: `matchmaking.js`

| Function | Purpose |
|----------|---------|
| `joinQueue(sessionId, ws, tc, name, videoEnabled)` | Adds player to queue with `videoEnabled` flag |
| `findMatch(wantsVideo)` | Finds opponent with matching video preference |
| `videoMatches(a, b)` | Returns true if both players have same video preference |

Video-enabled players only match with other video-enabled players. Non-video players only match with non-video players.

## Configuration

No new environment variables or database changes. Signaling is stateless relay only.

## Integration

- **chess-client js/video-chat.js** — WebRTC peer connection manager that sends/receives signaling messages
- **chess-client js/multiplayer.js** — WebSocket client that bridges signaling between VideoChat and the server
