# Authentication Architecture Analysis
**Generated**: 2025-12-26
**Status**: CRITICAL ISSUE IDENTIFIED
**Project**: 0G Router

---

## Executive Summary

A critical architectural flaw has been identified in the authentication system. The current implementation conflates two distinct authentication scenarios, creating a circular dependency that makes the system non-functional:

**The Problem**: You need an API Key to create an API Key.

This document provides a comprehensive analysis of the issue, compares intended vs. actual implementation, and proposes concrete solutions.

---

## Problem Statement

### User-Reported Issue (Original Feedback in Chinese)

> "我看现在的 api key 和 user login 的逻辑有点奇怪. 我们的 api key 是在后续调用 llm 请求的时候用的, 而 router 的业务请求,比如 api key 的生成和 revoke 应该是 login 之后, 用户的账户的登录信息来决定的, 比如可能是 jwt token (我看现在代码用的似乎是 EIP 721, 我看如果前端要用rainbowkit 似乎得用 ERC-4361 ). 但是 Login 之后只是返回了一个 user 的结构, 后续应用这个登录信息来 auth 的地方, 我理解是 protected.Use(authMiddleware.RequireAuth()) 里面对业务的请求, 却用的是 create api key. 整个逻辑混乱了"

**Translation**:
"I see the current API key and user login logic is strange. Our API keys are for subsequent LLM requests, but router business requests like API key generation and revoke should be based on login session info, maybe JWT token (I see the code uses EIP-712, if frontend uses RainbowKit it should be ERC-4361). But Login only returns a User structure, and the subsequent auth points using `protected.Use(authMiddleware.RequireAuth())` for business requests use API key creation. The whole logic is confused."

### The Circular Dependency

```
┌─────────────────────────────────────────────────┐
│  User wants to create an API Key               │
│  ↓                                             │
│  Calls: POST /v1/auth/api-keys                │
│  ↓                                             │
│  Endpoint protected by RequireAuth()          │
│  ↓                                             │
│  RequireAuth() validates API Key              │
│  ↓                                             │
│  ❌ User doesn't have an API Key yet!         │
│  ↓                                             │
│  Request rejected: 401 Unauthorized           │
└─────────────────────────────────────────────────┘
```

**Impossibility**: The user cannot create their first API Key because creating an API Key requires already having an API Key.

---

## Current Implementation Analysis

### What Was Implemented

#### 1. Login Flow (Story 1.2)

**File**: `internal/controller/auth_controller.go:79-89`

```go
// LoginResponse represents the login response
type LoginResponse struct {
    User *model.User `json:"user"`
}

func (ctrl *AuthController) Login(req LoginRequest) (*LoginResponse, error) {
    user, err := ctrl.authService.AuthenticateWithWallet(...)
    if err != nil {
        return nil, fmt.Errorf("authentication failed: %w", err)
    }

    return &LoginResponse{
        User: user,  // ❌ Only returns User object, no JWT token!
    }, nil
}
```

**Issue**: Login returns ONLY the User object, with no session token (JWT) for subsequent authenticated requests.

#### 2. Protected Endpoints (Story 1.6)

**File**: `internal/handler/auth_handler.go:33-41`

```go
// RegisterRoutes registers authentication routes
func (h *AuthHandler) RegisterRoutes(router *gin.RouterGroup, authMiddleware *middleware.AuthMiddleware) {
    auth := router.Group("/auth")
    {
        // Public endpoints
        auth.POST("/nonce", h.GetNonce)
        auth.POST("/login", h.Login)

        // Protected endpoints (require authentication)
        protected := auth.Group("")
        protected.Use(authMiddleware.RequireAuth())  // ❌ Uses API Key auth!
        {
            protected.GET("/me", h.GetCurrentUser)
            protected.POST("/api-keys", h.CreateAPIKey)     // ❌ Need API Key to create API Key!
            protected.GET("/api-keys", h.ListAPIKeys)       // ❌ Need API Key to list API Keys!
            protected.DELETE("/api-keys/:id", h.RevokeAPIKey) // ❌ Need API Key to revoke API Key!
        }
    }
}
```

