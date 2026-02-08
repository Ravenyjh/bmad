# Router Tech Design

# 0G Inference Router 设计文档

## 1. P0 核心需求概览

本节梳理 Router 的所有 P0（最高优先级）功能需求，这些是 MVP 阶段必须实现的核心功能。

### 1.1 登录与账户管理（P0）

| 功能 | 需求描述 |
| --- | --- |
| **Web Dashboard** | 提供 Web 界面，连接钱包后查看账户信息 |
| **余额查询** | 实时显示 Credit 余额（0G Token 计价） |
| **API Key 管理** | 创建、查看、撤销签名式 API Key |

### 1.2 API 接口与认证（P0）

| 功能 | 需求描述 |
| --- | --- |
| **推理 API** | `POST /v1/chat/completions` - 兼容 OpenAI 格式 |
| **流式输出** | 支持 SSE 流式响应 |
| **账户 API** | `GET /v1/account/balance` - 查询余额 |
|  | `POST /v1/account/deposit` - 充值 |
| **服务 API** | `GET /v1/providers` - 获取可用 Provider 列表 |
|  | `GET /v1/models` - 获取可用模型列表 |
|  | `GET /v1/health` - Router 健康检查 |
| **API 认证** | 签名式 API Key：用户对消息签名生成可撤销的 Key |
| **请求验证** | Header 中携带签名式 API Key，Router 验证签名和状态 |

### 1.3 路由与负载均衡（P0）

| 需求编号 | 需求描述 |
| --- | --- |
| RT-001 | Router 从链上合约获取已注册的 Provider 列表 |
| RT-002 | 只路由到 `teeSignerAcknowledged=true` 的 Provider |
| RT-004 | 支持按 serviceType 过滤 Provider（chatbot/text-to-image/speech-to-text） |
| RT-010 | 支持轮询（Round-Robin）策略 |
| RT-020 | 连接超时自动切换到其他 Provider |
| RT-021 | 5xx 错误自动重试其他 Provider |
| RT-022 | 4xx 错误不重试，直接返回 |

### 1.4 健康监控与故障转移（P0）

| 需求编号 | 需求描述 |
| --- | --- |
| RT-030 | 被动健康检查：根据转发结果判断健康状态 |
| RT-032 | 连续 N 次失败后标记为不健康，暂停路由 |

### 1.5 计费与结算（P0）

| 需求编号 | 需求描述 |
| --- | --- |
| BL-001 | Router 维护独立的 Credit 系统 |
| BL-002 | 支持查询用户 Credit 余额 |
| BL-003 | Credit 余额不足时拒绝服务 |
| BL-004 | 实时扣除用户 Credit（数据库操作） |
| BL-005 | 按实际使用量计费（Token 数 × 单价） |
| BL-010 | 提供 Router 官方收款钱包地址 |
| BL-011 | 监听链上转账事件，确认到账后增加用户 Credit |
| BL-013 | 转账金额 1:1 转换为 Credit |
| BL-B01 | 数据库存储用户 Credit 余额 |
| BL-B02 | 数据库存储充值/扣费记录 |
| BL-B03 | 事务保证扣费原子性（防止超扣） |
| BL-S01 | Router 作为用户身份向 Provider 合约充值 |
| BL-S02 | 维护每个 Provider 的待结算金额 |

### 1.6 模型元数据管理（P0）

| 功能 | 需求描述 |
| --- | --- |
| **模型注册** | Provider 在链上合约注册时提交模型元数据 |
| **元数据结构** | 兼容 OpenRouter Schema：`model_id`, `context_length`, `pricing`, `supported_parameters` 等 |
| **元数据查询** | Router 提供 `/v1/models` API，从链上同步并缓存 |
| **能力筛选** | 根据 `supported_parameters` 筛选支持特定功能的模型（如 tools） |
| **价格索引** | 按 `pricing` 排序，支持价格优先路由 |

---

## 2. 架构决策

本节阐述 Router 的核心架构决策点，这些决策影响整体系统设计。

### 2.1 Router 运行环境：TEE vs 非 TEE

Router 是否运行在 TEE 中是一个独立的决策点，影响信任模型：

### 选项 1：Router 运行在 TEE 中

**优点：**
- ✅ 调度逻辑可证明：用户可验证路由选择是公平的
- ✅ 计费逻辑可证明：用户可验证扣费是准确的
- ✅ 与 Provider TEE 架构一致，端到端可信

