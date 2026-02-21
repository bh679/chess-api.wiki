[[Home]] · [[Features]] · COOP/COEP Headers

# Feature: COOP/COEP Headers

**Status:** Implemented | **Module:** `index.js` | **Category:** Security Headers

## Overview

Added Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy response headers to enable SharedArrayBuffer in the browser. Required by Fairy-Stockfish's multi-threaded WASM build (Emscripten pthreads).

## Technical Details

### File: `index.js`

Express middleware sets two headers on every response:

- `Cross-Origin-Opener-Policy: same-origin` — isolates the browsing context
- `Cross-Origin-Embedder-Policy: require-corp` — requires CORS/CORP for all subresources

### Database: `db.js`

Added `white_engine` and `black_engine` TEXT columns to the games table via backwards-compatible migration. Defaults to `'stockfish'`. Stored when creating or updating games to record which engine each side used.
