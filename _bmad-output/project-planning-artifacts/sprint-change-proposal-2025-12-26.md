# Sprint变更提议 - 认证架构修复
**日期**: 2025-12-26
**项目**: 0G Router
**触发Story**: 1.4 - API Key验证中间件
**严重程度**: 🔴 关键 - 阻碍功能完成
**范围分类**: 中等 - 需要开发团队协调

---

## 1. 问题摘要

### 核心问题
当前认证实现存在**循环依赖**,导致用户无法创建第一个API Key:

```
用户想创建API Key
  ↓
调用: POST /v1/auth/api-keys
  ↓
端点受RequireAuth()保护
  ↓
RequireAuth()验证API Key
  ↓
❌ 用户还没有API Key!
  ↓
请求被拒绝: 401 Unauthorized
```

**不可能性**: 用户需要API Key才能创建API Key,第一个API Key永远无法创建。

### 发现背景
在完成Story 1.4 (API Key验证中间件)并运行集成测试后,用户Raven识别了此问题:

> "我看现在的 api key 和 user login 的逻辑有点奇怪...整个逻辑混乱了"

**根本原因**:
1. 架构文档没有明确区分两种认证场景
2. Dashboard session认证(应使用JWT)和API调用认证(应使用API Key)被混淆
3. Login端点只返回User对象,没有JWT token
4. API Key管理端点错误地使用API Key认证而非JWT认证

### 证据
- **`internal/handler/auth_handler.go:33-40`**: Protected endpoints使用`authMiddleware.RequireAuth()`
- **`internal/middleware/auth_middleware.go:24`**: 中间件明确验证"API key from Authorization header"
- **`internal/controller/auth_controller.go:42-44`**: LoginResponse只包含`User`字段,无`Token`字段
- **`architecture.md`**: 显示`POST /auth/verify-wallet → 验证签名 + 生成 API Key`,暗示直接生成API Key而非JWT session

---

## 2. 影响分析

### Epic影响

#### Epic 1: 用户认证与 API Key 管理
**状态**: 🔴 需要修改
**影响**: 高

**需要的变更**:
- Story 1.2需要增强以在login响应中生成并返回JWT token
- Story 1.4需要澄清为"API Key验证中间件"(仅用于LLM端点)
- 新增Story 1.4b "JWT Token验证中间件"(用于Dashboard端点)
- Story 1.6需要更新路由注册使用JWT中间件而非API Key中间件

**功能需求影响**:
- ✅ FR13 (使用钱包签名生成API Key): 仍有效,但需JWT认证才能调用
- ❌ FR14 (列出API Keys): **当前无法实现** - 需API Key才能列出API Keys
- ❌ FR15 (撤销API Key): **当前无法实现** - 需API Key才能撤销API Keys
- ✅ FR16-FR19: API Key验证功能正确实现

#### Epic 2: 账户充值与余额管理
**状态**: ⚠️ 需要澄清
**影响**: 中

**需要的变更**:
- Story 2.2-2.6的充值/提现端点应该使用JWT认证(Dashboard操作)
- 需要在Story中明确指定使用JWT中间件保护这些端点

#### Epic 3: 基础AI推理服务(MVP)
**状态**: ✅ 设计正确
**影响**: 无

**说明**: LLM推理端点(`/v1/chat/completions`, `/v1/models`)正确规划为使用API Key认证,无需变更。

#### Epic 4-7
**状态**: ✅ 不受影响
**影响**: 无

### 文档冲突分析

#### PRD (Product Requirements Document)
**冲突**: ❌ 无核心冲突
**需要调整**: 轻微

- MVP范围不需要改变
- 功能需求FR13-FR19仍然有效
- 需要在实施细节中澄清两种认证机制

#### Architecture.md
**冲突**: ⚠️ 有歧义
**需要调整**: 中等

**需要更新的部分**:
1. **第2.1节 "Wallet签名验证与API Key生成"**
   - 当前: 显示`POST /auth/verify-wallet → 验证签名 + 生成 API Key`
   - 更新为: `POST /auth/login → 验证签名 + 生成 JWT Token`
   - 说明: API Key通过authenticated请求创建

