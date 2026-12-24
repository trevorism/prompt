## 1.8.0

Use micronaut-utility-beans 3.0.3 (micronaut-security-utils 4.1.0): a request whose token arrives while a cold instance
is still loading the published key set waits for it instead of being rejected with 401. Start from a JDK AOT cache
trained at deploy time and compile with C1 only, so a cold instance is ready in about half the time without a burst of
compilation memory.

## 1.7.0

Use micronaut-utility-beans 3.0.2 and secure-http-utils 3.4.0: an app token is fetched once per process, shared by
concurrent callers, and refreshed a minute before it expires, so the acceptance suite mints one token per run instead of
one per scenario.

## 1.6.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1 and micronaut-ui-auth 2.0.1. Frontend: axios 1.23.0, cypress
16.7.0 and vite 8.4.5.

## 1.5.0

Trust only auth's published key set for access and session tokens (micronaut-utility-beans 3.0.0 and micronaut-ui-auth
2.0.0): tokens signed with the former shared HS512 key are refused, and the key set loads at startup and refreshes in
the background, so requests never fetch keys themselves.

## 1.4.0

Verify access and session tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0 and micronaut-ui-auth
1.3.0): RS256 tokens signed by a key in auth's published key set are accepted alongside legacy HS512 tokens, which
still need `signingKey`.

## 1.3.1

Read the user list with prompt's own app token instead of the signed-in user's, ahead of the datastore restricting user records to platform callers.

## 1.3.0

Questions can expect a number. Set `answerType` to `number`, with an optional `unit`, `minValue` and `maxValue`; the answer card then shows a number input, and the answer is checked on the server and stored with a numeric `value`.

## 1.2.0

Move the session onto the shared auth libraries. Five views each decided
separately whether you were signed in; they now read one shared session, so the
page follows a login or a logout without a reload.

## 1.1.0

Add the ability to add choices when answering a question. Update dependencies.

## 1.0.0

Update UI dependencies; this is releasable now.

## 0.9.0

Upgraded to Micronaut 5.0.2, JDK 25, and latest dependencies:
- Micronaut: 4.5.1 → 5.0.2
- Shadow plugin: 8.1.1 → 9.4.1 (com.gradleup.shadow)
- micronaut-application plugin: 4.3.8 → 5.0.0
- appengine-gradle-plugin: 2.8.0 → 2.8.7
- gradle-acceptance-plugin: 2.7.2 → 2.8.2
- Reactor: 3.6.7 → 3.8.5
- Gson: 2.11.0 → 2.14.0
- micronaut-utility-beans: 1.6.0 → 2.0.0
- JDK and App Engine runtime updated from 17/java17 to 25/java25
- Added PR build workflow (build.yml)

## 0.8.0

Update dependencies.

## 0.7.0

Backend support for private questions and due dates.

## 0.6.0

Enable requests to a specific user.

## 0.5.0

Update dependencies.

## 0.4.0

Add ability to auto-answer with Chat GPT.

## 0.3.0

Ask and answer questions. Categorize questions as 'mine', 'unanswered', 'pending', and 'all'