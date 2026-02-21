[[Home]] · [[Features]] · SPA Catch-All

# Feature: SPA Catch-All

**Status:** Implemented | **Module:** `index.js` | **Category:** Client Serving

## Overview

A catch-all Express route that serves `index.html` for any non-API, non-static path when `CLIENT_DIR` is set. This enables the chess client's hash-based URL routing to work with path-based URLs during local development — paths like `/replay` or `/games` serve the SPA instead of returning 404.

## API Endpoints

No new API endpoints. This is middleware-level routing.

| Method | Path | Description |
|--------|------|-------------|
| GET | `*` (catch-all) | Serves `CLIENT_DIR/index.html` for any path not matched by static files or `/api/*` routes |

## Technical Details

### File: `index.js`

The catch-all is registered **after** all API routes and **only when `CLIENT_DIR` is set** (dev mode). The middleware order is:

1. `express.static(CLIENT_DIR)` — serve real files (JS, CSS, images)
2. `/api/*` routes — handle API requests
3. **Catch-all `app.get('*', ...)`** — serve `index.html` for everything else

The catch-all includes a guard to skip `/api` paths (defence in depth):

```
if (req.path.startsWith('/api')) return next();
```

## Configuration

| Setting | Value | Description |
|---------|-------|-------------|
| `CLIENT_DIR` | env var | Path to chess-client directory. If not set, the catch-all is not registered. |

**Production note:** In production, Apache serves static files and proxies `/api/*` to Node.js. The catch-all never activates because `CLIENT_DIR` is not set. Path-based URL support in production would require Apache `.htaccess` rewrite rules (not needed since the client uses hash-based routing).

## Integration

- **Chess client [[Feature: URL Routing]]** — the client's Router redirects path-based URLs to hash equivalents. The catch-all ensures the SPA loads for any path during local development.