2. **API端点列表**
   - 增加认证方法标注
   - Dashboard管理端点: `Authorization: Bearer <JWT>`
   - LLM推理端点: `Authorization: Bearer <API_KEY>`

3. **认证流程部分**
   - 增加新章节: "认证架构"
   - 明确区分两种认证场景:
     - **场景1: Dashboard会话认证** (钱包登录 → JWT token → 管理API Keys)
     - **场景2: API调用认证** (API Key → 调用LLM服务)

#### Story文件
**需要更新的Story文件**:

1. **`1-2-wallet-connection-and-user-authentication.md`**
   - 更新验收标准: Login响应必须包含JWT token
   - 增加JWT token规范(过期时间、claims等)

2. **`1-4-api-key-validation-middleware.md`**
   - 澄清标题为"API Key验证中间件(用于LLM端点)"
   - 说明此中间件仅用于推理服务端点,不用于Dashboard

3. **新建 `1-4b-jwt-token-validation-middleware.md`**
   - 创建新Story描述JWT验证中间件
   - 定义JWT生成、验证和过期策略

4. **`1-6-api-key-management-endpoints.md`**
   - 更新验收标准: "Given I am authenticated with JWT token"
   - 更新路由注册示例使用`RequireJWT()`而非`RequireAuth()`

#### 测试文件
**需要更新**:
- `tests/integration/auth_test.go`: 验证login返回JWT token
- 新增JWT中间件测试用例
- 更新API Key管理测试使用JWT token而非API Key

---

## 3. 推荐方法

### 选择的路径: 直接调整(选项1)

**方法**: 在现有Epic 1结构内添加JWT认证层,保持API Key验证逻辑不变。

### 理由

| 因素 | 评估 | 说明 |
|------|------|------|
| **实施工作量** | 低(1-2天) | 只需添加JWT生成/验证逻辑,现有代码保持不变 |
| **技术风险** | 低 | JWT是成熟标准,Go有可靠的库(`github.com/golang-jwt/jwt/v5`) |
| **团队士气** | 积极 | 快速识别并修复问题,展示敏捷响应能力 |
| **长期可持续性** | 高 | 清晰分离关注点,符合行业最佳实践 |
| **时间表影响** | 无延误 | 修复可在1-2天内完成,Epic 1按时交付 |
| **MVP影响** | 无 | 所有MVP功能仍可按计划实现 |

**替代方案考虑**:
- ❌ **回滚Story 1.4**: 不合理 - 现有代码正确,只是应用场景不对
- ❌ **缩减MVP范围**: 不必要 - 问题可以快速修复

### 技术方案: Option A (JWT + EIP-712)

**方案**: 在现有EIP-712钱包认证基础上增加JWT token层

**优点**:
- ✅ 最小代码改动
- ✅ 保留已实现的EIP-712签名验证
- ✅ 所有现有测试继续有效
- ✅ 快速实施(1-2天)

**缺点**:
- ⚠️ 使用自定义EIP-712而非标准SIWE (ERC-4361)
- ⚠️ RainbowKit原生支持SIWE,可能需要适配器

**替代方案(未来增强)**:
- **Option B**: 迁移到ERC-4361 (SIWE) + JWT
  - 更标准化,更好的RainbowKit集成
  - 需要3-5天重构EIP-712相关代码
  - 可作为Phase 2改进

---

## 4. 详细变更提议

### 代码变更

#### 变更 1: 增强LoginResponse返回JWT Token

**文件**: `internal/controller/auth_controller.go`
**部分**: LoginResponse结构体和Login方法

**当前代码**:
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
        User: user,
    }, nil
}
```

**新代码**:
```go
// LoginResponse represents the login response
type LoginResponse struct {
    User  *model.User `json:"user"`
    Token string      `json:"token"`  // ✅ 添加JWT token字段
}

