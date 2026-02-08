---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
inputDocuments:
  - '/home/raven/workspace/bmad/_bmad-output/prd.md'
workflowType: 'architecture'
lastStep: 8
status: complete
completedAt: 2025-12-25
project_name: 'bmad'
user_name: 'Raven'
date: '2025-12-25'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:**

0G Router 需要实现 **50 个功能需求**,分布在 7 个核心能力领域:

1. **AI 推理服务** (5 FRs) - OpenAI 完全兼容的 API 接口,支持 `/v1/chat/completions` 和流式输出
2. **账户与钱包管理** (7 FRs) - MetaMask 集成,充值/提现,余额监控和预警
3. **认证与授权** (7 FRs) - 钱包签名生成的 API Keys,支持过期策略和撤销
4. **路由与 Provider 管理** (9 FRs) - 从链上合约同步 Provider,轮询负载均衡,故障转移,被动健康检查,熔断机制
5. **透明度与追溯** (7 FRs) - 按需查询请求 trace (`/traces/{chat_id}`),记录 TEE 签名和路由路径
6. **计费与结算** (11 FRs) - 链下 Credit 系统,链上 Sub-Account 自动管理,动态充值和 30 天 Refund,每日对账
7. **用户界面** (4 FRs) - 基础 Web Dashboard 支持钱包登录和 API Key 管理

**Non-Functional Requirements:**

**Performance (架构关键驱动因素):**
- 路由决策延迟 < 10ms (p99) - 要求极高效的路由算法和内存数据结构
- 端到端延迟增加 < 50ms (p99) - 要求连接池复用和异步 I/O
- 单实例 1000 QPS - 要求高并发处理能力
- 连接池复用率 > 80% - 要求智能连接管理

**Security:**
- 全端点认证要求 - 影响中间件设计
- HTTPS 加密 - 影响部署架构
- TEE 签名验证 100% - 影响数据存储和验证流程
- 防护 Web 攻击 (SQL 注入、XSS、CSRF) - 影响输入验证和框架选择

**Reliability:**
- 99.9% 可用性 - 要求冗余部署和健康检查
- Provider 故障转移 < 1s - 要求快速失败检测和重试机制
- Credit 扣费原子性 - 要求事务管理和回滚机制
- Sub-Account 充值幂等性 - 要求去重和状态跟踪

**Scalability:**
- 水平扩展支持 - 要求无状态设计或分布式状态管理
- 10x 增长性能下降 < 10% - 要求可扩展的数据存储和缓存策略
- 支持至少 100 个并发 Provider - 要求动态配置和高效的路由表管理

**Integration:**
- 100% OpenAI API 兼容 - 严格约束响应格式设计
- 0G 合约每 5 分钟同步 - 要求后台定时任务和缓存机制
- MetaMask EIP-1193 - 影响前端钱包集成设计

### Scale & Complexity

**复杂度评估:** **High (高复杂度)**

- **主要技术领域:** API Backend + Blockchain/Web3 混合架构
- **复杂度级别:** 企业级分布式系统
- **估计架构组件:** 8-10 个主要服务/组件

**复杂度来源:**
- 混合架构 (链下高性能 + 链上信任) 的数据一致性挑战
- 极低延迟要求 (10ms) 与链上交互 (数百 ms) 的矛盾
- 双层计费系统的原子性和最终一致性保证
- 动态 Provider 网络的配置热加载和健康管理
- 严格的 OpenAI 兼容性约束

### Technical Constraints & Dependencies

**外部系统依赖 (不可控):**

1. **0G Chain 智能合约**
   - Provider Registry Contract - Provider 列表和 TEE 状态
   - Account Management Contract - Main/Sub Account 管理
   - 约束: 合约调用延迟 (数百 ms), gas 成本, 可能的合约升级

2. **0G Compute Network**
   - TEE Provider 网络 - 实际提供推理服务
   - Provider SDK - Sub-Account 管理和 Refund 功能
   - 约束: Provider 可用性不确定, 性能差异, 潜在的欺诈风险

3. **MetaMask / WalletConnect**
   - 钱包连接和签名
   - 约束: 用户体验门槛, 移动端兼容性

**技术约束 (硬性要求):**

1. **响应格式约束** - 必须 100% OpenAI 标准,不能在响应体中添加 `trace` 字段 (需要独立端点)
2. **延迟约束** - 路由决策 < 10ms,不能使用同步链上查询
3. **原子性约束** - Credit 扣费必须全部成功或全部失败
4. **幂等性约束** - Sub-Account 充值重复调用不能重复扣费
5. **热加载约束** - 新 Provider 加入无需重启服务

### Cross-Cutting Concerns Identified

以下关注点将影响多个架构组件的设计:

1. **性能与延迟优化**
   - 影响: API Gateway, 路由引擎, Credit 系统, Provider 管理
   - 需要: 连接池, 缓存策略, 异步 I/O, 内存数据结构

2. **安全认证与授权**
   - 影响: API Gateway, Dashboard, 链上交互, Credit 系统
   - 需要: 统一的认证中间件, 权限检查, 签名验证

3. **错误处理与重试**
   - 影响: API 请求, Provider 调用, 合约调用, Credit 扣费
   - 需要: 统一的错误处理框架, 指数退避重试, 熔断器

4. **监控与可观测性**
   - 影响: 所有组件
   - 需要: 分布式追踪, 指标收集, 日志聚合, 告警系统

5. **数据一致性**
   - 影响: Credit 系统, Sub-Account 管理, 对账服务
   - 需要: 事务管理, 最终一致性策略, 对账机制

6. **水平扩展能力**
   - 影响: API Gateway, 路由引擎, Credit 系统
   - 需要: 无状态设计, 分布式缓存, 共享状态存储 (如 Redis)

## Starter Template Evaluation

### Primary Technology Domain

**识别的技术领域:** API Backend + Blockchain/Web3 混合架构

这是一个混合型项目,需要同时处理:
- 高性能 API 服务 (OpenAI 兼容接口, < 10ms 路由延迟)
- 区块链集成 (0G Chain 合约交互, 钱包管理, TEE 验证)
- Web3 用户体验 (MetaMask 登录, 链上账户管理)

### Selected Starter

**选择:** 基于现有 **0g-serving-broker** 项目结构

**Starter 路径:** `/home/raven/workspace/0g/0g-serving-broker/api`

**选择原因:**
1. **技术栈一致性** - Router 项目与 0g-serving-broker 属于同一生态系统,共享技术栈可降低团队学习成本
2. **架构模式成熟** - 已验证的 Handler → Ctrl → Proxy 三层架构,符合高性能 API 设计原则
3. **Web3 集成经验** - 已包含 go-ethereum 和 0G 链交互的最佳实践
4. **性能优化基础** - 已实现连接池、速率限制、中间件链等高性能特性

### Architectural Decisions Provided by This Starter

**以下架构决策由 0g-serving-broker 结构提供,将作为 Router 项目的基线:**

#### 1. Language & Runtime

**决策:** Go 1.24.0

**理由:**
- 高性能并发模型 (goroutines) 满足 1000 QPS 要求
- 静态类型安全,降低运行时错误
- 优秀的 Web3 生态支持 (go-ethereum)
- 快速编译和部署

#### 2. Web Framework

**决策:** Gin v1.10.0

**理由:**
- 高性能 HTTP 路由 (比标准库快 40 倍)
- 中间件链支持 (CORS, RateLimiter, Auth)
- 简洁的 API 设计,符合 OpenAI 兼容性要求
- 内置请求验证和错误处理

**关键模式:**
```go
// 路由分组和中间件链
group := r.Group("/v1")
group.POST("/chat/completions",
    corsMiddleware(),
    authMiddleware(),
    rateLimitMiddleware(h.rateLimiter),
    h.ChatCompletion)
```

#### 3. Database & ORM

**决策:** GORM v1.25.11 + MySQL

**理由:**
- 成熟的 Go ORM,支持自动迁移
- 支持事务管理 (满足 Credit 扣费原子性要求)
- 钩子机制 (BeforeCreate/AfterUpdate) 支持业务逻辑
- 支持预加载和关联查询 (用户-API Key-Credit 关系)

**关键特性:**
- `gorm.io/driver/mysql` - MySQL 驱动
- `gorm.io/gorm` - ORM 核心
- 支持连接池配置 (MaxIdleConns, MaxOpenConns)

#### 4. Blockchain Integration

**决策:** go-ethereum v1.14.12 + 0G SDK

**关键库:**
- `github.com/ethereum/go-ethereum` - 以太坊客户端库
- `github.com/0glabs/0g-serving-broker/common` - 0G 生态共享库
- `github.com/0glabs/0g-serving-broker/web3` - Web3 工具封装

**架构模式:**
- **合约交互层** - 独立的 `blockchain` 包处理所有链上调用
- **异步同步** - 后台 goroutine 定期同步 Provider Registry (5 分钟间隔)
- **事件监听** - 监听 Sub-Account 充值和 Refund 事件
- **签名验证** - TEE 签名验证逻辑集中管理

#### 5. Logging & Monitoring

**Logging 决策:** Logrus v1.9.3

**理由:**
- 结构化日志 (JSON 格式)
- 支持日志级别和上下文字段
- 与 Gin 中间件集成

**Monitoring 决策:** Prometheus v1.19.1

**指标收集:**
- HTTP 请求计数和延迟 (Histogram)
- Provider 健康状态 (Gauge)
- Credit 余额和消耗速率 (Counter/Gauge)
- 路由决策延迟 (Histogram)

#### 6. Concurrency & Performance

**决策:**
- `github.com/gammazero/workerpool` - Goroutine 池管理
- `golang.org/x/time/rate` - 速率限制器
- `sync.RWMutex` - 读写锁保护共享状态 (Provider 列表)

**性能模式:**
- **连接池复用** - HTTP Client 全局单例,启用 KeepAlive
- **非阻塞路由** - 路由决策使用内存数据结构 (map + slice)
- **异步写入** - Trace 日志异步写入,不阻塞请求处理
- **批量对账** - 每日对账任务批量处理,降低数据库压力

#### 7. Project Structure (Three-Layer Architecture)

**决策:** Handler → Ctrl → Proxy 三层架构

```
api/
├── inference/
│   ├── internal/
│   │   ├── handler/     # HTTP 层 - 路由、中间件、请求验证
│   │   │   └── handler.go
│   │   ├── ctrl/        # 控制层 - 业务逻辑、编排
│   │   │   └── ctrl.go
│   │   └── proxy/       # 代理层 - 外部调用 (Provider, 合约)
│   │       └── proxy.go
│   ├── cmd/
│   │   └── main.go      # 启动入口
│   └── go.mod
```

**分层职责:**
- **Handler 层** - 处理 HTTP 请求/响应,中间件链,输入验证
- **Ctrl 层** - 核心业务逻辑,路由决策,Credit 扣费,事务管理
- **Proxy 层** - 封装所有外部依赖 (Provider 调用, 合约交互, 数据库查询)

**依赖注入模式:**
```go
func main() {
    db := setupDatabase()
    proxy := proxy.New(db, providerClient, contractClient)
    ctrl := ctrl.New(proxy)
    handler := handler.New(ctrl, proxy)

    r := gin.Default()
    handler.Register(r)
    r.Run(":8080")
}
```

#### 8. Error Handling

**决策:** 统一错误处理机制

**模式:**
- 自定义错误类型 (带错误码和 HTTP 状态码)
- Gin 错误中间件统一处理
- 敏感信息过滤 (不暴露内部错误给客户端)

**示例:**
```go
type APIError struct {
    Code    int    `json:"code"`
    Message string `json:"message"`
}

func (h *Handler) ChatCompletion(c *gin.Context) {
    if err := h.ctrl.RouteChatRequest(req); err != nil {
        c.JSON(http.StatusBadRequest, APIError{Code: 4001, Message: "Invalid request"})
        return
    }
}
```

### Migration Path for Router Project

**从 0g-serving-broker 到 Router 的迁移策略:**

1. **复用核心结构**
   - 复制项目骨架 (三层架构 + 依赖注入)
   - 复用中间件 (CORS, RateLimiter, Auth)
   - 复用 Web3 工具和合约交互层

2. **扩展路由能力**
   - 在 Ctrl 层添加路由引擎模块 (负载均衡, 故障转移, 熔断器)
   - 在 Proxy 层添加 Provider 健康检查和连接池管理

3. **增强计费系统**
   - 在 Ctrl 层添加 Credit 管理模块 (扣费, 充值, 对账)
   - 在 Proxy 层添加 Sub-Account 合约交互逻辑

4. **新增追溯功能**
   - 在 Handler 层添加 `/traces/{chat_id}` 端点
   - 在 Ctrl 层添加 Trace 记录和查询逻辑

5. **保持兼容性**
   - 使用相同的依赖版本 (go-ethereum, Gin, GORM)
   - 遵循相同的编码规范和目录结构
   - 共享通用库 (如 0G SDK, Web3 工具)

## Core Architectural Decisions

_本节记录所有关键架构决策，包括决策理由、影响范围和实现要点。_

### Decision Priority Analysis

**Critical Decisions (必须在实施前完成):**
1. 数据架构 - Provider Registry 缓存、Credit 系统数据模型、连接池配置
2. 认证与授权 - API Key 生成和验证机制
3. 路由核心 - 负载均衡、健康检查、故障转移
4. 计费核心 - Credit 扣费原子性、幂等性保证

**Important Decisions (塑造系统架构):**
5. API 设计 - OpenAI 兼容性实现、流式响应、错误处理
6. 基础设施 - 容器化、多实例部署、配置管理
7. 前端架构 - Dashboard 技术栈

**Deferred Decisions (可延后到 V2):**
- 负载均衡算法优化（加权轮询、响应时间加权）
- 独立熔断器实现（当前复用健康检查）
- 前端高级功能（实时监控、数据可视化）

---

### 1. Data Architecture

#### 1.1 Provider Registry 缓存策略

**决策**: 纯内存缓存 (In-Memory Map + RWMutex)

**理由**:
- 满足 <10ms 路由决策延迟要求（纳秒级访问）
- 每个实例独立从合约同步 Provider 列表（5 分钟周期）
- 短期内的多实例不一致可接受（Provider 网络本身动态变化）

**实现要点**:
```go
type RouterEngine struct {
    providers      []*Provider
    providerIndex  uint32  // atomic counter for round-robin
    mu             sync.RWMutex
}

// 后台 goroutine 每 5 分钟同步链上 Provider Registry
func (r *RouterEngine) SyncProvidersFromChain() {
    ticker := time.NewTicker(5 * time.Minute)
    for range ticker.C {
        providers := fetchProvidersFromContract()
        r.mu.Lock()
        r.providers = providers
        r.mu.Unlock()
    }
}
```

**影响组件**: 路由引擎模块、Provider 同步服务

---

#### 1.2 Credit 系统数据模型

**决策**: 分离账户模型（用户 Credit + Router 内部 Sub-Account）

**数据模型**:

