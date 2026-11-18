# Auth Endpoints

Login uses **GitHub OAuth** through Passport.js, under `/api/auth`. After a successful login, the user is saved in the express-session cookie (`connect.sid`). First-time users are added to the `users` table automatically. Frontend requests must use `credentials: "include"` to send the cookie (see [[Home]]).

**Flow:** the browser goes to `/github`, then GitHub redirects back to `/github/callback`, then the frontend calls `/login/success` to get the user.

---

## `GET /api/auth/github`

Starts GitHub login. Open this URL in the browser (a link or `window.location`), not with `fetch`, because it redirects to GitHub's login page. It asks for the `read:user` scope.

- **Auth:** not required
- **Params:** none
- **Example:** `<a href="http://localhost:3000/api/auth/github">Log in with GitHub</a>`

**Response:** a redirect to GitHub's login page

| Status | When |
|---|---|
| `302` | redirects to GitHub |

---

## `GET /api/auth/github/callback`

GitHub sends the user back here after they log in. The app never calls this route directly: it's the `GITHUB_CALLBACK_URL` set in the GitHub OAuth app. The server finds the user (or creates them), saves them in the session, and redirects to the frontend.

- **Auth:** not required
- **Params:** query `code` (added by GitHub)
- **Example:** `GET /api/auth/github/callback?code=abc123` (sent by GitHub)

**Response:** a redirect to the frontend

| Status | When |
|---|---|
| `302` | login worked: redirects to `FRONTEND_URL` |
| `302` | login failed: redirects to `FRONTEND_URL/login` |
| `500` | database error while saving the user |

---

## `GET /api/auth/login/success`

Returns the logged-in user. The frontend calls this on load to check if someone is logged in.

- **Auth:** not required (returns `401` for guests)
- **Params:** none
- **Example:** `GET /api/auth/login/success`

**Response (logged in):**
```json
{
  "success": true,
  "user": {
    "id": "3f2b8c1e-9a4d-4e7b-b1c2-7d5e6f8a9b0c",
    "username": "ChickPhilA",
    "created_at": "2026-10-02T17:45:00.000Z",
    "avatar": "https://avatars.githubusercontent.com/u/12345678?v=4",
    "github_id": 12345678
  }
}
```

**Response (guest):** `{ "success": false, "message": "User not authenticated" }`

- `id`: the user's UUID in the `users` table
- `username`: GitHub username
- `avatar`: GitHub profile picture URL
- `github_id`: GitHub account id, used to find returning users (usernames can change)

| Status | When |
|---|---|
| `200` | logged in |
| `401` | not logged in |

---

## `GET /api/auth/login/failed`

Returns a login-failed message.

- **Auth:** not required
- **Params:** none
- **Example:** `GET /api/auth/login/failed`

**Response:** `{ "success": true, "message": "Login Failed" }`

> Note: `success` is `true` here even though login failed. Use the `401` status, not `success`, to check for failure.

| Status | When |
|---|---|
| `401` | always |

---

## `GET /api/auth/logout`

Logs the user out. It ends the session and clears the `connect.sid` cookie. The frontend calls it with `fetch` and `credentials: "include"`.

- **Auth:** not required (works for guests too)
- **Params:** none
- **Example:** `GET /api/auth/logout`

**Response:** `{ "status": "logged out", "user": {} }`

| Status | When |
|---|---|
| `200` | logged out |
| `500` | logout failed |
