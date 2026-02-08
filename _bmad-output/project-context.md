---
project_name: 0G Router
created_at: 2025-12-25
last_updated: 2025-12-25
rule_count: 115
optimized_for_llm: true
last_updated: 2025-12-25
sections_completed: ["technology-stack", "language-rules", "framework-rules", "testing-rules", "code-quality", "critical-rules"]
status: complete
---

# Project Context for AI Agents

This document contains critical rules, patterns, and guidelines that AI agents MUST follow when implementing code for the 0G Router project. Focus on unobvious details and project-specific requirements.


## Technology Stack & Versions

**Backend Stack:**
- **Go 1.24.0** - REQUIRED: Latest stable, use generics and performance improvements
- **Gin v1.10.0** - Web framework for HTTP routing and middleware
- **GORM v1.25.11** - ORM fully compatible with MySQL 8.0
- **MySQL 8.0** - Primary database, uses JSON fields and window functions
- **Redis 7.x** - Caching and distributed locks, AOF persistence mode
- **go-ethereum v1.14.12** - Blockchain integration

**Frontend Stack:**
- **Next.js 14** - CRITICAL: Use App Router ONLY, NOT Pages Router
- **React 18.2** - Concurrent rendering features enabled
- **TypeScript 5.x** - Strict mode MUST be enabled
- **wagmi 2.x** - Web3 React hooks
- **RainbowKit 2.x** - Wallet connection UI (must match wagmi 2.x)
- **Tailwind CSS** - Utility-first CSS framework

**Key Dependencies:**
- **Logrus v1.9.3** - Structured logging (JSON format in production)
- **Prometheus v1.19.1** - Metrics collection
- **Axios** - HTTP client for frontend API calls

**Version Constraints:**
⚠️ Next.js 14 App Router is NOT compatible with Pages Router patterns
⚠️ wagmi 2.x and RainbowKit 2.x versions must be paired correctly
⚠️ Go 1.24.0 required for specific generics and performance features used in codebase


## Language-Specific Rules

### Go Language Rules

**Import Organization:**
- Group 1: Standard library imports
- Group 2: Third-party library imports  
- Group 3: Local project imports
- Separate groups with blank lines

**Naming Conventions:**
- Exported identifiers: `PascalCase` (e.g., `ChatCompletion`, `SelectProvider`)
- Unexported identifiers: `camelCase` (e.g., `forwardToProvider`, `validateRequest`)
- Constants: `PascalCase` (e.g., `MaxRetries`, `DefaultTimeout`)
- Error variables: MUST start with `Err` prefix (e.g., `ErrInvalidAPIKey`, `ErrInsufficientCredit`)
- Receivers: Use short 1-2 letter names (e.g., `h *Handler`, `c *Controller`)

**Error Handling:**
- Use `AppError` type to wrap all business errors
- NEVER return `errors.New()` directly to HTTP layer
- Unified conversion to OpenAI format through `middleware/error.go`
- Use `c.Error(err)` in Gin handlers to log errors

**Concurrency Patterns:**
- Provider registry: `sync.RWMutex` (read-heavy workload)
- Credit deduction: MySQL row locks (`SELECT FOR UPDATE`)
- Sub-Account recharge: Redis distributed locks (`SETNX`)
- Async Trace writes: Buffered channel with capacity 1000

**Critical Anti-Patterns (Go):**
- ❌ DO NOT access database directly in Handler layer
- ❌ DO NOT use `c.JSON()` or Gin methods in Ctrl layer
- ❌ DO NOT bypass Repository layer to use GORM directly
- ❌ DO NOT acquire RWMutex write lock inside loops

### TypeScript Language Rules

**Type Definitions:**
- All functions MUST explicitly declare return types
- Avoid `any`, use `unknown` when type is genuinely unknown
- Props interface naming: `{ComponentName}Props` (e.g., `ConnectWalletProps`)
- API response types MUST match backend DTOs (camelCase format)

