## 6.7 Break-in test results

| Test | What I did | Expected | What happened |
|---|---|---|---|
| 6.1 | Opened /tasks while logged out | Login page | Login page was shown |
| 6.2 | Entered a wrong password | One generic message | "Email or password is incorrect." |
| 6.3 | Opened /tasks/7 (Ben's task) as Amina | Not Found | 404 Not Found |
| 6.4 | Changed the hidden task id from 1 to 8 | "We could not find that item", task unchanged | Request was rejected, task 8 stayed `done = false` |
| 6.5 | Changed a project option to 3 (Ben's project) and added "Sneaky" | "A related item is missing", no task created | Request was rejected, count of "Sneaky" tasks was 0 |
| 6.6 | Logged out and pressed Back | Login page | No private data was shown |

## 6.10 OWASP 2025 mapping

| Risk | Where in my code |
|---|---|
| A01 Broken Access Control | `lib/repositories/tasks.ts`, `lib/repositories/projects.ts`, `requireUser()` in pages, `getCurrentUser()` in `app/tasks/actions.ts` |
| A04 Cryptographic Failures | bcrypt hashes in `password_hash`, `bcrypt.compare` in `lib/auth.ts` |
| A07 Authentication Failures | `login()` and `logout()` in `lib/auth.ts` (one error message, server-side sessions with expiry) |
| A10 Mishandling of Exceptional Conditions | `lib/result.ts`, `lib/errors.ts`, `toError()` in `app/tasks/actions.ts` |

## 6.13 Reflection

1. Why must the action check the user even though the page already did? 
  The action is public, so anyone can call it directly. The page check only protects the page, but the action check protects the data.

2. What did putting the owner in the query protect against? 
  It stopped users from accessing or changing other users' tasks by guessing an ID. Users can only access their own tasks.

3. Which risk from the OWASP list would still be open in this app? 
  Authentication Failures (A07) is still a risk because there is no limit on login attempts. An attacker can try many passwords until one works.

## 6.11 Checklist

- [x] Passwords are stored only as bcrypt hashes.
- [x] Login uses one message for a wrong email and a wrong password.
- [x] The session cookie is HttpOnly and SameSite, and logout deletes the session in the database.
- [x] Every page and every action checks the user on the server.
- [x] Every repository query includes the owner.
- [x] All six break-in tests behave as expected.
- [x] Typecheck and build pass.