**Issue**: API Key management endpoints are protected by `RequireAuth()` which validates **API Keys**, not session tokens.

#### 3. Auth Middleware (Story 1.4)

**File**: `internal/middleware/auth_middleware.go:24-76`

```go
// RequireAuth middleware validates API key from Authorization header
// Sets user and apiKey in context if valid
func (m *AuthMiddleware) RequireAuth() gin.HandlerFunc {
    return func(c *gin.Context) {
        // Get Authorization header
        authHeader := c.GetHeader("Authorization")
        if authHeader == "" {
            c.JSON(http.StatusUnauthorized, gin.H{
                "error": gin.H{
                    "message": "Missing Authorization header",
                    "type":    "authentication_error",
                    "code":    "missing_api_key",  // ❌ Expects API Key!
                },
            })
            c.Abort()
            return
        }

        // Extract API key from "Bearer <key>" format
        apiKey := extractAPIKey(authHeader)

        // Validate API key
        user, apiKeyRecord, err := m.authService.ValidateAPIKey(apiKey)  // ❌ Validates API Keys only!
        if err != nil {
            c.JSON(http.StatusUnauthorized, gin.H{
                "error": gin.H{
                    "message": "Invalid or expired API key",
                    "type":    "authentication_error",
                    "code":    "invalid_api_key",
                },
            })
            c.Abort()
            return
        }

        c.Set("user", user)
        c.Set("apiKey", apiKeyRecord)
        c.Set("userID", user.ID)
        c.Next()
    }
}
```

**Issue**: The middleware ONLY validates API Keys. There is no JWT token validation logic anywhere in the codebase.

---

## Architecture Documentation Analysis

### What Was Specified in architecture.md

**Grep Results** from `/home/raven/workspace/bmad/_bmad-output/architecture.md`:

```
POST   /auth/wallet-challenge        # 生成钱包签名挑战
POST   /auth/verify-wallet           # 验证签名 + 生成 API Key
```

**Finding**: The architecture document shows:
- `/auth/wallet-challenge` → Generate nonce
- `/auth/verify-wallet` → Verify signature + **Generate API Key**

This suggests the original design intended for wallet verification to **directly generate an API Key**, not a JWT session token.

**Problem with this design**: If wallet login directly generates an API Key, then:
1. How do users manage multiple API Keys?
2. How do users revoke specific API Keys?
3. How do users access Dashboard management functions?

The architecture document **does not clearly separate** the two authentication scenarios:
1. **Dashboard Session Authentication** (for managing account/API Keys)
2. **API Call Authentication** (for making LLM inference requests)

---

## Gap Analysis: Intended vs. Actual

### Authentication Flow Comparison

| Scenario | Intended (from Epics) | Current Implementation | Status |
|----------|----------------------|------------------------|---------|
| User connects wallet | Generate nonce + EIP-712 signature | ✅ Implemented correctly | ✅ PASS |
| User logs in | Verify signature → Return session token | ❌ Returns User object only, no token | ❌ FAIL |
| User manages API Keys | Use session token to authenticate | ❌ Uses API Key authentication (circular!) | ❌ FAIL |
| User calls LLM API | Use API Key to authenticate | ✅ Middleware validates API Keys | ✅ PASS (not tested yet) |

### Epic Requirements vs. Implementation

**From Epic 1 (epics.md)**:

> "用户能够通过 MetaMask 钱包建立身份，使用钱包签名生成 API Keys，管理多个 API Keys (列出、撤销)，并为使用 AI 推理服务做好准备。"

Translation: "Users can establish identity through MetaMask wallet, use wallet signature to generate API Keys, manage multiple API Keys (list, revoke), and prepare for using AI inference services."

**Functional Requirements Covered by Epic 1**:
- FR13: Users can use wallet signature to **generate** Signature-based API Key ✅
- FR14: Users can **list** their API Keys ❌ (requires API Key to list API Keys)
- FR15: Users can **revoke** specific API Keys ❌ (requires API Key to revoke API Keys)
- FR16: System validates API Key validity ✅
- FR18: All AI inference requests must use valid API Key ✅ (not yet implemented/tested)
- FR19: System rejects invalid/expired API Keys ✅