**Import Conventions:**
- React imports at top
- External library imports next
- Internal components/hooks/utils imports last
- Use path aliases: `@/components`, `@/lib`, `@/hooks`

**Async/Await Patterns:**
- All API calls MUST use `async/await` (NOT Promise chains)
- Wrap API calls in try-catch blocks
- Use `toast.error()` in catch blocks for user-friendly errors

**React Hooks Rules:**
- Custom hooks MUST start with `use` prefix
- State naming MUST use `{data, loading, error}` pattern
- Avoid calling APIs directly in hooks, use `lib/api.ts`

**Critical Anti-Patterns (TypeScript):**
- ❌ DO NOT use `useEffect` for API calls (use custom hooks instead)
- ❌ DO NOT mutate state directly (use setter functions)
- ❌ DO NOT hardcode API URLs in components (use environment variables)
- ❌ DO NOT forget to cleanup subscriptions in useEffect


## Framework-Specific Rules

### Gin Framework Rules

**Three-Layer Architecture Enforcement:**
- **Handler Layer**: ONLY handle HTTP request/response, call Ctrl layer
- **Ctrl Layer**: ONLY contain business logic, call Repository/Service/Proxy
- **Proxy Layer**: ONLY forward requests to external Providers

**Middleware Usage:**
- Auth middleware (`middleware/auth.go`) MUST run before all protected endpoints
- Error middleware (`middleware/error.go`) MUST be registered last
- Trace middleware (`middleware/trace.go`) generates `request_id` for each request
- Use `c.Set()` to pass data between middlewares, `c.Get()` to read

**Route Organization:**
```go
// OpenAI compatible endpoints (no /api prefix)
v1 := router.Group("/v1")
v1.POST("/chat/completions", handler.ChatCompletion)

// Dashboard API endpoints (/api/v1 prefix)
apiV1 := router.Group("/api/v1")
apiV1.GET("/credit", handler.GetCredit)
```

### Next.js 14 App Router Rules

**Route Structure:**
- Use `app/` directory (NOT `pages/` directory)
- `page.tsx` = route page
- `layout.tsx` = shared layout
- `loading.tsx` = loading state
- `error.tsx` = error boundary

**Server vs Client Components:**
- All components are Server Components by default
- Use `'use client'` ONLY when interaction needed
- Use `'use client'` for: hooks, event handlers, browser APIs

**Data Fetching Patterns:**
```typescript
// Server Component (preferred for initial data)
async function DashboardPage() {
  const data = await fetch('/api/v1/credit')
  return <CreditDisplay data={data} />
}

// Client Component (for dynamic data)
'use client'
function CreditBalance() {
  const { data, loading, error } = useCredit()
  if (loading) return <Spinner />
  return <Card>{data.balance}</Card>
}
```

### React Rules

**Component Structure Pattern:**
```typescript
// 1. Imports
import { useState } from 'react'

// 2. Type definitions
interface ComponentProps {
  onSubmit: (data: FormData) => void
}

// 3. Component
export function Component({ onSubmit }: ComponentProps) {
  // 4. Hooks (at top)
  const [data, setData] = useState()
  
  // 5. Event handlers
  const handleClick = () => {}
  
  // 6. Render
  return <div>...</div>
}
```

**State Management:**
- Local state: `useState`
- Form state: `useState` + controlled components
- Server state: Custom hooks (e.g., `useCredit`, `useAPIKeys`)
- Global state: React Context (e.g., `AuthContext`)

**Performance Optimization:**
- Wrap pure display components with `React.memo()`
- Cache expensive computations with `useMemo()`
- Stabilize callback references with `useCallback()`
- Dynamic import large components: `const Heavy = dynamic(() => import('./Heavy'))`

**RainbowKit + wagmi Integration:**
```typescript
// Configure in root layout
import { RainbowKitProvider } from '@rainbow-me/rainbowkit'
import { WagmiConfig } from 'wagmi'

export default function RootLayout({ children }) {
  return (
    <WagmiConfig config={wagmiConfig}>
      <RainbowKitProvider>
        {children}
      </RainbowKitProvider>
    </WagmiConfig>
  )
}
```

