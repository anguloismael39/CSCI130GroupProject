# Test plan and results

Automated: `node tests/logic.test.js` (scoring, letter evaluation, word-list normalisation) and
`php tests/api_test.php http://localhost/wordle` (authentication, persistence, duplicate completion, leaderboard).
Manual: steps below. Add screenshots to a `screenshots/` folder and fill in the Result column (Pass/Fail + date).

| Area | Case | How | Expected | Result |
|---|---|---|---|---|
| Scoring | Win on trials 1–6 | logic test + play | 1024, 512, 256, 128, 64, 32 |pass |
| Scoring | Loss after trial 6 | logic test + play | 0 points |pass |
| Scoring | Cumulative total | api test | Sum of all completed games |pass |
| Evaluation | All correct / all absent | logic test | All green / all gray |pass |
| Evaluation | Misplaced letters | logic test | Amber ↔ tiles |pass |
| Evaluation | Repeated letters in guess / target | logic test | Never more credits than copies in target |pass |
| Input | Too short | Press Enter with < 5 letters | "Not enough letters." |pass |
| Input | Too long | Type a 6th letter | Ignored |pass |
| Input | Non-letters | Type digits/symbols | Ignored |pass |
| Input | Word absent from list | Enter e.g. `zzzzz` | "Not in word list.", row stays, no guess used |pass |
| Input | Physical and on-screen keyboard | Play one game with each | Both work; keys colored with symbols |pass |
| Authentication | Valid registration and login | login.html | Redirect to game, name in menu |pass |
| Authentication | Duplicate username | Register same name twice | Error message |pass |
| Authentication | Incorrect password | Login with wrong password | Generic error |pass |
| Authentication | Logout | Menu → Logout | Back to guest |pass |
| Authentication | Protected route without login | api test / `curl /api/me` | 401 | |
| Persistence | Stats survive refresh and new login | Play, refresh, log out/in | Same stats shown |pass |
| Persistence | Completion cannot be recorded twice | api test | Second complete → 409 | |
| Leaderboard | Every sort field, both directions | Click each header twice | Correct order, indicator shown |pass |
| Leaderboard | Numeric time sorting | Compare 00:09:59 vs 00:10:00 | Sorted by seconds |pass |
| Leaderboard | Deterministic ties | Two players equal score | Completed ↓, time ↑, username ↑ |pass |
| Resilience | Server unavailable | Stop Apache, reload game page | Clear error, no crash | |
| Resilience | Word dataset unavailable | Empty `words` table | "Word list has not been loaded" message | |
| Resilience | Malformed response | Make `/api/words` return `{}` | "malformed" message | |
| Resilience | Database error | Stop MySQL | JSON 500, page shows message | |
| Accessibility | Keyboard-only play and sorting | Tab/Enter only | Fully usable, visible focus | |
