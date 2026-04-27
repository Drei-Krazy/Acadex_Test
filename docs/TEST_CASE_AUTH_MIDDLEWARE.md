| Test Case ID | Feature | Scenario | Preconditions | Steps | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-AUTH-001 | Auth Middleware | Missing Authorization header | Protected endpoint exists | Send request without Authorization header | API returns 401 with message `Missing or invalid authorization header` | (fill after test) | Pass/Fail |
| TC-AUTH-002 | Auth Middleware | Invalid token | Protected endpoint exists | Send request with `Bearer invalid-token` | API returns 401 with message `Invalid or expired token` | (fill after test) | Pass/Fail |
| TC-AUTH-003 | Auth Middleware | Valid token | Valid JWT is generated | Send request with valid `Bearer <token>` | Request proceeds and middleware calls `next()` | (fill after test) | Pass/Fail |