**Critical Anti-Patterns (Frameworks):**
- ❌ DO NOT mix Pages Router and App Router patterns
- ❌ DO NOT use hooks in Server Components
- ❌ DO NOT call Repository from Handler (must go through Ctrl)
- ❌ DO NOT bypass Gin middleware for authentication
- ❌ DO NOT perform sensitive operations in Client Components


## Testing Rules

### Go Testing Rules

**Test File Organization:**
```
tests/
├── unit/           # Unit tests - test single functions/methods
│   ├── ctrl/       # Controller business logic tests
│   └── service/    # Service independent functionality tests
├── integration/    # Integration tests - test multiple modules
│   ├── api/        # API end-to-end flow tests
│   └── repository/ # Repository + database integration tests
├── e2e/           # E2E tests - complete user scenarios
├── mocks/         # Mock objects (gomock generated)
└── fixtures/      # Test data (JSON)
```

**Test Naming Conventions:**
- File naming: `*_test.go` (same name as tested file)
- Function naming: `TestFunctionName_Scenario_ExpectedResult`
- Example: `TestCreditPreDeduct_InsufficientBalance_ReturnsError`

**Mock Usage Pattern:**
```go
// Generate mocks with gomock
//go:generate mockgen -source=repository.go -destination=../mocks/mock_repository.go

// Use in tests
mockRepo := mocks.NewMockCreditRepository(ctrl)
mockRepo.EXPECT().
    DeductWithLock(userID, amount).
    Return(nil)
```

**Test Database:**
- Integration tests use real MySQL (Docker testcontainer)
- Clean database before each test run
- Load test data from fixtures
- Cleanup data after tests complete

### TypeScript/React Testing Rules

**Test File Organization:**
```
tests/
├── unit/              # Component and hooks unit tests
│   ├── components/    # React component tests
│   └── hooks/         # Custom hooks tests
└── e2e/              # Playwright E2E tests
    ├── auth.spec.ts
    ├── credit.spec.ts
    └── apikey.spec.ts
```

**Test Naming Conventions:**
- Unit tests: `ComponentName.test.tsx`
- E2E tests: `feature.spec.ts`
- Test descriptions: `describe('Component', () => { it('should do something', () => {}) })`

**React Component Test Pattern (Jest + React Testing Library):**
```typescript
import { render, screen, fireEvent } from '@testing-library/react'
import { ConnectWallet } from './ConnectWallet'

describe('ConnectWallet', () => {
  it('should display connect button when not connected', () => {
    render(<ConnectWallet />)
    expect(screen.getByText('Connect Wallet')).toBeInTheDocument()
  })

  it('should call onConnect when button clicked', () => {
    const onConnect = jest.fn()
    render(<ConnectWallet onConnect={onConnect} />)
    fireEvent.click(screen.getByText('Connect Wallet'))
    expect(onConnect).toHaveBeenCalledTimes(1)
  })
})
```

**API Mock Pattern:**
```typescript
// Mock Axios in tests
jest.mock('axios')
const mockedAxios = axios as jest.Mocked<typeof axios>

mockedAxios.get.mockResolvedValue({
  data: { balance: 100 }
})
```

**E2E Test Pattern (Playwright):**
```typescript
test('user can recharge credit', async ({ page }) => {
  await page.goto('/dashboard/credit')
  await page.fill('[name="amount"]', '100')
  await page.click('button:has-text("Recharge")')
  await expect(page.locator('.success-message')).toBeVisible()
})
```

**Test Coverage Requirements:**
- Unit tests: Ctrl layer MUST have > 80% coverage
- Integration tests: API handlers MUST have > 70% coverage
- E2E tests: Critical user flows MUST have 100% coverage

**Critical Testing Anti-Patterns:**
- ❌ DO NOT access real database in unit tests (use mocks)
- ❌ DO NOT mock Repository layer in integration tests
- ❌ DO NOT use production environment in E2E tests
- ❌ DO NOT write tests that depend on execution order
- ❌ DO NOT test implementation details (test behavior, not internal state)