**Conclusion**: FR14 and FR15 are NOT properly implemented due to the circular authentication dependency.

---

## Two Authentication Scenarios

### Scenario 1: Dashboard Management (Currently Broken)

**User Flow**:
1. User connects MetaMask wallet
2. User signs EIP-712 message
3. Backend verifies signature → **Returns JWT token** ❌ Missing!
4. Frontend stores JWT token in localStorage
5. User navigates to "API Keys" page
6. Frontend sends request with `Authorization: Bearer <JWT>` ❌ Not implemented!
7. Backend validates JWT token ❌ No JWT middleware exists!
8. User creates/lists/revokes API Keys

**Authentication Method**: JWT Token (stateless session)
**Protected Endpoints**:
- `GET /v1/auth/me`
- `POST /v1/auth/api-keys`
- `GET /v1/auth/api-keys`
- `DELETE /v1/auth/api-keys/:id`
- Future: `GET /v1/account/balance`, `POST /v1/account/deposit`, etc.

### Scenario 2: LLM API Calls (Correctly Designed, Not Yet Tested)

**User Flow**:
1. User already has an API Key (created via Scenario 1)
2. User calls `POST /v1/chat/completions` with `Authorization: Bearer 0g_abc123...`
3. Backend validates API Key using `RequireAuth()` middleware
4. Request is forwarded to Provider
5. User receives LLM response

**Authentication Method**: API Key (long-lived, revocable)
**Protected Endpoints**:
- `POST /v1/chat/completions` (Epic 3, not yet implemented)
- `GET /v1/models` (Epic 3, not yet implemented)
- Future inference endpoints

---

## Root Cause Analysis

### Why Did This Happen?

1. **Ambiguous Architecture Documentation**:
   - `architecture.md` shows `/auth/verify-wallet` → "Generate API Key"
   - This implies login directly creates an API Key, skipping session management
   - Does not explicitly mention JWT tokens for Dashboard authentication

2. **Story Scope Confusion**:
   - Story 1.2 (Wallet Connection) specifies login returns User object
   - Story 1.4 (API Key Validation Middleware) only implements API Key validation
   - Story 1.5 (Generate API Key) assumes user is already authenticated, but doesn't specify HOW
   - No story explicitly covers JWT token generation/validation

3. **Missing Distinction in Requirements**:
   - The Epic description mentions "管理多个 API Keys (列出、撤销)" but doesn't specify authentication method
   - Acceptance criteria for Story 1.6 say "Given I am authenticated" without specifying the authentication mechanism

4. **Implementation Gap**:
   - Developer implemented API Key validation (Story 1.4) correctly
   - Developer applied API Key auth to API Key management endpoints (logical but wrong context)
   - No one caught the circular dependency because tests used in-memory database with pre-created API Keys

---

## Proposed Solutions

### Option A: Add JWT Layer (Minimal Changes) ⭐ RECOMMENDED

**Approach**: Keep EIP-712 wallet authentication, add JWT token generation for Dashboard session management.

**Changes Required**:

#### 1. Update LoginResponse to Include JWT Token

**File**: `internal/controller/auth_controller.go`

```go
type LoginResponse struct {
    User  *model.User `json:"user"`
    Token string      `json:"token"`  // ✅ Add JWT token
}

func (ctrl *AuthController) Login(req LoginRequest) (*LoginResponse, error) {
    user, err := ctrl.authService.AuthenticateWithWallet(...)
    if err != nil {
        return nil, fmt.Errorf("authentication failed: %w", err)
    }

    // ✅ Generate JWT token
    token, err := ctrl.authService.GenerateJWTToken(user.ID)
    if err != nil {
        return nil, fmt.Errorf("failed to generate token: %w", err)
    }

    return &LoginResponse{
        User:  user,
        Token: token,
    }, nil
}
```

#### 2. Create JWT Middleware

**New File**: `internal/middleware/jwt_middleware.go`

