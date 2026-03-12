[[Home]] · [[Features]] · TURN Server Diagnostics

# Feature: TURN Server Diagnostics

**Status:** Implemented | **Module:** `routes/ice-servers.js`, `routes/diagnostics-html.js` | **Category:** Diagnostics

## Overview

The ICE servers endpoint now reports which TURN credential provider is active, and the diagnostics dashboard displays this information. This makes it possible to debug WebRTC connectivity issues by knowing whether Cloudflare, Metered, HMAC/coturn, or STUN-only was used for a given session.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/chess/ice-servers` | Returns `{ iceServers: [...], turnProvider: "<provider>" }` |

### turnProvider Values

| Value | Meaning |
|-------|---------|
| `cloudflare` | Cloudflare TURN only |
| `cloudflare+metered` | Cloudflare primary + Metered fallback |
| `metered` | Static credentials (Metered.ca / Open Relay) |
| `hmac` | HMAC-SHA1 time-limited credentials (self-hosted coturn) |
| `stun-only` | No TURN configured, STUN servers only |

## Technical Details

### File: `routes/ice-servers.js`

The `GET /ice-servers` handler now returns a JSON object instead of a flat array. A `meteredProviderLabel()` helper determines the credential mode (`metered` or `hmac`) based on which environment variables are set. The response includes `turnProvider` alongside `iceServers`.

### File: `routes/diagnostics-html.js`

`computeWebRtcSummary()` extracts `turnProvider` from `ice_servers_config` events. `renderWebRtcSummary()` appends the provider name in brackets to the TURN status label (e.g., `TURN off [stun-only]`, `TURN [cloudflare] ✓ (2 relay)`).

## Configuration

| Env var | Provider |
|---------|----------|
| `CLOUDFLARE_TURN_KEY_ID` + `CLOUDFLARE_TURN_API_TOKEN` | cloudflare |
| `TURN_URLS` + `TURN_USERNAME` + `TURN_PASSWORD` | metered |
| `TURN_URL` + `TURN_SECRET` | hmac |
| _(none)_ | stun-only |

## Integration

- **Client** (`chess-client/js/video-chat.js`) parses the new response format and passes `turnProvider` to the diagnostics module
- **Diagnostics** (`chess-client/js/diagnostics.js`) includes `turnProvider` in `ice_servers_config` events sent to the server
- Backward-compatible: client handles both the new object format and the legacy flat-array format