## Code Quality & Style Rules

### Database Design Rules

**Table Naming:**
- Use plural snake_case: `users`, `credit_accounts`, `api_keys`
- Join tables: `{table1}_{table2}` (e.g., `user_providers`)

**Column Naming:**
- Use snake_case: `wallet_address`, `created_at`, `locked_balance`
- Foreign keys: `{table}_id` (e.g., `user_id`, `provider_id`)
- Boolean columns: `is_active`, `has_permission`
- Timestamps: `created_at`, `updated_at`, `deleted_at`

**Index Naming:**
- Regular indexes: `idx_{table}_{column}` (e.g., `idx_users_wallet`)
- Unique indexes: `uniq_{table}_{column}` (e.g., `uniq_api_keys_key`)
- Composite indexes: `idx_{table}_{col1}_{col2}` (e.g., `idx_traces_user_created`)

### API Design Rules

**Endpoint Naming:**
- OpenAI compatible: `/v1/chat/completions`, `/v1/completions`
- Dashboard API: `/api/v1/{resource}` (plural nouns)
- RESTful verbs: GET (read), POST (create), PUT (update), DELETE (delete)

**Request/Response Format:**
- Backend uses snake_case: `{"user_id": 1, "wallet_address": "0x..."}`
- Frontend auto-converts to camelCase: `{userId: 1, walletAddress: "0x..."}`
- Axios interceptors handle conversion (configured in `lib/api.ts`)

**Custom Headers:**
- Use `X-0G-` prefix: `X-0G-Trace-ID`, `X-0G-Provider`
- Authentication: `Authorization: Bearer <api-key>`

### File Organization Rules

**Go Project Structure:**
- `cmd/`: Application entry points (each subdirectory = one executable)
- `internal/`: Business code (cannot be imported externally)
- `pkg/`: Reusable libraries (can be imported externally)
- `migrations/`: SQL migration files (numbered prefix: `001_`, `002_`)

**TypeScript Project Structure:**
- `app/`: Next.js App Router pages
- `components/`: Grouped by function (`ui/`, `auth/`, `credit/`)
- `lib/`: Utility functions and configurations
- `hooks/`: Custom React hooks
- `types/`: TypeScript type definitions

### Documentation & Comments Rules

**Go Comments:**
```go
// ChatCompletion handles POST /v1/chat/completions
// It forwards the request to a selected Provider using round-robin load balancing.
func (h *Handler) ChatCompletion(c *gin.Context) {
    // ...
}
```

**TypeScript Comments:**
```typescript
/**
 * Custom hook for managing Credit balance
 * @returns {data, loading, error} - Credit account data and loading states
 */
export function useCredit() {
  // ...
}
```

**Comment Principles:**
- Comment "why", not "what" (code should be self-explanatory)
- Complex business logic MUST have comments
- Public APIs MUST have documentation comments
- TODO format: `// TODO(name): description`

### Performance Rules

**Backend Performance:**
- Database connection pool: `MaxOpenConns=100`, `MaxIdleConns=100`
- Redis TTL: API Key cache 5min, health status 5min
- Async Trace writes: channel buffer 1000, batch write 100 items/time
- HTTP connection pool: reuse rate target > 80%

**Frontend Performance:**
- Use `React.memo()` to avoid unnecessary re-renders
- Large components use dynamic imports: `dynamic(() => import('./Heavy'))`
- Image optimization: Use Next.js `<Image>` component
- API request deduplication: Same data only requested once

### Security Rules

**Backend Security:**
- All endpoints MUST go through `middleware/auth.go` (except `/health`, `/metrics`)
- Use `SELECT FOR UPDATE` to prevent concurrency conflicts
- Use Redis distributed locks to prevent duplicate operations
- NEVER log sensitive information (API Keys, passwords)

