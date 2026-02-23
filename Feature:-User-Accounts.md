[[Home]] · [[Features]] · User Accounts

# Feature: User Accounts

**Status:** Implemented | **Module:** `routes/auth.js`, `routes/users.js`, `routes/friends.js`, `routes/settings.js`, `middleware/auth.js`, `rating.js`, `db.js` | **Category:** Authentication & User Management

## Overview

Server-side user accounts system with local authentication (bcrypt + JWT), user profiles with Glicko-2 ratings, friends system, settings sync, and game-to-user linking. Games are linked to users at creation via optionalAuth middleware, and pre-login games can be batch claimed.

## API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/auth/register` | None | Register with username, display name, password |
| POST | `/api/auth/login` | None | Login, returns JWT token |
| GET | `/api/users/:username` | None | Public profile with Glicko-2 ratings |
| GET | `/api/users/:username/games` | None | User's games with filters (result, gameType, playerType, timeControl, eloMin, eloMax) |
| GET | `/api/friends` | Required | List friends and pending requests |
| POST | `/api/friends/request` | Required | Send friend request |
| POST | `/api/friends/respond` | Required | Accept/reject friend request |
| DELETE | `/api/friends/:id` | Required | Remove a friend |
| GET | `/api/settings` | Required | Get user settings |
| PUT | `/api/settings` | Update user settings |
| GET | `/api/game-history` | Optional | Game history (with user context if authenticated) |

## Database Schema

### `users` table
| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment ID |
| username | TEXT UNIQUE | Login identifier (lowercase) |
| display_name | TEXT | Display name shown in UI |
| password_hash | TEXT | bcrypt hash |
| created_at | DATETIME | Account creation timestamp |

### `friends` table
| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment ID |
| user_id | INTEGER FK | Requesting user |
| friend_id | INTEGER FK | Target user |
| status | TEXT | 'pending' or 'accepted' |
| created_at | DATETIME | Request timestamp |

### `settings` table
| Column | Type | Description |
|--------|------|-------------|
| user_id | INTEGER PK FK | User reference |
| data | TEXT | JSON blob of user settings |
| updated_at | DATETIME | Last update timestamp |

### `ratings` table
| Column | Type | Description |
|--------|------|-------------|
| user_id | INTEGER FK | User reference |
| category | TEXT | 'bullet', 'blitz', 'rapid', 'classical' |
| rating | REAL | Glicko-2 rating (default 1500) |
| rd | REAL | Rating deviation |
| vol | REAL | Rating volatility |
| wins | INTEGER | Win count |
| losses | INTEGER | Loss count |
| draws | INTEGER | Draw count |

### `games` table (modified columns)
| Column | Type | Description |
|--------|------|-------------|
| white_user_id | INTEGER FK | User who played white (NULL if guest) |
| black_user_id | INTEGER FK | User who played black (NULL if guest) |

## Technical Details

### File: `middleware/auth.js`

Two middleware functions:
- **`requireAuth`** — extracts JWT from `Authorization: Bearer <token>`, verifies it, attaches `req.user`. Returns 401 if missing/invalid.
- **`optionalAuth`** — same extraction but does not reject if missing. Attaches `req.user` if present, otherwise continues.

### File: `rating.js`

Glicko-2 rating engine implementation. Classifies time controls into categories:
- Bullet: base < 3 min
- Blitz: 3-9 min
- Rapid: 10-29 min
- Classical: 30+ min

### File: `db.js` — `listGamesByUser()`

Server-side game filtering with support for both legacy ('1-0'/'0-1'/'1/2-1/2') and current ('white'/'black'/'draw') result formats using SQL `IN` clauses. Supports filters: result (win/loss/draw/abandoned/ongoing), gameType, playerType (hvai/hvh/avai), timeControl, eloMin, eloMax.

The `ongoing` filter matches games where `result IS NULL` (in-progress games).

### File: `routes/auth.js`

Registration validates username uniqueness, hashes password with bcrypt (10 rounds), creates user, returns JWT. Login checks password with bcrypt compare, falls back to WordPress hash check for migrated users.

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| JWT_SECRET | `'chess-secret-key'` | JWT signing secret (should be overridden in production) |
| Token expiry | 7 days | JWT token lifetime |
| Bcrypt rounds | 10 | Password hashing cost factor |

## Integration

- **`routes/games.js`** — uses `optionalAuth` on POST `/api/games` to link user at creation time
- **Client `auth.js`** — communicates with auth endpoints, manages JWT lifecycle
- **Client `profile.js`** — fetches profile and filtered games from user endpoints