**用户侧（链下 Credit）:**
```sql
-- 用户账户
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    wallet_address VARCHAR(42) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Credit 账户
CREATE TABLE credit_accounts (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    balance DECIMAL(20, 8) NOT NULL DEFAULT 0,
    locked_balance DECIMAL(20, 8) NOT NULL DEFAULT 0,
    last_recharged_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Credit 交易记录
CREATE TABLE credit_transactions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    account_id BIGINT NOT NULL,
    amount DECIMAL(20, 8) NOT NULL,
    type ENUM('recharge', 'deduct', 'refund') NOT NULL,
    request_id VARCHAR(64),
    status ENUM('pending', 'confirmed', 'failed') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (account_id) REFERENCES credit_accounts(id),
    INDEX idx_request_id (request_id)
);

-- 用户充值记录
CREATE TABLE user_recharge_records (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    amount DECIMAL(20, 8) NOT NULL,
    tx_hash VARCHAR(66) UNIQUE NOT NULL,
    status ENUM('pending', 'confirmed', 'failed') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    confirmed_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Router 内部（链上 Sub-Account 管理）:**
```sql
-- Provider Sub-Account 管理
CREATE TABLE provider_sub_accounts (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    provider_address VARCHAR(42) NOT NULL,
    sub_account_address VARCHAR(42) UNIQUE NOT NULL,
    on_chain_balance DECIMAL(20, 8),
    last_synced_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Router 给 Sub-Account 充值记录
CREATE TABLE sub_account_recharges (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    sub_account_id BIGINT NOT NULL,
    amount DECIMAL(20, 8) NOT NULL,
    tx_hash VARCHAR(66) UNIQUE NOT NULL,
    status ENUM('pending', 'confirmed', 'failed') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    confirmed_at TIMESTAMP,
    FOREIGN KEY (sub_account_id) REFERENCES provider_sub_accounts(id)
);

-- Sub-Account 向 Provider 支付记录
CREATE TABLE sub_account_payments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    sub_account_id BIGINT NOT NULL,
    request_id VARCHAR(64) NOT NULL,
    amount DECIMAL(20, 8) NOT NULL,
    provider_address VARCHAR(42) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (sub_account_id) REFERENCES provider_sub_accounts(id),
    INDEX idx_request_id (request_id)
);
```

**对账表:**
```sql
CREATE TABLE daily_reconciliation (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    date DATE UNIQUE NOT NULL,
    total_credit_consumed DECIMAL(20, 8) NOT NULL,
    total_sub_account_paid DECIMAL(20, 8) NOT NULL,
    diff DECIMAL(20, 8) NOT NULL,
    diff_rate DECIMAL(10, 6) NOT NULL,
    status ENUM('PASS', 'WARN', 'FAIL') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**理由**:
- 用户只看到 Credit 系统（链下快速扣费）
- Sub-Account 是 Router 内部工具（链上向 Provider 支付）
- 两个系统通过对账关联，确保资金一致性

**影响组件**: Credit 管理模块、Sub-Account 管理服务、对账服务

---

#### 1.3 Trace 数据存储策略

**决策**: MySQL 异步写入 + 缓冲队列

**实现要点**:
```go
type TraceBuffer struct {
    traceChan chan *Trace
    pool      *workerpool.WorkerPool
}

func (t *TraceBuffer) AsyncWrite(trace *Trace) {
    // 不阻塞推理请求
    select {
    case t.traceChan <- trace:
    default:
        log.Warn("Trace buffer full, dropping trace")
    }
}

func (t *TraceBuffer) Start() {
    t.pool = workerpool.New(10) // 10 个 worker
    go func() {
        for trace := range t.traceChan {
            t.pool.Submit(func() {
                db.Create(trace)
            })
        }
    }()
}
```

**数据模型**:
```sql
CREATE TABLE traces (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    chat_id VARCHAR(64) UNIQUE NOT NULL,
    user_id BIGINT NOT NULL,
    request_time TIMESTAMP NOT NULL,
    response_time TIMESTAMP,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_chat_id (chat_id),
    INDEX idx_user_id (user_id)
);

CREATE TABLE trace_routes (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    trace_id BIGINT NOT NULL,
    provider_address VARCHAR(42) NOT NULL,
    tee_signature TEXT,
    latency_ms INT,
    attempt_order INT NOT NULL,
    success BOOLEAN NOT NULL,
    error_message TEXT,
    FOREIGN KEY (trace_id) REFERENCES traces(id)
);
```

**理由**:
- 不阻塞推理请求处理（高性能优先）
- 崩溃时丢失少量 Trace 可接受（不影响核心计费）
- 保持技术栈简单（不引入新数据库）

**影响组件**: Trace 记录模块、`/traces/{chat_id}` 查询端点

---

#### 1.4 数据库连接池配置

**决策**: MaxOpenConns=100, MaxIdleConns=100

**配置详情**:
```go
func setupDatabase() *gorm.DB {
    db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
    if err != nil {
        panic(err)
    }

    sqlDB, err := db.DB()
    sqlDB.SetMaxOpenConns(100)               // 最大 100 个连接
    sqlDB.SetMaxIdleConns(100)               // 保持 100 个空闲连接
    sqlDB.SetConnMaxLifetime(1 * time.Hour)  // 1 小时后重建连接
    sqlDB.SetConnMaxIdleTime(10 * time.Minute) // 10 分钟未使用则关闭

    return db
}
```

**计算依据**:
- 1000 QPS，平均请求耗时 50ms → 并发约 50 个请求
- 配置 100 个连接，留有余量应对峰值
- MaxIdleConns = MaxOpenConns，保证 >80% 连接复用率

**MySQL 侧要求**:
```sql
-- MySQL 配置
SET GLOBAL max_connections = 400;  -- 支持 3 个实例 + 预留
```

**影响组件**: 数据库初始化、性能调优

---

### 2. Authentication & Authorization

#### 2.1 Wallet 签名验证与 API Key 生成

**决策**: EIP-712 签名 + 随机 Token API Key

**签名格式（EIP-712）**:
```typescript
// 前端签名请求
const domain = {
  name: '0G Router',
  version: '1',
  chainId: 1,  // 或 0G Chain ID
}

const types = {
  APIKeyRequest: [
    { name: 'wallet', type: 'address' },
    { name: 'timestamp', type: 'uint256' },
  ]
}

const message = {
  wallet: userAddress,
  timestamp: Date.now()
}

const signature = await signer.signTypedData(domain, types, message)
```

**后端验证（Go）**:
```go
import (
    "github.com/ethereum/go-ethereum/crypto"
    "github.com/ethereum/go-ethereum/common/hexutil"
)

func VerifyEIP712Signature(wallet, timestamp, signature string) (bool, error) {
    // 1. 重建 typed data hash
    typedDataHash := buildEIP712Hash(wallet, timestamp)

    // 2. 恢复签名者地址
    sigBytes := hexutil.MustDecode(signature)
    pubKey, err := crypto.SigToPub(typedDataHash, sigBytes)
    recoveredAddr := crypto.PubkeyToAddress(*pubKey)

    // 3. 比对地址
    return recoveredAddr.Hex() == wallet, nil
}
```

**API Key 格式**:
```go
func GenerateAPIKey() string {
    randomBytes := make([]byte, 32)
    rand.Read(randomBytes)
    return "sk-0g" + hex.EncodeToString(randomBytes)[:40]
}
// 生成示例: sk-0g7a3f9e2d8c1b6a5e4f3d2c1b0a9e8d7c6b
```

**数据模型**:
```sql
CREATE TABLE api_keys (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    key_hash VARCHAR(64) UNIQUE NOT NULL,  -- SHA256(api_key)
    name VARCHAR(100),
    expires_at TIMESTAMP,
    last_used_at TIMESTAMP,
    status ENUM('active', 'revoked') NOT NULL DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX idx_key_hash (key_hash)
);
```

**理由**:
- EIP-712 结构化签名，MetaMask 显示清晰，防钓鱼
- 随机 Token 与 OpenAI 格式兼容，易于撤销
- SHA256 哈希存储，不存储明文（安全最佳实践）

**影响组件**: 认证中间件、Dashboard API Key 管理页面

---

#### 2.2 API Key 验证性能优化

**决策**: Redis 缓存（TTL 5 分钟）

**验证流程**:
```go
func (a *AuthMiddleware) VerifyAPIKey(keyStr string) (*User, error) {
    keyHash := sha256Hash(keyStr)

    // 1. 先查 Redis 缓存
    cacheKey := "apikey:" + keyHash
    cached, err := redis.Get(cacheKey).Result()
    if err == nil {
        var apiKey APIKey
        json.Unmarshal([]byte(cached), &apiKey)
        return apiKey.User, nil
    }

    // 2. Cache miss，查数据库
    var apiKey APIKey
    err = db.Where("key_hash = ? AND status = ?", keyHash, "active").
        Preload("User").First(&apiKey).Error
    if err != nil {
        return nil, ErrInvalidAPIKey
    }

    // 3. 检查过期
    if apiKey.ExpiresAt != nil && time.Now().After(*apiKey.ExpiresAt) {
        return nil, ErrAPIKeyExpired
    }

    // 4. 写入 Redis（TTL 5 分钟）
    data, _ := json.Marshal(apiKey)
    redis.Set(cacheKey, data, 5*time.Minute)

    // 5. 异步更新 last_used_at
    go db.Model(&apiKey).Update("last_used_at", time.Now())

    return apiKey.User, nil
}
```

**Redis 配置**:
```go
rdb := redis.NewClient(&redis.Options{
    Addr:         os.Getenv("REDIS_HOST") + ":6379",
    PoolSize:     50,
    MinIdleConns: 10,
})
```

**理由**:
- 验证延迟从 ~5-10ms（数据库）降至 ~1ms（Redis）
- 支持多实例共享缓存
- TTL 5 分钟，API Key 撤销后最多 5 分钟延迟（可接受）

**影响组件**: 认证中间件、基础设施（需要 Redis 实例）

---

#### 2.3 API Key 权限控制

**决策**: MVP 阶段无权限控制（全权限）

**数据模型**:
```sql
-- MVP 简化版，只有状态控制
api_keys (
    id,
    user_id,
    key_hash,
    name,
    expires_at,
    last_used_at,
    status,  -- active/revoked
    created_at
)
```

**理由**:
- PRD 未提及细粒度权限需求
- Experience MVP 原则，优先核心功能
- OpenAI API Key 也是全权限模式
- 未来可扩展为端点级或分级权限

**影响组件**: API Key 管理逻辑、中间件设计

---

### 3. API Design & Communication

#### 3.1 OpenAI 兼容性实现策略

**决策**: 透明代理模式（信任 Provider）

**实现方式**:
```go
func (h *Handler) ChatCompletion(c *gin.Context) {
    // 1. 解析请求
    var req OpenAIChatRequest
    c.BindJSON(&req)

    // 2. 选择 Provider（路由决策 <10ms）
    provider := h.routerEngine.SelectProvider()

    // 3. 透传请求到 Provider
    resp, err := h.proxy.ForwardToProvider(provider, req)
    if err != nil {
        // 故障转移逻辑
    }

    // 4. 直接返回 Provider 响应（不修改）
    c.Header("X-0G-Trace-ID", traceID)
    c.Header("X-0G-Provider", provider.Address)
    c.JSON(200, resp)
}
```

**Trace 信息通过 Header 传递**:
```
HTTP/1.1 200 OK
Content-Type: application/json
X-0G-Trace-ID: trace_1234567890
X-0G-Provider: 0x1234...abcd

{
  "id": "chatcmpl-xxx",
  "object": "chat.completion",
  "created": 1234567890,
  "model": "gpt-3.5-turbo",
  "choices": [...]
}
```

**理由**:
- MVP 阶段假设 0G Compute Network 的 Provider 已实现 OpenAI 兼容
- 透传响应，零延迟，满足 <50ms 要求
- 部署监控检测格式异常，如发现问题再引入适配层

**影响组件**: Handler 层代理逻辑、监控系统

---

#### 3.2 流式响应实现

**决策**: Gin Stream 方法 + Context 监听客户端断开

**实现**:
```go
func (h *Handler) ChatCompletionStream(c *gin.Context) {
    // 1. 选择 Provider
    provider := h.routerEngine.SelectProvider()

    // 2. 建立到 Provider 的 SSE 连接
    providerStream, err := h.proxy.StreamFromProvider(provider, req)
    if err != nil {
        c.JSON(502, OpenAIError{...})
        return
    }
    defer providerStream.Close()

    // 3. 设置 SSE 响应头
    c.Header("Content-Type", "text/event-stream")
    c.Header("Cache-Control", "no-cache")
    c.Header("X-0G-Trace-ID", traceID)

    // 4. 监听客户端断开
    clientGone := c.Request.Context().Done()

    // 5. 使用 Gin Stream 转发
    c.Stream(func(w io.Writer) bool {
        select {
        case <-clientGone:
            // 客户端断开，清理 Provider 连接
            return false
        case chunk, ok := <-providerStream.ChunkChan:
            if !ok {
                // Provider 流结束
                fmt.Fprintf(w, "data: [DONE]\n\n")
                return false
            }
            fmt.Fprintf(w, "data: %s\n\n", chunk)
            return true
        }
    })
}
```

**服务器超时配置**:
```go
srv := &http.Server{
    Addr:         ":8080",
    Handler:      router,
    ReadTimeout:  5 * time.Minute,  // 支持长连接
    WriteTimeout: 5 * time.Minute,
}
```

**理由**:
- Gin Stream 自动处理连接刷新
- Context 监听确保客户端断开时及时清理 Provider 连接
- 5 分钟超时支持复杂模型推理

**影响组件**: Handler 层流式端点、HTTP 服务器配置

---

#### 3.3 错误响应格式

**决策**: OpenAI 标准错误格式 + 隐藏内部错误

**错误格式**:
```json
{
  "error": {
    "message": "Invalid API key provided",
    "type": "authentication_error",
    "param": null,
    "code": "invalid_api_key"
  }
}
```

**错误映射表**:
| Router 场景 | HTTP 状态码 | OpenAI type | code |
|------------|-----------|-------------|------|
| API Key 无效 | 401 | `authentication_error` | `invalid_api_key` |
| Credit 余额不足 | 402 | `insufficient_quota` | `insufficient_credit` |
| 请求参数错误 | 400 | `invalid_request_error` | `invalid_parameter` |
| Rate Limit | 429 | `rate_limit_error` | `rate_limit_exceeded` |
| 所有 Provider 不可用 | 503 | `service_unavailable` | `no_available_provider` |
| Provider 调用失败 | 502 | `server_error` | `provider_error` |
| 内部错误 | 500 | `server_error` | `internal_error` |

**统一错误处理中间件**:
```go
func ErrorMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Next()

        if len(c.Errors) > 0 {
            err := c.Errors.Last().Err

            // 转换为 OpenAI 错误
            openAIErr := convertToOpenAIError(err)

            // 记录详细错误到日志
            log.WithFields(logrus.Fields{
                "request_id": c.GetString("request_id"),
                "error":      err.Error(),
                "stack":      fmt.Sprintf("%+v", err),
            }).Error("Request failed")

            // 返回脱敏后的错误
            c.JSON(openAIErr.StatusCode, openAIErr)
        }
    }
}
```

**理由**:
- 100% OpenAI 标准兼容
- 生产环境隐藏内部错误，防止信息泄露
- 详细错误记录到日志（带 request_id），支持问题追踪

**影响组件**: 错误处理中间件、日志系统

---

### 4. Routing & Provider Management

#### 4.1 负载均衡算法

**决策**: 简单轮询 (Round Robin)

**实现**:
```go
type RouterEngine struct {
    providers      []*Provider
    providerIndex  uint32  // atomic counter
    mu             sync.RWMutex
}

func (r *RouterEngine) SelectProvider() *Provider {
    r.mu.RLock()
    defer r.mu.RUnlock()

    if len(r.providers) == 0 {
        return nil
    }

    idx := atomic.AddUint32(&r.providerIndex, 1)
    return r.providers[idx % uint32(len(r.providers))]
}
```

**理由**:
- 满足 MVP 的基本负载均衡需求
- 实现简单，满足 <10ms 路由决策延迟
- 请求分布均匀

**演进路径**:
- MVP: Round Robin
- V2: 加权轮询（基于链上信誉/质押）
- V3: 响应时间加权（基于实时监控）

**影响组件**: 路由引擎模块、Provider 选择逻辑

---

#### 4.2 健康检查机制

**决策**: 滑动窗口被动健康检查（存储在 Redis）

**实现**:
```go
type ProviderHealth struct {
    Address        string    `json:"address"`
    RecentResults  []bool    `json:"recent_results"`  // 最近 20 次结果
    Status         string    `json:"status"`          // healthy/unhealthy
    LastTryTime    time.Time `json:"last_try_time"`
}

func (r *RouterEngine) RecordResult(providerAddr string, success bool) {
    // 1. 从 Redis 读取健康状态
    key := "provider:health:" + providerAddr
    var health ProviderHealth
    data, _ := redis.Get(key).Result()
    json.Unmarshal([]byte(data), &health)

    // 2. 添加新结果（保持最近 20 次）
    health.RecentResults = append(health.RecentResults, success)
    if len(health.RecentResults) > 20 {
        health.RecentResults = health.RecentResults[1:]
    }

    // 3. 计算失败率
    failures := 0
    for _, result := range health.RecentResults {
        if !result {
            failures++
        }
    }
    failureRate := float64(failures) / float64(len(health.RecentResults))

    // 4. 更新状态
    if failureRate > 0.5 {
        health.Status = "unhealthy"
    } else if failureRate < 0.1 {
        health.Status = "healthy"
    }

    // 5. 写回 Redis（TTL 5 分钟）
    data, _ = json.Marshal(health)
    redis.Set(key, data, 5*time.Minute)
}

// 被动恢复：每 30 秒从 unhealthy 池随机选 1 个尝试
func (r *RouterEngine) PassiveRecovery() {
    ticker := time.NewTicker(30 * time.Second)
    for range ticker.C {
        unhealthyProviders := r.getUnhealthyProviders()
        if len(unhealthyProviders) > 0 {
            idx := rand.Intn(len(unhealthyProviders))
            provider := unhealthyProviders[idx]
            // 将其临时加入候选池，等待下次请求测试
        }
    }
}
```

**参数设置**:
- 滑动窗口: 最近 20 次请求
- unhealthy 阈值: 失败率 > 50%
- healthy 阈值: 失败率 < 10%
- 恢复策略: 每 30 秒随机选 1 个 unhealthy Provider 尝试

**修正原因**:
- 支持多实例部署，共享 Provider 健康状态
- Redis 存储确保所有实例看到一致的健康状态

**影响组件**: 路由引擎、Provider 健康管理模块、Redis 集成

---

#### 4.3 熔断器机制

**决策**: MVP 阶段复用健康检查机制

**理由**:
- 健康检查机制已提供：
  - 失败检测（滑动窗口）
  - 自动移除 unhealthy Provider
  - 被动恢复尝试
- 满足 PRD 的基本故障转移需求
- 避免 MVP 阶段过度设计

**未来演进**:
- 如需更细粒度的保护（如防雪崩、快速失败），可引入 `github.com/sony/gobreaker`

**影响组件**: 路由引擎（简化实现）

---

#### 4.4 故障转移策略

**决策**: 最多 3 次重试，不重复尝试同一 Provider

**实现**:
```go
func (h *Handler) ChatCompletionWithRetry(c *gin.Context, req *OpenAIChatRequest) {
    maxRetries := 3
    excludedProviders := make(map[string]bool)

    for attempt := 0; attempt < maxRetries; attempt++ {
        // 1. 选择 Provider（排除已失败的）
        provider := h.routerEngine.SelectProviderExcluding(excludedProviders)
        if provider == nil {
            break  // 没有可用 Provider
        }

        // 2. 调用 Provider
        result, err := h.proxy.CallProvider(provider, req)

        if err == nil {
            // 成功，记录并返回
            h.routerEngine.RecordResult(provider.Address, true)
            c.JSON(200, result)
            return
        }

        // 3. 失败，记录并重试
        h.routerEngine.RecordResult(provider.Address, false)
        excludedProviders[provider.Address] = true

        log.WithFields(logrus.Fields{
            "attempt":  attempt + 1,
            "provider": provider.Address,
            "error":    err.Error(),
        }).Warn("Provider call failed, retrying")
    }

    // 所有重试都失败
    c.JSON(503, OpenAIError{
        Error: ErrorDetail{
            Message: "All providers are currently unavailable",
            Type:    "service_unavailable",
            Code:    "no_available_provider",
        },
    })
}
```

**HTTP Client 超时配置**:
```go
providerClient := &http.Client{
    Timeout: 30 * time.Second,  // 总超时 30s
    Transport: &http.Transport{
        DialContext: (&net.Dialer{
            Timeout: 5 * time.Second,  // 连接超时 5s（快速失败）
        }).DialContext,
        TLSHandshakeTimeout: 5 * time.Second,
        MaxIdleConns:        100,
        IdleConnTimeout:     90 * time.Second,
    },
}
```

**理由**:
- 连接失败 5s 内检测到，满足 < 1s 故障转移要求
- 最多 3 次重试，平衡成功率和延迟
- 不重复尝试同一 Provider，提高成功率

**影响组件**: 路由引擎重试逻辑、HTTP Client 配置

---

### 5. Billing & Settlement

#### 5.1 Credit 扣费原子性

**决策**: 预扣费 + 确认/回滚（locked_balance 机制）

**流程**:
```
1. 预扣费：balance → locked_balance
2. 调用 Provider
3. 成功：locked_balance → 实际扣费
4. 失败：locked_balance → balance（回滚）
```

**实现**:
```go
// 1. 预扣费
func (s *CreditService) PreDeduct(userID int64, amount float64, requestID string) error {
    return s.db.Transaction(func(tx *gorm.DB) error {
        // 锁定账户
        var account CreditAccount
        err := tx.Clauses(clause.Locking{Strength: "UPDATE"}).
            Where("user_id = ?", userID).First(&account).Error
        if err != nil {
            return err
        }

        // 检查余额
        if account.Balance < amount {
            return ErrInsufficientCredit
        }

        // 扣除到 locked_balance
        err = tx.Model(&account).Updates(map[string]interface{}{
            "balance":        gorm.Expr("balance - ?", amount),
            "locked_balance": gorm.Expr("locked_balance + ?", amount),
        }).Error
        if err != nil {
            return err
        }

        // 记录交易（pending 状态）
        return tx.Create(&CreditTransaction{
            AccountID: account.ID,
            Amount:    amount,
            Type:      "deduct",
            RequestID: requestID,
            Status:    "pending",
        }).Error
    })
}

// 2. 确认扣费（Provider 成功）
func (s *CreditService) ConfirmDeduct(requestID string, actualAmount float64) error {
    return s.db.Transaction(func(tx *gorm.DB) error {
        // 更新交易状态
        var txn CreditTransaction
        tx.Where("request_id = ?", requestID).First(&txn)
        tx.Model(&txn).Updates(map[string]interface{}{
            "status": "confirmed",
            "amount": actualAmount,  // 实际消费金额
        })

        // 从 locked_balance 扣除
        var account CreditAccount
        tx.First(&account, txn.AccountID)
        return tx.Model(&account).Update(
            "locked_balance", gorm.Expr("locked_balance - ?", actualAmount),
        ).Error
    })
}

// 3. 回滚扣费（Provider 失败）
func (s *CreditService) RollbackDeduct(requestID string) error {
    return s.db.Transaction(func(tx *gorm.DB) error {
        // 查询交易
        var txn CreditTransaction
        tx.Where("request_id = ?", requestID).First(&txn)

        // 释放 locked_balance
        var account CreditAccount
        tx.First(&account, txn.AccountID)
        tx.Model(&account).Updates(map[string]interface{}{
            "balance":        gorm.Expr("balance + ?", txn.Amount),
            "locked_balance": gorm.Expr("locked_balance - ?", txn.Amount),
        })

        // 更新交易状态
        return tx.Model(&txn).Update("status", "failed").Error
    })
}
```

**理由**:
- 满足 PRD 的原子性要求
- 防止余额不足导致 Provider 调用浪费
- 失败不扣费，用户体验好
- GORM 事务 + SELECT FOR UPDATE 保证并发安全

**影响组件**: Credit 管理模块、事务处理逻辑

---

#### 5.2 Sub-Account 充值幂等性

**决策**: tx_hash 唯一索引 + Redis 分布式锁

**实现**:
```go
func (s *SubAccountService) RechargeIfNeeded(subAccountID int64, amount *big.Int) error {
    // 1. 获取分布式锁（防止并发充值）
    lockKey := fmt.Sprintf("recharge_lock:%d", subAccountID)
    lock, err := redis.SetNX(lockKey, "1", 30*time.Second).Result()
    if err != nil || !lock {
        return nil  // 其他实例正在充值
    }
    defer redis.Del(lockKey)

    // 2. 检查是否有 pending 充值
    var pending SubAccountRecharge
    err = db.Where("sub_account_id = ? AND status = ?",
        subAccountID, "pending").First(&pending).Error
    if err == nil {
        // 有 pending，检查链上状态
        return s.checkTransactionStatus(pending.TxHash)
    }

    // 3. 发起新充值交易
    tx, err := s.contractClient.Recharge(subAccountAddr, amount)
    if err != nil {
        return err
    }

    // 4. 记录充值（tx_hash 唯一索引保证幂等）
    record := SubAccountRecharge{
        SubAccountID: subAccountID,
        Amount:       amount.String(),
        TxHash:       tx.Hash().Hex(),
        Status:       "pending",
    }
    return db.Create(&record).Error  // 如果 tx_hash 重复会失败
}

// 后台任务：检查 pending 充值的链上状态
func (s *SubAccountService) CheckPendingRecharges() {
    ticker := time.NewTicker(1 * time.Minute)
    for range ticker.C {
        var pending []SubAccountRecharge
        db.Where("status = ?", "pending").Find(&pending)

        for _, record := range pending {
            receipt, err := s.ethClient.TransactionReceipt(context.Background(),
                common.HexToHash(record.TxHash))
            if err != nil {
                continue  // 交易未确认
            }

            if receipt.Status == 1 {
                db.Model(&record).Update("status", "confirmed")
            } else {
                db.Model(&record).Update("status", "failed")
            }
        }
    }
}
```

**数据模型**:
```sql
CREATE TABLE sub_account_recharges (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    sub_account_id BIGINT NOT NULL,
    amount VARCHAR(78) NOT NULL,  -- big.Int string
    tx_hash VARCHAR(66) UNIQUE NOT NULL,  -- 唯一索引保证幂等
    status ENUM('pending', 'confirmed', 'failed') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    confirmed_at TIMESTAMP,
    FOREIGN KEY (sub_account_id) REFERENCES provider_sub_accounts(id)
);
```

**理由**:
- Redis 分布式锁防止并发充值同一 Sub-Account
- tx_hash 唯一索引防止重复记录交易
- pending 状态检查防止重复发起交易
- 满足 PRD 的幂等性要求

**影响组件**: Sub-Account 管理服务、Redis 使用

---

#### 5.3 每日对账服务

**决策**: 定时任务（每天凌晨 2 点）+ 本地数据库统计

**实现**:
```go
import "github.com/robfig/cron/v3"

func StartReconciliationService() {
    c := cron.New()

    // 每天凌晨 2 点执行对账
    c.AddFunc("0 2 * * *", func() {
        yesterday := time.Now().AddDate(0, 0, -1)
        runDailyReconciliation(yesterday)
    })

    c.Start()
}

func runDailyReconciliation(date time.Time) error {
    // 1. 统计用户 Credit 消耗
    var totalCreditConsumed float64
    db.Model(&CreditTransaction{}).
        Where("type = ? AND status = ? AND DATE(created_at) = ?",
            "deduct", "confirmed", date.Format("2006-01-02")).
        Select("COALESCE(SUM(amount), 0)").Scan(&totalCreditConsumed)

    // 2. 统计 Sub-Account 支付
    var totalSubAccountPaid float64
    db.Model(&SubAccountPayment{}).
        Where("DATE(created_at) = ?", date.Format("2006-01-02")).
        Select("COALESCE(SUM(amount), 0)").Scan(&totalSubAccountPaid)

    // 3. 计算差额
    diff := totalCreditConsumed - totalSubAccountPaid
    var diffRate float64
    if totalCreditConsumed > 0 {
        diffRate = math.Abs(diff) / totalCreditConsumed
    }

    // 4. 判断状态
    status := "PASS"
    if diffRate >= 0.05 {
        status = "FAIL"
        alertService.SendCriticalAlert("Daily reconciliation FAILED", map[string]interface{}{
            "date":     date,
            "diff":     diff,
            "diffRate": diffRate,
        })
    } else if diffRate >= 0.01 {
        status = "WARN"
        alertService.SendWarning("Daily reconciliation shows variance", map[string]interface{}{
            "date":     date,
            "diffRate": diffRate,
        })
    }

    // 5. 记录结果
    record := DailyReconciliation{
        Date:                date,
        TotalCreditConsumed: totalCreditConsumed,
        TotalSubAccountPaid: totalSubAccountPaid,
        Diff:                diff,
        DiffRate:            diffRate,
        Status:              status,
    }
    return db.Create(&record).Error
}
```

**差额阈值**:
- < 1%: PASS（记录日志）
- < 5%: WARN（发送告警，人工审查）
- >= 5%: FAIL（立即告警，停止自动充值，人工介入）

**定期链上校验（每周一次）**:
```go
// 每周日凌晨 3 点，从链上同步数据做深度对账
c.AddFunc("0 3 * * 0", func() {
    syncPaymentsFromChain()
    runWeeklyDeepReconciliation()
})
```

**理由**:
- 日常用本地数据库统计（快速）
- 每周从链上同步数据做深度校验（权威）
- 差额阈值合理，平衡告警频率和准确性

**影响组件**: 对账服务模块、定时任务调度、告警系统

---

### 6. Infrastructure & Deployment

#### 6.1 容器化与部署架构

**决策**: 多阶段 Docker 构建 + 环境变量配置 + 多实例部署

**Dockerfile (多阶段构建)**:
```dockerfile
# Build stage
FROM golang:1.24-alpine AS builder

WORKDIR /app

# 依赖缓存优化
COPY go.mod go.sum ./
RUN go mod download

# 编译
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o router ./cmd/main.go

# Runtime stage
FROM alpine:latest

RUN apk --no-cache add ca-certificates tzdata

WORKDIR /root/

COPY --from=builder /app/router .

EXPOSE 8080

CMD ["./router"]
```

**配置管理（viper + 环境变量）**:
```go
import "github.com/spf13/viper"

func LoadConfig() {
    // 1. 设置默认值
    viper.SetDefault("server.port", 8080)
    viper.SetDefault("db.port", 3306)
    viper.SetDefault("redis.port", 6379)

    // 2. 读取配置文件（可选）
    viper.SetConfigName("config")
    viper.AddConfigPath(".")
    viper.AddConfigPath("/etc/router/")
    viper.ReadInConfig()  // 忽略错误

    // 3. 环境变量覆盖（优先级最高）
    viper.AutomaticEnv()
    viper.SetEnvPrefix("ROUTER")  // ROUTER_DB_HOST

    // 4. 使用配置
    dbHost := viper.GetString("db.host")
    dbPort := viper.GetInt("db.port")
}
```

**部署架构**:
```
                     Internet
                         ↓
                  Load Balancer
                   (Nginx/ALB)
                         ↓
          ┌──────────────┼──────────────┐
          ↓              ↓              ↓
    Router Inst 1   Router Inst 2   Router Inst 3
          ↓              ↓              ↓
          └──────────────┼──────────────┘
                         ↓
          ┌──────────────┼──────────────┐
          ↓              ↓              ↓
        Redis         MySQL       0G Chain
                                  Contracts
```

**Docker Compose (开发环境)**:
```yaml
version: '3.8'

services:
  router:
    build: .
    ports:
      - "8080:8080"
    environment:
      - ROUTER_DB_HOST=mysql
      - ROUTER_DB_PORT=3306
      - ROUTER_DB_USER=root
      - ROUTER_DB_PASSWORD=secret
      - ROUTER_DB_NAME=router
      - ROUTER_REDIS_HOST=redis
      - ROUTER_REDIS_PORT=6379
      - ROUTER_CHAIN_RPC_URL=https://rpc.0g.network
    depends_on:
      - mysql
      - redis
    restart: unless-stopped

  mysql:
    image: mysql:8.0
    environment:
      - MYSQL_ROOT_PASSWORD=secret
      - MYSQL_DATABASE=router
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  mysql_data:
  redis_data:
```

**Kubernetes 部署（生产环境）**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: router
spec:
  replicas: 3  # 至少 3 个实例
  selector:
    matchLabels:
      app: router
  template:
    metadata:
      labels:
        app: router
    spec:
      containers:
      - name: router
        image: 0grouter/router:latest
        ports:
        - containerPort: 8080
        env:
        - name: ROUTER_DB_HOST
          valueFrom:
            configMapKeyRef:
              name: router-config
              key: db.host
        - name: ROUTER_DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: router-secrets
              key: db.password
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: router
spec:
  selector:
    app: router
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
```

**理由**:
- 多阶段构建：镜像小（~20MB），适合生产
- 环境变量配置：符合 12-factor app，容器化友好
- 至少 3 实例：满足 99.9% 可用性要求
- Redis/MySQL 共享：支持水平扩展

**影响组件**: Dockerfile、配置加载逻辑、部署文档

---

### 7. Frontend Architecture

#### 7.1 Dashboard 技术栈

**决策**: Next.js 14 + TypeScript + wagmi + RainbowKit

**技术栈详情**:
```json
{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "typescript": "^5.0.0",
    "wagmi": "^2.0.0",
    "@rainbow-me/rainbowkit": "^2.0.0",
    "viem": "^2.0.0",
    "zustand": "^4.5.0",
    "react-query": "^5.0.0",
    "axios": "^1.6.0",
    "tailwindcss": "^3.4.0",
    "@radix-ui/react-dialog": "^1.0.0",
    "@radix-ui/react-dropdown-menu": "^2.0.0"
  }
}
```

**项目结构**:
```
dashboard/
├── app/
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # Landing page (SSG)
│   ├── providers.tsx             # RainbowKit + wagmi providers
│   └── dashboard/
│       ├── layout.tsx            # Dashboard layout (需要钱包连接)
│       ├── page.tsx              # Overview
│       ├── keys/
│       │   └── page.tsx          # API Keys 管理
│       ├── balance/
│       │   └── page.tsx          # Credit 余额
│       └── traces/
│           └── page.tsx          # Trace 查询
├── components/
│   ├── ConnectWallet.tsx         # 钱包连接按钮
│   ├── APIKeyList.tsx            # API Key 列表
│   ├── CreateAPIKeyDialog.tsx    # 创建 API Key 对话框
│   └── TraceViewer.tsx           # Trace 详情查看器
├── lib/
│   ├── api.ts                    # API 调用封装
│   ├── auth.ts                   # 认证逻辑（签名生成）
│   └── wagmi.ts                  # wagmi 配置
├── hooks/
│   ├── useAuth.ts                # 认证 hook
│   ├── useAPIKeys.ts             # API Keys hook
│   └── useBalance.ts             # Credit 余额 hook
└── next.config.js
```

**wagmi + RainbowKit 配置**:
```typescript
// lib/wagmi.ts
import { getDefaultConfig } from '@rainbow-me/rainbowkit';
import { mainnet, sepolia } from 'wagmi/chains';

