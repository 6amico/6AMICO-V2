# Auth Testing Playbook (Emergent Google Auth)

This file is loaded by the testing agent. It explains how to set up a test user
and session for the visitor-Google-Auth flow used by the Wall posts feature.

## Backend setup
- Collection `users` stores Google-authenticated visitors with custom `user_id`.
- Collection `user_sessions` stores session tokens (7-day expiry).
- Endpoints:
  - `POST /api/auth/session` → exchanges `session_id` (URL fragment) for a `session_token` cookie + persisted user.
  - `GET /api/auth/me` → returns current user from cookie OR `Authorization: Bearer <session_token>`.
  - `POST /api/auth/logout` → deletes session and clears cookie.

## How to seed a test session via Mongo
```bash
mongosh --eval "
use('test_database');
var userId = 'test-user-' + Date.now();
var sessionToken = 'test_session_' + Date.now();
db.users.insertOne({
  user_id: userId,
  email: 'test.user.' + Date.now() + '@example.com',
  name: 'Test Visitor',
  picture: 'https://via.placeholder.com/150',
  created_at: new Date()
});
db.user_sessions.insertOne({
  user_id: userId,
  session_token: sessionToken,
  expires_at: new Date(Date.now() + 7*24*60*60*1000),
  created_at: new Date()
});
print('SESSION_TOKEN=' + sessionToken);
"
```

## Curl tests
```bash
TOKEN="<session_token>"
API_URL="https://amico-panel.preview.emergentagent.com"
curl -s -H "Authorization: Bearer $TOKEN" "$API_URL/api/auth/me"
curl -s -X POST -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" \
  "$API_URL/api/wall/campli" -d '{"text":"Bel borgo!","photo_url":null}'
curl -s "$API_URL/api/wall/campli"
```

## Playwright cookie injection
```python
await page.context.add_cookies([{
    "name": "session_token",
    "value": SESSION_TOKEN,
    "domain": "amico-panel.preview.emergentagent.com",
    "path": "/",
    "httpOnly": True,
    "secure": True,
    "sameSite": "None"
}])
```

## Routing / Frontend rules
- Provider component skips `/auth/me` if `window.location.hash` contains `session_id=`.
- `AppRouter` synchronously detects `session_id` in URL fragment and renders `<AuthCallback/>`.
- AuthCallback uses `useRef` for processed-flag (StrictMode safe) and POSTs `session_id` to `/api/auth/session`.

## Useful: clean test data
```bash
mongosh --eval "
use('test_database');
db.users.deleteMany({email: /test\\.user\\./});
db.user_sessions.deleteMany({session_token: /test_session/});
"
```
