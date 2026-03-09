[[Home]] · [[Features]] · ICE Servers Endpoint

# Feature: ICE Servers Endpoint

**Status:** Implemented | **Module:** `routes/ice-servers.js` | **Category:** Real-time Communication

## Overview

Provides an API endpoint that returns ICE server configuration for WebRTC peer connections. Returns STUN-only servers by default. When `TURN_SECRET` and `TURN_URL` environment variables are set, also generates short-lived TURN credentials using the coturn REST API (HMAC-SHA1) format — enabling NAT traversal for clients behind symmetric NAT (enterprise networks, some mobile/ISP setups).

## API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/chess/ice-servers` | None | Returns ICE server list with optional TURN credentials |

### Response (STUN only — default)

```json
[
  { "urls": "stun:stun.l.google.com:19302" },
  { "urls": "stun:stun1.l.google.com:19302" }
]
```

### Response (with TURN configured)

```json
[
  { "urls": "stun:stun.l.google.com:19302" },
  { "urls": "stun:stun1.l.google.com:19302" },
  {
    "urls": ["turn:yourturn.server", "turns:yourturn.server"],
    "username": "1741910400",
    "credential": "<base64-hmac-sha1>"
  }
]
```

## Technical Details

### File: `routes/ice-servers.js`

- **STUN fallback**: If `TURN_SECRET` or `TURN_URL` env vars are absent, returns the two Google STUN servers. No credentials are generated.
- **TURN credential generation**: Username is the Unix timestamp 24 hours in the future (coturn REST API format). Credential is `HMAC-SHA1(TURN_SECRET, username)` base64-encoded.
- **Expiry**: Credentials are valid for 24 hours from the time of the request.
- **No authentication required**: The endpoint is public — credentials are short-lived and scoped to the TURN server only.

## Configuration

| Env Var | Required | Description |
|---------|----------|-------------|
| `TURN_SECRET` | No | Shared secret configured in coturn (`use-auth-secret`). If absent, TURN is disabled. |
| `TURN_URL` | No | TURN server hostname (e.g. `turn.example.com:3478`). If absent, TURN is disabled. |

Both variables must be set together to enable TURN credentials.

## Integration

- **chess-client `video-chat.js`**: Calls `GET /api/chess/ice-servers` via `fetchIceServers()` before creating an `RTCPeerConnection`. Falls back to STUN-only if the request fails.
- **coturn**: Compatible with coturn's `use-auth-secret` REST API authentication mode.
- Related client fix: [[Feature: WebRTC ICE Fix]] (chess-client wiki) — pairs with this endpoint to fix race conditions and enable TURN support.