```go
package middleware

import (
    "net/http"
    "strings"
    "github.com/gin-gonic/gin"
    "github.com/golang-jwt/jwt/v5"
)

// RequireJWT validates JWT token from Authorization header
func (m *AuthMiddleware) RequireJWT() gin.HandlerFunc {
    return func(c *gin.Context) {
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

        tokenString := strings.TrimPrefix(authHeader, "Bearer ")

        // Parse and validate JWT token
        token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
            return []byte(m.jwtSecret), nil
        })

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

        claims := token.Claims.(jwt.MapClaims)
        userID := int64(claims["user_id"].(float64))

        // Load user from database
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

        c.Set("user", user)
        c.Set("userID", user.ID)
        c.Next()
    }
}
```

#### 3. Update Route Registration

**File**: `internal/handler/auth_handler.go`

```go
func (h *AuthHandler) RegisterRoutes(router *gin.RouterGroup, authMiddleware *middleware.AuthMiddleware) {
    auth := router.Group("/auth")
    {
        // Public endpoints
        auth.POST("/nonce", h.GetNonce)
        auth.POST("/login", h.Login)

        // Protected endpoints (require JWT session)
        protected := auth.Group("")
        protected.Use(authMiddleware.RequireJWT())  // ✅ Use JWT auth for Dashboard management
        {
            protected.GET("/me", h.GetCurrentUser)
            protected.POST("/api-keys", h.CreateAPIKey)
            protected.GET("/api-keys", h.ListAPIKeys)
            protected.DELETE("/api-keys/:id", h.RevokeAPIKey)
        }
    }
}
```

#### 4. Keep API Key Auth for LLM Endpoints (Epic 3)

**File**: `internal/handler/inference_handler.go` (future implementation)

```go
func (h *InferenceHandler) RegisterRoutes(router *gin.RouterGroup, authMiddleware *middleware.AuthMiddleware) {
    v1 := router.Group("/v1")
    v1.Use(authMiddleware.RequireAuth())  // ✅ Use API Key auth for LLM calls
    {
        v1.POST("/chat/completions", h.ChatCompletions)
        v1.GET("/models", h.ListModels)
    }
}
```

**Summary**:
- Dashboard management → JWT authentication
- LLM API calls → API Key authentication
- Both middleware types coexist in the same codebase

**Pros**:
- Minimal code changes
- Keeps existing EIP-712 implementation
- Clear separation of concerns
- All existing tests continue to work

**Cons**:
- Uses custom EIP-712 instead of standard SIWE (ERC-4361)
- RainbowKit natively supports SIWE, may need adapter for EIP-712

---

### Option B: Migrate to ERC-4361 (SIWE) + JWT (More Standard) 🔄

**Approach**: Replace custom EIP-712 with Sign-In with Ethereum (ERC-4361), add JWT tokens.

**Changes Required**:
1. Replace EIP-712 signature generation with SIWE message format
2. Update frontend to use RainbowKit's native SIWE integration
3. Implement JWT token generation (same as Option A steps 1-3)
4. Update signature verification to use SIWE standard

**SIWE Message Format**:
```
example.com wants you to sign in with your Ethereum account:
0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2

I accept the Example Terms of Service: https://example.com/tos

URI: https://example.com/login
Version: 1
Chain ID: 1
Nonce: 32891756
Issued At: 2021-09-30T16:25:24Z
```

**Pros**:
- Industry standard (ERC-4361)
- Native RainbowKit support
- Better UX (clearer message to users)
- Widely adopted (OpenSea, ENS, etc.)

**Cons**:
- More code changes required
- Need to update all EIP-712 related code
- Need to update test fixtures
- Stories 1.2 and integration tests need rework

---

### Option C: Temporary Workaround (NOT RECOMMENDED) ⚠️

**Approach**: Make `/auth/login` endpoint directly generate and return an API Key.

**Changes**:
```go
type LoginResponse struct {
    User   *model.User `json:"user"`
    APIKey string      `json:"api_key"`  // ⚠️ First API Key auto-generated
}
```

**Problems**:
1. User gets only ONE API Key
2. Cannot create multiple API Keys for different applications
3. Cannot revoke and recreate API Keys
4. Does not solve the fundamental architecture issue
5. Violates FR14 (list API Keys) and FR15 (revoke API Keys)

