# Welcome to the Mania-Development wiki!

This wiki documents the **Mania-dle backend API**, the Express server the React frontend calls to log in, play games, create custom wordles and load profile stats. For installation and setup, see the main [README](https://github.com/Mania-dle-Development/Mania-Development#readme).

**Base URL (local):** `http://localhost:3000`

## Pages

| Page | Covers |
|---|---|
| [[Auth]] | GitHub login, logout, and getting the current user (`/api/auth`) |
| [[Wordles]] | Playing games (Classic, Clock, Switcharoo), leaderboards, and custom wordles (`/api/wordles`) |
| [[Profile]] | A logged-in user's stats (`/api/profile`) |

## How auth works

- Users log in with **GitHub** (Passport.js). After login, the server remembers the user with an **express-session cookie** (`connect.sid`). No token is sent by hand.
- Because of the cookie, **every request must include credentials**. Otherwise the server treats you as a logged-out guest and won't see your current game.

```js
fetch(`${import.meta.env.VITE_BACKEND_URL}/api/wordles/classic/random`, {
  credentials: "include",
})
```

- The same session also stores your **current game**, including the answer. The answer never goes to the browser until the game ends.
- **Guests** can play every mode. Logging in adds saved stats, skips wordles you've already played, and lets you create custom wordles.
- Routes that require login return `401 { "error": "Not logged in" }` when you're logged out. Each endpoint's docs list whether login is required.