func (ctrl *AuthController) Login(req LoginRequest) (*LoginResponse, error) {
    user, err := ctrl.authService.AuthenticateWithWallet(...)
    if err != nil {
        return nil, fmt.Errorf("authentication failed: %w", err)
    }

    // ✅ 生成JWT token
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

**理由**: Login必须返回JWT token用于后续Dashboard操作的认证

---

#### 变更 2: 在AuthService中添加JWT Token生成

**文件**: `internal/service/auth_service.go`
**部分**: 新增GenerateJWTToken方法

**新增代码**:
```go
import (
    "time"
    "github.com/golang-jwt/jwt/v5"
)

// GenerateJWTToken generates a JWT token for the user
func (s *AuthService) GenerateJWTToken(userID int64) (string, error) {
    // Token expires in 24 hours
    expirationTime := time.Now().Add(24 * time.Hour)

    // Create claims
    claims := jwt.MapClaims{
        "user_id": userID,
        "exp":     expirationTime.Unix(),
        "iat":     time.Now().Unix(),
    }

    // Create token
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)

    // Sign token with secret
    tokenString, err := token.SignedString([]byte(s.jwtSecret))
    if err != nil {
        return "", fmt.Errorf("failed to sign token: %w", err)
    }

    return tokenString, nil
}
```

**理由**: 需要JWT生成逻辑用于创建session tokens

---

#### 变更 3: 创建JWT验证中间件

**文件**: `internal/middleware/jwt_middleware.go` (新文件)
**部分**: 完整文件

**新增代码**:
```go
package middleware

import (
    "net/http"
    "strings"
    "github.com/gin-gonic/gin"
    "github.com/golang-jwt/jwt/v5"
)

// RequireJWT validates JWT token from Authorization header
// Sets user in context if valid
func (m *AuthMiddleware) RequireJWT() gin.HandlerFunc {
    return func(c *gin.Context) {
        // Get Authorization header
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

        // Extract token
        tokenString := strings.TrimPrefix(authHeader, "Bearer ")

        // Parse and validate JWT token
        token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
            // Validate signing method
            if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
                return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
            }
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

        // Extract user ID from claims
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

        // Set user in context
        c.Set("user", user)
        c.Set("userID", user.ID)
        c.Next()
    }
}
```

**理由**: Dashboard管理端点需要JWT验证,与API Key验证分离

---

#### 变更 4: 重命名中间件方法以明确用途

**文件**: `internal/middleware/auth_middleware.go`
**部分**: RequireAuth方法

**当前方法名**:
```go
// RequireAuth middleware validates API key from Authorization header
func (m *AuthMiddleware) RequireAuth() gin.HandlerFunc {
```

**新方法名**:
```go
// RequireAPIKey middleware validates API key from Authorization header
// Use this for LLM inference endpoints (/v1/chat/completions, /v1/models)
func (m *AuthMiddleware) RequireAPIKey() gin.HandlerFunc {
```

**理由**: 方法名应明确表明它验证API Key,避免与JWT认证混淆

---

#### 变更 5: 更新路由注册使用正确的中间件

**文件**: `internal/handler/auth_handler.go`
**部分**: RegisterRoutes方法

**当前代码**:
```go
// Protected endpoints (require authentication)
protected := auth.Group("")
protected.Use(authMiddleware.RequireAuth())  // ❌ 错误: 使用API Key验证
{
    protected.GET("/me", h.GetCurrentUser)
    protected.POST("/api-keys", h.CreateAPIKey)
    protected.GET("/api-keys", h.ListAPIKeys)
    protected.DELETE("/api-keys/:id", h.RevokeAPIKey)
}
```

**新代码**:
```go
// Protected endpoints (require JWT session)
protected := auth.Group("")
protected.Use(authMiddleware.RequireJWT())  // ✅ 正确: 使用JWT验证
{
    protected.GET("/me", h.GetCurrentUser)
    protected.POST("/api-keys", h.CreateAPIKey)
    protected.GET("/api-keys", h.ListAPIKeys)
    protected.DELETE("/api-keys/:id", h.RevokeAPIKey)
}
```

**理由**: Dashboard管理端点必须使用JWT session认证,不是API Key认证

---

#### 变更 6: 添加JWT_SECRET配置

**文件**: `.env.example`
**部分**: 新增环境变量

**新增内容**:
```env
# JWT Authentication
JWT_SECRET=your-secret-key-min-32-chars-change-in-production
JWT_EXPIRATION_HOURS=24
```

**文件**: `cmd/server/main.go`
**部分**: 配置加载

**新增代码**:
```go
// Get JWT configuration
jwtSecret := getEnv("JWT_SECRET", "")
if jwtSecret == "" {
    log.Fatal("JWT_SECRET environment variable is required")
}
if len(jwtSecret) < 32 {
    log.Fatal("JWT_SECRET must be at least 32 characters long")
}

// Initialize services with JWT secret
authService := service.NewAuthService(userRepo, apiKeyRepo, nonceStore, chainID, verifyingContract, jwtSecret)
```

**理由**: JWT签名需要安全的密钥,必须通过环境变量配置

---

#### 变更 7: 更新中间件初始化

**文件**: `internal/middleware/auth_middleware.go`
**部分**: 构造函数

**当前代码**:
```go
type AuthMiddleware struct {
    authService *service.AuthService
}

func NewAuthMiddleware(authService *service.AuthService) *AuthMiddleware {
    return &AuthMiddleware{
        authService: authService,
    }
}
```

**新代码**:
```go
type AuthMiddleware struct {
    authService *service.AuthService
    jwtSecret   string  // ✅ 添加JWT密钥字段
}

func NewAuthMiddleware(authService *service.AuthService, jwtSecret string) *AuthMiddleware {
    return &AuthMiddleware{
        authService: authService,
        jwtSecret:   jwtSecret,
    }
}
```

**理由**: JWT中间件需要访问密钥来验证token

---

### 测试变更

#### 变更 8: 更新集成测试验证JWT Token

**文件**: `tests/integration/auth_test.go`
**部分**: TestLogin测试

**当前测试**:
```go
func TestLogin_ReturnsUser(t *testing.T) {
    // ... setup and sign message ...

    loginResp := login(t, walletAddress, nonce, timestamp, signature)

    // Assert user is returned
    assert.NotEmpty(t, loginResp.User)
    assert.Equal(t, walletAddress, loginResp.User.WalletAddress)
}
```

**新测试**:
```go
func TestLogin_ReturnsUserAndJWTToken(t *testing.T) {
    // ... setup and sign message ...

    loginResp := login(t, walletAddress, nonce, timestamp, signature)

    // Assert user is returned
    assert.NotEmpty(t, loginResp.User)
    assert.Equal(t, walletAddress, loginResp.User.WalletAddress)

    // ✅ Assert JWT token is returned
    assert.NotEmpty(t, loginResp.Token)
    assert.True(t, strings.HasPrefix(loginResp.Token, "eyJ")) // JWT starts with eyJ

    // ✅ Validate token can be parsed
    token, err := jwt.Parse(loginResp.Token, ...)
    assert.NoError(t, err)
    assert.True(t, token.Valid)
}
```

**理由**: 确保login正确返回JWT token

---

#### 变更 9: 新增JWT中间件测试

**文件**: `internal/middleware/jwt_middleware_test.go` (新文件)
**部分**: 完整测试套件

**新增测试**:
```go
func TestJWTMiddleware_ValidToken(t *testing.T)
func TestJWTMiddleware_ExpiredToken(t *testing.T)
func TestJWTMiddleware_InvalidSignature(t *testing.T)
func TestJWTMiddleware_MissingHeader(t *testing.T)
func TestJWTMiddleware_MalformedToken(t *testing.T)
```

**理由**: 全面测试JWT验证的所有场景

---

#### 变更 10: 更新API Key管理测试使用JWT

**文件**: `tests/integration/auth_test.go`
**部分**: API Key管理测试

**当前测试**:
```go
func TestCreateAPIKey_Success(t *testing.T) {
    // Setup: Create a user and API key for authentication
    existingAPIKey := createAPIKeyDirectly(t, userID)  // ❌ 循环依赖!

    // Call endpoint with API key
    req := createAPIKeyRequest(t, existingAPIKey, "New Key")
}
```

**新测试**:
```go
func TestCreateAPIKey_Success(t *testing.T) {
    // Setup: Login to get JWT token
    jwtToken := loginAndGetJWTToken(t, walletAddress)  // ✅ 使用JWT

    // Call endpoint with JWT token
    req := createAPIKeyRequest(t, jwtToken, "New Key")

    // Assert API key created successfully
    assert.NotEmpty(t, req.APIKey)
    assert.True(t, strings.HasPrefix(req.APIKey, "0g_"))
}
```

**理由**: 验证使用JWT token可以成功创建API Key

---

### 文档变更

#### 变更 11: 更新架构文档

**文件**: `/home/raven/workspace/bmad/_bmad-output/architecture.md`
**部分**: 第2.1节 "Wallet签名验证与API Key生成"

**当前内容**:
```markdown
#### 2.1 Wallet 签名验证与 API Key 生成

**决策**: EIP-712 签名 + 随机 Token API Key

POST   /auth/wallet-challenge        # 生成钱包签名挑战
POST   /auth/verify-wallet           # 验证签名 + 生成 API Key
```

**新内容**:
```markdown
#### 2.1 双重认证架构

**决策**: EIP-712 签名 + JWT Session + API Key

**认证架构概览**:

系统使用两种独立的认证机制,分别服务不同的使用场景:

1. **Dashboard Session认证** (JWT Token)
   - 用途: Web Dashboard管理操作
   - 流程: 钱包登录 → JWT Token → 管理账户和API Keys
   - 端点: `/v1/auth/me`, `/v1/auth/api-keys/*`, `/v1/account/*`
   - Header: `Authorization: Bearer <JWT_TOKEN>`

2. **API调用认证** (API Key)
   - 用途: AI推理服务请求
   - 流程: 用API Key调用LLM端点
   - 端点: `/v1/chat/completions`, `/v1/models`
   - Header: `Authorization: Bearer <API_KEY>`

**端点**:
```
POST   /v1/auth/nonce                # 生成钱包签名挑战
POST   /v1/auth/login                # 验证签名 + 返回JWT Token
GET    /v1/auth/me                   # 查询当前用户 (需要JWT)
POST   /v1/auth/api-keys             # 创建API Key (需要JWT)
GET    /v1/auth/api-keys             # 列出API Keys (需要JWT)
DELETE /v1/auth/api-keys/:id         # 撤销API Key (需要JWT)
```

**JWT Token规范**:
- 签名算法: HS256
- 过期时间: 24小时
- Claims: `user_id`, `exp`, `iat`
- 密钥: 通过JWT_SECRET环境变量配置(最少32字符)

**完整用户流程**:
1. 用户连接MetaMask钱包
2. 前端调用`POST /v1/auth/nonce`获取nonce
3. 用户签名EIP-712结构化消息
4. 前端调用`POST /v1/auth/login`提交签名
5. 后端验证签名,返回User对象和JWT Token
6. 前端存储JWT Token到localStorage
7. 用户在Dashboard创建API Key(使用JWT Token认证)
8. 用户在应用代码中使用API Key调用LLM服务
```

**理由**: 明确区分两种认证场景,避免未来混淆

---

#### 变更 12: 更新Story 1.2验收标准

**文件**: `/home/raven/workspace/bmad/_bmad-output/implementation-artifacts/1-2-wallet-connection-and-user-authentication.md`
**部分**: 验收标准

**在现有标准后添加**:
```markdown
**And** the system returns 200 with {"user": {...}, "token": "eyJ..."}
**And** the token is a valid JWT token with HS256 signature
**And** the token contains claims: user_id, exp (expiration), iat (issued at)
**And** the token expires in 24 hours from issuance
**And** if signature is valid but token generation fails, return 500 "Failed to generate session token"
```

**理由**: 明确Login必须返回JWT token

---

#### 变更 13: 创建新Story 1.4b

**文件**: `/home/raven/workspace/bmad/_bmad-output/implementation-artifacts/1-4b-jwt-token-validation-middleware.md` (新文件)

**内容**:
```markdown
# Story 1.4b: JWT Token验证中间件

## Story
As a developer,
I want to implement JWT token authentication middleware,
So that Dashboard management endpoints are protected by session authentication.

## Acceptance Criteria

**Given** a user has logged in and received JWT token "eyJhbGc..."
**When** the user calls a protected Dashboard endpoint with header "Authorization: Bearer eyJhbGc..."
**Then** the middleware extracts and validates the JWT token
**And** if token is valid and not expired, the middleware loads the User and sets user_id and *User into gin.Context
**And** the request proceeds to the handler
**And** if token is invalid, return 401 with {"error": {"message": "Invalid token", "type": "authentication_error"}}
**And** if token is expired, return 401 with {"error": {"message": "Token expired", "type": "authentication_error"}}
**And** if Authorization header is missing, return 401 with {"error": {"message": "Missing Authorization header", "type": "authentication_error"}}
**And** if token signature is invalid, return 401 "Invalid token signature"
**And** token validation completes within 100ms

## Implementation Tasks
- [ ] Create `internal/middleware/jwt_middleware.go`
- [ ] Implement `RequireJWT()` gin middleware
- [ ] Add JWT parsing and validation logic
- [ ] Extract user_id from token claims
- [ ] Load user from database and set in context
- [ ] Add comprehensive unit tests for JWT middleware
- [ ] Update AuthMiddleware to include jwtSecret field
- [ ] Update middleware initialization in main.go

## Dependencies
- Story 1.2 (JWT token generation in login)
- JWT library: `github.com/golang-jwt/jwt/v5`

## Testing
- Unit tests: Valid token, expired token, invalid signature, missing header
- Integration tests: Full login + protected endpoint call workflow
```

**理由**: JWT中间件需要独立的Story描述和验收标准

---

#### 变更 14: 更新Story 1.4标题澄清

**文件**: `/home/raven/workspace/bmad/_bmad-output/implementation-artifacts/1-4-api-key-validation-middleware.md`
**部分**: 标题和描述

**当前标题**:
```markdown
# Story 1.4: API Key验证中间件
```

**新标题**:
```markdown
# Story 1.4: API Key验证中间件 (用于LLM端点)

**注意**: 此中间件仅用于AI推理服务端点(`/v1/chat/completions`, `/v1/models`)。
Dashboard管理端点使用JWT Token认证,见Story 1.4b。
```

**理由**: 明确此中间件的应用范围,避免误用

---

#### 变更 15: 更新Story 1.6验收标准

**文件**: `/home/raven/workspace/bmad/_bmad-output/implementation-artifacts/1-6-api-key-management-endpoints.md`
**部分**: 验收标准

**当前**:
```markdown
**Given** I am authenticated with user_id = 123
```

**更新为**:
```markdown
**Given** I am authenticated with JWT token (user_id = 123)
**When** I call GET /v1/auth/api-keys with header "Authorization: Bearer <JWT_TOKEN>"
```

**当前路由示例**:
```go
protected.Use(authMiddleware.RequireAuth())
```

**更新为**:
```go
protected.Use(authMiddleware.RequireJWT())  // Use JWT auth for management endpoints
```

**理由**: 明确API Key管理端点使用JWT认证

---

### 依赖项变更

#### 变更 16: 添加JWT库依赖

**文件**: `go.mod`
**操作**: 添加依赖

**命令**:
```bash
go get github.com/golang-jwt/jwt/v5
```

**理由**: JWT生成和验证需要专业的库

---

## 5. 实施移交

### 变更范围分类

**分类**: 🟡 中等

**理由**:
- 涉及多个文件(12个文件需要修改/创建)
- 需要开发团队协调实施和测试
- 但不需要PM/架构师级别的战略决策
- 技术方案明确,风险可控

### 移交接收方

#### 主要责任: 开发团队
**任务**:
1. 实施所有代码变更(变更1-10)
2. 执行所有测试并确保通过
3. 更新文档(变更11-15)
4. 添加JWT库依赖(变更16)
5. 进行代码审查

**预估工作量**: 1-2天

**里程碑**:
- Day 1 AM: 实施JWT生成和验证逻辑
- Day 1 PM: 更新路由和中间件,编写测试
- Day 2 AM: 完成所有测试并通过
- Day 2 PM: 更新文档,代码审查

#### 次要责任: 产品负责人
**任务**:
1. 审查更新的Story验收标准
2. 确认Sprint目标仍可按时完成
3. 批准Sprint Change Proposal

**所需时间**: 1小时

#### 可选: 架构师
**任务**:
1. 审查JWT实现的安全性
2. 确认JWT密钥管理策略
3. 审查双重认证架构设计

**所需时间**: 2小时

### 实施检查清单

**Phase 1: 代码实施** (Day 1)
- [ ] 添加JWT库依赖 (`go get github.com/golang-jwt/jwt/v5`)
- [ ] 在AuthService中实现`GenerateJWTToken()`
- [ ] 更新LoginResponse结构体添加Token字段
- [ ] 更新Login控制器调用JWT生成
- [ ] 创建`internal/middleware/jwt_middleware.go`
- [ ] 实现`RequireJWT()`中间件
- [ ] 重命名`RequireAuth()`为`RequireAPIKey()`
- [ ] 更新AuthMiddleware构造函数接收jwtSecret
- [ ] 在main.go中加载JWT_SECRET配置
- [ ] 更新auth_handler.go路由注册使用`RequireJWT()`

**Phase 2: 测试** (Day 1-2)
- [ ] 创建JWT中间件单元测试
- [ ] 更新集成测试验证JWT token返回
- [ ] 更新API Key管理测试使用JWT
- [ ] 执行所有测试并确保通过
- [ ] 修复任何失败的测试

**Phase 3: 文档** (Day 2)
- [ ] 更新architecture.md添加双重认证架构章节
- [ ] 更新Story 1.2验收标准
- [ ] 创建新Story 1.4b文件
- [ ] 更新Story 1.4添加范围说明
- [ ] 更新Story 1.6验收标准
- [ ] 更新sprint-status.yaml标记变更

**Phase 4: 审查和部署** (Day 2)
- [ ] 代码审查
- [ ] 安全审查(JWT密钥管理)
- [ ] 更新.env.example
- [ ] 部署到开发环境
- [ ] 端到端测试

### 成功标准

变更成功实施的标志:

✅ **功能标准**:
1. 用户可以登录并接收JWT token
2. 用户可以使用JWT token创建API Key
3. 用户可以使用JWT token列出和撤销API Keys
4. 循环依赖被消除
5. 所有Epic 1的Story可以完成

✅ **技术标准**:
1. 所有单元测试通过(目标>65个测试)
2. 所有集成测试通过
3. JWT token正确验证和过期
4. API Key仍然正确用于LLM端点(一旦实施)

✅ **文档标准**:
1. 架构文档清晰描述双重认证
2. 所有Story验收标准准确反映JWT使用
3. README.md包含JWT配置说明

---

## 6. 风险和缓解措施

### 识别的风险

| 风险 | 可能性 | 影响 | 缓解措施 |
|------|--------|------|----------|
| JWT密钥泄露 | 低 | 高 | • 强制最小32字符密钥<br>• 通过环境变量配置<br>• 不提交到版本控制<br>• 生产环境使用强随机密钥 |
| Token过期处理不当 | 中 | 低 | • 前端实施自动刷新逻辑(未来)<br>• 清晰的过期错误消息<br>• 24小时过期时间平衡安全和UX |
| 中间件应用混淆 | 低 | 中 | • 清晰的方法命名(`RequireJWT` vs `RequireAPIKey`)<br>• 代码注释说明使用场景<br>• 文档明确两种认证场景 |
| 测试覆盖不足 | 低 | 中 | • 综合测试计划(单元+集成)<br>• 代码审查检查测试覆盖率<br>• 端到端测试验证完整流程 |
| 与RainbowKit集成问题 | 中 | 低 | • 当前方案与RainbowKit兼容<br>• 未来可迁移到SIWE (Phase 2)<br>• 前端可使用适配器层 |

### 回滚计划

如果实施遇到重大问题:

**回滚步骤**:
1. 恢复到Story 1.4完成时的git commit
2. 移除JWT相关代码
3. 临时方案: Login直接生成并返回一个API Key
   - 用户初次登录自动获得第一个API Key
   - 可以用这个API Key创建更多API Keys
4. 标记为技术债务,在Epic 2之前修复

**回滚成本**: 半天工作量

**注意**: 回滚不是推荐方案,仅在极端情况下使用

---

## 7. 时间表影响

### Sprint时间轴

**当前Sprint状态**:
- Epic 1: 进行中
- 已完成: Story 1.1, 1.2, 1.3, 1.4
- 待办: Story 1.5, 1.6

**变更实施时间表**:
- **Day 1-2**: 实施JWT认证修复
- **Day 3**: 继续Story 1.5 (生成Signature-based API Key)
- **Day 4**: 完成Story 1.6 (API Key管理端点)
- **Day 5**: Epic 1 retrospective

**结论**:
✅ Epic 1仍可按时完成
✅ 无需调整Sprint目标
✅ 对Epic 2-7无影响

### 资源分配

**开发人员**: 1名全职开发者,1-2天
**代码审查**: 0.5天(可与开发并行)
**测试**: 包含在开发时间内
**文档更新**: 0.25天

**总工作量**: 1.5-2天

---

## 8. 附加说明

### 为什么选择JWT而非其他方案?

**考虑的替代方案**:
1. **Session Cookies**:
   - ❌ 不适合SPA和移动应用
   - ❌ CSRF保护复杂

2. **OAuth 2.0**:
   - ❌ 过度工程,我们不是OAuth provider
   - ❌ 增加复杂性

3. **直接使用API Key管理API Keys**:
   - ❌ 循环依赖无法解决
   - ❌ 安全风险高(API Key过于强大)

4. **JWT Token** (选择):
   - ✅ 无状态,易于水平扩展
   - ✅ 标准化,成熟的库
   - ✅ 适合SPA和移动应用
   - ✅ 可以设置短期过期
   - ✅ 明确分离session认证和API认证

### 未来增强考虑

**Phase 2 (可选,非阻碍)**:
1. **迁移到ERC-4361 (SIWE)**:
   - 替换自定义EIP-712为标准SIWE
   - 更好的RainbowKit原生集成
   - 工作量: 3-5天

2. **Refresh Token机制**:
   - 添加长期refresh token
   - 允许无缝token更新
   - 工作量: 1-2天

3. **JWT Token Rotation**:
   - 自动轮换JWT密钥
   - 提高安全性
   - 工作量: 2-3天

这些增强不是MVP必需的,可以在产品稳定后考虑。

---

## 9. 批准和签署

### 提议者
**姓名**: Claude (AI开发助手)
**日期**: 2025-12-26
**角色**: Sprint协调

### 待批准
**产品负责人**: [ ] 已审查和批准
**技术负责人**: [ ] 已审查和批准
**用户 (Raven)**: [ ] 已审查和批准

### 批准标准
- [ ] 问题陈述清晰准确
- [ ] 影响分析全面
- [ ] 推荐方案合理可行
- [ ] 变更提议具体可执行
- [ ] 时间表影响可接受
- [ ] 风险已识别并有缓解措施

---

## 附录: 参考文档

### 相关文档
- [认证架构分析](./AUTHENTICATION_ARCHITECTURE_ANALYSIS.md) - 详细技术分析
- [Epic 1: 用户认证与API Key管理](./epics.md#epic-1) - Epic定义
- [Story 1.2](./implementation-artifacts/1-2-wallet-connection-and-user-authentication.md) - 钱包连接
- [Story 1.4](./implementation-artifacts/1-4-api-key-validation-middleware.md) - API Key中间件
- [Sprint Status](./implementation-artifacts/sprint-status.yaml) - 当前进度

### 外部参考
- [JWT Best Practices (RFC 8725)](https://datatracker.ietf.org/doc/html/rfc8725)
- [EIP-712: Typed Structured Data](https://eips.ethereum.org/EIPS/eip-712)
- [ERC-4361: Sign-In with Ethereum](https://eips.ethereum.org/EIPS/eip-4361)
- [golang-jwt/jwt Documentation](https://github.com/golang-jwt/jwt)

---

**文档版本**: 1.0
**最后更新**: 2025-12-26
**状态**: 等待批准
**下一步**: 用户审查并批准此提议