**Verdict**: This is a band-aid solution that doesn't fix the root cause.

---

## Recommended Implementation Plan

### Phase 1: Immediate Fix (Option A) - 1-2 Days

**Goal**: Make the system functional by adding JWT authentication.

#### Tasks:

1. **Add JWT Token Generation** (Story 1.2 Enhancement)
   - [ ] Add JWT library: `go get github.com/golang-jwt/jwt/v5`
   - [ ] Create `GenerateJWTToken(userID int64) (string, error)` in AuthService
   - [ ] Update `LoginResponse` struct to include `Token` field
   - [ ] Update `Login()` controller to call JWT generation
   - [ ] Add `JWT_SECRET` to `.env` and config
   - [ ] Update integration tests to validate JWT in login response

2. **Create JWT Validation Middleware** (New Story 1.4b)
   - [ ] Create `internal/middleware/jwt_middleware.go`
   - [ ] Implement `RequireJWT()` gin middleware
   - [ ] Parse and validate JWT tokens
   - [ ] Extract userID from claims and load User
   - [ ] Unit tests for JWT middleware (valid token, expired token, invalid signature)

3. **Rename and Clarify Middleware** (Story 1.4 Refactor)
   - [ ] Rename `RequireAuth()` → `RequireAPIKey()` (clarify it validates API Keys)
   - [ ] Add method `RequireJWT()` to AuthMiddleware struct
   - [ ] Update all middleware tests to reflect new names

4. **Update Route Registration** (Story 1.6 Fix)
   - [ ] Change Dashboard management routes to use `RequireJWT()`
   - [ ] Document which endpoints use JWT vs API Key
   - [ ] Update handler tests to send JWT tokens instead of API Keys

5. **Update Documentation**
   - [ ] Update `architecture.md` to clearly separate two auth scenarios
   - [ ] Add section "Authentication Architecture" explaining JWT vs API Key usage
   - [ ] Update Story 1.2 acceptance criteria to include JWT token in response
   - [ ] Update Story 1.4 to clarify it implements API Key validation only
   - [ ] Create new Story 1.4b "JWT Token Validation Middleware"

6. **End-to-End Testing**
   - [ ] Test login flow returns JWT token
   - [ ] Test creating API Key with JWT token succeeds
   - [ ] Test listing API Keys with JWT token succeeds
   - [ ] Test revoking API Key with JWT token succeeds
   - [ ] Test using API Key (not JWT) on Dashboard endpoints fails
   - [ ] Test using JWT token on LLM endpoints fails (when implemented)

#### Acceptance Criteria for Phase 1 Completion:

✅ User can login and receive JWT token
✅ User can create API Keys using JWT token
✅ User can list API Keys using JWT token
✅ User can revoke API Keys using JWT token
✅ Circular dependency is eliminated
✅ All tests pass
✅ Documentation is updated

### Phase 2: Future Enhancement (Option B) - 3-5 Days

**Goal**: Migrate to ERC-4361 (SIWE) for better RainbowKit integration.

#### Tasks:

1. **Research SIWE Integration**
   - [ ] Review ERC-4361 specification
   - [ ] Test RainbowKit SIWE support
   - [ ] Identify Go libraries for SIWE validation (spruceid/siwe-go)

2. **Replace EIP-712 with SIWE**
   - [ ] Update nonce/login endpoints to use SIWE message format
   - [ ] Replace signature verification with SIWE library
   - [ ] Update frontend to use RainbowKit's SIWE hooks
   - [ ] Migrate all tests to new signature format

3. **Testing and Validation**
   - [ ] End-to-end test with RainbowKit
   - [ ] Verify cross-browser compatibility
   - [ ] Performance testing

**Dependencies**: Phase 1 must be completed first

---

## Files Requiring Changes

### Immediate Changes (Phase 1)

