# Gameplay Endpoints

All modes (Classic, Clock, Switcharoo) use these routes under `/api/wordles`. None of them require login: guests can play, and only logged-in users have their games saved (wins and losses). The answer stays in the server session and is only sent back when the game ends.

**Flow:** start a game (`/:mode/random` or `/:mode/:id`), then `POST /clock/:id/start` (Clock only), then `POST /:id/guesses` up to 6 times.

---

## `GET /api/wordles/:mode/random`

Starts a game with a random default wordle. Logged-in users never get a wordle they've already played in that mode. Switcharoo only picks words that have at least one anagram.

- **Auth:** not required
- **Params:** `mode` = `classic`, `clock`, or `switcharoo`
- **Example:** `GET /api/wordles/classic/random`

**Response:** `{ "id": 412, "length": 5 }` (`id` is used in later calls, `length` is the number of letters)

| Status | When |
|---|---|
| `200` | game started |
| `400` | invalid mode |
| `404` | no wordles found, or the logged-in user played them all |
| `500` | server error |

---

## `GET /api/wordles/:mode/:id`

Starts a game for a specific custom wordle (shareable links from Browse).

- **Auth:** not required
- **Params:** `mode` = `classic` or `clock`, `id` = custom wordle id
- **Example:** `GET /api/wordles/clock/2401`

**Response:** `{ "id": 2401, "length": 7 }`

| Status | When |
|---|---|
| `200` | game started |
| `400` | invalid mode, invalid id, or the wordle wasn't made for this mode |
| `404` | custom wordle not found |
| `500` | server error |

---

## `POST /api/wordles/clock/:id/start`

Starts the Clock mode timer when the player types their first letter. Only the first call counts.

- **Auth:** not required
- **Params:** `id` = wordle id
- **Body (optional):** `{ "startedAt": 1763400000000 }` (frontend start time in ms. The server keeps it between the fetch time and now.)
- **Example:** `POST /api/wordles/clock/412/start`

**Response:** `{ "startedAt": "2026-11-17T18:40:00.000Z" }`

| Status | When |
|---|---|
| `200` | clock started (or the original start time is returned) |
| `400` | no active Clock game for this id, or the game is already over |

---

## `POST /api/wordles/:id/guesses`

Scores a guess. The mode comes from the session.