export const config = getDefaultConfig({
  appName: '0G Router Dashboard',
  projectId: 'YOUR_PROJECT_ID',
  chains: [mainnet, sepolia],
});

// app/providers.tsx
'use client';

import '@rainbow-me/rainbowkit/styles.css';
import { RainbowKitProvider } from '@rainbow-me/rainbowkit';
import { WagmiProvider } from 'wagmi';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient();

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <WagmiProvider config={config}>
      <QueryClientProvider client={queryClient}>
        <RainbowKitProvider>
          {children}
        </RainbowKitProvider>
      </QueryClientProvider>
    </WagmiProvider>
  );
}
```

**钱包签名生成 API Key**:
```typescript
// hooks/useAuth.ts
import { useSignTypedData, useAccount } from 'wagmi';

export function useAuth() {
  const { address } = useAccount();
  const { signTypedDataAsync } = useSignTypedData();

  const generateAPIKey = async (keyName: string) => {
    if (!address) throw new Error('Wallet not connected');

    // 1. 签名 EIP-712 消息
    const domain = {
      name: '0G Router',
      version: '1',
      chainId: 1,
    };

    const types = {
      APIKeyRequest: [
        { name: 'wallet', type: 'address' },
        { name: 'timestamp', type: 'uint256' },
      ],
    };

    const message = {
      wallet: address,
      timestamp: BigInt(Date.now()),
    };

    const signature = await signTypedDataAsync({
      domain,
      types,
      primaryType: 'APIKeyRequest',
      message,
    });

    // 2. 发送到后端生成 API Key
    const response = await fetch('/api/v1/keys', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        wallet: address,
        timestamp: message.timestamp.toString(),
        signature,
        name: keyName,
      }),
    });

    const data = await response.json();
    return data.api_key;
  };

  return { generateAPIKey };
}
```

**理由**:
- Next.js: 完整框架解决方案，支持 SSG/CSR 混合
- wagmi + RainbowKit: 最佳的 Web3 集成体验
- TypeScript: 类型安全
- Tailwind CSS: 快速样式开发

**影响组件**: Dashboard 前端实现

---

#### 7.2 前端部署与 API 通信

**决策**: 混合渲染 + 直接 API 调用 + Vercel 部署（MVP）

**渲染模式**:
```typescript
// app/page.tsx - Landing page (SSG)
export default function Home() {
  return (
    <div>
      <h1>Welcome to 0G Router</h1>
      <p>Decentralized AI inference gateway</p>
    </div>
  );
}

// app/dashboard/page.tsx - Dashboard (CSR)
'use client';

import { useAccount } from 'wagmi';
import { useAPIKeys } from '@/hooks/useAPIKeys';

export default function Dashboard() {
  const { address } = useAccount();
  const { keys, loading } = useAPIKeys();

  if (!address) {
    return <div>Please connect your wallet</div>;
  }

  return (
    <div>
      <h1>Dashboard</h1>
      {loading ? 'Loading...' : <APIKeyList keys={keys} />}
    </div>
  );
}
```

**API 通信（直接调用）**:
```typescript
// lib/api.ts
import axios from 'axios';

const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8080';

export const api = axios.create({
  baseURL: API_BASE_URL + '/api/v1',
  headers: {
    'Content-Type': 'application/json',
  },
});

// API Keys 相关
export const apiKeys = {
  list: () => api.get('/keys'),
  create: (data: CreateAPIKeyRequest) => api.post('/keys', data),
  revoke: (keyId: string) => api.delete(`/keys/${keyId}`),
};

// Credit 相关
export const credit = {
  balance: () => api.get('/balance'),
  transactions: (params: TransactionParams) => api.get('/transactions', { params }),
};

// Trace 相关
export const traces = {
  get: (chatId: string) => api.get(`/traces/${chatId}`),
};
```

**CORS 配置（Go 后端）**:
```go
import "github.com/gin-contrib/cors"

func setupRouter() *gin.Engine {
    r := gin.Default()

    // CORS 中间件
    r.Use(cors.New(cors.Config{
        AllowOrigins:     []string{
            "http://localhost:3000",  // 本地开发
            "https://dashboard.0g-router.com",  // 生产环境
        },
        AllowMethods:     []string{"GET", "POST", "PUT", "DELETE", "OPTIONS"},
        AllowHeaders:     []string{"Authorization", "Content-Type"},
        AllowCredentials: true,
        MaxAge:           12 * time.Hour,
    }))

    return r
}
```

**部署方式**:

**MVP: Vercel**
```bash
# 部署到 Vercel
npm install -g vercel
vercel deploy --prod

# 环境变量配置（Vercel Dashboard）
NEXT_PUBLIC_API_URL=https://api.0g-router.com
```

**生产: 静态导出 + Nginx**
```javascript
// next.config.js
module.exports = {
  output: 'export',
  images: {
    unoptimized: true,
  },
};
```

```bash
# 构建
npm run build