**缺点：**
- ❌ 多实例部署困难：TEE 实例间状态同步复杂
- ❌ 性能受限：TEE 环境有一定开销
- ❌ 开发调试复杂

### 选项 2：Router 不在 TEE 中（✅ 拟采用）

**优点：**
- ✅ 部署灵活：支持多实例、弹性扩缩容
- ✅ 开发简单：标准环境，便于迭代
- ✅ 性能更好：无 TEE 开销

**信任保障：**
- **Response Trace**：每个响应中附带 trace 信息（请求 ID、选中的 Provider、计费明细），用户可核验
- **Provider TEE 签名**：最终推理结果由 Provider TEE 签名，用户可验证结果未被篡改
- **品牌背书**：Router 由 0G 官方运营，调度和计费的公正性由品牌信誉保证
- **日志审计**：可选地公开部分审计日志，供社区监督

**决策：选项 2** - Router 不在 TEE 中运行

**理由：**
1. Router 是单一官方服务，品牌背书足以建立信任
2. 关键的推理结果仍由 Provider TEE 签名保护
3. 多实例部署对可用性至关重要
4. Response Trace 提供了足够的可验证性

---

### 2.2 Credit 管理方案：链上 vs 链下

Router 的 Credit 账户管理有两种实现方案：

### 方案 A：链上合约管理 Credit（充值、记账都在链上）

```
┌─────────────────────────────────────────────────────────────────┐
│  用户 ──0G充值──> Credit合约 ──链上记录──> Router读取           │
│                    (链上)       (余额/消费)    (本地缓存)        │
└─────────────────────────────────────────────────────────────────┘
```

**流程：**
1. 用户调用 Credit 合约的 `deposit()` 充值 0G Token
2. 合约记录用户 Credit 余额
3. Router 监听链上事件，同步本地余额缓存
4. 用户请求时，Router 验证余额并在链下记录消费
5. 定期将链下消费记录提交到合约（批量扣费）
6. Router 定期向 Provider 合约结算

**优点：**
- ✅ 用户资金由合约保管，非托管
- ✅ 充值/余额链上可审计
- ✅ 与现有 Provider 合约架构一致

**缺点：**
- ❌ 架构复杂：需要链上链下同步
- ❌ Gas 成本：充值、批量扣费、结算都需要 Gas
- ❌ 批量/滞后结算：实时性差
- ❌ 对于单一中心化 Router 实例来说过度设计

---

### 方案 B：链下数据库管理 Credit（✅ 拟采用）

采用 **“合约充值入口 + 链下数据库记账”** 的混合架构。

- **资金流**：用户资金经由合约直接归集至官方冷钱包，确保资产安全。
- **数据流**：通过监听链上事件（Event）同步余额，消费逻辑完全在链下数据库执行，确保毫秒级响应。

```mermaid
graph TD
    User[用户] -->|1. 调用合约 deposit| Contract[充值辅助合约]

    subgraph "链上层 (On-Chain)"
        Contract -->|2. 资金自动归集| ColdWallet[官方冷钱包]
        Contract -.->|3. 抛出 Deposit 事件| Event[链上事件]
    end

    subgraph "业务层 (Off-Chain)"
        Watcher[监听服务] -.->|4. 监听事件 & 确认| Event
        Watcher -->|5. 写入余额| DB[(Router 数据库)]
        RouterAPI[Router API] -->|6. 实时扣费 & 响应| DB
    end

    User -->|7. 请求服务| RouterAPI
```

**充值流程：**
1. 用户行为：前端调用辅助合约的 `deposit(amount)` 函数。
2. 合约动作：
- 转账：立即将 Token 从用户地址转发至 `ColdWallet`（官方多签钱包）。
- 通知：抛出 `Deposit(user, amount)` 事件。
3. 入账动作：
- 后端 Watcher 捕获事件。
- 等待区块确认（防止分叉）。
- 数据库更新：`UserBalance += amount`。

**计费流程：**
1. 服务请求：用户发起请求，Router 验证身份（Signature/API Key）。
2. 余额检查：Router 查询数据库，确认余额充足。
3. 实时扣费：
- 数据库执行 `UserBalance -= cost`。
- 记录消费流水（用于审计）。
4. 服务交付：Router 处理任务并返回结果。

**决策：方案 B** - 链下数据库管理 Credit