- **Auth:** not required (logged-in users' finished games are saved)
- **Params:** `id` = wordle id
- **Body:** `{ "guess": "crane" }`
- **Example:** `POST /api/wordles/412/guesses`

**Response (game still going):**
```json
{ "result": ["absent", "present", "absent", "correct", "absent"], "status": "playing" }
```

**Response (game over):** adds `timeMs` and `answer`
```json
{ "result": ["correct", "correct", "correct", "correct", "correct"], "status": "won", "timeMs": 57342, "answer": "crane" }
```

- `result`: `correct` = green, `present` = yellow, `absent` = gray
- `status`: `playing`, `won`, or `lost`
- Switcharoo: from guess 4 on, guesses are scored against an anagram of the answer. If the game ends after the switch, `answer` is the anagram.

| Status | When |
|---|---|
| `200` | guess scored |
| `400` | no active game, game already over, wrong length, not in word list, or letters only (custom wordles) |
| `500` | server error |

---

## `GET /api/wordles/:id/leaderboard`

Gets the top 10 players who solved a wordle in one mode. Clock ranks by fastest time. Classic and Switcharoo rank by fewest guesses, with time breaking ties. Only wins are ranked.

- **Auth:** not required (if you're logged in and ranked below the top 10, your own row is added at the end)
- **Params:** `id` = wordle id. Query `mode` = `classic`, `clock`, or `switcharoo` (required).
- **Example:** `GET /api/wordles/412/leaderboard?mode=clock`

**Response:**
```json
{
  "wordleId": 412,
  "mode": "clock",
  "total": 14,
  "players": [
    { "rank": 1, "username": "ChickPhilA", "guesses": 3, "time_ms": 41250, "is_me": true }
  ]
}
```

- `total`: how many players solved it in this mode
- `time_ms`: solve time in ms
- `is_me`: `true` on the logged-in user's row

| Status | When |
|---|---|
| `200` | leaderboard returned (`players` can be empty) |
| `400` | invalid id, or `mode` missing or invalid |
| `404` | wordle not found |
| `500` | server error |

---

# Custom Wordle Endpoints

Wordles that users create and share (the Create and Browse pages). They're separate from the default word pool and never show up in `/:mode/random`. A custom word is 4 to 8 letters (letters only), stored in lowercase, and played in `classic` or `clock` mode.

Routes that require login return `401 { "error": "Not logged in" }` when you're logged out.

---

## `GET /api/wordles`

Lists every custom wordle, newest first. The answer is hidden, only its length is shown.

- **Auth:** not required
- **Example:** `GET /api/wordles`

**Response:**
```json
[{ "id": 2401, "letters": 7, "mode": "clock", "created_at": "2026-11-15T20:12:00.000Z", "creator": "ChickPhilA", "plays": 3 }]
```

- `letters`: answer length
- `creator`: creator's username
- `plays`: how many saved games this wordle has

| Status | When |
|---|---|
| `200` | list returned (can be empty) |
| `500` | server error |

---

## `GET /api/wordles/me`

Lists the wordles the logged-in user created, newest first. The answer is shown, since they're the creator.

- **Auth:** required
- **Example:** `GET /api/wordles/me`

**Response:**
```json
[{ "id": 2401, "word": "pancake", "mode": "clock", "created_at": "2026-11-15T20:12:00.000Z", "plays": 3 }]
```

| Status | When |
|---|---|
| `200` | list returned (can be empty) |
| `401` | not logged in |
| `500` | server error |

---

## `GET /api/wordles/:id`

Gets one wordle's info. The answer is hidden.

- **Auth:** not required
- **Params:** `id` = wordle id
- **Example:** `GET /api/wordles/2401`

**Response:**
```json
{ "id": 2401, "letters": 7, "mode": "clock", "created_at": "2026-11-15T20:12:00.000Z", "creator": "ChickPhilA" }
```

| Status | When |
|---|---|
| `200` | wordle found |
| `404` | wordle not found |
| `500` | server error (including an `id` that isn't a number) |

---

## `POST /api/wordles`

Creates a custom wordle.

- **Auth:** required
- **Body:** `{ "word": "pancake", "mode": "clock" }` (`mode` defaults to `classic`)
- **Example:** `POST /api/wordles`

**Response:**
```json
{ "id": 2401, "word": "pancake", "mode": "clock", "created_at": "2026-11-15T20:12:00.000Z", "plays": 0 }
```

| Status | When |
|---|---|
| `201` | wordle created |
| `400` | word isn't 4 to 8 letters, or the mode is invalid |
| `401` | not logged in |
| `500` | server error |

---

## `PATCH /api/wordles/:id`

Edits your own wordle. Both fields are required.

- **Auth:** required (creator only)
- **Params:** `id` = wordle id
- **Body:** `{ "word": "waffles", "mode": "classic" }`
- **Example:** `PATCH /api/wordles/2401`

**Response:**
```json
{ "id": 2401, "word": "waffles", "mode": "classic", "created_at": "2026-11-15T20:12:00.000Z" }
```

| Status | When |
|---|---|
| `200` | wordle updated |
| `400` | missing word or mode, invalid word, invalid mode, or invalid id |
| `401` | not logged in |
| `403` | the wordle isn't yours |
| `404` | wordle not found |
| `500` | server error |

---

## `DELETE /api/wordles/:id`

Deletes your own wordle.

- **Auth:** required (creator only)
- **Params:** `id` = wordle id
- **Example:** `DELETE /api/wordles/2401`

**Response:** `{ "message": "Wordle deleted." }`

| Status | When |
|---|---|
| `200` | wordle deleted |
| `400` | invalid id |
| `401` | not logged in |
| `403` | the wordle isn't yours |
| `404` | wordle not found |
| `500` | server error |
