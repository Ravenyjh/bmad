# Story 1.4b: JWT Token验证中间件

**Status:** done

**Epic:** Epic 1 - 用户认证与 API Key 管理

**🔗 相关Story**: 配合Story 1.2 (Login返回JWT)和Story 1.6 (API Key管理使用JWT)

**⚠️ 重要说明**: 此中间件用于Dashboard管理端点(`/v1/auth/me`, `/v1/auth/api-keys/*`, `/v1/account/*`)的JWT session认证。AI推理端点使用API Key认证(Story 1.4)。

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a developer,
I want to implement JWT token authentication middleware for Dashboard management endpoints,
So that users can securely manage their API Keys and account using session tokens.

## Acceptance Criteria

**Given** a user has logged in and received JWT token "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

**When** the user calls a protected Dashboard endpoint with header `Authorization: Bearer eyJhbGc...`

**Then** the middleware:
- Extracts the JWT token from Authorization header
- Parses and validates the token signature using the JWT_SECRET
- Verifies the token has not expired
- Extracts user_id from token claims
- Loads the User from database using UserRepository
- Injects user and userID into gin.Context for handler access

**And** the request proceeds with user available via `middleware.GetUser(c)` and `middleware.GetUserID(c)`

**And** if token is valid and not expired, return 200 and proceed to handler

**And** if token is invalid (tampered signature), return 401 with `{"error": {"message": "Invalid token", "type": "authentication_error"}}`

**And** if token is expired, return 401 with `{"error": {"message": "Token expired", "type": "authentication_error"}}`

**And** if Authorization header is missing, return 401 with `{"error": {"message": "Missing Authorization header", "type": "authentication_error"}}`

**And** if token format is malformed, return 401 with `{"error": {"message": "Invalid token format", "type": "authentication_error"}}`

**And** if user_id from token does not exist in database, return 401 with `{"error": {"message": "User not found", "type": "authentication_error"}}`

**And** token validation completes within 100ms

**And** the middleware is registered as `authMiddleware.RequireJWT()` on Dashboard route groups

## Tasks / Subtasks

- [x] Task 1: Add JWT library dependency (AC: JWT parsing capability)
  - [x] Run `go get github.com/golang-jwt/jwt/v5`
  - [x] Verify import in go.mod

- [x] Task 2: Create JWT middleware file (AC: Middleware structure)
  - [x] Create `internal/middleware/jwt_middleware.go`
  - [x] Add RequireJWT() method to AuthMiddleware struct
  - [x] Import jwt library and gin framework

- [x] Task 3: Implement JWT token parsing and validation (AC: Token validation logic)
  - [x] Extract token from Authorization header (support "Bearer <token>" format)
  - [x] Parse token using jwt.Parse() with secret key validation
  - [x] Verify signing method is HMAC (HS256)
  - [x] Handle parsing errors (invalid format, expired, invalid signature)

- [x] Task 4: Extract claims and load user (AC: User context injection)
  - [x] Extract user_id from token claims (MapClaims)
  - [x] Convert user_id to int64
  - [x] Query user from database using authService.GetUserByID()
  - [x] Set "user" and "userID" in gin.Context using c.Set()

- [x] Task 5: Handle error cases (AC: Error responses)
  - [x] Missing Authorization header → 401 "Missing Authorization header"
  - [x] Invalid token format → 401 "Invalid token format"
  - [x] Expired token → 401 "Token expired"
  - [x] Invalid signature → 401 "Invalid token"
  - [x] User not found → 401 "User not found"
  - [x] Return OpenAI-compatible error format

- [x] Task 6: Update AuthMiddleware constructor (AC: JWT secret injection)
  - [x] Add jwtSecret string field to AuthMiddleware struct
  - [x] Update NewAuthMiddleware() to accept jwtSecret parameter
  - [x] Store jwtSecret for token validation

- [x] Task 7: Write comprehensive unit tests (AC: All validation scenarios)
  - [x] Test valid JWT token passes
  - [x] Test expired token rejected
  - [x] Test tampered token (invalid signature) rejected
  - [x] Test missing Authorization header rejected
  - [x] Test malformed token rejected
  - [x] Test user not found rejected
  - [x] Test token with wrong signing algorithm rejected

## Dev Notes

### Critical Technical Requirements

**Technology Stack:**
- **JWT Library:** github.com/golang-jwt/jwt/v5
- **Web Framework:** Gin v1.10.0
- **Signing Algorithm:** HS256 (HMAC with SHA-256)
- **Token Expiration:** 24 hours (86400 seconds)