**理由：**
- Router 仅由 0G 官方维护（单一实例），链上合约的复杂度收益不大
- 链下管理更简单高效，记账的可信由 0G 品牌背书
- 充值路径仍然链上可审计（合约事件）

---

## 3. 功能模块设计

### 3.1 登录与账户管理

### 3.1.1 Phase 1: 钱包为主（MVP）

**登录方式：** 必须连接钱包（MetaMask/WalletConnect）

**核心流程：**

```
用户 → 连接钱包 → Dashboard → API Key（钱包签名） → 使用服务
```

**功能实现：**

| 功能 | 实现方案 | 优先级 |
| --- | --- | --- |
| **Web Dashboard** | 提供 Web 界面，连接钱包后查看账户信息 | P0 |
| **余额查询** | 实时显示 Credit 余额（0G Token 计价），链下数据库 + 链上充值记录 | P0 |
| **API Key 管理** | 创建、查看、撤销签名式 API Key | P0 |
| **使用统计** | 按时间查看请求历史、Token 消耗、费用明细 | P1 |
| **充值记录** | 查看链上充值记录和 Payment Layer 划转记录 | P1 |

### 3.1.2 Phase 2: 增加 OAuth 登录（扩展）

**新增登录方式：** OAuth (GitHub/Google) + 托管钱包

**托管钱包方案：**
- 系统自动为 OAuth 用户生成托管钱包（私钥由平台管理）
- API Key 使用托管钱包签名生成

**技术架构：**

```
Phase 1 架构：
用户 → 连接钱包 → Dashboard → API Key（钱包签名）

Phase 2 架构（向后兼容）：
用户 → 选择登录方式
  ├─ 钱包连接（保留 Phase 1 流程）
  └─ OAuth 登录 → 自动生成托管钱包 → Dashboard → API Key（托管钱包签名）
```

---

### 3.2 客户端使用方式

### 3.2.1 使用方式对比

| 使用方式 | 功能范围 | 适用场景 | 实现复杂度 | 优先级 |
| --- | --- | --- | --- | --- |
| **Web Dashboard** | 账户管理、API Key 创建、余额查询、使用统计 | 非技术用户、账户管理 | N/A（Web UI） | P0 |
| **OpenAI SDK 兼容** | 基本推理请求（只需改 `baseURL`）、标准 OpenAI 参数 | 已有 OpenAI 代码、快速迁移 | 低（改 2 行代码） | P0 |
| **直接 HTTP 请求** | 所有功能（包括 0G Router 特有参数） | 自定义需求、完全控制请求 | 中（需手动处理 headers） | P0 |
| **0G Router SDK** | 所有功能 + 自动 headers + 类型安全 | 新项目、需要高级功能 | 中（官方 SDK） | P2 |

### 3.2.2 0G Router 特有参数

以下参数是 0G Router 专属的，通过 HTTP 请求体传递：

| 参数类别 | 参数名 | 功能 | 示例 | 优先级 |
| --- | --- | --- | --- | --- |
| **Provider 路由** | `provider_address` | 指定 Provider 地址 | `"0x1234...abcd"` | P1 |
|  | `route_preference` | 路由策略 | `"latency"` / `"price"` / `"weighted"` | P1 |
|  | `provider_whitelist` | Provider 白名单 | `["0xaaaa...", "0xbbbb..."]` | P2 |
|  | `provider_blacklist` | Provider 黑名单 | `["0xcccc..."]` | P2 |
| **验证** | `verify_tee` | 验证 TEE 签名 | `true`（默认） | P1 |

**使用示例：**

```jsx
// OpenAI SDK 兼容模式（只支持标准参数）
import OpenAI from "openai";
const client = new OpenAI({
  baseURL: "https://router.0g.network/v1",
  apiKey: process.env.OG_API_KEY
});
// ✅ 支持：标准 OpenAI 参数
// ❌ 不支持：provider_address, route_preference 等 0G Router 特有参数

// 直接 HTTP 请求（支持所有参数）
fetch("https://router.0g.network/v1/chat/completions", {
  method: "POST",
  headers: {
    "Authorization": `Bearer${OG_API_KEY}`,
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    model: "meta-llama/llama-3.1-70b-instruct",
    messages: [{ role: "user", content: "Hello" }],

    // ✅ 支持 0G Router 特有参数
    provider_address: "0x1234...abcd",
    route_preference: "latency",
    verify_tee: true,

    // 标准 OpenAI 参数
    temperature: 0.7,
    max_tokens: 1000
  })
});
```