| File | Change Type | Description |
|------|-------------|-------------|
| `internal/controller/auth_controller.go` | ✏️ Edit | Add JWT token to LoginResponse |
| `internal/service/auth_service.go` | ✏️ Edit | Add GenerateJWTToken() method |
| `internal/middleware/auth_middleware.go` | ✏️ Edit | Rename RequireAuth() → RequireAPIKey() |
| `internal/middleware/jwt_middleware.go` | ➕ New | Create JWT validation middleware |
| `internal/handler/auth_handler.go` | ✏️ Edit | Update route registration to use RequireJWT() |
| `cmd/server/main.go` | ✏️ Edit | Add JWT_SECRET config loading |
| `.env.example` | ✏️ Edit | Add JWT_SECRET variable |
| `tests/integration/auth_test.go` | ✏️ Edit | Update tests to validate JWT tokens |
| `internal/middleware/auth_middleware_test.go` | ➕ New | Add JWT middleware tests |
| `/home/raven/workspace/bmad/_bmad-output/architecture.md` | ✏️ Edit | Add "Authentication Architecture" section |
| `/home/raven/workspace/bmad/_bmad-output/implementation-artifacts/1-2-wallet-connection-and-user-authentication.md` | ✏️ Edit | Update acceptance criteria to include JWT |
| `/home/raven/workspace/bmad/_bmad-output/implementation-artifacts/1-4-api-key-validation-middleware.md` | ✏️ Edit | Clarify it validates API Keys only |

### Future Changes (Phase 2)

| File | Change Type | Description |
|------|-------------|-------------|
| `internal/service/auth_service.go` | ✏️ Edit | Replace EIP-712 with SIWE verification |
| `frontend/hooks/useAuth.ts` | ✏️ Edit | Use RainbowKit SIWE hooks |
| All test files | ✏️ Edit | Update signature fixtures to SIWE format |

---

## Testing Strategy

### Unit Tests

1. **JWT Token Generation**:
   - Test token generation with valid user ID
   - Test token includes correct claims (user_id, exp, iat)
   - Test token expiration (default 24 hours)

2. **JWT Token Validation**:
   - Test valid token passes
   - Test expired token rejected
   - Test tampered token rejected
   - Test token with invalid signature rejected
   - Test missing Authorization header rejected

3. **Middleware Behavior**:
   - Test `RequireJWT()` accepts JWT tokens
   - Test `RequireJWT()` rejects API Keys
   - Test `RequireAPIKey()` accepts API Keys
   - Test `RequireAPIKey()` rejects JWT tokens

### Integration Tests

1. **Login Flow**:
   ```go
   func TestLogin_ReturnsJWTToken(t *testing.T) {
       // POST /auth/nonce
       nonceResp := getNonce(t, walletAddress)

       // Sign EIP-712 message
       signature := signMessage(t, nonceResp.Nonce, nonceResp.Timestamp)

       // POST /auth/login
       loginResp := login(t, walletAddress, nonceResp.Nonce, nonceResp.Timestamp, signature)

       // Assert JWT token is returned
       assert.NotEmpty(t, loginResp.Token)
       assert.True(t, strings.HasPrefix(loginResp.Token, "eyJ")) // JWT starts with eyJ
   }
   ```

2. **API Key Management with JWT**:
   ```go
   func TestCreateAPIKey_WithJWT_Success(t *testing.T) {
       // Login to get JWT token
       token := loginAndGetToken(t, walletAddress)

       // POST /auth/api-keys with JWT
       req := createAPIKeyRequest(t, token, "My Key")

       // Assert API key created
       assert.NotEmpty(t, req.APIKey)
       assert.True(t, strings.HasPrefix(req.APIKey, "0g_"))
   }

   func TestCreateAPIKey_WithAPIKey_Rejected(t *testing.T) {
       // Try to use API Key to create API Key (should fail)
       existingAPIKey := "0g_abc123..."

       req := createAPIKeyRequestWithAPIKey(t, existingAPIKey, "New Key")

       // Assert request rejected
       assert.Equal(t, 401, req.StatusCode)
       assert.Contains(t, req.Error, "Invalid token")
   }
   ```