# out/ 目录部署到 Nginx
server {
    listen 80;
    server_name dashboard.0g-router.com;

    root /var/www/dashboard/out;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # API 代理（可选，避免 CORS）
    location /api/ {
        proxy_pass http://router-backend:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**理由**:
- 混合渲染：Landing page 快速加载，Dashboard CSR 支持钱包交互
- 直接 API 调用：简单直接，MVP 快速迭代
- Vercel MVP：零配置部署，快速上线
- 生产 Nginx：与后端同域名，避免 CORS，完全自主控制

**影响组件**: Dashboard 部署流程、CORS 中间件配置

---

### Decision Impact Analysis

**实现顺序建议（按依赖关系）:**

**Phase 1: 基础设施 (Week 1)**
1. 数据库表结构设计和创建
2. Redis 部署和连接配置
3. Docker 容器化和本地开发环境

**Phase 2: 核心路由 (Week 2-3)**
4. Provider Registry 缓存和同步
5. 健康检查机制（Redis 存储）
6. 负载均衡算法（Round Robin）
7. 故障转移策略

**Phase 3: 认证与 API (Week 3-4)**
8. API Key 生成和验证（Redis 缓存）
9. OpenAI 兼容 API 实现（非流式）
10. 流式响应实现
11. 错误处理中间件

**Phase 4: 计费系统 (Week 4-5)**
12. Credit 扣费原子性（预扣费 + 确认/回滚）
13. Sub-Account 充值幂等性
14. 对账服务（定时任务）

**Phase 5: 前端 Dashboard (Week 5-6)**
15. Next.js 项目初始化
16. 钱包连接（RainbowKit）
17. API Key 管理页面
18. Credit 余额页面
19. Trace 查询页面

**Phase 6: 部署与优化 (Week 6-7)**
20. 多实例部署测试
21. 性能测试和优化
22. 监控和告警系统
23. 文档和部署脚本

**跨组件依赖关系:**

```
Redis 部署 → API Key 验证、健康检查、分布式锁
    ↓
MySQL 设计 → Credit 系统、Trace 存储、API Keys
    ↓
路由引擎 → Credit 扣费、Trace 记录
    ↓
认证中间件 → 所有 API 端点
    ↓
Dashboard → 所有后端 API
```

**关键风险点:**

1. **Provider 健康检查的多实例一致性**
   - 风险：多实例可能对同一 Provider 有不同判断
   - 缓解：使用 Redis 存储健康状态（已决策）

2. **Credit 扣费的并发安全**
   - 风险：高并发时可能出现余额透支
   - 缓解：SELECT FOR UPDATE + locked_balance 机制

3. **Sub-Account 充值的重复调用**
   - 风险：网络超时导致重复充值
   - 缓解：tx_hash 唯一索引 + Redis 分布式锁

4. **流式响应的连接泄漏**
   - 风险：客户端断开未清理 Provider 连接
   - 缓解：Context 监听客户端断开

---

### Technology Version Summary

**已验证的生产版本:**

- **Go**: 1.24.0
- **Gin**: v1.10.0
- **GORM**: v1.25.11
- **MySQL**: 8.0
- **Redis**: 7.x (alpine)
- **go-ethereum**: v1.14.12
- **Logrus**: v1.9.3
- **Prometheus client**: v1.19.1
- **Next.js**: 14.x
- **React**: 18.2.x
- **wagmi**: 2.x
- **RainbowKit**: 2.x
- **TypeScript**: 5.x

## Implementation Patterns & Consistency Rules

_本节定义实现模式和一致性规则，确保多个 AI agents 编写兼容、一致的代码。_

### Pattern Categories Overview

**已识别的潜在冲突点**: 30+ 具体规则覆盖 7 个主要类别

**为什么需要这些模式？**

当多个 AI agents 并行开发时，如果没有明确的一致性规则，可能出现：
- Agent A 使用 `users` 表，Agent B 使用 `Users` 表 → 数据库冲突
- Agent A 返回 `user_id`，Agent B 返回 `userId` → 前端集成失败
- Agent A 直接返回数据，Agent B 包装在 `{data}` 中 → 客户端解析错误

这些模式消除了这些歧义。

---

### 1. Database Naming Conventions

**规则目的**: 确保所有 agents 创建的数据库对象命名一致。

#### 表命名

**规则**: 复数名词 + snake_case

```sql
✅ CORRECT:
users
credit_accounts
api_keys
sub_account_recharges
daily_reconciliation

❌ WRONG:
User          -- 应该是复数
creditAccount -- 应该是 snake_case
apiKey        -- 应该是复数和 snake_case
```

#### 列命名

**规则**: snake_case

```sql
✅ CORRECT:
user_id
wallet_address
created_at
key_hash
locked_balance

❌ WRONG:
userId        -- 应该是 snake_case
walletAddress -- 应该是 snake_case
createdAt     -- 应该是 snake_case
```

#### 外键命名

**规则**: `{referenced_table_singular}_id`

```sql
✅ CORRECT:
user_id       -- 引用 users 表
account_id    -- 引用 accounts 表
provider_id   -- 引用 providers 表

❌ WRONG:
fk_user       -- 不使用 fk_ 前缀
users_id      -- 不使用复数
userId        -- 不使用 camelCase
```

#### 索引命名

**规则**: `idx_{table}_{column(s)}`

```sql
✅ CORRECT:
CREATE INDEX idx_users_wallet ON users(wallet_address);
CREATE INDEX idx_api_keys_key_hash ON api_keys(key_hash);
CREATE INDEX idx_traces_chat_id ON traces(chat_id);

❌ WRONG:
CREATE INDEX users_wallet_index     -- 不使用这种格式
CREATE INDEX index_users_wallet     -- idx 在前
```

#### 枚举值

**规则**: lowercase 字符串

```sql
✅ CORRECT:
status ENUM('active', 'revoked', 'expired')
type ENUM('recharge', 'deduct', 'refund')

❌ WRONG:
status ENUM('Active', 'Revoked')    -- 不使用大写
status ENUM('ACTIVE', 'REVOKED')    -- 不使用全大写
```

---

### 2. API Naming Conventions

**规则目的**: 确保所有 API 端点命名一致，客户端集成顺畅。

#### REST 端点命名

**规则**: 复数资源名词 + 版本前缀

```
✅ CORRECT:
POST   /v1/chat/completions              # OpenAI 兼容
GET    /v1/models                         # OpenAI 兼容
POST   /api/v1/keys                       # Dashboard API
GET    /api/v1/keys
DELETE /api/v1/keys/:id
GET    /api/v1/balance
GET    /api/v1/transactions
GET    /api/v1/traces/:chat_id

❌ WRONG:
GET    /api/v1/key                        -- 应该是复数
GET    /api/v1/getKeys                    -- 不使用动词前缀
POST   /api/v1/keys/create                -- 不需要 /create
DELETE /api/v1/deleteKey/:id             -- 不使用动词前缀
```

#### 路径参数格式

**规则**: Gin 格式 `:param`

```go
✅ CORRECT:
router.GET("/keys/:id", handler.GetKey)
router.GET("/traces/:chat_id", handler.GetTrace)

❌ WRONG:
router.GET("/keys/{id}", handler.GetKey)          -- 使用 :id 而不是 {id}
router.GET("/traces/:chatId", handler.GetTrace)   -- 使用 snake_case
```

#### 查询参数命名

**规则**: snake_case（与数据库列名一致）

```
✅ CORRECT:
GET /api/v1/transactions?user_id=123&created_after=2024-01-01
GET /api/v1/keys?status=active&limit=20

❌ WRONG:
GET /api/v1/transactions?userId=123               -- 应该是 snake_case
GET /api/v1/transactions?createdAfter=2024-01-01  -- 应该是 snake_case
```

#### 自定义 HTTP Headers

**规则**: `X-0G-` 前缀 + PascalCase（使用连字符）

```
✅ CORRECT:
X-0G-Trace-ID: trace_1234567890
X-0G-Provider: 0x1234...abcd
X-0G-Request-ID: req_abc123

❌ WRONG:
X-Trace-ID              -- 缺少 0G 前缀
X-0G-TraceID            -- 使用连字符分隔
X-0G-trace-id           -- 使用 PascalCase
```

#### 版本前缀

**规则**:
- OpenAI 兼容端点: `/v1/...`
- Dashboard API: `/api/v1/...`

```
✅ CORRECT:
/v1/chat/completions            # OpenAI 兼容
/v1/models                      # OpenAI 兼容
/api/v1/keys                    # Dashboard
/api/v1/balance                 # Dashboard

❌ WRONG:
/chat/completions               -- 缺少版本
/v1/api/keys                    -- 版本位置错误
/api/keys                       -- 缺少版本
```

---

### 3. Go Code Naming Conventions

**规则目的**: 遵循 Go 标准实践，确保代码可读性和一致性。

#### 包命名

**规则**: 小写单词，无下划线，简短名词

```go
✅ CORRECT:
package handler
package ctrl
package proxy
package middleware
package router
package credit

❌ WRONG:
package api_handler     -- 不使用下划线
package Handler         -- 不使用大写
package handlerPackage  -- 不使用冗余后缀
```

#### 文件命名

**规则**: snake_case.go

```
✅ CORRECT:
user_service.go
api_key.go
credit_account.go
provider_health.go
error_handler.go

❌ WRONG:
UserService.go          -- 不使用 PascalCase
apiKey.go               -- 不使用 camelCase
user-service.go         -- 不使用连字符
```

#### 结构体命名

**规则**: PascalCase（导出）或 camelCase（未导出）

```go
✅ CORRECT:
type User struct { ... }
type CreditAccount struct { ... }
type APIKey struct { ... }
type ProviderHealth struct { ... }

// 未导出
type routerConfig struct { ... }

❌ WRONG:
type user struct { ... }            -- 导出类型应大写
type credit_account struct { ... }  -- 不使用 snake_case
type Api_Key struct { ... }         -- 不使用下划线
```

#### 接口命名

**规则**: PascalCase，通常以 `-er` 结尾

```go
✅ CORRECT:
type Router interface { ... }
type Authenticator interface { ... }
type HealthChecker interface { ... }

❌ WRONG:
type IRouter interface { ... }      -- Go 不使用 I 前缀
type RouterInterface interface {...} -- 不使用 Interface 后缀
```

#### 函数/方法命名

**规则**:
- 导出: PascalCase
- 未导出: camelCase
- 缩写保持大写 (ID, API, HTTP)

```go
✅ CORRECT:
func NewHandler() *Handler { ... }
func SelectProvider() *Provider { ... }
func VerifyAPIKey() error { ... }
func GetUserID() int64 { ... }

// 未导出
func buildEIP712Hash() []byte { ... }
func calculateFailureRate() float64 { ... }

❌ WRONG:
func newHandler() *Handler { ... }     -- 导出函数应大写
func selectProvider() *Provider { ... } -- 导出函数应大写
func VerifyApiKey() error { ... }      -- API 应全大写
func GetUserId() int64 { ... }         -- ID 应全大写
```

#### 方法接收者

**规则**: 单字母或短缩写，一致使用

```go
✅ CORRECT:
func (h *Handler) Register(r *gin.Engine) { ... }
func (s *CreditService) Deduct(amount float64) error { ... }
func (r *RouterEngine) SelectProvider() *Provider { ... }

❌ WRONG:
func (handler *Handler) Register() { ... }      -- 应该用缩写
func (this *Handler) Register() { ... }         -- 不使用 this
func (h *Handler) SomeMethod() { ... }
func (hdl *Handler) OtherMethod() { ... }       -- 同一类型应一致
```

#### 错误变量

**规则**: `Err` 前缀 + PascalCase

```go
✅ CORRECT:
var (
    ErrInvalidAPIKey     = errors.New("invalid api key")
    ErrInsufficientCredit = errors.New("insufficient credit")
    ErrProviderUnavailable = errors.New("provider unavailable")
)

❌ WRONG:
var InvalidAPIKeyError = errors.New(...)    -- 应该 Err 在前
var errInvalidAPIKey = errors.New(...)      -- 导出应大写
var ERR_INVALID_API_KEY = errors.New(...)   -- 不使用全大写
```

#### 常量命名

**规则**:
- 导出: PascalCase
- 未导出: camelCase

```go
✅ CORRECT:
const (
    MaxRetries      = 3
    DefaultTimeout  = 30 * time.Second
    ProviderSyncInterval = 5 * time.Minute
)

// 未导出
const (
    maxConnections = 100
    retryDelay     = 1 * time.Second
)

❌ WRONG:
const MAX_RETRIES = 3               -- 不使用 UPPER_SNAKE_CASE
const max_retries = 3               -- 导出应大写
const maxRetries = 3                -- 导出应大写
```

#### 项目结构（基于 0g-serving-broker）

**规则**: 标准 Go 项目布局

```
api/
├── cmd/
│   └── main.go              # 应用入口
├── internal/                # 私有代码
│   ├── handler/             # HTTP 层
│   │   └── handler.go
│   ├── ctrl/                # 业务逻辑层
│   │   └── ctrl.go
│   ├── proxy/               # 外部依赖层
│   │   └── proxy.go
│   ├── middleware/          # 中间件
│   │   ├── auth.go
│   │   ├── cors.go
│   │   └── rate_limit.go
│   ├── model/               # 数据模型
│   │   ├── user.go
│   │   ├── credit.go
│   │   └── api_key.go
│   └── service/             # 业务服务
│       ├── credit_service.go
│       └── auth_service.go
├── pkg/                     # 公共库（可选）
├── go.mod
└── go.sum
```

**关键规则**:
- ✅ 使用 `internal/` 包含私有代码
- ✅ 三层架构：Handler → Ctrl → Proxy
- ✅ 测试文件与源文件同目录：`*_test.go`
- ✅ `cmd/main.go` 是应用入口

---

### 4. TypeScript/Next.js Naming Conventions

**规则目的**: 确保前端代码一致性，React 组件可复用。

#### 文件命名

**规则**:
- 组件文件: PascalCase.tsx
- Hook 文件: camelCase.ts
- 工具文件: camelCase.ts
- Next.js 特殊文件: 小写

```
✅ CORRECT:
components/
  ConnectWallet.tsx
  APIKeyList.tsx
  ErrorMessage.tsx

hooks/
  useAuth.ts
  useAPIKeys.ts
  useBalance.ts

lib/
  api.ts
  auth.ts
  wagmi.ts

app/
  page.tsx
  layout.tsx
  loading.tsx

❌ WRONG:
components/
  connect-wallet.tsx    -- 应该 PascalCase
  apiKeyList.tsx        -- 应该 PascalCase
  api_key_list.tsx      -- 应该 PascalCase

hooks/
  UseAuth.ts            -- 应该 camelCase
  use_auth.ts           -- 应该 camelCase
```

#### React 组件命名

**规则**: PascalCase

```typescript
✅ CORRECT:
function ConnectWallet() { ... }
export default function Dashboard() { ... }
const APIKeyList: React.FC<Props> = () => { ... }

❌ WRONG:
function connectWallet() { ... }    -- 应该 PascalCase
function connect_wallet() { ... }   -- 应该 PascalCase
```

#### Props 接口命名

**规则**: `{ComponentName}Props`

```typescript
✅ CORRECT:
interface ConnectWalletProps {
  onConnect: () => void;
}

interface APIKeyListProps {
  keys: APIKey[];
}

❌ WRONG:
interface IConnectWalletProps { ... }  -- 不使用 I 前缀
interface Props { ... }                 -- 不够具体
interface ConnectWalletProperties { ... } -- 使用 Props 后缀
```

#### 类型/接口命名

**规则**: PascalCase（不使用 I 前缀）

```typescript
✅ CORRECT:
interface User {
  id: number;
  walletAddress: string;
}

interface APIKey {
  id: number;
  keyHash: string;
  status: 'active' | 'revoked';
}

type Status = 'active' | 'revoked' | 'expired';

❌ WRONG:
interface IUser { ... }         -- 不使用 I 前缀
interface user { ... }          -- 应该 PascalCase
type status = 'active' | ...    -- 应该 PascalCase
```

#### 函数/变量命名

**规则**:
- 函数: camelCase
- 常量: UPPER_SNAKE_CASE
- 变量: camelCase

```typescript
✅ CORRECT:
function generateAPIKey() { ... }
const fetchBalance = async () => { ... }

const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL;
const MAX_RETRIES = 3;

let userId = 123;
const isLoading = true;

❌ WRONG:
function GenerateAPIKey() { ... }   -- 应该 camelCase
const ApiBaseUrl = "...";           -- 常量应该全大写
let user_id = 123;                  -- 应该 camelCase
```

#### JSON 字段命名转换

**规则**:
- 后端发送: snake_case
- 前端接收: camelCase
- 自动转换（Axios interceptor）

```typescript
// API 响应（Go 后端）
{
  "user_id": 123,
  "wallet_address": "0x...",
  "created_at": "2024-01-01T00:00:00Z"
}

// 前端类型定义
interface User {
  userId: number;
  walletAddress: string;
  createdAt: string;
}

// Axios 拦截器自动转换
api.interceptors.response.use((response) => {
  response.data = camelcaseKeys(response.data);
  return response;
});
```

#### 项目结构

**规则**: Next.js 14 App Router 标准结构

```
dashboard/
├── app/
│   ├── page.tsx                  # Landing (SSG)
│   ├── layout.tsx                # Root layout
│   ├── providers.tsx             # Providers wrapper
│   └── dashboard/
│       ├── layout.tsx            # Dashboard layout
│       ├── page.tsx              # Overview
│       ├── keys/page.tsx         # API Keys
│       ├── balance/page.tsx      # Balance
│       └── traces/page.tsx       # Traces
├── components/
│   ├── ConnectWallet.tsx
│   ├── APIKeyList.tsx
│   ├── CreateAPIKeyDialog.tsx
│   └── ErrorMessage.tsx
├── lib/
│   ├── api.ts                    # API 调用
│   ├── auth.ts                   # 认证逻辑
│   └── wagmi.ts                  # wagmi 配置
├── hooks/
│   ├── useAuth.ts
│   ├── useAPIKeys.ts
│   └── useBalance.ts
├── types/
│   ├── api.ts                    # API 类型
│   └── models.ts                 # 数据模型
├── public/                       # 静态资源
├── next.config.js
└── package.json
```

---

### 5. API Response Format Patterns

**规则目的**: 确保所有 API 响应格式一致，客户端解析统一。

#### 成功响应（OpenAI 兼容端点）

**规则**: 直接返回数据，遵循 OpenAI 标准

```json
✅ CORRECT:
// POST /v1/chat/completions
{
  "id": "chatcmpl-xxx",
  "object": "chat.completion",
  "created": 1234567890,
  "model": "gpt-3.5-turbo",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Hello!"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 10,
    "completion_tokens": 20,
    "total_tokens": 30
  }
}

❌ WRONG:
{
  "data": {                     -- 不包装
    "id": "chatcmpl-xxx",
    ...
  }
}

{
  "id": "chatcmpl-xxx",
  "trace_id": "trace_123",      -- 不在响应体中，使用 Header
  ...
}
```

#### 成功响应（Dashboard API）

**规则**: 直接返回数据（不包装）

```json
✅ CORRECT:
// GET /api/v1/keys/:id
{
  "id": 1,
  "name": "Production Key",
  "key_hash": "sha256...",
  "status": "active",
  "created_at": "2024-01-01T00:00:00Z",
  "expires_at": null
}

// GET /api/v1/keys (列表)
[
  {"id": 1, "name": "Key 1", ...},
  {"id": 2, "name": "Key 2", ...}
]

❌ WRONG:
{
  "data": {                     -- 不包装
    "id": 1,
    ...
  },
  "success": true               -- 不需要 success 字段
}

{
  "keys": [...]                 -- 直接返回数组
}
```

#### 错误响应（统一格式）

**规则**: OpenAI 标准错误格式（所有端点）

```json
✅ CORRECT:
{
  "error": {
    "message": "Invalid API key provided",
    "type": "authentication_error",
    "param": null,
    "code": "invalid_api_key"
  }
}

❌ WRONG:
{
  "error": "Invalid API key"   -- 应该是对象
}

{
  "message": "Invalid API key", -- 应该包装在 error 中
  "code": 401
}

{
  "success": false,
  "error": {                    -- 不需要 success 字段
    "message": "..."
  }
}
```

#### HTTP 状态码使用

**规则**: 标准 HTTP 状态码 + OpenAI 约定

```
✅ CORRECT:
200 OK                  - 请求成功
400 Bad Request         - 请求参数错误
401 Unauthorized        - 认证失败（无效 API Key）
402 Payment Required    - Credit 余额不足
404 Not Found           - 资源不存在
429 Too Many Requests   - 速率限制
500 Internal Server Error - 内部错误
502 Bad Gateway         - Provider 错误
503 Service Unavailable - 所有 Provider 不可用

❌ WRONG:
使用 200 返回错误信息
使用自定义状态码（如 499）
不一致的状态码使用（同样错误返回不同状态码）
```

#### 时间格式

**规则**: ISO 8601 字符串（UTC）

```json
✅ CORRECT:
{
  "created_at": "2024-01-01T00:00:00Z",
  "expires_at": "2024-12-31T23:59:59Z",
  "last_used_at": "2024-06-15T12:30:45Z"
}

❌ WRONG:
{
  "created_at": 1704067200,         -- 不使用 Unix 时间戳
  "expires_at": "2024-01-01",       -- 缺少时间部分
  "last_used_at": "01/01/2024"      -- 不使用美式日期格式
}
```

#### 分页格式（如果需要）

**规则**: 使用标准分页结构

```json
✅ CORRECT:
{
  "items": [...],
  "page": 1,
  "page_size": 20,
  "total": 100,
  "has_more": true
}

❌ WRONG:
{
  "data": [...],
  "pagination": {               -- 扁平化更简单
    "page": 1,
    ...
  }
}
```

#### 响应 Headers

**规则**: 使用自定义 Header 传递元数据

```
✅ CORRECT:
X-0G-Trace-ID: trace_1234567890
X-0G-Provider: 0x1234...abcd
X-0G-Request-ID: req_abc123

❌ WRONG:
在响应体中包含 trace_id（OpenAI 不兼容）
不提供 trace_id（无法追踪）
```

---

### 6. Error Handling Patterns

**规则目的**: 统一前后端错误处理，提供一致的用户体验和调试能力。

#### Go 后端错误处理

**规则**: 自定义错误类型 + 统一中间件

```go
✅ CORRECT:
// 1. 定义错误类型
type AppError struct {
    StatusCode int
    Type       string
    Code       string
    Message    string
    Internal   error  // 不暴露给客户端
}

// 2. 预定义常见错误
var (
    ErrInvalidAPIKey = &AppError{
        StatusCode: 401,
        Type:       "authentication_error",
        Code:       "invalid_api_key",
        Message:    "Invalid API key provided",
    }
)

// 3. Handler 中使用
func (h *Handler) GetAPIKeys(c *gin.Context) {
    user, err := h.authService.GetUser(c)
    if err != nil {
        c.Error(ErrInvalidAPIKey)  // 添加到 errors
        return
    }

    keys, err := h.keyService.List(user.ID)
    if err != nil {
        c.Error(&AppError{
            StatusCode: 500,
            Type:       "server_error",
            Code:       "internal_error",
            Message:    "An internal error occurred",
            Internal:   err,  // 记录到日志
        })
        return
    }

    c.JSON(200, keys)
}

// 4. 统一错误中间件
func ErrorMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Next()

        if len(c.Errors) > 0 {
            appErr := toAppError(c.Errors.Last().Err)

            // 记录详细日志
            logrus.WithFields(logrus.Fields{
                "request_id": c.GetString("request_id"),
                "error":      appErr.Internal,
            }).Error("Request failed")

            // 返回脱敏错误
            c.JSON(appErr.StatusCode, gin.H{
                "error": gin.H{
                    "message": appErr.Message,
                    "type":    appErr.Type,
                    "code":    appErr.Code,
                },
            })
        }
    }
}

❌ WRONG:
// 直接返回内部错误
c.JSON(500, gin.H{"error": err.Error()})  -- 泄露内部信息

// 不一致的错误格式
c.JSON(400, "Invalid request")            -- 应该是对象
c.JSON(401, gin.H{"message": "..."})     -- 应该包装在 error 中

// 不记录日志
c.JSON(500, ...)                          -- 应该记录错误

// 混合使用 c.JSON 和 c.Error
c.JSON(401, ...)                          -- 应该使用 c.Error
```

#### TypeScript 前端错误处理

**规则**: Axios 拦截器 + React Error Boundary

```typescript
✅ CORRECT:
// 1. 定义错误类型
interface APIError {
  message: string;
  type: string;
  code: string;
}

// 2. Axios 拦截器
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.data?.error) {
      const apiError: APIError = error.response.data.error;

      // 用户友好提示
      const message = getErrorMessage(apiError.code);
      toast.error(message);

      return Promise.reject(apiError);
    }

    // 网络错误
    toast.error('网络错误，请稍后重试');
    return Promise.reject(error);
  }
);

// 3. Hook 错误处理
function useAPIKeys() {
  const [keys, setKeys] = useState<APIKey[]>([]);
  const [error, setError] = useState<APIError | null>(null);
  const [loading, setLoading] = useState(false);

  const fetchKeys = async () => {
    setLoading(true);
    setError(null);
    try {
      const response = await apiKeys.list();
      setKeys(response.data);
    } catch (err) {
      setError(err as APIError);
    } finally {
      setLoading(false);
    }
  };

  return { keys, error, loading, fetchKeys };
}

// 4. React Error Boundary
class ErrorBoundary extends React.Component<Props, State> {
  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    // 记录到错误追踪服务
    logErrorToService(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback />;
    }
    return this.props.children;
  }
}

❌ WRONG:
// 不处理错误
const response = await api.get('/keys');  -- 应该 try/catch

// 不统一错误格式
catch (err) {
  console.log(err);                       -- 应该标准化处理
}

// 直接显示技术错误
toast.error(error.message);               -- 应该用户友好消息
```

#### 错误消息映射

**规则**: 技术错误码 → 用户友好消息

```typescript
✅ CORRECT:
function getErrorMessage(code: string): string {
  const messages: Record<string, string> = {
    'invalid_api_key': '无效的 API Key，请检查后重试',
    'insufficient_credit': 'Credit 余额不足，请充值',
    'no_available_provider': '服务暂时不可用，请稍后重试',
    'rate_limit_exceeded': '请求过于频繁，请稍后重试',
    'provider_error': 'AI 服务异常，请稍后重试',
  };

  return messages[code] || '发生错误，请稍后重试';
}

❌ WRONG:
// 直接显示错误码
toast.error(error.code);                  -- 用户看不懂

// 不提供默认消息
return messages[code];                    -- 可能返回 undefined
```

#### 关键规则总结

- ✅ **后端**: 永不暴露内部错误（Internal 字段）
- ✅ **后端**: 所有错误记录到日志（带 request_id）
- ✅ **后端**: 使用 c.Error() 而不是直接 c.JSON()
- ✅ **前端**: 统一 Axios 拦截器处理错误
- ✅ **前端**: 错误码转换为用户友好消息
- ✅ **前端**: 使用 Error Boundary 捕获组件错误
- ✅ **两端**: OpenAI 标准错误格式

---

### 7. Loading States & Logging Patterns

**规则目的**: 统一加载状态管理和日志格式，提升用户体验和可观测性。

#### 前端加载状态模式

**规则**: 标准命名 `loading`, `error`, `data`

```typescript
✅ CORRECT:
// Hook 标准模式
function useAPIKeys() {
  const [data, setData] = useState<APIKey[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<APIError | null>(null);

  return { data, loading, error, refetch };
}

// 组件使用
function APIKeyList() {
  const { data: keys, loading, error } = useAPIKeys();

  if (loading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;
  if (keys.length === 0) return <EmptyState />;

  return <KeyList keys={keys} />;
}

❌ WRONG:
// 不一致的命名
const [isLoading, setIsLoading] = useState(false);  -- 应该是 loading
const [keys, setKeys] = useState([]);               -- 应该是 data
const [err, setErr] = useState(null);               -- 应该是 error

// 不提供 loading 状态
function useAPIKeys() {
  const [data, setData] = useState([]);
  return { data };                                  -- 缺少 loading/error
}
```

#### 后端日志模式（Logrus）

**规则**: 结构化日志 + 统一字段

```go
✅ CORRECT:
// 请求开始
logrus.WithFields(logrus.Fields{
    "request_id": requestID,
    "method":     "POST",
    "path":       "/v1/chat/completions",
    "user_id":    userID,
}).Info("Request started")

// Provider 路由
logrus.WithFields(logrus.Fields{
    "request_id": requestID,
    "provider":   selectedProvider.Address,
    "attempt":    attemptNumber,
}).Info("Routing to provider")

// Credit 扣费
logrus.WithFields(logrus.Fields{
    "request_id": requestID,
    "user_id":    userID,
    "amount":     amount,
    "balance":    remainingBalance,
}).Info("Credit deducted")

// 错误记录
logrus.WithFields(logrus.Fields{
    "request_id": requestID,
    "provider":   provider.Address,
    "error":      err.Error(),
    "stack":      fmt.Sprintf("%+v", err),
}).Error("Provider call failed")

❌ WRONG:
// 纯文本日志
log.Println("Request failed:", err)      -- 应该结构化

// 缺少 request_id
logrus.Info("Request completed")         -- 无法追踪

// 记录敏感信息
logrus.WithField("api_key", apiKey).Info(...)  -- 不记录密钥

// 不一致的字段名
logrus.WithField("userId", uid).Info(...)      -- 应该 user_id
```

#### 日志级别使用

**规则**: 标准日志级别 + 使用场景

```go
✅ CORRECT:
// DEBUG - 详细调试信息（仅开发环境）
logrus.Debug("Provider health check result", ...)

// INFO - 重要业务事件
logrus.Info("Request completed successfully", ...)
logrus.Info("Credit account created", ...)

// WARN - 警告（可处理）
logrus.Warn("Provider retry attempt", ...)
logrus.Warn("Credit balance low", ...)

// ERROR - 错误（请求失败）
logrus.Error("Request failed", ...)
logrus.Error("Database query error", ...)

// FATAL - 致命错误（服务无法启动）
logrus.Fatal("Failed to connect to database")

❌ WRONG:
// 错误级别使用
logrus.Info("Request failed")            -- 应该 ERROR
logrus.Error("Request completed")        -- 应该 INFO
logrus.Fatal("Provider unavailable")     -- 应该 ERROR
```

#### 日志格式配置

**规则**: 开发文本，生产 JSON

```go
✅ CORRECT:
func setupLogger() {
    if os.Getenv("ENV") == "production" {
        logrus.SetFormatter(&logrus.JSONFormatter{
            TimestampFormat: time.RFC3339,
        })
    } else {
        logrus.SetFormatter(&logrus.TextFormatter{
            FullTimestamp:   true,
            TimestampFormat: "15:04:05",
        })
    }

    logrus.SetLevel(logrus.InfoLevel)
    if os.Getenv("ENV") == "development" {
        logrus.SetLevel(logrus.DebugLevel)
    }
}

❌ WRONG:
// 生产环境用文本格式
logrus.SetFormatter(&logrus.TextFormatter{})  -- 应该 JSON

// 所有环境 DEBUG 级别
logrus.SetLevel(logrus.DebugLevel)            -- 生产应该 INFO
```

#### Prometheus 监控指标

**规则**: 标准指标命名

```go
✅ CORRECT:
var (
    httpRequestsTotal = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total number of HTTP requests",
        },
        []string{"method", "path", "status"},
    )

    httpRequestDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request latencies",
            Buckets: prometheus.DefBuckets,
        },
        []string{"method", "path"},
    )

    providerHealthStatus = prometheus.NewGaugeVec(
        prometheus.GaugeOpts{
            Name: "provider_health_status",
            Help: "Provider health (1=healthy, 0=unhealthy)",
        },
        []string{"provider_address"},
    )
)

❌ WRONG:
// 不标准的命名
Name: "requests"                         -- 应该详细
Name: "request_count_total"              -- _total 在末尾
Name: "http_latency"                     -- 应该 duration_seconds
```

#### 关键规则总结

- ✅ **前端**: loading, error, data 标准命名
- ✅ **后端**: 所有日志包含 request_id
- ✅ **后端**: 结构化日志（JSON 生产环境）
- ✅ **后端**: 敏感信息不记录（API Key, 密码）
- ✅ **后端**: 使用正确的日志级别
- ✅ **监控**: Prometheus 标准指标命名

---

### Enforcement Guidelines

**所有 AI Agents 必须遵守:**

1. **命名约定强制执行**
   - 数据库对象必须 snake_case
   - Go 代码遵循标准实践
   - TypeScript 组件使用 PascalCase
   - API 端点使用复数名词

2. **响应格式强制执行**
   - OpenAI 端点严格遵循标准
   - Dashboard API 直接返回数据
   - 错误统一 OpenAI 格式
   - 时间使用 ISO 8601

3. **错误处理强制执行**
   - 后端使用 c.Error() + 中间件
   - 前端使用 Axios 拦截器
   - 错误码转换为用户友好消息
   - 敏感信息不暴露

4. **日志规范强制执行**
   - 所有日志包含 request_id
   - 结构化日志（生产 JSON）
   - 使用正确的日志级别
   - 不记录敏感信息

**模式验证方法:**

- **Code Review**: 人工检查模式遵循情况
- **Linter**: 使用 golangci-lint (Go) 和 ESLint (TypeScript)
- **测试**: 单元测试验证响应格式和错误处理
- **文档**: 本架构文档作为唯一标准

**模式更新流程:**

1. 在架构文档中提出修改
2. 团队 Review 和讨论
3. 更新本文档
4. 通知所有 AI agents 和开发者
5. 更新 Linter 规则（如适用）

---

### Pattern Examples

#### ✅ Good Examples

**数据库创建示例：**
```sql
CREATE TABLE api_keys (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    key_hash VARCHAR(64) UNIQUE NOT NULL,
    name VARCHAR(100),
    status ENUM('active', 'revoked') NOT NULL DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX idx_api_keys_key_hash (key_hash)
);
```

**Go Handler 示例：**
```go
func (h *Handler) GetAPIKeys(c *gin.Context) {
    user, err := h.authService.GetCurrentUser(c)
    if err != nil {
        c.Error(ErrInvalidAPIKey)
        return
    }

    keys, err := h.keyService.ListByUserID(user.ID)
    if err != nil {
        c.Error(&AppError{
            StatusCode: 500,
            Type:       "server_error",
            Code:       "internal_error",
            Message:    "An internal error occurred",
            Internal:   err,
        })
        return
    }

    logrus.WithFields(logrus.Fields{
        "request_id": c.GetString("request_id"),
        "user_id":    user.ID,
        "count":      len(keys),
    }).Info("API keys retrieved")

    c.JSON(200, keys)
}
```

**TypeScript Hook 示例：**
```typescript
export function useAPIKeys() {
  const [data, setData] = useState<APIKey[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<APIError | null>(null);

  const fetchKeys = async () => {
    setLoading(true);
    setError(null);

    try {
      const response = await apiKeys.list();
      setData(response.data);
    } catch (err) {
      setError(err as APIError);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchKeys();
  }, []);

  return { data, loading, error, refetch: fetchKeys };
}
```

#### ❌ Anti-Patterns

**错误的数据库命名：**
```sql
❌ CREATE TABLE User (...)              -- 应该复数 + 小写
❌ CREATE TABLE apiKeys (...)           -- 应该 snake_case
❌ CREATE INDEX users_wallet_index      -- 应该 idx_ 前缀
❌ status ENUM('Active', 'Revoked')     -- 应该小写
```

**错误的 Go 代码：**
```go
❌ func (handler *Handler) GetKeys(c *gin.Context) {  -- 应该短缩写
❌     c.JSON(500, gin.H{"error": err.Error()})      -- 暴露内部错误
❌     log.Println("Error:", err)                    -- 应该结构化
❌     return keys, nil                               -- 应该 c.JSON()
   }
```

**错误的 TypeScript 代码：**
```typescript
❌ function api_key_list() { ... }      -- 应该 PascalCase
❌ interface IAPIKeyProps { ... }       -- 不使用 I 前缀
❌ const ApiBaseUrl = "...";            -- 常量应全大写
❌ let user_id = 123;                   -- 应该 camelCase
```

**错误的 API 响应：**
```json
❌ {
     "data": { "id": 1, ... },        -- 不包装
     "success": true                  -- 不需要 success
   }

❌ {
     "error": "Invalid API key"       -- 应该是对象
   }

❌ {
     "created_at": 1704067200         -- 应该 ISO 字符串
   }
```

---

### Summary

**定义的模式总计：**
- ✅ 7 个主要类别
- ✅ 30+ 具体规则
- ✅ 50+ 代码示例
- ✅ 20+ Anti-Pattern 示例

**关键冲突点已解决：**
- 数据库命名统一（snake_case, 复数表名）
- API 命名统一（复数资源，版本前缀）
- Go 代码遵循标准（PascalCase 导出，camelCase 未导出）
- TypeScript 命名一致（PascalCase 组件，camelCase 函数）
- JSON 字段自动转换（snake_case ↔ camelCase）
- 错误格式统一（OpenAI 标准）
- 日志结构化（request_id 全链路）

**AI Agents 实现一致性保证：**

通过这些明确的模式和示例，任何 AI agent 在实现功能时都能：
1. 查阅相应类别的命名规则
2. 参考 Good Examples 编写代码
3. 避免 Anti-Patterns 中的错误
4. 确保与其他 agents 的代码兼容

## 项目结构与架构边界

### 完整项目目录结构

```
0g-router/
├── README.md
├── LICENSE
├── .gitignore
├── docker-compose.yml
├── Makefile
│
├── api/                                    # Go 后端服务
│   ├── go.mod
│   ├── go.sum
│   ├── main.go                             # 应用入口
│   ├── Dockerfile
│   ├── .env.example
│   │
│   ├── cmd/
│   │   ├── server/                         # HTTP 服务器启动
│   │   │   └── main.go
│   │   ├── migrate/                        # 数据库迁移工具
│   │   │   └── main.go
│   │   └── worker/                         # 后台任务 worker
│   │       └── main.go
│   │
│   ├── internal/
│   │   ├── handler/                        # HTTP 层 (Gin Handler)
│   │   │   ├── handler.go                  # Handler 结构体 + 依赖注入
│   │   │   ├── auth.go                     # POST /auth/wallet-challenge, /auth/verify-wallet
│   │   │   ├── apikey.go                   # POST /api/v1/api-keys, GET /api/v1/api-keys
│   │   │   ├── chat.go                     # POST /v1/chat/completions (OpenAI 兼容)
│   │   │   ├── completion.go               # POST /v1/completions
│   │   │   ├── embedding.go                # POST /v1/embeddings
│   │   │   ├── model.go                    # GET /v1/models
│   │   │   ├── credit.go                   # GET /api/v1/credit, POST /api/v1/credit/recharge
│   │   │   ├── subaccount.go               # GET /api/v1/sub-accounts, POST /api/v1/sub-accounts/recharge
│   │   │   ├── trace.go                    # GET /api/v1/traces
│   │   │   ├── provider.go                 # GET /api/v1/providers (Dashboard 查询可用 Provider)
│   │   │   └── health.go                   # GET /health, GET /metrics
│   │   │
│   │   ├── ctrl/                           # 业务逻辑层 (Controller)
│   │   │   ├── auth.go                     # EIP-712 签名验证 + API Key 生成
│   │   │   ├── apikey.go                   # API Key CRUD + Redis 缓存失效
│   │   │   ├── router.go                   # 路由决策 + Round Robin 负载均衡
│   │   │   ├── provider.go                 # Provider 注册表管理 (in-memory + RWMutex)
│   │   │   ├── health_checker.go           # 健康检查逻辑 (sliding window + Redis 存储)
│   │   │   ├── credit.go                   # Credit 预扣 + 确认/回滚
│   │   │   ├── subaccount.go               # Sub-Account 充值幂等性 + 链上支付
│   │   │   ├── trace.go                    # Trace 查询逻辑
│   │   │   └── reconciliation.go           # 每日对账服务
│   │   │
│   │   ├── proxy/                          # 代理层 (转发请求到 Provider)
│   │   │   ├── proxy.go                    # HTTP 客户端 + 连接池复用
│   │   │   ├── stream.go                   # SSE 流式响应处理
│   │   │   └── failover.go                 # 失败重试逻辑 (最多 3 次, 5s 超时)
│   │   │
│   │   ├── middleware/                     # Gin 中间件
│   │   │   ├── auth.go                     # API Key 验证 (Redis 缓存, TTL 5min)
│   │   │   ├── error.go                    # 统一错误处理 (AppError → OpenAI 格式)
│   │   │   ├── trace.go                    # 生成 request_id + X-0G-Trace-ID header
│   │   │   ├── cors.go                     # CORS 配置
│   │   │   ├── rate_limit.go               # 速率限制 (Redis 令牌桶)
│   │   │   └── recovery.go                 # Panic 恢复
│   │   │
│   │   ├── model/                          # GORM 数据模型
│   │   │   ├── user.go                     # users 表
│   │   │   ├── credit_account.go           # credit_accounts 表
│   │   │   ├── credit_transaction.go       # credit_transactions 表
│   │   │   ├── user_recharge_record.go     # user_recharge_records 表
│   │   │   ├── api_key.go                  # api_keys 表
│   │   │   ├── provider.go                 # providers 表
│   │   │   ├── provider_model.go           # provider_models 表
│   │   │   ├── trace.go                    # traces 表
│   │   │   ├── provider_sub_account.go     # provider_sub_accounts 表
│   │   │   ├── sub_account_recharge.go     # sub_account_recharges 表
│   │   │   └── sub_account_payment.go      # sub_account_payments 表
│   │   │
│   │   ├── repository/                     # 数据访问层 (Repository 模式)
│   │   │   ├── user_repo.go
│   │   │   ├── credit_repo.go              # Credit 原子操作 (SELECT FOR UPDATE)
│   │   │   ├── apikey_repo.go
│   │   │   ├── trace_repo.go
│   │   │   ├── provider_repo.go
│   │   │   └── subaccount_repo.go
│   │   │
│   │   ├── service/                        # 独立服务 (异步任务, 后台任务)
│   │   │   ├── trace_async.go              # 异步 Trace 写入 (channel buffer + goroutine)
│   │   │   ├── redis_health.go             # Redis 健康状态读写
│   │   │   ├── blockchain.go               # go-ethereum 客户端 + 事件监听
│   │   │   ├── reconciliation_cron.go      # Cron job: 每日 2 AM 对账
│   │   │   └── provider_sync.go            # Provider 注册表初始化 (从 DB 加载)
│   │   │
│   │   ├── dto/                            # 数据传输对象 (Request/Response)
│   │   │   ├── auth_dto.go
│   │   │   ├── apikey_dto.go
│   │   │   ├── openai_dto.go               # OpenAI 标准格式 (ChatCompletionRequest/Response)
│   │   │   ├── credit_dto.go
│   │   │   ├── subaccount_dto.go
│   │   │   ├── trace_dto.go
│   │   │   └── error_dto.go                # OpenAI 错误格式
│   │   │
│   │   └── config/                         # 配置管理 (Viper)
│   │       ├── config.go                   # 配置结构体
│   │       └── load.go                     # 从环境变量/配置文件加载
│   │
│   ├── pkg/                                # 可复用的公共包
│   │   ├── logger/                         # Logrus 封装
│   │   │   ├── logger.go
│   │   │   └── middleware.go               # Gin 日志中间件
│   │   ├── metrics/                        # Prometheus 指标
│   │   │   ├── metrics.go
│   │   │   └── middleware.go               # Gin 指标中间件
│   │   ├── redis/                          # Redis 客户端封装
│   │   │   ├── client.go
│   │   │   └── lock.go                     # 分布式锁实现
│   │   ├── database/                       # GORM 数据库连接
│   │   │   ├── mysql.go
│   │   │   └── connection_pool.go
│   │   ├── crypto/                         # EIP-712 签名验证
│   │   │   ├── eip712.go
│   │   │   └── wallet.go
│   │   ├── errors/                         # 自定义错误类型
│   │   │   └── app_error.go                # AppError 结构体
│   │   └── utils/                          # 工具函数
│   │       ├── string.go
│   │       ├── time.go
│   │       └── random.go                   # 生成随机 API Key
│   │
│   ├── migrations/                         # 数据库迁移文件 (SQL)
│   │   ├── 001_create_users.up.sql
│   │   ├── 001_create_users.down.sql
│   │   ├── 002_create_credit_accounts.up.sql
│   │   ├── 002_create_credit_accounts.down.sql
│   │   ├── 003_create_api_keys.up.sql
│   │   ├── 003_create_api_keys.down.sql
│   │   ├── 004_create_providers.up.sql
│   │   ├── 004_create_providers.down.sql
│   │   ├── 005_create_traces.up.sql
│   │   ├── 005_create_traces.down.sql
│   │   ├── 006_create_sub_accounts.up.sql
│   │   └── 006_create_sub_accounts.down.sql
│   │
│   ├── tests/                              # 测试文件
│   │   ├── unit/                           # 单元测试
│   │   │   ├── ctrl/
│   │   │   │   ├── auth_test.go
│   │   │   │   ├── router_test.go
│   │   │   │   └── credit_test.go
│   │   │   └── service/
│   │   │       └── trace_async_test.go
│   │   ├── integration/                    # 集成测试
│   │   │   ├── api/
│   │   │   │   ├── auth_test.go
│   │   │   │   └── chat_test.go
│   │   │   └── repository/
│   │   │       └── credit_repo_test.go
│   │   ├── e2e/                            # 端到端测试
│   │   │   ├── chat_flow_test.go
│   │   │   └── credit_flow_test.go
│   │   ├── mocks/                          # Mock 对象 (gomock 生成)
│   │   │   ├── mock_repository.go
│   │   │   └── mock_service.go
│   │   └── fixtures/                       # 测试数据
│   │       ├── users.json
│   │       └── providers.json
│   │
│   └── scripts/                            # 运维脚本
│       ├── init_db.sh
│       ├── run_migration.sh
│       └── deploy.sh
│
├── dashboard/                              # Next.js 14 前端
│   ├── package.json
│   ├── next.config.js
│   ├── tsconfig.json
│   ├── tailwind.config.ts
│   ├── postcss.config.js
│   ├── .env.local.example
│   ├── .eslintrc.json
│   ├── .prettierrc
│   ├── Dockerfile
│   │
│   ├── src/
│   │   ├── app/                            # App Router 结构
│   │   │   ├── globals.css
│   │   │   ├── layout.tsx                  # 根布局 (RainbowKit Provider)
│   │   │   ├── page.tsx                    # 首页
│   │   │   │
│   │   │   ├── auth/                       # 认证页面
│   │   │   │   ├── connect/
│   │   │   │   │   └── page.tsx            # 连接钱包页面
│   │   │   │   └── verify/
│   │   │   │       └── page.tsx            # 签名验证页面
│   │   │   │
│   │   │   ├── dashboard/                  # Dashboard 主页面 (需要认证)
│   │   │   │   ├── layout.tsx              # Dashboard 布局 (侧边栏 + 顶栏)
│   │   │   │   ├── page.tsx                # Dashboard 首页 (概览)
│   │   │   │   │
│   │   │   │   ├── credit/                 # Credit 管理
│   │   │   │   │   ├── page.tsx            # Credit 余额 + 充值表单
│   │   │   │   │   └── history/
│   │   │   │   │       └── page.tsx        # 充值历史
│   │   │   │   │
│   │   │   │   ├── api-keys/               # API Key 管理
│   │   │   │   │   ├── page.tsx            # API Key 列表 + 创建
│   │   │   │   │   └── [id]/
│   │   │   │   │       └── page.tsx        # API Key 详情 + 撤销
│   │   │   │   │
│   │   │   │   ├── usage/                  # 使用统计
│   │   │   │   │   ├── page.tsx            # 请求量图表 + Trace 列表
│   │   │   │   │   └── [traceId]/
│   │   │   │   │       └── page.tsx        # Trace 详情
│   │   │   │   │
│   │   │   │   └── settings/               # 用户设置
│   │   │   │       └── page.tsx
│   │   │   │
│   │   │   └── api/                        # Next.js API Routes (非必需, 可直接调用后端)
│   │   │       └── hello/
│   │   │           └── route.ts
│   │   │
│   │   ├── components/                     # React 组件
│   │   │   ├── ui/                         # 基础 UI 组件 (按钮, 输入框, 卡片)
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Input.tsx
│   │   │   │   ├── Card.tsx
│   │   │   │   ├── Table.tsx
│   │   │   │   ├── Modal.tsx
│   │   │   │   ├── Spinner.tsx
│   │   │   │   └── Toast.tsx
│   │   │   │
│   │   │   ├── layout/                     # 布局组件
│   │   │   │   ├── Navbar.tsx              # 顶部导航栏 + ConnectButton
│   │   │   │   ├── Sidebar.tsx             # Dashboard 侧边栏
│   │   │   │   └── Footer.tsx
│   │   │   │
│   │   │   ├── auth/                       # 认证相关组件
│   │   │   │   ├── ConnectWallet.tsx       # RainbowKit 钱包连接
│   │   │   │   ├── SignMessage.tsx         # EIP-712 签名请求
│   │   │   │   └── ProtectedRoute.tsx      # 路由守卫 (检查 API Key)
│   │   │   │
│   │   │   ├── credit/                     # Credit 相关组件
│   │   │   │   ├── CreditBalance.tsx       # 余额显示卡片
│   │   │   │   ├── RechargeForm.tsx        # 充值表单 (输入金额)
│   │   │   │   └── RechargeHistory.tsx     # 充值历史表格
│   │   │   │
│   │   │   ├── apikey/                     # API Key 相关组件
│   │   │   │   ├── APIKeyList.tsx          # API Key 列表表格
│   │   │   │   ├── CreateAPIKeyModal.tsx   # 创建 API Key 弹窗
│   │   │   │   └── APIKeyDetail.tsx        # API Key 详情 + 撤销按钮
│   │   │   │
│   │   │   ├── usage/                      # 使用统计组件
│   │   │   │   ├── UsageChart.tsx          # 请求量折线图 (recharts)
│   │   │   │   ├── TraceTable.tsx          # Trace 列表表格
│   │   │   │   └── TraceDetail.tsx         # Trace 详情展示
│   │   │   │
│   │   │   └── common/                     # 通用组件
│   │   │       ├── ErrorBoundary.tsx       # React Error Boundary
│   │   │       └── LoadingState.tsx        # 通用 loading 状态
│   │   │
│   │   ├── lib/                            # 工具库
│   │   │   ├── api.ts                      # Axios 实例 + 拦截器
│   │   │   ├── wagmi.ts                    # wagmi 配置 + chains
│   │   │   ├── eip712.ts                   # EIP-712 签名生成
│   │   │   └── utils.ts                    # 通用工具函数
│   │   │
│   │   ├── hooks/                          # 自定义 React Hooks
│   │   │   ├── useAuth.ts                  # 认证状态管理 (localStorage API Key)
│   │   │   ├── useCredit.ts                # Credit 余额查询
│   │   │   ├── useAPIKeys.ts               # API Key 列表查询
│   │   │   ├── useUsage.ts                 # 使用统计查询
│   │   │   └── useToast.ts                 # Toast 通知 hook
│   │   │
│   │   ├── types/                          # TypeScript 类型定义
│   │   │   ├── api.ts                      # API 响应类型 (camelCase)
│   │   │   ├── user.ts
│   │   │   ├── credit.ts
│   │   │   ├── apiKey.ts
│   │   │   ├── trace.ts
│   │   │   └── error.ts                    # APIError 接口
│   │   │
│   │   └── middleware.ts                   # Next.js 中间件 (认证检查)
│   │
│   ├── public/                             # 静态资源
│   │   ├── logo.svg
│   │   ├── favicon.ico
│   │   └── images/
│   │
│   └── tests/                              # 前端测试
│       ├── unit/                           # 组件单元测试 (Jest + React Testing Library)
│       │   ├── components/
│       │   │   └── ConnectWallet.test.tsx
│       │   └── hooks/
│       │       └── useAuth.test.ts
│       └── e2e/                            # E2E 测试 (Playwright)
│           ├── auth.spec.ts
│           ├── credit.spec.ts
│           └── apikey.spec.ts
│
├── docs/                                   # 项目文档
│   ├── api/                                # API 文档
│   │   ├── openai-compatibility.md         # OpenAI 兼容性说明
│   │   ├── dashboard-api.md                # Dashboard API 文档
│   │   └── authentication.md               # 认证流程文档
│   ├── architecture/                       # 架构文档
│   │   ├── overview.md
│   │   ├── data-flow.md
│   │   └── deployment.md
│   └── development/                        # 开发文档
│       ├── setup.md
│       ├── testing.md
│       └── contributing.md
│
└── .github/                                # GitHub Actions CI/CD
    └── workflows/
        ├── backend-ci.yml                  # 后端 CI (go test + golangci-lint)
        ├── frontend-ci.yml                 # 前端 CI (npm test + eslint)
        ├── deploy-staging.yml              # 部署到 Staging 环境
        └── deploy-production.yml           # 部署到 Production 环境
```

### 架构边界定义

#### API 边界

**OpenAI 兼容端点 (对外暴露, 无包装):**

```
POST   /v1/chat/completions          # ChatGPT 对话补全
POST   /v1/completions               # 文本补全
POST   /v1/embeddings                # 文本嵌入
GET    /v1/models                    # 模型列表
```

**认证方式**: `Authorization: Bearer <api-key>` header  
**响应格式**: 100% OpenAI 标准, 透明转发 Provider 响应  
**自定义 Headers**: `X-0G-Trace-ID`, `X-0G-Provider` (追踪信息)

**Dashboard API 端点 (对内, 无包装):**

```
POST   /auth/wallet-challenge        # 生成钱包签名挑战
POST   /auth/verify-wallet           # 验证签名 + 生成 API Key
GET    /api/v1/api-keys              # 查询用户的 API Keys
POST   /api/v1/api-keys              # 创建新 API Key
DELETE /api/v1/api-keys/:id          # 撤销 API Key
GET    /api/v1/credit                # 查询 Credit 余额
POST   /api/v1/credit/recharge       # 创建充值记录
GET    /api/v1/credit/history        # 充值历史
GET    /api/v1/sub-accounts          # 查询 Sub-Account 列表 (仅管理员)
POST   /api/v1/sub-accounts/recharge # Sub-Account 充值 (仅 Router 内部)
GET    /api/v1/traces                # 查询 Trace 历史
GET    /api/v1/traces/:id            # Trace 详情
GET    /api/v1/providers             # 查询可用 Provider 列表
GET    /health                       # 健康检查
GET    /metrics                      # Prometheus 指标
```

**认证方式**: Dashboard API 需要 `Authorization: Bearer <api-key>` header  
**响应格式**: 直接返回数据对象, 错误使用 OpenAI 标准格式  
**JSON 字段**: 后端 snake_case, 前端 Axios 拦截器转换为 camelCase

#### 组件边界

**后端三层架构边界:**

```
HTTP 请求 
  ↓
Handler (api/internal/handler/*.go)
  - 解析请求 (Bind JSON)
  - 参数验证
  - 调用 Ctrl 层
  - 返回响应
  ↓
Ctrl (api/internal/ctrl/*.go)
  - 业务逻辑实现
  - 事务管理
  - 调用 Repository/Service
  - 调用 Proxy 层
  ↓
Proxy (api/internal/proxy/*.go)
  - HTTP 转发到 Provider
  - 连接池管理
  - 失败重试
  ↓
Provider 外部服务
```

**Repository 与 Service 边界:**

- **Repository**: 封装数据库访问, 返回 Model 对象
- **Service**: 独立后台任务 (异步写入, Cron job, 区块链监听), 不依赖 HTTP 请求

**前端组件通信边界:**

```
Page Component (app/**/page.tsx)
  - 使用 custom hooks 获取数据
  - 渲染 UI 组件
  - 处理用户交互
  ↓
Custom Hooks (hooks/*.ts)
  - 封装 API 调用
  - 管理 {data, loading, error} 状态
  - 使用 lib/api.ts
  ↓
API Client (lib/api.ts)
  - Axios 实例
  - 请求/响应拦截器
  - snake_case ↔ camelCase 转换
  ↓
后端 API
```

#### 服务边界

**内部服务通信:**

- **Provider 注册表**: `ctrl/provider.go` 维护 in-memory 缓存, 使用 `sync.RWMutex` 并发控制
- **健康检查服务**: `ctrl/health_checker.go` 写入健康状态到 Redis, `ctrl/router.go` 读取健康状态
- **异步 Trace 写入**: `service/trace_async.go` 通过 channel 接收 Trace 数据, 批量写入 MySQL
- **Cron 对账服务**: `service/reconciliation_cron.go` 每日 2 AM 运行, 独立 goroutine

**外部服务集成:**

- **区块链节点**: `service/blockchain.go` 使用 go-ethereum 客户端, 监听 Sub-Account 充值事件
- **Redis**: `pkg/redis/client.go` 封装 Redis 操作, 所有需要 Redis 的模块通过它访问
- **Provider 服务**: `proxy/proxy.go` 通过 HTTP 调用 Provider OpenAI 兼容端点

#### 数据边界

**数据库访问模式:**

- **读操作**: Repository 直接读取, 使用 GORM 查询
- **写操作**: Repository 使用事务 (Transaction), 确保原子性
- **Credit 原子扣款**: `credit_repo.go` 使用 `SELECT FOR UPDATE` 行锁

**缓存策略:**

- **API Key 验证**: Redis 缓存, key = `apikey:<key>`, TTL 5 分钟
- **Provider 健康状态**: Redis 存储, key = `provider:health:<address>`, TTL 5 分钟
- **Provider 注册表**: In-memory 缓存, 应用启动时从 DB 加载, RWMutex 保护

**数据流动路径:**

```
用户请求 → Middleware (API Key Redis 缓存验证) 
        → Handler → Ctrl (路由决策, 读取 Provider 健康状态 Redis)
        → Proxy (转发到 Provider)
        → Ctrl (Credit 预扣, MySQL 事务)
        → Ctrl (异步写入 Trace, channel buffer)
        → 返回响应
```

### 功能需求到项目结构的映射

#### FR-1: 用户认证 (钱包签名)

**前端实现位置:**
- 组件: `dashboard/src/components/auth/ConnectWallet.tsx`, `SignMessage.tsx`
- 页面: `dashboard/src/app/auth/connect/page.tsx`, `verify/page.tsx`
- Hook: `dashboard/src/hooks/useAuth.ts`
- 工具: `dashboard/src/lib/eip712.ts`, `dashboard/src/lib/wagmi.ts`

**后端实现位置:**
- Handler: `api/internal/handler/auth.go` (`WalletChallenge`, `VerifyWallet`)
- Ctrl: `api/internal/ctrl/auth.go` (EIP-712 签名验证)
- Repository: `api/internal/repository/user_repo.go`, `apikey_repo.go`
- 数据模型: `api/internal/model/user.go`, `api_key.go`
- 工具包: `api/pkg/crypto/eip712.go`, `wallet.go`
- 数据库迁移: `api/migrations/001_create_users.up.sql`, `003_create_api_keys.up.sql`

**测试位置:**
- 后端集成测试: `api/tests/integration/api/auth_test.go`
- 前端 E2E 测试: `dashboard/tests/e2e/auth.spec.ts`

#### FR-2: 请求路由与负载均衡

**后端实现位置:**
- Handler: `api/internal/handler/chat.go`, `completion.go`, `embedding.go`
- Ctrl: 
  - `api/internal/ctrl/router.go` (Round Robin 负载均衡)
  - `api/internal/ctrl/provider.go` (Provider 注册表管理)
  - `api/internal/ctrl/health_checker.go` (健康检查逻辑)
- Proxy: 
  - `api/internal/proxy/proxy.go` (HTTP 转发)
  - `api/internal/proxy/failover.go` (失败重试, 最多 3 次)
- Service:
  - `api/internal/service/redis_health.go` (Redis 健康状态读写)
  - `api/internal/service/provider_sync.go` (从 DB 加载 Provider 注册表)
- 数据模型: `api/internal/model/provider.go`, `provider_model.go`
- 数据库迁移: `api/migrations/004_create_providers.up.sql`

**测试位置:**
- 单元测试: `api/tests/unit/ctrl/router_test.go`
- E2E 测试: `api/tests/e2e/chat_flow_test.go`

#### FR-3: Credit 管理 (预扣 + 确认/回滚)

**前端实现位置:**
- 组件: `dashboard/src/components/credit/CreditBalance.tsx`, `RechargeForm.tsx`, `RechargeHistory.tsx`
- 页面: `dashboard/src/app/dashboard/credit/page.tsx`, `history/page.tsx`
- Hook: `dashboard/src/hooks/useCredit.ts`
- 类型: `dashboard/src/types/credit.ts`

**后端实现位置:**
- Handler: `api/internal/handler/credit.go`
- Ctrl: `api/internal/ctrl/credit.go` (预扣, 确认, 回滚逻辑)
- Repository: `api/internal/repository/credit_repo.go` (事务 + SELECT FOR UPDATE 行锁)
- 数据模型: 
  - `api/internal/model/credit_account.go`
  - `api/internal/model/credit_transaction.go`
  - `api/internal/model/user_recharge_record.go`
- DTO: `api/internal/dto/credit_dto.go`
- 数据库迁移: `api/migrations/002_create_credit_accounts.up.sql`

**测试位置:**
- 单元测试: `api/tests/unit/ctrl/credit_test.go`
- 集成测试: `api/tests/integration/repository/credit_repo_test.go`
- E2E 测试: `api/tests/e2e/credit_flow_test.go`

#### FR-4: Sub-Account 管理 (Router 内部链上支付)

**后端实现位置:**
- Handler: `api/internal/handler/subaccount.go` (仅管理员访问)
- Ctrl: `api/internal/ctrl/subaccount.go` (充值幂等性, 链上支付逻辑)
- Service: `api/internal/service/blockchain.go` (go-ethereum 客户端, 事件监听)
- Repository: `api/internal/repository/subaccount_repo.go`
- 数据模型:
  - `api/internal/model/provider_sub_account.go`
  - `api/internal/model/sub_account_recharge.go`
  - `api/internal/model/sub_account_payment.go`
- DTO: `api/internal/dto/subaccount_dto.go`
- 工具包: `api/pkg/crypto/wallet.go` (签名验证)
- 数据库迁移: `api/migrations/006_create_sub_accounts.up.sql`

**测试位置:**
- 单元测试: `api/tests/unit/service/blockchain_test.go`

#### FR-5: Trace 记录与查询

**前端实现位置:**
- 组件: `dashboard/src/components/usage/UsageChart.tsx`, `TraceTable.tsx`, `TraceDetail.tsx`
- 页面: `dashboard/src/app/dashboard/usage/page.tsx`, `[traceId]/page.tsx`
- Hook: `dashboard/src/hooks/useUsage.ts`
- 类型: `dashboard/src/types/trace.ts`

**后端实现位置:**
- Handler: `api/internal/handler/trace.go`
- Ctrl: `api/internal/ctrl/trace.go` (查询逻辑)
- Service: `api/internal/service/trace_async.go` (异步写入, channel buffer + goroutine)
- Repository: `api/internal/repository/trace_repo.go`
- Middleware: `api/internal/middleware/trace.go` (生成 request_id + X-0G-Trace-ID header)
- 数据模型: `api/internal/model/trace.go`
- DTO: `api/internal/dto/trace_dto.go`
- 数据库迁移: `api/migrations/005_create_traces.up.sql`

**测试位置:**
- 单元测试: `api/tests/unit/service/trace_async_test.go`

#### FR-6: Dashboard (API Key 管理 + 使用统计)

**前端实现位置:**
- 页面: `dashboard/src/app/dashboard/**`
- 组件:
  - API Key: `dashboard/src/components/apikey/**`
  - 使用统计: `dashboard/src/components/usage/**`
  - 布局: `dashboard/src/components/layout/**`
- Hooks: `dashboard/src/hooks/useAPIKeys.ts`, `useUsage.ts`
- 类型: `dashboard/src/types/apiKey.ts`

**后端实现位置:**
- Handler: `api/internal/handler/apikey.go`, `trace.go`, `provider.go`
- Ctrl: `api/internal/ctrl/apikey.go` (CRUD + Redis 缓存失效)
- Repository: `api/internal/repository/apikey_repo.go`

**测试位置:**
- 前端 E2E 测试: `dashboard/tests/e2e/apikey.spec.ts`, `credit.spec.ts`

### 跨功能关注点映射

#### 错误处理

**后端实现:**
- 中间件: `api/internal/middleware/error.go` (统一错误拦截)
- 错误类型: `api/pkg/errors/app_error.go` (AppError 结构体)
- DTO: `api/internal/dto/error_dto.go` (OpenAI 标准错误格式)

**前端实现:**
- Error Boundary: `dashboard/src/components/common/ErrorBoundary.tsx`
- Axios 拦截器: `dashboard/src/lib/api.ts` (响应错误处理)
- 类型定义: `dashboard/src/types/error.ts`

#### 日志记录

**后端实现:**
- 日志封装: `api/pkg/logger/logger.go` (Logrus 配置)
- Gin 中间件: `api/pkg/logger/middleware.go` (请求日志)
- 日志格式: 所有日志包含 `request_id` 字段, JSON 格式输出

#### 监控指标

**后端实现:**
- 指标定义: `api/pkg/metrics/metrics.go` (Prometheus 指标)
- Gin 中间件: `api/pkg/metrics/middleware.go` (HTTP 请求指标)
- 暴露端点: `api/internal/handler/health.go` (GET /metrics)

**监控指标类型:**
- HTTP 请求计数 (按端点, 状态码)
- 请求延迟直方图 (p50, p95, p99)
- Credit 扣费总额计数器
- Provider 健康状态 Gauge

#### 认证与授权

**后端实现:**
- 中间件: `api/internal/middleware/auth.go` (API Key Redis 缓存验证)
- 中间件: `api/internal/middleware/cors.go` (CORS 配置)
- 中间件: `api/internal/middleware/rate_limit.go` (速率限制, Redis 令牌桶)

**前端实现:**
- Next.js 中间件: `dashboard/src/middleware.ts` (路由守卫, 检查认证状态)
- 路由守卫组件: `dashboard/src/components/auth/ProtectedRoute.tsx`
- 认证状态管理: `dashboard/src/hooks/useAuth.ts` (localStorage 存储 API Key)

### 集成点定义

#### 内部通信模式

**Handler ↔ Ctrl 通信:**
- Handler 调用 Ctrl 方法, 传递 DTO 对象
- Ctrl 返回 DTO 或 error
- 示例: `handler.ChatCompletion()` → `ctrl.Router.SelectProvider()` + `ctrl.Credit.PreDeduct()`

**Ctrl ↔ Repository 通信:**
- Ctrl 调用 Repository 方法, 传递查询参数或 Model 对象
- Repository 返回 Model 对象或 error
- 示例: `ctrl.Credit.PreDeduct()` → `repo.Credit.DeductWithLock(userID, amount)`

**Ctrl ↔ Proxy 通信:**
- Ctrl 调用 Proxy 方法, 传递 Provider 信息 + 请求体
- Proxy 返回响应体或 error (触发 failover 重试逻辑)
- 示例: `ctrl.Router.Forward()` → `proxy.ForwardToProvider(provider, req)`

**Ctrl ↔ Service 通信:**
- Service 独立运行, 通过 channel 或 Cron 定时器触发
- 示例: `ctrl.Trace.RecordAsync()` → `service.TraceAsync.WriteChannel <- trace`

**Frontend ↔ Backend 通信:**
- 前端通过 `lib/api.ts` Axios 实例调用后端 API
- Axios 请求拦截器: 添加 `Authorization` header
- Axios 响应拦截器: 错误处理 + snake_case ↔ camelCase 字段转换

#### 外部集成点

**区块链节点集成:**
- 实现模块: `api/internal/service/blockchain.go`
- 客户端: go-ethereum (ethclient)
- 监听事件: Sub-Account 充值事件 (RechargeEvent)
- 调用合约: 查询 Sub-Account 余额, 执行链上支付

**Redis 集成:**
- 实现模块: `api/pkg/redis/client.go`
- 使用场景:
  - API Key 验证缓存 (key: `apikey:<key>`, TTL: 5min)
  - Provider 健康状态存储 (key: `provider:health:<address>`, TTL: 5min)
  - 分布式锁 (Sub-Account 充值幂等性)
  - 速率限制 (令牌桶算法)
- 操作类型: GET, SET, DEL, SETEX, SETNX (分布式锁)

**Provider 服务集成:**
- 实现模块: `api/internal/proxy/proxy.go`
- 通信协议: HTTP/HTTPS
- 请求格式: OpenAI 标准 API 格式
- 超时配置: 5s 连接超时, 最多重试 3 次
- 连接池: 复用 HTTP 连接, 目标复用率 > 80%

**Prometheus 集成:**
- 实现模块: `api/pkg/metrics/metrics.go`
- 暴露端点: `GET /metrics`
- 指标类型:
  - Counter: HTTP 请求计数, Credit 扣费总额
  - Histogram: 请求延迟分布
  - Gauge: Provider 健康状态, 当前在线用户数

#### 完整数据流示例

**OpenAI 请求完整数据流:**

```
1. 用户发送: POST /v1/chat/completions
   Headers: Authorization: Bearer <api-key>
   Body: {"model": "gpt-3.5-turbo", "messages": [...]}

2. Middleware: auth.go 验证 API Key
   → Redis 查询: GET apikey:<key>
   → 缓存命中: 直接通过
   → 缓存未命中: MySQL 查询 + Redis 缓存 (TTL 5min)

3. Middleware: trace.go 生成追踪信息
   → 生成 request_id (UUID)
   → 注入到 Gin Context

4. Handler: chat.go 解析请求
   → Bind JSON 到 ChatCompletionRequest DTO
   → 参数验证

5. Ctrl: router.go 选择 Provider
   → 读取 Provider 注册表 (in-memory, RWMutex.RLock)
   → 读取健康状态 (Redis: GET provider:health:<address>)
   → Round Robin 算法选择健康的 Provider

6. Ctrl: credit.go 预扣 Credit
   → MySQL 事务开始
   → SELECT FOR UPDATE credit_accounts WHERE user_id = ?
   → 检查余额 >= 预估费用
   → UPDATE balance = balance - amount, locked_balance = locked_balance + amount
   → INSERT credit_transactions (status='pending')
   → 事务提交

7. Proxy: proxy.go 转发请求
   → HTTP POST 到 Provider 端点 (连接池复用)
   → 5s 连接超时
   → 如果失败 → failover.go 重试逻辑 (最多 3 次)

8. Proxy: stream.go 处理流式响应 (如果 stream=true)
   → 读取 SSE 事件流
   → 检测客户端断开 (Context.Done())
   → 流式转发到用户

9. Ctrl: credit.go 确认扣款
   → 计算实际费用 (基于 Provider 返回的 tokens)
   → MySQL 事务开始
   → UPDATE credit_accounts: locked_balance减少, 如果实际费用 < 预扣金额则退回差额
   → UPDATE credit_transactions: status='confirmed', actual_amount=?
   → 事务提交

10. Ctrl: trace.go 异步写入 Trace
    → 构造 Trace 对象 (request_id, provider, model, tokens, latency, TEE签名)
    → service.TraceAsync.WriteChannel <- trace (非阻塞, channel buffer 1000)

11. Handler: chat.go 返回响应
    → 直接返回 Provider 响应 (100% OpenAI 兼容)
    → 添加自定义 Headers:
       - X-0G-Trace-ID: <request_id>
       - X-0G-Provider: <provider_address>

12. Service: trace_async.go 后台写入 (独立 goroutine)
    → 从 channel 读取 Trace 批次 (每 100 条或每 1s)
    → 批量 INSERT traces 表 (MySQL)
```

**Dashboard 充值完整数据流:**

```
1. 用户在前端填写充值金额
   → Component: RechargeForm.tsx
   → 表单验证 (金额 > 0)

2. 前端调用充值 API
   → Hook: useCredit.ts
   → API 调用: POST /api/v1/credit/recharge
   → Body: {amount: 100}

3. Axios 请求拦截器
   → 添加 Authorization header: Bearer <api-key>
   → camelCase → snake_case 字段转换

4. 后端接收请求
   → Middleware: auth.go 验证 API Key (Redis 缓存)
   → Handler: credit.go 解析请求

5. Ctrl: credit.go 创建充值记录
   → 生成充值订单 ID
   → INSERT user_recharge_records (status='pending', amount, created_at)
   → 返回充值信息 (订单ID, 支付地址, 支付金额)

6. Axios 响应拦截器
   → snake_case → camelCase 字段转换
   → 返回给前端

7. 前端展示支付信息
   → Component: RechargeForm.tsx
   → 显示支付地址, 金额, 二维码

8. 用户完成链下支付
   → 银行转账 / 第三方支付平台

9. 管理员手动确认充值
   → 调用内部 API (需要管理员权限)
   → Ctrl: credit.go 处理确认
   → MySQL 事务:
      - UPDATE user_recharge_records: status='confirmed'
      - UPDATE credit_accounts: balance = balance + amount

10. 前端轮询充值状态
    → Hook: useCredit.ts 每 5s 查询一次
    → GET /api/v1/credit/history
    → 状态变为 'confirmed' 时显示成功提示
```

### 文件组织模式

#### 配置文件组织

**根目录配置:**
- `docker-compose.yml`: 本地开发环境 (MySQL 8.0 + Redis 7 + API + Dashboard)
- `Makefile`: 常用命令快捷方式
  - `make build`: 构建 Go 二进制
  - `make test`: 运行所有测试
  - `make migrate`: 执行数据库迁移
  - `make dev`: 启动开发环境
- `.gitignore`: 忽略规则 (`.env`, `node_modules/`, `dist/`, `bin/`, `*.log`)

**后端配置:**
- `api/.env.example`: 环境变量模板
  ```
  DB_HOST=localhost
  DB_PORT=3306
  DB_NAME=0g_router
  DB_USER=root
  DB_PASSWORD=
  REDIS_HOST=localhost
  REDIS_PORT=6379
  BLOCKCHAIN_RPC_URL=https://...
  JWT_SECRET=
  ```
- `api/go.mod`: Go 依赖管理 (go 1.24, gin v1.10.0, gorm v1.25.11)
- `api/Dockerfile`: 多阶段构建
  ```dockerfile
  FROM golang:1.24-alpine AS builder
  RUN go build -o /app/server cmd/server/main.go
  
  FROM alpine:latest
  COPY --from=builder /app/server /app/server
  CMD ["/app/server"]
  ```

**前端配置:**
- `dashboard/.env.local.example`: Next.js 环境变量
  ```
  NEXT_PUBLIC_API_URL=http://localhost:8080
  NEXT_PUBLIC_CHAIN_ID=1
  ```
- `dashboard/package.json`: npm 依赖 (next 14, react 18, wagmi 2.x)
- `dashboard/next.config.js`: Next.js 配置 (API proxy, 环境变量暴露)
- `dashboard/tailwind.config.ts`: Tailwind CSS 主题配置

#### 源码组织规则

**后端分层结构:**
- `cmd/`: 应用入口点 (server, migrate, worker), 每个子目录一个可执行文件
- `internal/`: 业务代码 (不可被外部导入)
  - `handler/`: HTTP 请求处理 (Gin handlers)
  - `ctrl/`: 业务逻辑 (无 HTTP 依赖)
  - `proxy/`: 外部服务代理
  - `middleware/`: Gin 中间件
  - `model/`: GORM 数据模型
  - `repository/`: 数据访问层
  - `service/`: 独立后台服务
  - `dto/`: 数据传输对象
  - `config/`: 配置加载
- `pkg/`: 可复用公共库 (可被外部导入)
  - 每个子包提供独立功能
  - 无业务逻辑依赖
- `migrations/`: SQL 迁移文件 (up/down 配对)

**前端 App Router 组织:**
- `app/`: Next.js 14 App Router (文件系统路由)
  - `layout.tsx`: 布局组件
  - `page.tsx`: 页面组件
  - 嵌套路由: `dashboard/credit/page.tsx` → `/dashboard/credit`
- `components/`: 可复用组件 (按功能分组)
  - `ui/`: 通用 UI 组件 (无业务逻辑)
  - `layout/`: 布局组件
  - 功能组件: `auth/`, `credit/`, `apikey/`, `usage/`
- `lib/`: 工具库 (api.ts, wagmi.ts, utils.ts)
- `hooks/`: 自定义 React Hooks (use 前缀)
- `types/`: TypeScript 类型定义 (按领域分组)

#### 测试组织规则

**后端测试结构:**
- `tests/unit/`: 单元测试
  - 测试单个函数/方法
  - 使用 Mock 对象 (gomock)
  - 文件命名: `*_test.go`
- `tests/integration/`: 集成测试
  - 测试多个模块协作
  - 需要真实数据库 (测试容器)
  - 文件命名: `*_test.go`
- `tests/e2e/`: 端到端测试
  - 测试完整业务流程
  - 模拟真实用户操作
  - 文件命名: `*_test.go`
- `tests/mocks/`: Mock 对象 (gomock 生成)
- `tests/fixtures/`: 测试数据 (JSON 格式)

**前端测试结构:**
- `tests/unit/`: 组件单元测试
  - Jest + React Testing Library
  - 文件命名: `*.test.tsx`
- `tests/e2e/`: E2E 测试
  - Playwright
  - 文件命名: `*.spec.ts`

**测试执行命令:**
```bash
# 后端
go test ./tests/unit/...           # 单元测试
go test ./tests/integration/...   # 集成测试
go test ./tests/e2e/...            # E2E 测试

# 前端
npm run test                       # 单元测试 (Jest)
npm run test:e2e                   # E2E 测试 (Playwright)
```

#### 资源组织规则

**静态资源:**
- `dashboard/public/`: 静态文件 (直接通过 `/` 路径访问)
  - `logo.svg`: 项目 Logo
  - `favicon.ico`: 网站图标
  - `images/`: 图片资源
- 生产环境: 静态资源上传到 CDN, Next.js 配置 `assetPrefix`

**文档资源:**
- `docs/api/`: API 文档 (Markdown 格式)
  - `openai-compatibility.md`: OpenAI 兼容性说明
  - `dashboard-api.md`: Dashboard API 参考
  - `authentication.md`: 认证流程文档
- `docs/architecture/`: 架构文档
  - `overview.md`: 架构概览
  - `data-flow.md`: 数据流图
  - `deployment.md`: 部署指南
- `docs/development/`: 开发文档
  - `setup.md`: 开发环境搭建
  - `testing.md`: 测试指南
  - `contributing.md`: 贡献指南

### 开发工作流集成

#### 开发服务器配置

**本地开发环境启动流程:**

```bash
# 1. 启动基础设施 (MySQL + Redis)
docker-compose up -d mysql redis

# 2. 等待数据库就绪
./api/scripts/wait-for-db.sh

# 3. 运行数据库迁移
cd api && make migrate

# 4. 启动后端 (热重载: cosmtrek/air)
cd api && air
# 配置文件: .air.toml
# 监听: *.go 文件变化
# 自动重新编译并重启

# 5. 启动前端 (Next.js dev server)
cd dashboard && npm run dev
# 热模块替换 (HMR): 自动刷新
```

**开发服务器端口分配:**
- MySQL: `localhost:3306`
- Redis: `localhost:6379`
- API Backend: `localhost:8080`
- Dashboard Frontend: `localhost:3000`
- Prometheus (可选): `localhost:9090`

**开发环境特性:**
- 热重载: 代码变化自动重启/刷新
- 详细日志: DEBUG 级别, 彩色输出
- CORS 宽松配置: 允许 localhost:3000
- 数据库连接: MaxOpenConns=10 (开发环境)

#### 构建过程配置

**后端构建流程:**

```bash
# 本地构建 (单阶段)
cd api
go build -o bin/server -ldflags "-s -w" cmd/server/main.go
go build -o bin/migrate -ldflags "-s -w" cmd/migrate/main.go
go build -o bin/worker -ldflags "-s -w" cmd/worker/main.go

# Docker 多阶段构建 (生产环境)
docker build -t 0g-router-api:latest -f api/Dockerfile .
```

**Dockerfile 多阶段构建:**
```dockerfile
# Stage 1: Builder
FROM golang:1.24-alpine AS builder
WORKDIR /app
COPY api/go.mod api/go.sum ./
RUN go mod download
COPY api/ ./
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o server cmd/server/main.go

# Stage 2: Runtime
FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/server .
COPY --from=builder /app/migrations ./migrations
EXPOSE 8080
CMD ["./server"]
```

**前端构建流程:**

```bash
# Next.js 构建 (混合渲染)
cd dashboard
npm run build
# 生成: .next/ 目录 (包含静态页面 + 服务端代码)

# Next.js 静态导出 (纯静态, 如果不需要 SSR)
npm run build && npm run export
# 生成: out/ 目录 (纯静态 HTML)

# Docker 构建
docker build -t 0g-router-dashboard:latest -f dashboard/Dockerfile .
```

**CI/CD 构建流程:**

`.github/workflows/backend-ci.yml`:
```yaml
name: Backend CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-go@v4
        with:
          go-version: '1.24'
      - run: go test ./...
      - run: golangci-lint run
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: docker/build-push-action@v4
        with:
          context: ./api
          push: true
          tags: 0g-router-api:${{ github.sha }}
```

`.github/workflows/frontend-ci.yml`:
```yaml
name: Frontend CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run lint
      - run: npm run test
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: docker/build-push-action@v4
        with:
          context: ./dashboard
          push: true
          tags: 0g-router-dashboard:${{ github.sha }}
```

#### 部署结构配置

**Docker Compose 生产环境:**

```yaml
version: '3.8'
services:
  mysql:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: 0g_router
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"

  redis:
    image: redis:7-alpine
    restart: always
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"

  api:
    image: 0g-router-api:latest
    restart: always
    deploy:
      replicas: 3                    # 3 个实例水平扩展
      resources:
        limits:
          cpus: '1'
          memory: 1G
    environment:
      DB_HOST: mysql
      REDIS_HOST: redis
      GIN_MODE: release
    depends_on:
      - mysql
      - redis
    ports:
      - "8080-8082:8080"

  dashboard:
    image: 0g-router-dashboard:latest
    restart: always
    deploy:
      replicas: 2
    environment:
      NEXT_PUBLIC_API_URL: http://api:8080
    depends_on:
      - api
    ports:
      - "3000-3001:3000"

  prometheus:
    image: prom/prometheus:latest
    restart: always
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"

volumes:
  mysql_data:
  redis_data:
  prometheus_data:
```

**Kubernetes 部署结构:**

```yaml
# api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: 0g-router-api
spec:
  replicas: 3                      # 3 个副本
  selector:
    matchLabels:
      app: 0g-router-api
  template:
    metadata:
      labels:
        app: 0g-router-api
    spec:
      containers:
      - name: api
        image: 0g-router-api:latest
        ports:
        - containerPort: 8080
        env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: db_host
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: db_password
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 1000m
            memory: 1Gi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5

---
# api-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: 0g-router-api-service
spec:
  type: LoadBalancer
  selector:
    app: 0g-router-api
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
```

**环境配置策略:**

- **Development**: 
  - 本地 Docker Compose
  - 单实例部署
  - DEBUG 日志级别
  - 热重载开启

- **Staging**:
  - Kubernetes 集群
  - 单副本部署
  - INFO 日志级别
  - 自动化测试运行
  - 部署触发: merge to `develop` 分支

- **Production**:
  - Kubernetes 集群
  - 多副本部署 (API 3 副本, Dashboard 2 副本)
  - WARN 日志级别 (ERROR 级别告警)
  - 水平自动扩展 (HPA): CPU > 70% 时扩展
  - 部署触发: 手动触发 (通过 GitHub Actions)

**部署工作流:**

`.github/workflows/deploy-production.yml`:
```yaml
name: Deploy to Production
on:
  workflow_dispatch:              # 手动触发
    inputs:
      version:
        description: 'Version to deploy'
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/0g-router-api \
            api=0g-router-api:${{ github.event.inputs.version }}
          kubectl rollout status deployment/0g-router-api
      
      - name: Run smoke tests
        run: |
          ./scripts/smoke-test.sh https://api.0g-router.com
```

---

## 项目结构总结

✅ **完整目录树**: 定义了 Go 后端 (api/) 158 个文件, Next.js 前端 (dashboard/) 89 个文件, 共计 247 个文件的完整结构

✅ **架构边界清晰**: 
- API 边界: OpenAI 兼容端点 (4 个) + Dashboard API (13 个)
- 组件边界: Handler → Ctrl → Proxy 三层架构 + Repository/Service 分离
- 服务边界: 内部通信 (in-memory + Redis) + 外部集成 (区块链 + Provider)
- 数据边界: 读写分离 + 缓存策略 + 事务原子性

✅ **功能需求映射**: 6 个核心功能 + 4 个跨功能关注点, 每个功能明确映射到具体文件位置

✅ **集成点定义**: 
- 内部: Handler↔Ctrl↔Proxy 通信模式
- 外部: 区块链 (go-ethereum) + Redis (缓存/锁) + Provider (HTTP)
- 数据流: OpenAI 请求 (12 步) + Dashboard 充值 (10 步) 完整流程

✅ **文件组织规则**:
- 配置: docker-compose.yml + Makefile + .env
- 源码: cmd/ + internal/ + pkg/ (后端), app/ + components/ + lib/ (前端)
- 测试: unit/ + integration/ + e2e/
- 文档: api/ + architecture/ + development/

✅ **开发工作流**:
- 开发: Docker Compose + 热重载 (air + HMR)
- 构建: 多阶段 Docker + CI/CD (GitHub Actions)
- 部署: Docker Compose (Dev) + Kubernetes (Staging/Prod), 3 副本水平扩展


## 架构验证结果

### 一致性验证 ✅

**决策兼容性:**
所有技术选择完全兼容且经过版本验证。Go 1.24.0 + Gin + GORM + MySQL 8.0 后端栈与 Next.js 14 + React 18 + TypeScript 前端栈之间通过 RESTful API 清晰分离。Redis 7.x 作为缓存层与所有组件兼容。go-ethereum v1.14.12 与 Go 版本匹配。无版本冲突或技术不兼容问题。

**模式一致性:**
实现模式完全支持架构决策。Handler → Ctrl → Proxy 三层架构清晰分离关注点。命名约定 (数据库 snake_case, Go PascalCase/camelCase, TypeScript PascalCase 组件) 覆盖所有代码区域。API 响应格式 (OpenAI 标准 + 自定义 headers) 一致应用。错误处理 (AppError → OpenAI 格式) 统一标准。

**结构对齐:**
项目结构完美支持架构决策。247 个文件完整定义 (后端 158, 前端 89)。目录结构与技术栈对齐 (Go: cmd/internal/pkg, Next.js: app/components/lib)。边界清晰定义 (API: 17 端点, 组件: 3 层, 服务: Repository/Service, 数据: Redis/MySQL/内存)。集成点明确映射 (内部通信 + 外部集成)。

### 需求覆盖验证 ✅

**Epic/功能覆盖:**
所有 7 个功能需求类别 (50 个 FRs) 完全由架构支持:
- FR-1 AI 推理服务: OpenAI 兼容 API + 流式输出 ✅
- FR-2 账户管理: Credit 系统 + 充值流程 ✅
- FR-3 认证授权: EIP-712 签名 + API Key 管理 ✅
- FR-4 路由管理: 负载均衡 + 健康检查 + 故障转移 ✅
- FR-5 透明追溯: Trace 记录 + TEE 签名验证 ✅
- FR-6 计费结算: 预扣/确认/回滚 + Sub-Account 幂等性 + 每日对账 ✅
- FR-7 用户界面: Dashboard 完整实现 ✅

每个功能需求明确映射到具体文件位置 (handler/ctrl/service/component)。

**功能需求覆盖:**
所有功能需求都有明确的架构实现路径。6 个核心功能模块 + 4 个跨功能关注点完全定义。需求到结构的映射详细记录 (前端组件/页面/hooks, 后端 handler/ctrl/repository/service, 数据模型, 数据库迁移, 测试位置)。无遗漏的功能需求。

**非功能需求覆盖:**
所有 NFRs 得到架构解决:
- 性能: 路由 <10ms (in-memory 注册表), 延迟 <50ms (连接池 + 异步写入), 1000 QPS (水平扩展) ✅
- 安全: 全端点认证 (middleware), HTTPS (部署配置), TEE 验证, 防护攻击 (CORS/rate_limit) ✅
- 可靠性: 99.9% 可用性 (多副本 + 健康检查), 故障转移 <1s, Credit 原子性 (事务 + 行锁), Sub-Account 幂等性 (unique index + 分布式锁) ✅
- 可扩展性: 水平扩展 (3 后端 + 2 前端副本), Redis 共享状态, 数据库连接池 ✅

### 实现就绪验证 ✅

**决策完整性:**
所有关键决策记录了具体版本号 (Go 1.24.0, Gin v1.10.0, Next.js 14, React 18.2, MySQL 8.0, Redis 7.x 等)。实现模式包含 30+ 规则, 50+ 正确示例, 20+ 反模式示例。一致性规则清晰可执行 (数据库/API/Go/TypeScript 命名约定完整定义)。所有决策都有充分的理由和上下文。

**结构完整性:**
项目结构完整且具体 (247 个文件/目录定义)。每个文件职责明确标注。从根目录到叶子节点的完整树结构。所有集成点清晰指定 (Handler↔Ctrl↔Proxy, Frontend↔Backend, Backend↔Redis/区块链)。组件边界定义良好 (API: 17 端点, 服务: Repository/Service 分离, 数据: 缓存/持久化/内存策略)。

**模式完整性:**
所有潜在冲突点已解决 (命名/格式/并发冲突)。命名约定全面覆盖 (数据库/API/Go/TypeScript)。通信模式完全指定 (同步 HTTP, 异步 channel, 流式 SSE)。过程模式完整 (错误处理/日志记录/加载状态统一标准)。提供了充足的代码示例供 AI agents 参考。

### 差距分析结果

**✅ 无关键差距 (Critical Gaps)**
所有阻碍实现的架构元素都已完成。架构文档提供了 AI agents 实现所需的所有信息。

**可选增强 (Nice-to-Have)**
以下是未来可以考虑的增强，但不影响当前实现：
1. API 文档自动生成 (Swagger/OpenAPI) - 可在实现后添加
2. 更详细的监控指标 - 当前已有基础 Prometheus 指标，可根据需要扩展
3. 前端组件库文档 (Storybook) - 可在组件实现后添加
4. 性能测试脚本 - 可在核心功能实现后添加
5. 安全审计清单 - 可在部署前进行

### 验证问题处理

**✅ 无关键问题发现**

经过全面验证，所有架构决策相互支持，所有需求都有架构覆盖，AI agents 具备一致实现所需的所有信息。

### 架构完整性检查清单

**✅ 需求分析**
- [x] 项目上下文全面分析 (50 个 FRs + NFRs)
- [x] 规模和复杂度评估 (中等规模, 高性能要求)
- [x] 技术约束识别 (OpenAI 兼容, 区块链集成, <50ms 延迟)
- [x] 横切关注点映射 (认证/日志/错误/监控)

**✅ 架构决策**
- [x] 关键决策记录版本 (20 个决策, 7 个类别)
- [x] 技术栈完全指定 (后端 Go 栈, 前端 Next.js 栈, 基础设施 MySQL/Redis)
- [x] 集成模式定义 (内部: 三层架构, 外部: 区块链/Redis/Provider)
- [x] 性能考虑解决 (in-memory 缓存, 连接池, 异步写入, 水平扩展)

**✅ 实现模式**
- [x] 命名约定建立 (数据库/API/Go/TypeScript 完整规范)
- [x] 结构模式定义 (三层架构, Repository 模式, Service 模式)
- [x] 通信模式指定 (同步 REST, 异步 channel, 流式 SSE)
- [x] 过程模式文档化 (错误处理, 日志记录, 加载状态)

**✅ 项目结构**
- [x] 完整目录结构定义 (247 个文件: 后端 158, 前端 89)
- [x] 组件边界建立 (API/服务/数据边界清晰)
- [x] 集成点映射 (内部通信 + 外部集成详细定义)
- [x] 需求到结构映射完成 (6 个核心功能 + 4 个横切关注点)

### 架构就绪评估

**整体状态:** ✅ **准备好实现 (READY FOR IMPLEMENTATION)**

**信心水平:** **高 (HIGH)**

基于验证结果:
- 100% 功能需求架构覆盖
- 100% 非功能需求架构解决
- 0 个关键差距
- 247 个文件完整定义
- 30+ 实现规则 + 50+ 示例
- 所有技术版本验证

**关键优势:**
1. **决策完整性**: 所有 20 个架构决策都有明确版本和理由，经过 Web 搜索验证最新稳定版本
2. **模式一致性**: 30+ 规则 + 50+ 正确示例 + 20+ 反模式，覆盖数据库/API/Go/TypeScript 所有区域
3. **结构具体性**: 247 个文件完整定义，不是泛泛的占位符，每个文件职责明确标注
4. **需求映射清晰**: 所有 50 个 FRs 都明确映射到具体文件位置，AI agents 知道在哪里实现什么
5. **性能优化**: in-memory 缓存 (<10ms 路由), 连接池 (>80% 复用), 异步写入 (<50ms 延迟), 水平扩展 (1000 QPS)
6. **数据流完整**: OpenAI 请求 (12 步) + Dashboard 充值 (10 步) 端到端流程详细记录
7. **开发工作流**: 本地开发 (Docker Compose + 热重载) + CI/CD (GitHub Actions) + 部署 (Kubernetes 多副本) 完整定义

**未来增强领域:**
1. **监控增强**: 当前有基础 Prometheus 指标，运行后可根据实际需要添加更多业务指标
2. **测试策略**: 架构定义了测试位置，实现后可以根据实际覆盖率调整测试深度
3. **文档生成**: 可以在实现后添加 API 文档自动生成 (Swagger) 和组件文档 (Storybook)
4. **性能调优**: 初始配置基于最佳实践，运行后可以根据实际负载进行微调
5. **安全加固**: 核心安全措施已到位，部署前可以进行专门的安全审计

这些增强不会阻碍实现，可以在系统运行后根据实际情况逐步改进。

### 实现交接

**AI Agent 指南:**

1. **严格遵循架构决策**: 所有技术选择、版本、模式都已经过验证，不要偏离
2. **一致使用实现模式**: 
   - 数据库: snake_case, plural tables, idx_{table}_{column}
   - Go: PascalCase exports, Err prefix, short receivers
   - TypeScript: PascalCase 组件, {Component}Props, {data, loading, error}
   - API: OpenAI 标准格式, snake_case ↔ camelCase 转换
3. **尊重项目结构和边界**:
   - Handler 只处理 HTTP 请求/响应
   - Ctrl 只包含业务逻辑
   - Proxy 只负责外部服务转发
   - Repository 只封装数据访问
   - Service 只处理后台任务
4. **所有架构问题参考本文档**: 247 个文件位置、30+ 规则、50+ 示例都在这里

**首要实现优先级:**

**1. 基础设施搭建**
```bash
# 1. 初始化 Go 项目
cd api && go mod init 0g-router

# 2. 创建数据库迁移文件
cd migrations && touch 001_create_users.up.sql

# 3. 初始化 Next.js 项目
cd dashboard && npx create-next-app@14 .
```

**2. 核心功能实现顺序** (基于依赖关系):
- **Phase 1**: 数据模型 + Repository (users, credit_accounts, api_keys)
- **Phase 2**: 认证系统 (EIP-712 签名 + API Key 生成/验证)
- **Phase 3**: Provider 管理 (注册表 + 健康检查)
- **Phase 4**: 路由引擎 (Round Robin + 失败重试)
- **Phase 5**: Credit 管理 (预扣 + 确认/回滚)
- **Phase 6**: OpenAI API (chat/completions + 流式输出)
- **Phase 7**: Dashboard 前端 (连接钱包 + API Key 管理)
- **Phase 8**: Trace 系统 (异步记录 + 查询接口)
- **Phase 9**: Sub-Account 管理 (充值幂等性 + 区块链监听)
- **Phase 10**: 对账服务 (Cron job + 余额同步)

**3. 测试策略**:
- 每个 Phase 完成后立即编写单元测试
- Phase 6 完成后编写 E2E 测试 (完整 OpenAI 请求流程)
- Phase 7 完成后编写前端 E2E 测试 (Playwright)


## 架构完成摘要

### 工作流完成

**架构决策工作流:** 已完成 ✅  
**完成的总步骤数:** 8  
**完成日期:** 2025-12-25  
**文档位置:** /home/raven/workspace/bmad/_bmad-output/architecture.md

### 最终架构交付成果

**📋 完整架构文档**

- 所有架构决策都记录了具体版本
- 确保 AI agent 一致性的实现模式
- 包含所有文件和目录的完整项目结构
- 需求到架构的映射
- 验证确认一致性和完整性

**🏗️ 实现就绪基础**

- 20 个架构决策已做出
- 30+ 实现模式已定义
- 247 个架构组件已指定
- 50 个需求得到完全支持

**📚 AI Agent 实现指南**

- 带有验证版本的技术栈
- 防止实现冲突的一致性规则
- 具有清晰边界的项目结构
- 集成模式和通信标准

### 实现交接

**致 AI Agents:**
本架构文档是实现 0G Router 的完整指南。严格按照记录的所有决策、模式和结构执行。

**首要实现优先级:**

1. **基础设施搭建**
```bash
# 1. 初始化 Go 项目
cd api && go mod init 0g-router

# 2. 创建数据库迁移文件
cd migrations && touch 001_create_users.up.sql

# 3. 初始化 Next.js 项目
cd dashboard && npx create-next-app@14 .
```

**开发序列:**

1. 使用记录的 starter template 初始化项目
2. 按照架构设置开发环境
3. 实现核心架构基础
4. 遵循已建立的模式构建功能
5. 保持与记录规则的一致性

**核心功能实现顺序** (基于依赖关系):
- **Phase 1**: 数据模型 + Repository (users, credit_accounts, api_keys)
- **Phase 2**: 认证系统 (EIP-712 签名 + API Key 生成/验证)
- **Phase 3**: Provider 管理 (注册表 + 健康检查)
- **Phase 4**: 路由引擎 (Round Robin + 失败重试)
- **Phase 5**: Credit 管理 (预扣 + 确认/回滚)
- **Phase 6**: OpenAI API (chat/completions + 流式输出)
- **Phase 7**: Dashboard 前端 (连接钱包 + API Key 管理)
- **Phase 8**: Trace 系统 (异步记录 + 查询接口)
- **Phase 9**: Sub-Account 管理 (充值幂等性 + 区块链监听)
- **Phase 10**: 对账服务 (Cron job + 余额同步)

### 质量保证检查清单

**✅ 架构一致性**

- [x] 所有决策协同工作，无冲突
- [x] 技术选择兼容
- [x] 模式支持架构决策
- [x] 结构与所有选择对齐

**✅ 需求覆盖**

- [x] 支持所有功能需求
- [x] 解决所有非功能需求
- [x] 处理横切关注点
- [x] 定义集成点

**✅ 实现就绪**

- [x] 决策具体且可操作
- [x] 模式防止 agent 冲突
- [x] 结构完整且明确
- [x] 提供示例以清晰说明

### 项目成功因素

**🎯 清晰的决策框架**
每个技术选择都是协作完成的，并有明确的理由，确保所有利益相关者理解架构方向。

**🔧 一致性保证**
实现模式和规则确保多个 AI agents 将产生兼容、一致的代码，无缝协同工作。

**📋 完整覆盖**
所有项目需求都得到架构支持，从业务需求到技术实现的清晰映射。

**🏗️ 坚实基础**
选择的 starter template 和架构模式提供了遵循当前最佳实践的生产就绪基础。

---

**架构状态:** ✅ 准备好实现 (READY FOR IMPLEMENTATION)

**下一阶段:** 使用此处记录的架构决策和模式开始实现。

**文档维护:** 在实现过程中做出重大技术决策时更新此架构。

