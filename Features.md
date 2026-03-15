[[Home]] · Features

# Features

Comprehensive documentation of all implemented features in the chess-api server.

## Server Infrastructure
- [[Feature: Express Server]] — HTTP server configuration, middleware, and health endpoint
- [[Feature: SQLite Database]] — database schema, WAL mode, and migration system

## Game Management API
- [[Feature: Game CRUD]] — create, read, update, and delete game records
- [[Feature: Move Recording]] — idempotent move storage with FEN positions
- [[Feature: Game Results]] — record game outcomes and reasons
- [[Feature: Player Management]] — player metadata and name updates

## Game Listing & Discovery
- [[Feature: Game Listing]] — paginated game lists with filtering
- [[Feature: Public Games]] — browse all games without authentication

## Security Headers
- [[Feature: COOP-COEP Headers]] — Cross-Origin headers for SharedArrayBuffer support (Fairy-Stockfish)

## Real-time Communication
- [[Feature: Live Multiplayer]] — WebSocket server for real-time multiplayer chess with room management, matchmaking, and server-authoritative game state
- [[Feature: Pre-Game Settings Lobby]] — lobby phase inserted between room join and game start; both players negotiate settings, ready state, and odds TC before `startGameFromLobby` fires
- [[Feature: Video Call Mode]] — WebRTC signaling relay and video-aware matchmaking for live video calls during games
- [[Feature: Active Games & Pending Challenges]] — per-session room tracking, 30-minute grace period, REST and WebSocket APIs for listing and cancelling rooms
- [[Feature: Shared Review Relay]] — WebSocket relay for post-game shared review: navigation sync, peer annotation arrows, and collaborative analysis
- [[Feature: Chess960 Multiplayer]] — server-side Chess960 FEN generation for multiplayer games with preference-based matchmaking
- [[Feature: Random Color Assignment]] — randomly assign white/black when the second player joins a private room (50/50)
- [[Feature: Asymmetric Time Controls]] — parse and apply `"X/Y+inc"` format for friend games where each player gets a different starting time; creator/opponent clock model maps to w/b at game start
- [[Feature: Odds TC Player-Relative Refactor]] — refactored clock storage from color-based to creator/opponent model; removed swap hack; added isCreator flag to WebSocket payloads
- [[Feature: ICE Servers Endpoint]] — `GET /api/chess/ice-servers` returns STUN servers by default; with `TURN_SECRET`+`TURN_URL` env vars, generates short-lived HMAC-SHA1 TURN credentials (coturn REST API format) for NAT traversal
- [[Feature: Name Change Relay]] — WebSocket relay for real-time player name changes between multiplayer opponents via `relaySignaling()`
- [[Feature: Multiplayer Reconnection]] — enhanced auth_ok with room membership status and application-level heartbeat for reliable reconnection
- [[Feature: Reconnect Move Replay Fix]] — server sends `startingFen` in the reconnect payload so clients can replay move history from the correct starting position (fixes "Invalid move" error on reconnect)
- [[Feature: Public Lobbies]] — room creators can toggle public visibility; other players can list and join public waiting rooms without a room code

## User Management
- [[Feature: User Accounts]] — local auth (bcrypt + JWT), user profiles with Glicko-2 ratings, friends system, settings sync, game-to-user linking

## Observability
- [[Feature: Game Error Reports]] — diagnostic event pipeline for debugging production issues: client-side event collection, SQLite storage with 30-day retention, REST API for querying by game/room/session
- [[Feature: Recent Game Diagnostics Endpoint]] — `GET /api/chess/diagnostics/recent` returns diagnostics for the most recently played game without needing a game ID
- [[Feature: Diagnostics HTML View]] — content negotiation on all diagnostics endpoints: browsers receive a styled per-session HTML report; API clients receive JSON unchanged
- [[Feature: Diagnostics Game Pill Colors]] — color-coded game selection pills in the diagnostics dashboard: green (complete), yellow (abandoned/short), red (connection failure), blue (ongoing with per-player connection dots)
- [[Feature: Dashboard Game Moves Filter Pills]] — game moves panel and interactive category filter pills in the diagnostics dashboard
- [[Feature: Issue Reporting API]] — REST endpoints for creating and updating issue reports; `issue_reports` table with categories, description, auto-detected flag; integrated into diagnostics dashboard and JSON responses
- [[Feature: White Pills for Issue Reports]] — game pills in the diagnostics sidebar render in white when the game has user-submitted issue reports, making flagged games immediately identifiable
- [[Feature: Lobby Diagnostics Report]] — lobby-only sessions (no game started) appear in the diagnostics dashboard nav via `getDiagnosticsLobbyOnlyRooms()`; `?roomCode=` param on GET /diagnostics renders a room-scoped HTML view with issue reports
- [[Feature: TURN Server Diagnostics]] — ICE servers endpoint returns `turnProvider` field identifying which TURN credential mode is active; diagnostics dashboard displays the provider in the TURN status label

## Security
- [[Feature: Input Validation]] — centralised validators for FEN, SAN, time control, room codes, and pagination; reject malformed requests at route entry points with 400 before any DB access

## Data Integrity
- [[Feature: Result Format Standardization]] — normalize game results to chess notation with startup migration

## Client Serving
- [[Feature: SPA Catch-All]] — serve index.html for non-API paths in dev mode, enabling client-side routing

## Bug Fixes
- [[Feature: Rematch Fix]] — fresh room created per rematch instead of in-place reset; new room ID, clean state, old room deleted

## Multiplayer
- [[Feature: Open Game Names]] — `updatePlayerName()` persists host name changes to room memory; `name_change` WS handler broadcasts updated `public_rooms_list` to all clients when room is public waiting; `listPublicRooms()` now includes `camMode`
