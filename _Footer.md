# API Endpoints

Every endpoint the Mania-dle backend exposes.

**Base URL:** `http://localhost:3000`

**Sessions:** the server tracks logins and active games with a session cookie. Frontend requests must send it (`credentials: "include"` in `fetch`).

**Auth labels:**
- **Required:** returns `401 { "error": "Not logged in" }` when logged out
- **Optional:** works for guests, with extra behavior for logged-in users
- **None:** login isn't checked

## Contents

| Section | Owner |
|---|---|
| [Auth](#auth) | Vanessa (`v74c63t`) |
| [Custom Wordles](#custom-wordles) | Evelyn (`errodri3`) |
| [Profile](#profile) | Jay (`jw-online`) |
| [Gameplay](#gameplay) | Phil (`ChickPhilA`), with Switcharoo by Vanessa |

> **(for everyone else):** fill in your section by replacing every `TODO`. Follow the same layout as the [Gameplay](#gameplay) section: description, auth, URL params, request body, `200` response, and an errors table. Delete any table that doesn't apply (for example, URL params on a route that has none) and write "none" instead.

---

# Auth

**Base path:** `/api/auth`
**Owner:** Vanessa

TODO: one or two lines explaining how login works (GitHub OAuth through Passport, what gets stored in the session).

---

## Log in with GitHub

`GET /api/auth/github`

TODO: description

**Auth:** TODO

**Request body:** TODO

**Response:** TODO

---

## GitHub callback

`GET /api/auth/github/callback`

TODO: description

**Auth:** TODO

**Response:** TODO

---

## Get the logged-in user

`GET /api/auth/login/success`

TODO: description

**Auth:** TODO

**Response `200`**

```json
TODO
```

**Errors**

| Status | Body | When |
|---|---|---|
| TODO | TODO | TODO |

---

## Login failed

`GET /api/auth/login/failed`

TODO: description

**Auth:** TODO

**Response:** TODO

---

## Log out

`GET /api/auth/logout`

TODO: description

**Auth:** TODO

**Response `200`**

```json
TODO
```

---

# Custom Wordles

**Base path:** `/api/wordles`
**Owner:** Evelyn

TODO: one or two lines explaining what custom wordles are (made by users, separate from the default word pool, Classic or Clock only).

---

## Get all custom wordles

`GET /api/wordles`

TODO: description

**Auth:** TODO

**Response `200`**

```json
TODO
```

**Errors**

| Status | Body | When |
|---|---|---|
| TODO | TODO | TODO |

---

## Get my wordles

`GET /api/wordles/me`

TODO: description

**Auth:** TODO

**Response `200`**

```json
TODO
```

**Errors**

| Status | Body | When |
|---|---|---|
| TODO | TODO | TODO |

---

## Get one wordle

`GET /api/wordles/:id`

TODO: description

**Auth:** TODO

**URL params**

| Param | Type | Description |
|---|---|---|
| TODO | TODO | TODO |

**Response `200`**

```json
TODO
```

**Errors**

| Status | Body | When |
|---|---|---|
| TODO | TODO | TODO |

---

## Create a wordle

`POST /api/wordles`

TODO: description

**Auth:** TODO

**Request body**

```json
TODO
```

| Field | Type | Description |
|---|---|---|
| TODO | TODO | TODO |

**Response `201`**

```json
TODO
```

**Errors**

| Status | Body | When |
|---|---|---|
| TODO | TODO | TODO |

---

## Edit a wordle

`PATCH /api/wordles/:id`

TODO: description

**Auth:** TODO

**URL params**

| Param | Type | Description |
|---|---|---|
| TODO | TODO | TODO |

**Request body**

```json
TODO
```

| Field | Type | Description |
|---|---|---|
| TODO | TODO | TODO |

**Response `200`**

```json
TODO
```

**Errors**

| Status | Body | When |
|---|---|---|
| TODO | TODO | TODO |

---

## Delete a wordle

`DELETE /api/wordles/:id`

TODO: description

**Auth:** TODO

**URL params**

| Param | Type | Description |
|---|---|---|
| TODO | TODO | TODO |

**Response `200`**

```json
TODO
```

**Errors**

| Status | Body | When |
|---|---|---|
| TODO | TODO | TODO |

---

# Profile

**Base path:** `/api/profile`
**Owner:** Jay

---

## Get my profile

`GET /api/profile`

TODO: description

**Auth:** TODO

**Response `200`**

```json
TODO
```

| Field | Description |
|---|---|
| TODO | TODO |

**Errors**

| Status | Body | When |
|---|---|---|
| TODO | TODO | TODO |

---

# Gameplay

**Base path:** `/api/wordles`
**Owner:** Phil (Classic, Clock, custom games by id). Vanessa built Switcharoo and combined all the modes into these shared routes.

All three modes (Classic, Clock, Switcharoo) share these endpoints.

## How a game works

1. **Start a game:** `GET /:mode/random` (or `GET /:mode/:id` for a custom wordle). The server saves the game in your session and sends back only the wordle's `id` and `length`.
2. **Clock mode only:** `POST /clock/:id/start` when the player types their first letter.
3. **Guess:** `POST /:id/guesses` up to 6 times, until the status is `won` or `lost`.

> **Anti-cheat:** the answer is kept only in the server session (`req.session.game`). It is never sent to the client until the game ends.

**One game at a time:** each session has one active game, so starting a new game replaces the old one.

**Guests vs. logged-in users:** guests can play every mode, but only logged-in users get their games saved, both wins and losses. Logged-in users never get a default wordle they have already played in that mode.

**Tile results:** each guess returns one value per letter:

| Value | Tile |
|---|---|
| `correct` | 🟩 green (right letter, right spot) |
| `present` | 🟨 yellow (in the word, wrong spot) |
| `absent` | ⬜ gray (not in the word) |

---

## Get a random wordle

`GET /api/wordles/:mode/random`

Starts a new game with a random **default** wordle (custom wordles are never picked).

**Auth:** Optional. If you are logged in, wordles you have already played in this mode are skipped.

**URL params**

| Param | Type | Description |
|---|---|---|
| `mode` | string | `classic`, `clock`, or `switcharoo` |

**Request body:** none

**Response `200`**

```json
{
  "id": 412,
  "length": 5
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| `400` | `{ "error": "Mode must be either 'classic', 'clock', or 'switcharoo'" }` | `mode` is not a valid mode |
| `404` | `{ "error": "You've played every classic wordle!" }` | logged-in user has played every wordle in this mode |
| `404` | `{ "error": "No Wordle found" }` | guest, and no wordles exist for this mode |
| `500` | `{ "error": "<message>" }` | database error |

> Switcharoo only picks words that have at least one anagram.

---

## Start a custom wordle by id

`GET /api/wordles/:mode/:id`

Starts a game for one specific **custom** wordle. Shareable links from the Browse page use this endpoint.

**Auth:** Optional. Logged-in users can replay a custom wordle, but only their first play is saved.

**URL params**

| Param | Type | Description |
|---|---|---|
| `mode` | string | `classic` or `clock` (custom wordles don't support Switcharoo) |
| `id` | integer | the custom wordle's id |

**Request body:** none

**Response `200`**

```json
{
  "id": 2401,
  "length": 7
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| `400` | `{ "error": "Mode must be either 'classic' or 'clock'" }` | `mode` is not `classic` or `clock` |
| `400` | `{ "error": "Invalid Wordle id." }` | `id` is not a number |
| `400` | `{ "error": "This Wordle cannot be played in Clock Mode." }` | the creator picked a different mode |
| `404` | `{ "error": "Wordle not found." }` | no custom wordle has this id (default wordles can't be played by id) |
| `500` | `{ "error": "<message>" }` | database error |

---

## Start the clock (Clock mode)

`POST /api/wordles/clock/:id/start`

Starts the Clock mode stopwatch. Call it when the player types their first letter.

**Auth:** Optional

**URL params**

| Param | Type | Description |
|---|---|---|
| `id` | integer | the id from the game you just started |

**Request body** (optional)

```json
{
  "startedAt": 1763400000000
}
```

| Field | Type | Description |
|---|---|---|
| `startedAt` | number | when the frontend's stopwatch started, in ms (`Date.now()`) |

The server uses `startedAt` so the saved time matches the stopwatch on screen. To prevent cheating, the server keeps the value between the time the wordle was fetched and the current time. Without `startedAt`, the server uses the current time.

**Only the first call counts.** Later calls (for example, after a refresh) return the original start time and don't reset the clock. If this request never arrives, the clock starts on the first guess.

**Response `200`**

```json
{
  "startedAt": "2026-11-17T18:40:00.000Z"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| `400` | `{ "error": "No active game for this wordle" }` | there is no game, the id doesn't match, or the game is not in Clock mode |
| `400` | `{ "error": "Game is already over" }` | the game is already won or lost |

---

## Submit a guess

`POST /api/wordles/:id/guesses`

Scores one guess for the current game. The mode comes from the session, so this endpoint works for every mode.

**Auth:** Optional. When a logged-in user's game ends (win or loss), it is saved to their stats.

**URL params**

| Param | Type | Description |
|---|---|---|
| `id` | integer | the id from the game you started |

**Request body**

```json
{
  "guess": "crane"
}
```

| Field | Type | Description |
|---|---|---|
| `guess` | string | must have as many letters as the answer (case doesn't matter) |

**Response `200`** (game still going)

```json
{
  "result": ["absent", "present", "absent", "correct", "absent"],
  "status": "playing"
}
```

**Response `200`** (game over)

```json
{
  "result": ["correct", "correct", "correct", "correct", "correct"],
  "status": "won",
  "timeMs": 57342,
  "answer": "crane"
}
```

| Field | Description |
|---|---|
| `result` | one tile value per letter (see the tile results table above) |
| `status` | `playing`, `won`, or `lost` (lost after 6 wrong guesses) |
| `timeMs` | sent only when the game ends: how long the game took, in ms. Clock mode shows this as the final time, so the screen matches the database. |
| `answer` | sent only when the game ends: the answer (in Switcharoo, this is the switched word if the switch happened) |

**Mode notes**
- **Classic:** standard Wordle, with 6 guesses.
- **Clock:** same rules as Classic. The server times the game from `startedAt` until the final guess.
- **Switcharoo:** from guess 4 on, guesses are scored against an anagram of the original answer. *(Vanessa: please confirm.)*
- **Custom wordles:** guesses can be any letters (names, for example) and skip the dictionary check.

**Errors**

| Status | Body | When |
|---|---|---|
| `400` | `{ "error": "No active game for this wordle" }` | there is no game in the session, or the id doesn't match |
| `400` | `{ "error": "Game is already over" }` | the game is already won or lost |
| `400` | `{ "error": "Guess must be 5 letters" }` | the guess is the wrong length (the number matches the answer's length) |
| `400` | `{ "error": "Not in word list" }` | default wordle: the guess isn't a valid word |
| `400` | `{ "error": "Letters only" }` | custom wordle: the guess has characters that aren't letters |
| `500` | `{ "error": "<message>" }` | server or database error |
