# Profile Endpoints

Stats for the logged-in user, under `/api/profile`. Stats include every saved game across all modes (wins and losses). Guests have no saved games, so this route requires login.

---

## `GET /api/profile`

Gets the logged-in user's info and stats: games played, solve rate, streaks, guess distribution, and their 3 most recent games.

- **Auth:** required
- **Params:** none (the user comes from the session cookie)
- **Example:** `GET /api/profile`

**Response:**
```json
{
  "id": "3f2b8c1e-9a4d-4e7b-b1c2-7d5e6f8a9b0c",
  "username": "example_user",
  "avatar": "https://avatars.githubusercontent.com/u/12345678?v=4",
  "joinedAt": "2026-10-02T17:45:00.000Z",
  "played": 8,
  "solved": 6,
  "solveRate": 75,
  "currentStreak": 1,
  "bestStreak": 3,
  "guessDistribution": [
    { "guesses": 1, "total": 0 },
    { "guesses": 2, "total": 1 },
    { "guesses": 3, "total": 2 },
    { "guesses": 4, "total": 2 },
    { "guesses": 5, "total": 1 },
    { "guesses": 6, "total": 0 }
  ],
  "recentGames": [
    { "word": "crane", "mode": "clock", "won": true, "guesses": 3, "seconds": 57, "playedAt": "2026-11-17T18:40:00.000Z" },
    { "word": "plant", "mode": "classic", "won": false, "guesses": 6, "seconds": null, "playedAt": "2026-11-16T21:05:00.000Z" }
  ]
}
```

- `joinedAt`: when the account was created
- `played` / `solved`: total games, and how many were won
- `solveRate`: percent of games won, rounded down (`0` if no games)
- `currentStreak`: wins in a row since the last loss
- `bestStreak`: longest run of wins ever
- `guessDistribution`: number of wins for each guess count, 1 to 6 (always 6 entries)
- `recentGames`: the last 3 games, newest first (empty if none). `seconds` is the solve time for won Clock games, and `null` otherwise.

| Status | When |
|---|---|
| `200` | profile returned |
| `401` | not logged in |
| `404` | the logged-in user isn't in the database (for example, after a database reset) |
| `500` | server error (`{ "error": "Could not get profile info" }`) |
