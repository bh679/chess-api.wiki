[[Home]] · [[Features]] · Express Server

# Feature: Express Server

**Status:** Implemented | **Module:** `index.js` | **Category:** Server Infrastructure

## Overview

Lightweight Express.js HTTP server providing the REST API for chess game storage. Listens on `127.0.0.1:3002` (localhost only — accessed via Apache reverse proxy).

## Architecture

- **Framework:** Express 4.21
- **Bind address:** `127.0.0.1:3002` (not publicly exposed)
- **Access:** Behind Apache reverse proxy at `/api/*`
- **Body parsing:** `express.json()` middleware for JSON request bodies

## Endpoints

### Health Check

```
GET /api/health
```

**Response:**
```json
{
  "status": "ok",
  "version": "1.0.0"
}
```

Returns the server version from `package.json`. Used by the client for compatibility verification on startup.

### Route Mounting

All game endpoints are mounted under `/api` via the games router:

```javascript
app.use('/api', require('./routes/games'));
```

## Error Handling

Global error handler catches unhandled errors and returns a 500 response:

```javascript
app.use((err, req, res, next) => {
  console.error('Unhandled error:', err.message);
  res.status(500).json({ error: err.message });
});
```

Individual route handlers also have try/catch blocks with specific error logging.

## Startup

```javascript
const PORT = 3002;
app.listen(PORT, '127.0.0.1', () => {
  console.log(`Chess API running on http://127.0.0.1:${PORT}`);
});
```

Database is initialised before the server starts listening.

## Technical Details

### Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `express` | ^4.21 | HTTP server and routing |
| `better-sqlite3` | ^11.0 | SQLite database driver |

### File Structure

```
index.js          — Server setup, health endpoint, error handler
routes/games.js   — All game API endpoints
db.js             — Database initialisation and query helpers
```

## Security Notes

- No authentication — the server trusts all requests
- Bound to localhost only — not directly accessible from the internet
- Apache proxy handles TLS termination and public access
- No rate limiting (relies on infrastructure-level protection)
- CORS not configured (same-origin requests via proxy)

## Integration

- **`db.js`** — database initialised on server startup
- **`routes/games.js`** — all game endpoints registered as Express router
- **Client (`js/database.js`)** — calls health endpoint on startup, all game operations via REST