---

### 3.3 路由功能

### 3.3.1 统一 API

**需求：** 兼容 OpenAI API 规范，开发者只需更改 `base_url` 和 `api_key` 即可迁移

**实现：**
- 端点：`POST /v1/chat/completions`
- 请求/响应格式：完全兼容 OpenAI API
- 支持标准参数：`model`, `messages`, `temperature`, `max_tokens`, `stream`, `tools` 等

**优先级：** P0

### 3.3.2 模型元数据结构（Model Schema）

**重要性：** 路由功能的核心基础是统一的模型元数据结构。Router 需要根据模型的能力、价格、上下文长度等信息进行路由决策。

**0G Router Model Schema：**

在 OpenRouter 标准字段基础上，0G Router 添加了链上和 TEE 相关字段：

```json
{
  // OpenRouter 标准字段
  "id": "meta-llama/llama-3.1-70b-instruct",
  "name": "Llama 3.1 70B Instruct",
  "context_length": 128000,
  "architecture": {
    "input_modalities": ["text"],
    "output_modalities": ["text"]
  },
  "pricing": {
    "prompt": "0.0000005",      // 0G Token/M tokens
    "completion": "0.0000008"
  },
  "supported_parameters": ["tools", "stream", "temperature"],

  // 0G 扩展字段
  "provider_address": "0x1234...abcd",
  "tee_attested": true,
  "tee_type": "SGX",
  "on_chain_registered_at": 1704067200,
  "health_score": 0.98
}
```

**关键字段实现：**

| 字段类别 | 字段名 | 用途 | 优先级 |
| --- | --- | --- | --- |
| **标识信息** | `id`, `name` | API 请求时指定模型、UI 展示 | P0 |
| **性能与容量** | `context_length` | 根据请求长度筛选模型 | P0 |
| **技术架构** | `input_modalities` | 多模态请求筛选（text/image/audio） | P1 |
|  | `supported_parameters` | 能力筛选（如筛选支持 `tools` 的模型） | P0 |
| **定价** | `pricing.prompt`, `pricing.completion` | 价格优先路由、成本计算 | P0 |
| **0G 扩展** | `provider_address` | 指定 Provider 路由 | P0 |
|  | `tee_attested` | 筛选 TEE 认证的 Provider | P0 |
|  | `health_score` | 路由决策权重 | P1 |

**API 端点：**
- `GET /v1/models` - 返回所有可用模型列表（从链上同步并缓存）
- 优先级：P0

### 3.3.3 服务发现

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| RT-001 | Router 从链上合约获取已注册的 Provider 列表 | P0 |
| RT-002 | 只路由到 `teeSignerAcknowledged=true` 的 Provider | P0 |
| RT-003 | 监听合约事件，实时更新 Provider 列表 | P1 |
| RT-004 | 支持按 serviceType 过滤 Provider（chatbot/text-to-image/speech-to-text） | P0 |
| RT-005 | 支持按 model 过滤 Provider | P1 |

### 3.3.4 负载均衡策略

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| RT-010 | 支持轮询（Round-Robin）策略 | P0 |
| RT-011 | 支持延迟优先（Least Latency）策略 | P1 |
| RT-012 | 支持价格优先（Lowest Price）策略 | P1 |
| RT-013 | 支持加权策略（综合延迟和价格） | P2 |
| RT-014 | 用户可通过请求参数指定路由偏好（`route_preference`） | P2 |

### 3.3.5 故障转移

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| RT-020 | 连接超时自动切换到其他 Provider | P0 |
| RT-021 | 5xx 错误自动重试其他 Provider | P0 |
| RT-022 | 4xx 错误不重试，直接返回 | P0 |
| RT-023 | 支持配置最大重试次数（默认 3） | P1 |
| RT-024 | 记录每个 Provider 的故障次数，用于路由决策 | P1 |

**故障转移逻辑：**

```
1. Router 选择 Provider A 转发请求
2. 场景 A：连接超时
   → 立即切换到 Provider B 重试
3. 场景 B：返回 5xx（服务器错误）
   → 切换到 Provider B 重试
4. 场景 C：返回 4xx（客户端错误，如参数错误）
   → 不重试，直接返回错误给用户
5. 重试次数达到上限
   → 返回最后一次错误
```

---

### 3.4 Provider 健康监控

### 3.4.1 为什么 0G Router 需要主动健康检查

