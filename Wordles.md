_**TODO:**_
_**Document all endpoints under `/api/wordles`**_
_**List out each endpoint with a short description of what it does. List out the request parameters if necessary (with an example) and the response structure (with an example). Make sure to list which endpoints require authentication. List out all possible response status codes.**_

_**Can separate game logic and wordle creator into separate pages**_

## Fetching a Random Wordle - `GET /api/wordles/:mode/random`

**Description**: Fetches a random Wordle based on the specified mode. For Switcharoo mode, it only fetches Wordles that have values in the `valid_anagrams` array. For authenticated users, it only fetches Wordles that they have not solved before.

### Game Session Data

_**TODO: Add in any missing parameters**_

```
req.session.game = {
  wordleId: int,
  answer: string,
  anagram: string, // wordle answer switches to this after the halfway point in Switcharoo mode
  startedAt: Date,
  guesses: array, // stores all guesses that a user made during the game
  status: game_status("playing", "won", "lost") // initialized as "playing" when starting a game
}
```

### Server Responses
_**TODO: Reorganize/reformat this info + Add in any missing info**_
  - Server sends back these responses:
    - Status `200`: 
      - `id`: int; the Wordle's ID
      - `length`: int; the Wordle answer's length
    - Status `404`: 
      - `error`: string; error message
      - returned if an authenticated user played all available Wordles for that mode
      - returned if no Wordles for that mode are found
    - Status `500`:
      - `error`: string; error message
      - returned if there is any other error

## Submitting a Wordle Guess - `POST /api/wordles/:id/guesses`

_**TODO: Reorganize/reformat this info + Add in any missing info + Add in information about other modes**_

**Description:** Compares a guess with the answer for a specific Wordle. Returns the status of each letter in the guess (`correct`, `present`, or `absent`).

  - Checks a guess against an answer for a specific Switcharoo wordle
  - Once the guess number has past the halfway mark (`Math.ceil(MAX_GUESSES/2`), the solution/answer is switched with an anagram so the guess is checked against the anagram instead
  - If the user is authenticated, once the game is won or lost, their solve is saved into the `solves` table
    - When inserting data for their solve, `switch_word` is only inserted if the answer is switched during the game. If they guessed the answer before it was swapped with the anagram, `NULL` is inserted into `switch_word`.
  - Guests do not have their solves saved
  - Server sends back these responses:
    - Status `200`:
      - `result`: Array(letter_status("correct", "present", "absent")); the result of each letter in the guess
      - `status`: game_status("playing", "won", "lost")
      - `answer`?: string; this is only set once the game is over (if the game status is "won" or "lost")
    - Status `400`:
      - `error`: string; error message
      - returned if game data doesn't exist in session data or if the wordle id not valid
      - returned if the game is already won or lost (if the game status is not "playing")
      - returned if the guess is not the same length as the answer (contains less letters than the answer)
      - returned if the guess is not in the valid guesses list
    - Status `500`:
      - `error`: string; error message
      - returned if there is any other error