**Frontend Security:**
- Store API Key in localStorage (NOT cookies)
- NEVER store private keys on client side
- Use environment variables for API URLs (don't hardcode)
- CSP headers configured in Next.js middleware

**Critical Code Quality Anti-Patterns:**
- ❌ DO NOT hardcode configurations in code (use environment variables)
- ❌ DO NOT commit `.env` files to Git (use `.env.example`)
- ❌ DO NOT use DEBUG log level in production
- ❌ DO NOT ignore error return values
- ❌ DO NOT query database inside loops (use batch operations)


## Critical Don't-Miss Rules

### Architecture Boundary Enforcement (CRITICAL)

**Three-Layer Architecture Violations are BLOCKERS:**
```go
// ❌ WRONG: Handler directly accesses database
func (h *Handler) GetCredit(c *gin.Context) {
    var account CreditAccount
    h.db.Where("user_id = ?", userID).First(&account)  // Architecture violation!
}

// ✅ CORRECT: Handler → Ctrl → Repository
func (h *Handler) GetCredit(c *gin.Context) {
    account, err := h.ctrl.Credit.GetAccount(userID)
    if err != nil {
        c.Error(err)
        return
    }
    c.JSON(200, account)
}
```

### Data Consistency Critical Rules

**Credit Deduction MUST Be Atomic:**
```go
// ❌ WRONG: Two-step operation, potential inconsistency
balance := getBalance(userID)
balance -= amount
updateBalance(userID, balance)  // Race condition!

// ✅ CORRECT: Use transaction + row lock
db.Transaction(func(tx *gorm.DB) error {
    var account CreditAccount
    tx.Clauses(clause.Locking{Strength: "UPDATE"}).
        Where("user_id = ?", userID).First(&account)
    
    if account.Balance < amount {
        return ErrInsufficientCredit
    }
    
    return tx.Model(&account).Updates(map[string]interface{}{
        "balance": gorm.Expr("balance - ?", amount),
        "locked_balance": gorm.Expr("locked_balance + ?", amount),
    }).Error
})
```

**Sub-Account Recharge MUST Be Idempotent:**
```go
// ❌ WRONG: May process same transaction twice
func (s *Service) ProcessRecharge(txHash string, amount float64) error {
    return s.db.Create(&SubAccountRecharge{
        TxHash: txHash,
        Amount: amount,
    }).Error  // Duplicate possible!
}

// ✅ CORRECT: Use unique index + distributed lock
func (s *Service) ProcessRecharge(txHash string, amount float64) error {
    lockKey := fmt.Sprintf("recharge:lock:%s", txHash)
    if !s.redis.SetNX(lockKey, 1, 30*time.Second) {
        return ErrRechargeInProgress
    }
    defer s.redis.Del(lockKey)
    
    return s.db.Create(&SubAccountRecharge{
        TxHash: txHash,  // unique index prevents duplicates
        Amount: amount,
    }).Error
}
```

### OpenAI Compatibility Critical Rules

**Response Format MUST Be 100% OpenAI Standard:**
```typescript
// ❌ WRONG: Add custom fields to response body
{
  "id": "chatcmpl-123",
  "choices": [...],
  "0g_trace_id": "uuid"  // Breaks OpenAI compatibility!
}

// ✅ CORRECT: Custom info in headers
Response Headers:
  X-0G-Trace-ID: uuid
  X-0G-Provider: 0x123...

Response Body:
{
  "id": "chatcmpl-123",
  "choices": [...]  // Pure OpenAI format
}
```

### Performance Traps (CRITICAL)

**Routing Decision MUST Be < 10ms:**
```go
// ❌ WRONG: Query database on every route
func (r *Router) SelectProvider() (*Provider, error) {
    var providers []Provider
    r.db.Find(&providers)  // Too slow!
    return selectRoundRobin(providers), nil
}

// ✅ CORRECT: Use in-memory cache + RWMutex
func (r *Router) SelectProvider() (*Provider, error) {
    r.mu.RLock()
    providers := r.providerRegistry  // in-memory, <1ms
    r.mu.RUnlock()
    return selectRoundRobin(providers), nil
}
```

**Connection Pool Reuse MUST Be > 80%:**
```go
// ❌ WRONG: Create new connection each time
client := &http.Client{}
resp, err := client.Do(req)  // No reuse!

// ✅ CORRECT: Reuse HTTP client
var httpClient = &http.Client{
    Transport: &http.Transport{
        MaxIdleConns: 100,
        MaxIdleConnsPerHost: 100,
    },
}
resp, err := httpClient.Do(req)
```

### Security Critical Rules

**NEVER Trust User Input:**
```typescript
// ❌ WRONG: Directly use user input
const amount = req.body.amount
await deductCredit(userId, amount)  // Could be negative!

// ✅ CORRECT: Validate all inputs
const amount = parseFloat(req.body.amount)
if (isNaN(amount) || amount <= 0 || amount > 10000) {
    throw new Error('Invalid amount')
}
await deductCredit(userId, amount)
```

**API Key MUST Go Through Middleware:**
```go
// ❌ WRONG: Manual validation in handler
func (h *Handler) ChatCompletion(c *gin.Context) {
    apiKey := c.GetHeader("Authorization")
    if !isValid(apiKey) {
        c.JSON(401, gin.H{"error": "Unauthorized"})
        return
    }
    // ... repeated in every handler!
}

// ✅ CORRECT: Use unified middleware
router.Group("/v1").Use(middleware.Auth()).POST("/chat/completions", handler.ChatCompletion)
```

### Next.js App Router Critical Errors

**Server Components CANNOT Use Hooks:**
```typescript
// ❌ WRONG: Server Component using useState
async function DashboardPage() {
  const [data, setData] = useState()  // Error!
  return <div>{data}</div>
}

// ✅ CORRECT: Add 'use client' or refactor to Server Component
'use client'
function DashboardPage() {
  const [data, setData] = useState()
  return <div>{data}</div>
}
```

### Edge Case Handling

**Streaming MUST Detect Client Disconnect:**
```go
// ❌ WRONG: Ignore client disconnect
for chunk := range providerStream {
    c.SSEvent("message", chunk)  // Client already disconnected!
}

// ✅ CORRECT: Monitor Context.Done()
for {
    select {
    case chunk := <-providerStream:
        c.SSEvent("message", chunk)
    case <-c.Request.Context().Done():
        return  // Client disconnected, stop sending
    }
}
```

**Async Trace Write MUST Have Fault Tolerance:**
```go
// ❌ WRONG: Channel blocking affects request
traceChannel <- trace  // May block main flow!

// ✅ CORRECT: Use buffered channel + non-blocking write
select {
case traceChannel <- trace:
    // Write succeeded
default:
    // Channel full, log but don't block
    logrus.Warn("Trace channel full, dropping trace")
}
```

### Production Deployment Checklist

**Production Environment MUST Have:**
- ✅ Set `GIN_MODE=release`
- ✅ Disable DEBUG log level
- ✅ Use HTTPS (not HTTP)
- ✅ Set appropriate CORS policy
- ✅ Configure health check endpoints
- ✅ Enable Prometheus metrics collection
- ✅ Configure database connection pool limits
- ✅ Set Redis max connections


---

## Usage Guidelines

**For AI Agents:**
- Read this file BEFORE implementing any code
- Follow ALL rules exactly as documented
- When in doubt, prefer the more restrictive option
- Refer back to this file for all implementation questions
- Update this file if new patterns emerge during implementation

**For Humans:**
- Keep this file lean and focused on agent needs
- Update when technology stack or versions change
- Review quarterly for outdated rules
- Remove rules that become obvious or are universally adopted
- Add new rules when you notice agents making consistent mistakes

**Document Maintenance:**
- Last Updated: 2025-12-25
- Review Before: 2026-03-25 (quarterly review)
- Update Triggers: Major version upgrades, new architectural decisions, persistent agent errors