**OpenRouter 可以只用被动监控的原因：**
- ✓ 流量大：每秒大量请求，故障发现延迟低（几秒内就有请求触发）
- ✓ Provider 稳定：平台审核的合作伙伴，有 SLA 约束，故障率低
- ✓ 首个请求失败可接受：自动重试对用户透明，体验影响小

**0G Router 必须使用主动健康检查的原因：**
- ✗ 流量可能低：初期流量少，被动监控可能几分钟才发现故障
- ✗ Provider 不稳定：链上注册的任意节点，无 SLA，随时可能下线
- ✗ TEE 僵尸状态：HTTP 服务正常但 TEE 崩溃，被动检查无法发现
- ✗ 首个请求失败代价高：用户已经付费，失败体验差

**结论：** 主动健康检查是必要的

### 3.4.2 健康监控实现

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| RT-030 | 被动健康检查：根据转发结果记录成功/失败，计算健康分数 | P0 |
| RT-031 | 主动健康检查：定期探测 Provider 的 `/health` 端点 | P1 |
| RT-032 | 连续 N 次失败后标记为不健康，暂停路由 60 秒 | P0 |
| RT-033 | 不健康节点恢复后自动重新加入路由 | P1 |
| RT-034 | TEE 心跳验证：主动检查时验证 TEE 签名，确认 TEE 环境存活 | P1 |
| RT-035 | 链上状态同步：监听合约事件，同步 Provider 注册/注销/Slash 状态 | P1 |

**被动健康检查逻辑：**

```
每次请求转发后：
1. 成功（2xx）：SuccessCount++, FailCount = 0
2. 失败（5xx/timeout）：FailCount++
3. 计算健康分数：HealthScore = SuccessCount / (SuccessCount + FailCount)
4. 如果 FailCount >= N（如 3）：标记为不健康，暂停路由 60 秒
```

**主动健康检查逻辑：**

```
定期（如每 30 秒）：
1. 向 Provider 的 /health 端点发送请求
2. 验证响应中的 TEE 签名
3. 成功：重置 FailCount
4. 失败：FailCount++
5. 如果连续 N 次失败：标记为不健康
```

**熔断恢复机制：**

```
不健康的 Provider：
1. 暂停路由 60 秒
2. 60 秒后：尝试主动健康检查
3. 检查成功：恢复路由，FailCount = 0
4. 检查失败：继续暂停，等待下一个周期
```

---

### 3.5 计费功能