3. **End-to-End Workflow**:
   ```go
   func TestFullAuthWorkflow(t *testing.T) {
       // 1. Get nonce
       nonceResp := getNonce(t, walletAddress)

       // 2. Login and get JWT token
       token := login(t, walletAddress, nonceResp.Nonce, signature)

       // 3. Create API Key using JWT
       apiKey := createAPIKey(t, token, "Test Key")

       // 4. List API Keys using JWT
       keys := listAPIKeys(t, token)
       assert.Len(t, keys, 1)
       assert.Equal(t, "Test Key", keys[0].Name)

       // 5. Use API Key for LLM call (future Epic 3)
       // resp := chatCompletion(t, apiKey, "Hello")
       // assert.NotEmpty(t, resp.Choices)

       // 6. Revoke API Key using JWT
       revokeAPIKey(t, token, keys[0].ID)

       // 7. Verify API Key is revoked
       keys2 := listAPIKeys(t, token)
       assert.NotNil(t, keys2[0].RevokedAt)
   }
   ```

---

## Security Considerations

### JWT Token Security

1. **Token Expiration**: Set reasonable expiration (24 hours recommended)
2. **Secret Key**: Use strong JWT_SECRET (min 32 bytes random)
3. **Algorithm**: Use HS256 or RS256 (avoid none algorithm)
4. **Claims**: Include only necessary info (user_id, exp, iat)
5. **Refresh Tokens**: Consider adding refresh token mechanism for long sessions

### API Key Security (Already Implemented)

✅ API Keys are SHA-256 hashed before storage
✅ API Keys are never logged or returned after creation
✅ API Keys support expiration and revocation
✅ API Keys are validated on every request

### Additional Recommendations

1. **Rate Limiting**: Add rate limiting to login endpoint (prevent brute force)
2. **HTTPS Only**: Enforce HTTPS in production (NFR-S2)
3. **Token Refresh**: Implement refresh token mechanism
4. **Audit Logging**: Log all authentication attempts and API Key operations

---

## Metrics and Monitoring

### Metrics to Track

1. **Authentication Success/Failure Rate**:
   - `auth_login_attempts_total{result="success|failure"}`
   - `auth_jwt_validation_total{result="valid|invalid|expired"}`
   - `auth_apikey_validation_total{result="valid|invalid|expired"}`

2. **API Key Usage**:
   - `apikeys_created_total`
   - `apikeys_revoked_total`
   - `apikeys_active_count`

3. **Performance**:
   - `auth_jwt_validation_duration_seconds`
   - `auth_apikey_validation_duration_seconds`

### Alerts

1. **High Failure Rate**: Alert if login failure rate > 10%
2. **JWT Validation Failures**: Alert if expired/invalid JWT rate > 5%
3. **API Key Exhaustion**: Alert if user has > 50 active API Keys

---

## Conclusion

The current authentication architecture has a **critical circular dependency** that prevents the system from functioning. The root cause is conflating Dashboard session authentication (should use JWT) with API call authentication (should use API Keys).

**Immediate Action Required**:
1. Implement Option A (Add JWT Layer) within 1-2 days
2. Update documentation to clearly separate the two authentication scenarios
3. Add comprehensive tests to prevent regression

**Recommended Future Enhancement**:
1. Migrate to ERC-4361 (SIWE) for better RainbowKit integration (Phase 2)

**Blockers Resolved**:
- ✅ Users can now create their first API Key (using JWT from login)
- ✅ Users can manage multiple API Keys (using JWT session)
- ✅ Users can use API Keys for LLM calls (once Epic 3 is implemented)

---

## References

- **EIP-712**: https://eips.ethereum.org/EIPS/eip-712
- **ERC-4361 (SIWE)**: https://eips.ethereum.org/EIPS/eip-4361
- **RainbowKit SIWE**: https://www.rainbowkit.com/docs/authentication
- **JWT Best Practices**: https://datatracker.ietf.org/doc/html/rfc8725
- **OpenAI API Authentication**: https://platform.openai.com/docs/api-reference/authentication

---

**Document Version**: 1.0
**Last Updated**: 2025-12-26
**Status**: Awaiting User Approval for Implementation
**Next Step**: User decision on Option A (JWT + EIP-712) vs Option B (JWT + SIWE)