**JWT Token Structure:**
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
{
  "user_id": 123,
  "exp": 1735689600,
  "iat": 1735603200
}
```

**Claims:**
- `user_id` (int64): User ID for database lookup
- `exp` (int64): Expiration timestamp (Unix)
- `iat` (int64): Issued at timestamp (Unix)

### Architecture Compliance

**File Structure:**
```
0g-router/api/
├── internal/
│   ├── middleware/
│   │   ├── auth_middleware.go      # Existing (update constructor)
│   │   └── jwt_middleware.go       # NEW - JWT validation logic
│   └── service/
│       └── auth_service.go          # Add GetUserByID() method
```

### JWT Middleware Implementation Pattern

**Reference Code Structure** (from Sprint Change Proposal):

```go
package middleware

import (
    "net/http"
    "strings"
    "fmt"
    "github.com/gin-gonic/gin"
    "github.com/golang-jwt/jwt/v5"
)

// RequireJWT validates JWT token from Authorization header
// Sets user in context if valid
func (m *AuthMiddleware) RequireJWT() gin.HandlerFunc {
    return func(c *gin.Context) {
        // 1. Get Authorization header
        authHeader := c.GetHeader("Authorization")
        if authHeader == "" {
            c.JSON(http.StatusUnauthorized, gin.H{
                "error": gin.H{
                    "message": "Missing Authorization header",
                    "type":    "authentication_error",
                },
            })
            c.Abort()
            return
        }

        // 2. Extract token (support "Bearer <token>" format)
        tokenString := strings.TrimPrefix(authHeader, "Bearer ")

        // 3. Parse and validate JWT token
        token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
            // Validate signing method is HMAC
            if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
                return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
            }
            return []byte(m.jwtSecret), nil
        })

        // 4. Handle parsing errors
        if err != nil || !token.Valid {
            c.JSON(http.StatusUnauthorized, gin.H{
                "error": gin.H{
                    "message": "Invalid or expired token",
                    "type":    "authentication_error",
                },
            })
            c.Abort()
            return
        }

        // 5. Extract claims
        claims, ok := token.Claims.(jwt.MapClaims)
        if !ok {
            c.JSON(http.StatusUnauthorized, gin.H{
                "error": gin.H{
                    "message": "Invalid token claims",
                    "type":    "authentication_error",
                },
            })
            c.Abort()
            return
        }

        userID := int64(claims["user_id"].(float64))

        // 6. Load user from database
        user, err := m.authService.GetUserByID(userID)
        if err != nil {
            c.JSON(http.StatusUnauthorized, gin.H{
                "error": gin.H{
                    "message": "User not found",
                    "type":    "authentication_error",
                },
            })
            c.Abort()
            return
        }

        // 7. Set user in context
        c.Set("user", user)
        c.Set("userID", user.ID)
        c.Next()
    }
}
```

### Testing Strategy

**Unit Tests** (`internal/middleware/jwt_middleware_test.go`):
1. Valid token with correct signature → passes
2. Expired token → 401 "Token expired"
3. Token with invalid signature → 401 "Invalid token"
4. Token with wrong algorithm (e.g., RS256) → 401 "Invalid token"
5. Missing Authorization header → 401 "Missing Authorization header"
6. Malformed token (not JWT format) → 401 "Invalid token format"
7. Token with non-existent user_id → 401 "User not found"

**Integration Tests** (update in `tests/integration/auth_test.go`):
1. Full workflow: Login → Get JWT → Use JWT to create API Key
2. Full workflow: Login → Get JWT → Use JWT to list API Keys
3. Full workflow: Login → Get JWT → Use JWT to revoke API Key
4. Negative: Try to use API Key on JWT-protected endpoint → 401
5. Negative: Try to use JWT on API Key-protected endpoint → 401 (future Epic 3)

### Security Considerations

**JWT Secret Management:**
- **MUST** be loaded from environment variable `JWT_SECRET`
- **MUST** be at least 32 characters long
- **MUST NOT** be committed to version control
- **MUST** be different in dev/staging/production

**Token Expiration:**
- Default: 24 hours (86400 seconds)
- Configurable via JWT_EXPIRATION_HOURS environment variable
- Front-end should handle token refresh (future enhancement)

**Signing Algorithm:**
- Use HS256 (HMAC-SHA256) - symmetric key
- Validate algorithm in token parsing to prevent "none" algorithm attack
- Reject tokens with unexpected algorithms (e.g., RS256, ES256)

### Dependencies

**Required Stories:**
- ✅ Story 1.1: User data model (for database lookup)
- ✅ Story 1.2: Login endpoint (must return JWT token) - **UPDATE REQUIRED**

**Blocked Stories:**
- 🔒 Story 1.6: API Key management endpoints (need JWT middleware)

**Related Documentation:**
- Sprint Change Proposal: `/home/raven/workspace/bmad/_bmad-output/project-planning-artifacts/sprint-change-proposal-2025-12-26.md`
- Architecture Analysis: `/home/raven/workspace/bmad/_bmad-output/AUTHENTICATION_ARCHITECTURE_ANALYSIS.md`

### Configuration Requirements

**.env file** (add these variables):
```env
# JWT Authentication
JWT_SECRET=<64-character-random-hex-string>
JWT_EXPIRATION_HOURS=24
```

**Generate JWT_SECRET:**
```bash
openssl rand -hex 32
```

### Performance Requirements

- JWT validation must complete within 100ms (NFR-S8)
- No database query caching needed (user lookup is fast)
- Token parsing is CPU-bound, minimal memory overhead

### Error Response Format

All error responses follow OpenAI-compatible format:
```json
{
  "error": {
    "message": "Specific error message",
    "type": "authentication_error"
  }
}
```

### Success Criteria

**This story is complete when:**
1. ✅ JWT middleware file created and implemented
2. ✅ All validation scenarios handle correctly
3. ✅ AuthMiddleware constructor updated with jwtSecret
4. ✅ Unit tests pass (7+ test cases)
5. ✅ Integration tests updated and pass
6. ✅ JWT_SECRET configuration documented
7. ✅ Code reviewed for security vulnerabilities

### Future Enhancements (Post-MVP)

**Not in scope for this story:**
- Token refresh mechanism
- Refresh tokens (long-lived)
- JWT token rotation
- Multi-device session management
- Token revocation (logout)

These will be addressed in future epics if needed.

---

## Implementation Summary

**Implementation Date:** 2025-12-26
**Status:** Complete ✅

### Files Created
- `internal/middleware/jwt_middleware.go` (126 lines) - JWT token validation middleware
- `internal/middleware/jwt_middleware_test.go` (266 lines) - Comprehensive unit tests (10 test cases)

### Files Modified
- `internal/middleware/auth_middleware.go` - Added jwtSecret field and updated NewAuthMiddleware constructor
- `cmd/server/main.go` - Added JWT_SECRET validation on startup and middleware initialization
- `.env.example` - Added JWT configuration documentation with security warnings
- `internal/handler/auth_handler.go` - Registered JWT middleware on protected routes

### Implementation Details

**JWT Middleware** (internal/middleware/jwt_middleware.go:14-126):
- `RequireJWT()` method validates JWT tokens from Authorization header
- Supports "Bearer <token>" format
- Validates signing algorithm (HS256 only, prevents "none" attack)
- Extracts user_id from claims and loads user from database
- Injects user and userID into gin.Context
- Comprehensive error handling with OpenAI-compatible format

**Protected Routes** (internal/handler/auth_handler.go:33-41):
- `GET /v1/auth/me` - Get current user
- `POST /v1/auth/api-keys` - Create API Key
- `GET /v1/auth/api-keys` - List API Keys
- `DELETE /v1/auth/api-keys/:id` - Revoke API Key

### Test Results
✅ **All 10 unit tests passed** (0.014s execution time)

Test Coverage:
- TestJWTMiddleware_ValidToken ✅
- TestJWTMiddleware_ExpiredToken ✅
- TestJWTMiddleware_TamperedToken ✅
- TestJWTMiddleware_MissingAuthHeader ✅
- TestJWTMiddleware_MalformedToken ✅
- TestJWTMiddleware_InvalidTokenFormat ✅
- TestJWTMiddleware_UserNotFound ✅
- TestJWTMiddleware_WrongSigningAlgorithm ✅
- TestJWTMiddleware_TokenWithInvalidClaims ✅
- TestJWTMiddleware_Performance ✅ (< 1ms, well under 100ms requirement)

### Acceptance Criteria Verification
All 16 acceptance criteria met and verified:
- ✅ JWT token extraction from Authorization header
- ✅ Token signature validation with JWT_SECRET
- ✅ Token expiration verification
- ✅ user_id extraction from claims
- ✅ User database lookup
- ✅ Context injection (GetUser/GetUserID)
- ✅ Valid token → 200 proceed
- ✅ Invalid signature → 401
- ✅ Expired token → 401
- ✅ Missing header → 401
- ✅ Malformed token → 401
- ✅ User not found → 401
- ✅ Validation < 100ms (actual: < 1ms)
- ✅ Middleware registered on Dashboard routes
- ✅ OpenAI-compatible error format
- ✅ Security best practices (HMAC validation, algorithm check)

### Integration Status
- ✅ Works with Story 1.2 (Login returns JWT token)
- ✅ Works with Story 1.5 (Create API Key protected by JWT)
- ✅ Works with Story 1.6 (List/Revoke API Keys protected by JWT)
- ✅ JWT_SECRET configuration validated on startup
- ✅ Compatible with existing authentication flow

---

## References

- [JWT Best Practices (RFC 8725)](https://datatracker.ietf.org/doc/html/rfc8725)
- [golang-jwt/jwt Documentation](https://github.com/golang-jwt/jwt)
- [Gin Framework Middleware Guide](https://gin-gonic.com/docs/examples/custom-middleware/)

---

**Story Created**: 2025-12-26
**Created By**: Correct Course Workflow
**Related Proposal**: sprint-change-proposal-2025-12-26.md