> 架构决策：采用方案 B（链下数据库管理 Credit）+ Payment Layer 集成
> 
> 
> 详见 [2.2 Credit 管理方案](about:blank#22-credit-%E7%AE%A1%E7%90%86%E6%96%B9%E6%A1%88%E9%93%BE%E4%B8%8A-vs-%E9%93%BE%E4%B8%8B)
> 

### 3.5.1 Credit 系统（核心需求）

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| BL-001 | Router 维护独立的 Credit 系统（类似 OpenRouter） | P0 |
| BL-002 | 支持查询用户 Credit 余额 | P0 |
| BL-003 | Credit 余额不足时拒绝服务 | P0 |
| BL-004 | 实时扣除用户 Credit（数据库操作） | P0 |
| BL-005 | 按实际使用量计费（Token 数 × 单价） | P0 |

**Credit 系统架构：**

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│   ┌─────────────────┐                      ┌─────────────────┐      │
│   │  Payment Layer  │  ──Credit 划转──>    │   Router Credit │      │
│   │  (法币/稳定币)   │                      │   (仅 0G Token) │      │
│   └────────▲────────┘                      └────────▲────────┘      │
│            │                                        │               │
│       法币/稳定币                              0G Token              │
│       充值                                    直接充值               │
│            │                                        │               │
│   ┌────────┴────────────────────────────────────────┴────────┐      │
│   │                         用户                              │      │
│   └───────────────────────────────────────────────────────────┘      │
│                                                                     │
│   Router 使用统一的 Credit 余额进行服务计费                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.5.2 充值通道一：0G Token 直充

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| BL-010 | 提供 Router 官方收款钱包地址 | P0 |
| BL-011 | 监听链上转账事件，确认到账后增加用户 Credit | P0 |
| BL-012 | 支持配置确认区块数（防止链重组） | P1 |
| BL-013 | 转账金额 1:1 转换为 Credit（无兑换损耗） | P0 |
| BL-014 | 记录充值历史（用户地址、金额、区块、时间） | P1 |

**充值流程：**

```
1. 用户前端调用辅助合约的 deposit(amount) 函数
2. 合约动作：
   - 转账：将 Token 从用户地址转发至官方冷钱包
   - 通知：抛出 Deposit(user, amount) 事件
3. Router 后端 Watcher 捕获事件
4. 等待区块确认（防止分叉）
5. 数据库更新：UserBalance += amount
6. 前端显示充值成功
```

### 3.5.3 充值通道二：Payment Layer 划转

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| BL-020 | 提供 Credit 划转 API（供 Payment Layer 调用） | P2 |
| BL-021 | 验证 Payment Layer 请求签名（防伪造） | P2 |
| BL-022 | 支持幂等性（相同 payment_tx_id 不重复增加 Credit） | P2 |
| BL-023 | 记录划转历史（便于对账） | P2 |

**Payment Layer 调用 Router 的接口：**

```json
POST /api/v1/credits/transfer
{
  "user_id": "0x...",
  "amount": "1000000000000000000",
  "payment_tx_id": "txn_xxx",
  "signature": "..."
}
```

**集成方案待与 Payment Layer 对接确认。**

### 3.5.4 计费逻辑

**实时扣费流程：**

```
1. 用户发起推理请求
2. Router 验证 API Key
3. 查询数据库，检查 Credit 余额
4. 余额不足：返回 402 Payment Required
5. 余额充足：转发请求到 Provider
6. Provider 返回响应（包含 usage 信息）
7. 计算费用：
   cost = (prompt_tokens × prompt_price) + (completion_tokens × completion_price)
8. 数据库事务：
   BEGIN;
   UPDATE users SET credit = credit - cost WHERE user_id = ? AND credit >= cost;
   INSERT INTO usage_logs (user_id, cost, tokens, timestamp);
   COMMIT;
9. 返回响应给用户（附带 x_0g_trace）
```

**计费公式：**

```
total_cost = (input_tokens × pricing.prompt) + (output_tokens × pricing.completion)
```

### 3.5.5 链下数据库管理

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| BL-B01 | 数据库存储用户 Credit 余额 | P0 |
| BL-B02 | 数据库存储充值/扣费/划转记录 | P0 |
| BL-B03 | 事务保证扣费原子性（防止超扣） | P0 |
| BL-B04 | 定期备份 Credit 数据 | P1 |
| BL-B05 | 提供对账报表导出功能 | P2 |

**数据库 Schema（示意）：**

```sql
-- 用户余额表
CREATE TABLE user_balances (
  user_address VARCHAR(42) PRIMARY KEY,
  credit DECIMAL(30, 18) NOT NULL DEFAULT 0,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 充值记录表
CREATE TABLE deposits (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  user_address VARCHAR(42) NOT NULL,
  amount DECIMAL(30, 18) NOT NULL,
  tx_hash VARCHAR(66) NOT NULL,
  block_number BIGINT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_user (user_address),
  INDEX idx_tx (tx_hash)
);

-- 使用记录表
CREATE TABLE usage_logs (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  user_address VARCHAR(42) NOT NULL,
  request_id VARCHAR(64) NOT NULL,
  provider_address VARCHAR(42) NOT NULL,
  model_id VARCHAR(128) NOT NULL,
  input_tokens INT NOT NULL,
  output_tokens INT NOT NULL,
  cost DECIMAL(30, 18) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_user (user_address),
  INDEX idx_provider (provider_address)
);
```

### 3.5.6 Provider 结算

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| BL-S01 | Router 作为用户身份向 Provider 合约充值 | P0 |
| BL-S02 | 维护每个 Provider 的待结算金额 | P0 |
| BL-S03 | 定期批量结算（如每小时） | P1 |
| BL-S04 | 结算失败时重试机制 | P1 |

**结算流程：**

```
1. Router 记录每个 Provider 的服务费用
2. 定期（如每小时）：
   - 汇总每个 Provider 的待结算金额
   - Router 作为用户身份，向 Provider 合约充值
   - 记录结算交易
3. 结算失败：
   - 记录失败日志
   - 下次结算时重试
```

### 3.5.7 Response Trace（可验证性）

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| BL-T01 | 每个响应附带 trace 信息 | P1 |
| BL-T02 | Trace 包含：请求 ID、选中的 Provider 地址 | P1 |
| BL-T03 | Trace 包含：计费明细（input/output tokens、单价、总费用） | P1 |
| BL-T04 | Trace 包含：Provider TEE 签名（用户可验证） | P1 |

**Response Trace 示例：**

```json
{
  "id": "chatcmpl-xxx",
  "choices": [...],
  "usage": {
    "prompt_tokens": 100,
    "completion_tokens": 50,
    "total_tokens": 150
  },
  "x_0g_trace": {
    "request_id": "req_xxx",
    "provider": "0x1234...",
    "billing": {
      "input_cost": "0.00005",
      "output_cost": "0.00004",
      "total_cost": "0.00009"
    },
    "tee_signature": "0xabc..."
  }
}
```

---

### 3.6 API 认证与密钥管理

### 3.6.1 签名式 API Key（推荐方案）

OpenRouter 使用传统的随机字符串作为 API Key，而 0G Router 采用**签名式 API Key**，兼顾安全性和去中心化特性。

| 功能 | 实现方式 | 优势 | 优先级 |
| --- | --- | --- | --- |
| **API Key 生成** | 用户对明文消息签名（包含 id、nonce、过期时间） | 无需服务器生成随机字符串，用户自主控制 | P0 |
| **API Key 格式** | `{ message: {...}, signature: "0x..." }` 的 Base64 编码 | 可验证、可追溯、可撤销 | P0 |
| **密钥管理** | Web Dashboard 显示已创建的 API Key 列表，支持 revoke | 服务器保存 key id、过期时间、是否被撤销 | P0 |
| **请求认证** | Header 中携带签名式 API Key，Router 验证签名和状态 | 比纯签名方便（无需每次签名），比随机 Key 更安全 | P0 |
| **密钥撤销** | 用户在 Dashboard 点击 revoke，服务器标记为失效 | 钱包丢失时可快速撤销所有 API Key | P0 |

### 3.6.2 签名式 API Key 工作流程

```
1. 用户在 Web Dashboard 连接钱包
2. 用户点击"创建 API Key"，输入名称、过期时间
3. 前端生成明文消息：
   {
     id: "uuid",
     name: "my-api-key",
     expire: "2025-12-31T23:59:59Z",
     nonce: "random_string"
   }
4. 用户钱包签名该消息
5. 前端将 { message, signature } Base64 编码作为 API Key
6. 服务器存储：
   {
     key_id: "uuid",
     wallet: "0x...",
     expire: "2025-12-31T23:59:59Z",
     revoked: false
   }
7. 用户在代码中使用该 API Key：
   Authorization: Bearer <BASE64_ENCODED_KEY>
8. Router 验证：
   - Base64 解码
   - 验证签名（ecrecover）
   - 检查是否过期
   - 检查是否被 revoked
```

### 3.6.3 对比传统 API Key

| 维度 | OpenRouter 随机 Key | 0G Router 签名式 Key |
| --- | --- | --- |
| **生成方式** | 服务器生成随机字符串 | 用户钱包签名明文消息 |
| **安全性** | 泄露后需立即 revoke | 泄露后可 revoke，且可验证签名来源 |
| **去中心化** | 中心化（服务器控制生成） | 去中心化（用户自主签名） |
| **可追溯性** | 仅服务器日志 | 链上钱包地址 + 签名可审计 |

---

### 3.7 服务验证与隐私

### 3.7.1 与 OpenRouter 对比

| 功能 | OpenRouter | 0G Router | 差异点 |
| --- | --- | --- | --- |
| **Provider 准入** | 平台人工审核，筛选合作的 Provider | 链上注册 + TEE 认证（`teeSignerAcknowledged=true`） | **去中心化准入**：无需平台审核 |
| **响应可信度** | 信任 Provider 返回的结果，无额外验证 | TEE 签名验证，确保结果未被篡改 | **可验证推理**：硬件级保证 |
| **数据隐私** | 默认不记录 Prompt/Completion，可选日志换 1% 折扣 | TEE 环境保护，数据不可被外部访问 | **硬件级隐私**：比”承诺不记录”更可信 |

### 3.7.2 TEE 验证流程

```
1. Router 转发请求到 Provider
2. Provider 在 TEE 环境中执行推理
3. Provider 返回：
   {
     response: "推理结果",
     tee_signature: "0x...",
   }
4. Router（或用户）验证 TEE 签名：
   - 提取 Provider 的 TEE 公钥（从链上合约）
   - 验证 signature = sign(response, tee_private_key)
   - 验证通过：确认结果来自 TEE，未被篡改
   - 验证失败：拒绝结果，标记 Provider 为不健康
```

---

## 4. 非功能需求

### 4.1 性能需求

| 需求编号 | 需求描述 | 指标 |
| --- | --- | --- |
| NF-001 | 单实例 QPS | >= 1000 |
| NF-002 | 路由决策延迟 | < 10ms |
| NF-003 | 端到端延迟增加 | < 50ms |
| NF-004 | 连接池复用率 | > 80% |

### 4.2 可用性需求

| 需求编号 | 需求描述 | 指标 |
| --- | --- | --- |
| NF-010 | 服务可用性 | >= 99.9% |
| NF-011 | 故障转移时间 | < 1s |
| NF-012 | 支持水平扩展 | 无状态设计 |
| NF-013 | 支持平滑重启 | 不丢失请求 |

### 4.3 安全需求

| 需求编号 | 需求描述 | 优先级 |
| --- | --- | --- |
| NF-020 | 所有 API 需要认证 | P0 |
| NF-021 | 支持 HTTPS | P0 |
| NF-022 | 防 DDoS（限流） | P1 |
| NF-023 | 敏感数据不落盘 | P0 |

---

## 5. 实施路线图

### Phase 1: MVP（最小可行产品）

**目标：** 实现基础路由和计费功能

**核心功能：**
- [ ] 服务发现（从合约同步 Provider）
- [ ] 基础负载均衡（轮询）
- [ ] 请求转发和故障重试
- [ ] 签名式 API Key 认证
- [ ] 用户充值和余额管理（链下数据库）
- [ ] 按量计费和实时扣费
- [ ] Provider 结算
- [ ] Web Dashboard（连接钱包、余额查询、API Key 管理）
- [ ] `/v1/chat/completions` API（OpenAI 兼容）
- [ ] 被动健康检查
- [ ] 模型元数据同步

**预期交付时间：** TBD

---

### Phase 2: 增强

**目标：** 提升路由智能和系统稳定性

**增强功能：**
- [ ] 主动健康检查
- [ ] TEE 心跳验证
- [ ] 延迟优先路由
- [ ] 价格优先路由
- [ ] TEE 签名验证
- [ ] 监控指标（Prometheus）
- [ ] 使用统计（Dashboard）
- [ ] Response Trace（计费明细）
- [ ] Payment Layer 集成
- [ ] 支持 text-to-image 服务
- [ ] 支持 speech-to-text 服务

**预期交付时间：** TBD

---

### Phase 3: 高级功能与生态

**目标：** 支持更多场景和优化

**高级功能：**
- [ ] 粘性路由（KV Cache 优化）
- [ ] 地理位置路由
- [ ] 加权路由策略
- [ ] 模型变体（`:nitro`, `:extended`）
- [ ] OAuth PKCE 授权
- [ ] Provisioning API
- [ ] 官方 TypeScript/Python SDK
- [ ] 工具调用适配层
- [ ] 响应修复（JSON Healing）
- [ ] 消息转换（Middle-out）
- [ ] 申请提现功能

**预期交付时间：** TBD

---

## 6. 参考资料

### 6.1 外部文档

- [OpenRouter API 文档](https://openrouter.ai/docs)
- [OpenRouter 模型列表](https://openrouter.ai/models)
- [OpenRouter 路由机制](https://openrouter.ai/docs/features/model-routing)
- [OpenRouter Provider Routing](https://openrouter.ai/docs/features/provider-routing)
- [OpenRouter OAuth 集成](https://openrouter.ai/docs/features/oauth-pkce)

### 6.2 内部文档

- [Router Requirements](https://www.notion.so/Router-Requirements-2d3d6515e14380fe870ad20d6beda017?pvs=21)

---

## 附录：用户场景示例

### 场景一：普通用户使用 Router

```
1. 用户向 Router 合约充值 100 0G Token
2. 用户调用 Router API 发送推理请求
3. Router 选择最优 Provider 转发请求（可以有不同的策略）
4. Provider 完成推理，返回结果
5. Router 从用户余额扣除费用
6. Router 定期向 Provider 合约结算
```

### 场景二：Provider 故障自动切换

```
1. 用户发送请求到 Router
2. Router 选择 Provider A 转发
3. Provider A 连接超时
4. Router 自动切换到 Provider B 重试
5. Provider B 成功返回结果
6. 用户无感知，只收到成功响应
```