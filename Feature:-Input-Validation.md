[[Home]] · [[Features]] · Input Validation

# Feature: Input Validation

**Status:** Implemented | **Module:** `validation.js` | **Category:** Security

## Overview

Centralised input validation guards for all route handlers that accept user-supplied data. Invalid requests are rejected at the route entry point with a `400 Bad Request` and a descriptive error message before any business logic or database access occurs.

## API Endpoints Affected

| Method | Path | Validators Applied |
|--------|------|--------------------|
| POST | `/api/chess/games` | `validateFEN` (startingFen), `validateTimeControl` (timeControl) |
| POST | `/api/chess/games/:id/moves` | `validateSAN` (san), `validateFEN` (fen) |
| POST | `/api/chess/games/list` | `validatePagination` (offset, limit) |
| POST | `/api/chess/games/list-all` | `validatePagination` (offset, limit) |
| GET | `/api/chess/my-games` | `validatePagination` (offset, limit) |
| GET | `/api/chess/users/:username/games` | `validatePagination` (offset, limit) |
| GET | `/api/chess/users/:username/rating-history` | `validatePagination` (limit) |
| POST | `/api/chess/issues` | `validateRoomCode` (roomCode, if present) |
| POST | `/api/chess/diagnostics` | `validateRoomCode` (roomCode, if present) |

## Technical Details

### File: `validation.js`

All validators return `{ valid: true }` on success or `{ valid: false, error: '<message>' }` on failure, so callers can early-return a 400 without any additional logic.

**`validateRoomCode(code)`**
- Must be a string of exactly 6 alphanumeric characters (`/^[A-Za-z0-9]{6}$/`)

**`validateSAN(san)`**
- 1–10 characters
- Accepts castling (`O-O`, `O-O-O`), standard piece moves, pawn moves, captures, promotions (`e8=Q`), and check/mate suffixes (`+`, `#`)

**`validateTimeControl(tc)`**
- Matches `N+N` (standard) or `N/N+N` (asymmetric odds) where N is a non-negative integer
- `timeControl` is optional on `POST /games`; validation only runs if the field is present

**`validateFEN(fen)`**
- 4–6 space-separated fields
- First field must have exactly 8 ranks separated by `/`
- Each rank may only contain valid FEN characters (`[pPnNbBrRqQkK1-8]`)

**`validatePagination(page, limit)`**
- `offset`/`page`: non-negative integer
- `limit`: positive integer, maximum 100

## Integration

Imported by route modules as:

```javascript
const { validateFEN, validateSAN, ... } = require('../validation');
```

Used at the top of each handler before any DB calls:

```javascript
const fenCheck = validateFEN(startingFen);
if (!fenCheck.valid) return res.status(400).json({ error: fenCheck.error });
```

No business logic was changed — only entry-point guards were added.
