# Router Requirements

## 1. 产品定位

### 1.1 背景

0G Serving 需要一个统一的 API 网关（Router），作为用户与去中心化 Provider 网络之间的桥梁。Router 负责：

- 统一接入：用户只需对接 Router，无需关心底层 Provider
- 费用代收：用户向 Router 付费，Router 管理与各 Provider 的结算
- 智能路由：根据价格、延迟、可用性等因素选择最优 Provider

---

## 2. OpenRouter 功能分析与 0G Router 对标

### 2.1 登录方式

**OpenRouter 实现：**

| 功能 | 描述 | 参考 |
| --- | --- | --- |
| **OAuth 登录** | 支持 Google OAuth / GitHub OAuth 登录 | [Sign In](https://openrouter.ai/auth) |
| **邮箱密码** | 支持传统邮箱密码注册和登录 | - |
| **钱包连接** | 支持 MetaMask 连接（作为可选方式之一） | - |
| **登录流程** | 访问网站 → 选择登录方式 → 授权 → 进入 Dashboard | - |
| **账户创建** | 首次登录自动创建账户，无需额外注册步骤 | - |

**0G Router 实施方案（分阶段）：**

---

### **Phase 1: 钱包为主（MVP）**

**登录方式**：必须连接钱包（MetaMask/WalletConnect）

**核心流程**：

```
用户 → 连接钱包 → Dashboard → API Key（钱包签名） → 使用服务
```

---

### **Phase 2: 增加 OAuth 登录（扩展）**

**新增登录方式**：OAuth (GitHub/Google) + 托管钱包

**托管钱包方案**：

- 系统自动为 OAuth 用户生成托管钱包（私钥由平台管理）
- API Key 使用托管钱包签名生成

**技术架构**：

```
Phase 1 架构：
用户 → 连接钱包 → Dashboard → API Key（钱包签名）

Phase 2 架构（向后兼容）：
用户 → 选择登录方式
  ├─ 钱包连接（保留 Phase 1 流程）
  └─ OAuth 登录 → 自动生成托管钱包 → Dashboard → API Key（托管钱包签名）
```

---

### 2.2 账户管理

**OpenRouter 实现：**

| 功能 | 描述 | 参考 |
| --- | --- | --- |
| **Web Dashboard** | 完整的用户控制面板，查看和管理所有账户信息 | [Dashboard](https://openrouter.ai/dashboard) |
| **余额查询** | 实时显示账户余额（USD Credit） | [Credits](https://openrouter.ai/credits) |
| **使用统计** | 按时间查看 Token 消耗、费用明细、请求历史 | [Activity](https://openrouter.ai/activity) |
| **API Key 管理** | 创建、查看、命名、删除 API Key | [Keys](https://openrouter.ai/settings/keys) |
| **充值记录** | 查看充值历史和交易记录 | [Activity](https://openrouter.ai/activity) |
| **账户设置** | 修改邮箱、密码、通知偏好等 | [Settings](https://openrouter.ai/settings) |

**0G Router 对应实现：**

| 功能 | 实现方案 | 差异点 | 优先级 |
| --- | --- | --- | --- |
| **Web Dashboard** | 提供 Web 界面，连接钱包后查看账户信息 | 相同 | P0 |
| **余额查询** | 实时显示 Credit 余额（0G Token 计价） | 链下数据库 + 链上充值记录 | P0 |
| **API Key 管理** | 创建、查看、撤销签名式 API Key | **签名式 Key**：钱包签名生成 | P0 |
| **使用统计** | 按时间查看请求历史、Token 消耗、费用明细 | 类似 | P1 |
| **充值记录** | 查看链上充值记录和 Payment Layer 划转记录 | **链上可审计** | P1 |
| **提现功能** | 暂不支持 | 暂不支持 |  |

---

### 2.3 客户端使用方式 (Client Usage)

**重要性：** 用户可以通过多种方式与 Router 交互，不同方式的功能支持和复杂度不同。

**OpenRouter 实现：**

OpenRouter 提供了多种客户端使用方式，从简单到复杂满足不同场景需求：

| 使用方式 | 功能范围 | 适用场景 | 实现复杂度 | 参考 |
| --- | --- | --- | --- | --- |
| **Web Dashboard** | 账户管理、API Key 创建、余额查询、Playground 测试模型、配置预设 | 非技术用户、快速测试、账户管理 | N/A（Web UI） | [Dashboard](https://openrouter.ai/dashboard) |
| **OpenAI SDK 兼容** | 基本推理请求（只需改 `baseURL`）、标准 OpenAI 参数（temperature, max_tokens, tools 等） | 已有 OpenAI 代码、快速迁移、不需要高级功能 | 低（改 2 行代码） | [OpenAI SDK](https://openrouter.ai/docs/guides/community/openai-sdk) |
| **直接 HTTP 请求** | 所有功能（包括 OpenRouter 特有参数） | 自定义需求、完全控制请求 | 中（需手动处理 headers） | [API Reference](https://openrouter.ai/docs/api/reference/overview) |
| **OpenRouter SDK** | 所有功能 + 自动 headers + 类型安全 + OAuth + Analytics | 新项目、需要高级功能、TypeScript/Python | 中（官方 SDK，类型提示） | [TypeScript SDK](https://openrouter.ai/docs/sdks/typescript), [Python SDK](https://openrouter.ai/docs/sdks/python/overview) |

---

**OpenRouter 特有参数（需要 HTTP 请求或 OpenRouter SDK）：**

以下参数是 OpenRouter 专属的，**不能通过 OpenAI SDK 使用**：

| 参数类别 | 参数名 | 功能 | 示例 | 参考 |
| --- | --- | --- | --- | --- |
| **Provider 路由** | `provider.order` | 指定 Provider 优先级顺序 | `["Anthropic", "Together"]` | [Provider Routing](https://openrouter.ai/docs/guides/routing/provider-selection) |
|  | `provider.only` | 白名单：只使用指定 Provider | `["openai", "anthropic"]` | 同上 |
|  | `provider.ignore` | 黑名单：排除指定 Provider | `["together", "huggingface"]` | 同上 |
|  | `provider.allow_fallbacks` | 是否允许 Provider 故障时自动降级 | `false` | 同上 |
|  | `provider.require_parameters` | 确保 Provider 支持所有指定参数 | `true` | [API Parameters](https://openrouter.ai/docs/api/reference/parameters) |
| **数据隐私** | `provider.data_collection` | 数据收集策略（`allow` / `deny`） | `"deny"` 只使用不收集数据的 Provider | [Provider Routing](https://openrouter.ai/docs/guides/routing/provider-selection) |
|  | `provider.zdr` | Zero Data Retention（零数据保留） | `true` | 同上 |
| **消息转换** | `transforms` | 消息压缩策略 | `["middle-out"]` | [Message Transforms](https://github.com/cline/cline/discussions/743) |
| **路由策略** | `route` | 路由算法选择 | `fallback` | [Model Routing](https://openrouter.ai/docs/features/model-routing) |
|  | `models` | Model Fallback 列表 | `["model1", "model2"]` | [Model Fallbacks](https://openrouter.ai/docs/features/fallback-models) |

**使用示例：**

```tsx
// 1. OpenAI SDK 兼容模式（只支持标准参数）
import OpenAI from "openai";
const client = new OpenAI({
  baseURL: "https://openrouter.ai/api/v1",
  apiKey: process.env.OPENROUTER_API_KEY
});
// ✅ 支持：标准 OpenAI 参数
// ❌ 不支持：provider.order, transforms 等 OpenRouter 特有参数

// 2. 直接 HTTP 请求（支持所有参数）
fetch("https://openrouter.ai/api/v1/chat/completions", {
  method: "POST",
  headers: {
    "Authorization": `Bearer${OPENROUTER_API_KEY}`,
    "Content-Type": "application/json",
    "HTTP-Referer": "https://your-app.com",  // 可选，用于统计
    "X-Title": "Your App Name"
  },
  body: JSON.stringify({
    model: "anthropic/claude-3.5-sonnet",
    messages: [{ role: "user", content: "Hello" }],
    // ✅ 支持 OpenRouter 特有参数
    provider: {
      order: ["Anthropic", "Together"],
      data_collection: "deny"
    },
    transforms: ["middle-out"]
  })
});

// 3. OpenRouter SDK（推荐，自动处理 headers）
import { OpenRouter } from "@openrouter/sdk";
const router = new OpenRouter({ apiKey: OPENROUTER_API_KEY });
// ✅ 支持所有参数 + 自动处理 headers + 类型安全
```

---

**0G Router 对应实现（分阶段）：**

| 阶段 | 实现内容 | 支持的使用方式 | 优先级 | 说明 |
| --- | --- | --- | --- | --- |
| **Phase 1: MVP** | Web Dashboard + HTTP API | Web 管理 + 直接 HTTP 请求（fetch/curl） | P0 | 最小可用产品，覆盖核心场景 |
|  | - Web Dashboard（账户管理、API Key、余额、统计） | ✅ | P0 |  |
|  | - OpenAI 兼容 API（`/v1/chat/completions`） | ✅ | P0 |  |
|  | - 支持标准 OpenAI 参数 | ✅ | P0 | 兼容 OpenAI SDK |
|  | - 支持 0G Router 特有参数（通过 HTTP body） | ✅ | P0 | `provider_address`, `route_preference` 等 |
| **Phase 2: SDK** | 官方 TypeScript/Python SDK | 0G Router SDK | P2 | 提升开发体验 |
|  | - 类型安全的 TypeScript SDK |  | P2 | 自动补全、类型检查 |
|  | - Python SDK |  | P2 | 支持 Python 生态 |
|  | - 自动处理签名式 API Key |  | P2 | 简化认证流程 |
|  | - 内置 TEE 验证 |  | P2 | 自动验证 Provider 响应签名 |

**0G Router 特有参数（通过 HTTP 请求）：**

```tsx
// 0G Router 请求示例
fetch("https://0g-router.ai/v1/chat/completions", {
  method: "POST",
  headers: {
    "Authorization": `Bearer${API_KEY}`,  // 签名式 API Key
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    model: "meta-llama/llama-3.1-70b-instruct",
    messages: [{ role: "user", content: "Hello" }],

    // 0G Router 特有参数
    provider_address: "0x1234...abcd",           // 指定 Provider 地址
    route_preference: "latency",                 // 路由策略：latency/price/weighted
    provider_whitelist: ["0xaaaa...", "0xbbbb..."], // Provider 白名单
    verify_tee: true,                            // 验证 TEE 签名（默认 true）

    // 标准 OpenAI 参数
    temperature: 0.7,
    max_tokens: 1000
  })
});
```

---

### 2.4 路由功能

**OpenRouter 实现：**

OpenRouter 的核心价值在于作为”通用网关”，统一了全球主流 LLM 的访问入口。

| 功能 | 描述 | 参考 |
| --- | --- | --- |
| **统一 API** | 完全兼容 OpenAI API 规范，开发者只需更改 `base_url` 和 `api_key` 即可迁移 | [Quick Start](https://openrouter.ai/docs/quickstart) |
| **自动路由** | 提供虚拟模型 `openrouter/auto`，根据系统状态动态选择价格最低且性能足够的 Provider | [Model Routing](https://openrouter.ai/docs/features/model-routing) |
| **负载均衡** | 同一模型接入数十个底层 Provider，根据实时延迟、吞吐量、错误率自动分发流量 | [Provider Routing](https://openrouter.ai/docs/features/provider-routing) |
| **故障转移** | 首选 Provider 请求失败（502/超时）时，自动重试下一个 Provider | [Provider Routing](https://openrouter.ai/docs/features/provider-routing) |
| **Provider 偏好** | 支持指定/排除特定 Provider，支持按吞吐量或价格优先排序 | [Provider Routing](https://openrouter.ai/docs/features/provider-routing) |

**0G Router 对应实现：**

| 功能 | 实现方案 | 差异点 | 优先级 |
| --- | --- | --- | --- |
| **统一 API** | 兼容 OpenAI API 规范（`/v1/chat/completions`） | 相同 | P0 |
| **自动路由** | 支持多种策略：轮询、延迟优先、价格优先、加权 | 类似，但 Provider 来源不同 | P0 |
| **负载均衡** | 从链上合约获取 Provider 列表，本地维护健康状态 | **去中心化**：Provider 链上注册 | P0 |
| **故障转移** | 5xx/超时自动重试，4xx 不重试 | 相同 | P0 |
| **Provider 偏好** | 用户可通过参数指定路由偏好（`route_preference`） | 类似 | P2 |

---

### 2.5 Provider 健康监控

**OpenRouter 实现：**

OpenRouter 通过实时监控和智能路由来维护 Provider 的可用性和可靠性。

| 功能 | 描述 | 参考 |
| --- | --- | --- |
| **实时监控** | 持续追踪每个 Provider 的响应时间、错误率和可用性 | [Uptime Optimization](https://openrouter.ai/docs/features/uptime-optimization) |
| **被动健康检查** | 基于请求反馈判断健康状态：成功请求数 ÷ 总请求数（排除用户错误） | [Provider Routing](https://openrouter.ai/docs/features/provider-routing) |
| **30 秒熔断窗口** | 优先选择最近 30 秒内未出现重大故障的 Provider | [Provider Routing](https://openrouter.ai/docs/features/provider-routing) |
| **自动故障转移** | 上游返回错误时自动切换到其他 Provider，对用户透明 | [Model Fallbacks](https://openrouter.ai/docs/features/fallback-models) |
| **限流管理** | 监控各 Provider 的 Rate Limit 状态，避免触发限流 | [Provider Routing](https://openrouter.ai/docs/features/provider-routing) |
| **状态页面** | 提供公开的状态监控页面 | [Status](https://status.openrouter.ai/) |

**关键特点：**

- **纯被动监控**：OpenRouter 不主动发送健康检查探针，依赖实际用户请求的反馈【去要进一步确认】
- **30 秒滑动窗口**：记录每个 Provider 在过去 30 秒内的请求成功/失败情况，路由决策时参考这个窗口内的历史数据
- **流量驱动发现**：只有当有请求路由到某个 Provider 并失败时，才会知道它故障了
- **中心化可信**：由于 OpenRouter 与 Provider 是合作关系，Provider 的可信度由平台背书

**被动监控的局限性：**

- **冷启动问题**：新上线或长时间无流量的 Provider 没有健康数据
- **首个请求牺牲**：必须有用户请求失败才能发现 Provider 故障
- **低流量场景**：流量少时，故障发现延迟高（可能超过 30 秒才有请求触发）

**0G Router 对应实现：**

| 功能 | 实现方案 | 差异点 | 优先级 |
| --- | --- | --- | --- |
| **被动健康检查** | 根据转发结果记录成功/失败，计算健康分数 | 相同 | P0 |
| **熔断机制** | 连续 N 次失败后标记为不健康，暂停路由 60 秒 | 类似 | P0 |
| **自动故障转移** | 5xx/超时自动重试其他 Provider | 相同 | P0 |
| **主动健康检查** | 定期探测 Provider 的 `/health` 端点 | **我们需要** | P1 |
| **TEE 心跳验证** | 主动检查时验证 TEE 签名，确认 TEE 环境存活 | **我们独有** | P1 |
| **链上状态同步** | 监听合约事件，同步 Provider 注册/注销/Slash 状态 | **去中心化** | P1 |

**为什么 0G Router 需要主动健康检查：**

```
OpenRouter 可以只用被动监控的原因：
┌─────────────────────────────────────────────────────────────────┐
│  ✓ 流量大：每秒大量请求，故障发现延迟低（几秒内就有请求触发）       │
│  ✓ Provider 稳定：平台审核的合作伙伴，有 SLA 约束，故障率低        │
│  ✓ 首个请求失败可接受：自动重试对用户透明，体验影响小              │
└─────────────────────────────────────────────────────────────────┘

0G Router 必须使用主动健康检查的原因：
┌─────────────────────────────────────────────────────────────────┐
│  ✗ 流量可能低：初期流量少，被动监控可能几分钟才发现故障            │
│  ✗ Provider 不稳定：链上注册的任意节点，无 SLA，随时可能下线       │
│  ✗ TEE 僵尸状态：HTTP 服务正常但 TEE 崩溃，被动检查无法发现        │
│  ✗ 首个请求失败代价高：用户已经付费，失败体验差                    │
│  → 主动健康检查是必要的                       │
└─────────────────────────────────────────────────────────────────┘
```

---

### 2.6 计费功能

**OpenRouter 实现：**

| 功能 | 描述 | 参考 |
| --- | --- | --- |
| **Credit 系统** | 用户充值 USD，转换为 Credit，按使用量扣除 | [Credits](https://openrouter.ai/credits) |
| **多支付方式** | 支持信用卡（Stripe）、加密货币（Coinbase Commerce）等多种支付 | [Credits](https://openrouter.ai/credits) |
| **无加价策略** | 对绝大多数模型直接透传 Provider 原始价格，不加价 | [Pricing](https://openrouter.ai/pricing) |
| **Token 计费** | 按 prompt_tokens 和 completion_tokens 分别计费 | [Models](https://openrouter.ai/models) |
| **使用统计** | Dashboard 查看 Token 消耗和费用，API 返回精确 `usage` 字段 | [Activity](https://openrouter.ai/activity) |
| **退款政策** | 24 小时内可退款，之后不可退 | [FAQ](https://openrouter.ai/docs/faq) |

**0G Router 对应实现：**

| 功能 | 实现方案 | 差异点 | 优先级 |
| --- | --- | --- | --- |
| **Credit 系统** | 链下数据库管理，支持 0G Token 充值 | 去中心化：充值到合约而非平台账户 | P0 |
| **充值方式** | 链上转账 + Payment Layer 集成 | 多种方式：直接充值 0G Token 或通过 Payment Layer | 直接充值 0G Token ：P0 |
| 通过 Payment Layer：P1 |  |  |  |
| **计费模式** | 按 Token 数计费，实时扣除 | 相同 | P0 |
| **使用统计** | API 返回 usage 字段，Web Dashboard 查看历史 | 类似 | P1 |
| **提现/退款** | 暂不支持 | 暂不支持 |  |

**0G Router 计费架构：**

我们有一个外部的 payment layer 去支持法币/稳定币充值，并和 0G 的服务（storage，compute）对接，因此 router 中只需支持原生代币即可。

**核心设计：**

1. **Router 拥有独立的 Credit 系统**
    - 用户充值 0G Token → 转换为 Credit
    - 请求时按 Credit 扣费
    - 仅支持 0G Token 直接充值（保持简单）
2. **Payment Layer 是上游充值通道**
    - 支持法币、稳定币等多种支付方式
    - 用户在 Payment Layer 充值后，可将余额划转为 Router Credit
    - Router 不直接处理法币，降低复杂度
3. **两种充值路径**：
    - **Web3 用户**：0G Token → Router Credit（直接）
    - **Web2 用户**：法币/稳定币 → Payment Layer → Router Credit（间接）

---

### 2.7 API 认证与密钥管理

**OpenRouter 实现：**

| 功能 | 描述 | 参考 |
| --- | --- | --- |
| **API Key 生成** | Web Dashboard 生成，可命名、删除 | [API Keys](https://openrouter.ai/docs/api-reference/authentication) |
| **API Key 格式** | 随机字符串（如 `sk-or-v1-xxx`） | - |
| **密钥管理** | 用户可在 Web 界面查看列表、revoke | [Settings/Keys](https://openrouter.ai/settings/keys) |
| **密钥安全** | 与 GitHub 合作扫描泄露密钥，邮件通知 | - |
| **请求认证** | Bearer Token，`Authorization: Bearer $API_KEY` | [Authentication](https://openrouter.ai/docs/api-reference/authentication) |

**0G Router 对应实现：**

OpenRouter 使用传统的随机字符串作为 API Key，而 0G Router 可以采用**签名式 API Key**

| 功能 | 实现方式 | 区别 | 优先级 |
| --- | --- | --- | --- |
| **API Key 生成** | 用户对消息签名（包含 id、nonce、过期时间， ） | 使用钱包签名生成 | P0 |
| **API Key 格式** | `{ message: {...}, signature: "0x..." }` 的 Base64 编码 | 可验证、可追溯、可撤销 | P0 |
| **密钥管理** | Web Dashboard 显示已创建的 API Key 列表，支持 revoke | 类似：服务器保存 key id、过期时间、是否被撤销 | P0 |
| **请求认证** | Header 中携带签名式 API Key，Router 验证签名和状态 |  | P0 |
| **密钥撤销** | 用户在 Dashboard 点击 revoke，服务器标记为失效 | 类似 | P0 |

---

### 2.8 服务验证与隐私

**OpenRouter 实现：**

| 功能 | 描述 | 参考 |
| --- | --- | --- |
| **Provider 准入** | 平台人工审核，筛选合作的 Provider | [Models](https://openrouter.ai/models) |
| **响应可信度** | 信任 Provider 返回的结果，无额外验证 | - |
| **数据隐私** | 默认不记录 Prompt/Completion，可选日志换 1% 折扣 | [Privacy](https://openrouter.ai/docs/features/privacy-controls) |

**0G Router 对应实现：**

| 功能 | 实现方案 | 差异点 | 优先级 |
| --- | --- | --- | --- |
| **Provider 准入** | 链上注册 + TEE 认证（`teeSignerAcknowledged=true`） | **去中心化准入**：无需平台审核 | 已完成 |
| **响应可信度** | TEE 签名验证，确保结果未被篡改 | **可验证推理**：硬件级保证 | 已完成 |
| **数据隐私** | TEE 环境保护，数据不可被外部访问 | **硬件级隐私**：比”承诺不记录”更可信 | 已完成 |

---

### 2.9 开发者生态与高级集成

**OpenRouter 实现：**

| 功能 | 描述 | 参考 |
| --- | --- | --- |
| **OAuth PKCE 授权** | 第三方 App 通过 OAuth 授权使用用户余额，支持用户代付模式 | [OAuth PKCE](https://openrouter.ai/docs/features/oauth-pkce) |
| **Provisioning API** | 为企业客户提供编程式创建/管理 API Key 的能力，支持 B2B/多租户场景 | [API Reference](https://openrouter.ai/docs/api-reference/provisioning) |
| **BYOP (Provider 选择)** | 允许用户在请求中指定或排除特定 Provider，实现更精细的控制 | [Provider Routing](https://openrouter.ai/docs/features/provider-routing) |
| **应用排行榜** | 统计 App Token 使用量，首页展示排行榜 | [Rankings](https://openrouter.ai/rankings) |
| **归因 Header** | 要求携带 `HTTP-Referer` 和 `X-Title` 标识应用 | [API Reference](https://openrouter.ai/docs/api-reference/overview) |
| **免费模型** | 提供社区赞助的免费推理服务（有速率限制） | [Free Models](https://openrouter.ai/models?q=free) |

---

### 2.9.1 OAuth PKCE 授权流（用户代付模式）

**使用场景：**
第三方应用集成 0G Router，用户使用自己的 Router 余额支付推理费用，而非由应用开发者垫付。

**OpenRouter 实现方式：**
1. App 引导用户访问 OpenRouter 授权页面
2. 用户登录并授权 App 访问其账户
3. App 获得 Access Token，代表用户调用 API
4. 费用从用户的 OpenRouter 余额扣除

**0G Router 实施方案：**

| 功能 | 实现方案 | 差异点 | 优先级 |
| --- | --- | --- | --- |
| **授权流程** | 支持 OAuth 2.0 PKCE 流程，用户在 Router Dashboard 授权第三方 App | 需实现 OAuth 服务器 | P2 |
| **Scope 控制** | 用户可控制授权范围（只读余额 / 允许调用推理 API / 访问历史记录） | 细粒度权限控制 | P2 |
| **余额扣费** | 第三方 App 调用时，从授权用户的余额扣费 | 相同：用户代付 | P2 |
| **使用审计** | 用户可在 Dashboard 查看第三方 App 的消费记录 | 透明化消费 | P2 |
| **授权撤销** | 用户可随时撤销 App 的访问权限 | 相同 | P2 |

**典型集成流程：**

```
1. 第三方 App 注册为 0G Router OAuth Client（获得 client_id）
2. 用户在 App 中点击"连接 0G Router"
3. 跳转到 Router 授权页面（带 PKCE challenge）
4. 用户登录钱包并授权 App
5. Router 重定向回 App，返回授权码
6. App 使用授权码换取 Access Token
7. App 使用 Access Token 代表用户调用推理 API
8. 费用从用户余额扣除，用户可在 Dashboard 查看 App 消费
```

---

### 2.9.2 Provisioning API（企业多租户管理）

**使用场景：**
企业客户（如 SaaS 平台）需要为其用户批量创建和管理 API Key，实现多租户架构。

**OpenRouter 实现方式：**
- 提供 `/api/v1/keys` 端点，支持编程式创建/列出/撤销 API Key
- 企业账户可批量管理子账户的 Key
- 支持设置 Key 的使用配额和过期时间

**0G Router 实施方案：**

| 功能 | 实现方案 | 差异点 | 优先级 |
| --- | --- | --- | --- |
| **Key 创建 API** | `POST /api/v1/keys/create` - 编程式创建签名式 API Key | 结合钱包签名机制 | P2 |
| **Key 列表查询** | `GET /api/v1/keys` - 查询账户下所有 API Key | 相同 | P2 |
| **Key 撤销 API** | `DELETE /api/v1/keys/:id` - 撤销指定 Key | 相同 | P2 |
| **Key 配额限制** | 支持为每个 Key 设置使用配额（Token 上限、有效期） | 相同 | P2 |
| **子账户管理** | 主账户可为子账户（如企业的客户）创建独立 Key | 相同 | P2 |

**API 示例：**

```bash
# 创建新的 API Key
POST /api/v1/keys/create
Authorization: Bearer <MASTER_KEY>
{
  "name": "Customer-Alice-Key",
  "quota": {
    "max_tokens": 1000000,
    "expires_at": "2025-12-31T23:59:59Z"
  }
}

# 响应
{
  "key_id": "key_abc123",
  "api_key": "sk-0g-...",
  "created_at": "2025-01-15T10:00:00Z"
}
```

---

### 2.9.3 BYOP - Bring Your Own Provider

**使用场景：**
用户希望直接指定使用某个特定 Provider，而非由 Router 自动选择。

**OpenRouter 实现方式：**
- 支持请求参数 `provider.order`：按偏好排序 Provider
- 支持 `provider.allow` / `provider.deny`：白名单/黑名单过滤
- 支持 `provider.quantizations`：指定量化版本

**0G Router 实施方案：**

| 功能 | 实现方案 | 差异点 | 优先级 |
| --- | --- | --- | --- |
| **指定 Provider** | 请求参数 `provider_address`：直接指定 Provider 链上地址 |  | P1 |
| **Provider 白名单** | 请求参数 `provider_whitelist`：仅从白名单中选择 | 类似 OpenRouter 的 `allow` | P2 |
| **Provider 黑名单** | 请求参数 `provider_blacklist`：排除指定 Provider | 类似 OpenRouter 的 `deny` | P2 |
| **路由偏好** | 请求参数 `route_preference`：`latency` / `price` / `weighted` | 相同 | P1 |
| **直连模式** | 用户可选择绕过 Router，直接与 Provider 交互（链上验证） | **0G 独有**：完全去中心化 | P2 |

**请求示例：**

```json
POST /v1/chat/completions
{
  "model": "meta-llama/Llama-3.1-70B-Instruct",
  "messages": [...],
  "provider_address": "0x1234567890abcdef...",  // 指定 Provider
  "route_preference": "latency",                 // 或让 Router 自动选择
  "provider_blacklist": ["0xabcd...", "0xef01..."]  // 排除某些 Provider
}
```

---

### 2.10 增值服务与高级功能

### 2.10.1 模型变体 (Model Variants)

OpenRouter 通过模型名后缀（如 `:nitro`, `:extended`）提供不同的路由策略，无需修改复杂的请求参数。

**OpenRouter 实现：**

| 变体后缀 | 功能定义 | 参考 |
| --- | --- | --- |
| **:extended** | 支持超长上下文（Extended Context Window）的版本 | [Models](https://openrouter.ai/models) |
| **:exacto** | 强制不使用任何 Prompt 优化或压缩，原样发送 | - |
| **:thinking** | 针对带有 CoT（思维链）能力的推理模型（如 o1, DeepSeek-R1） | [Models](https://openrouter.ai/models) |
| **:online** | 自动在 Prompt 前增加 Web 搜索结果 | [Online Models](https://openrouter.ai/models?q=online) |
| **:nitro** | 路由到当前**吞吐量（Throughput）**最高的 Provider | [Nitro](https://openrouter.ai/docs/features/nitro) |

**0G Router 对应实现：**

| 功能 | 实现方案 | 差异点 | 优先级 |
| --- | --- | --- | --- |
| **扩展上下文** | 识别 Provider 声明的最大 Context Window，自动路由 | 从链上 Provider 注册信息读取 | P1 |
| **透明转发** | 默认原样转发，不做 Prompt 优化 | 0G 本身就是透明转发，作为默认特性 | P0 |
| **推理模型标识** | 在 Dashboard UI 对推理型模型（CoT）做特殊标识 | 类似 | P1 |
| **联网搜索** | 集成搜索 API，Prompt 前自动补充搜索结果 | 初期可不做 | P3 |
| **极速模式 (Nitro)** | 基于被动监控的 Token/s 数据，路由到吞吐量最高的 Provider | 类似：基于实时监控数据 | P1 |
| **模型后缀支持** | 支持通过 API 模型名后缀快速切换路由策略（如 `llama-3:nitro`） | 简化用户体验 | P2 |

---

### 2.10.2 核心功能增强 (Core Features)

这些是网关层的增值服务，解决了不同模型协议不统一、输出不稳定的痛点。

**OpenRouter 实现：**

| 功能 | 描述 | OpenRouter 控制 | 参考 |
| --- | --- | --- | --- |
| **Presets** | 保存常用的 System Prompt、Temperature 等配置 | ✅ **自己实现**：Dashboard 功能 | [Presets](https://openrouter.ai/docs/features/presets) |
| **Tool Calling** | 统一各模型的 Function Calling 格式，兼容 OpenAI 标准 | ⚠️ **适配层**：接受 OpenAI 格式并转换为各 Provider 的原生格式，但依赖模型本身支持 | [Tool Use](https://openrouter.ai/docs/api-reference/responses-api-alpha/tool-calling) |
| **Structured Outputs** | 支持模型返回符合 JSON Schema 的输出 | ⚠️ **筛选**：只有特定模型支持（OpenAI 4o, Fireworks），OpenRouter 提供统一接口 | [Structured Outputs](https://openrouter.ai/announcements/structured-outputs-and-free-gemini-flash-20) |
| **Response Healing** | 自动修复格式错误的 JSON 响应（缺少括号、多余逗号等） | ✅ **自己实现**：OpenRouter Plugin，独立于 Structured Outputs | [Response Healing](https://openrouter.ai/announcements/response-healing-reduce-json-defects-by-80percent) |
| **Message Transforms** | 自动压缩上下文，如 **Middle-out**（压缩中间信息保留首尾） | ✅ **自己实现**：OpenRouter 主动处理消息，默认启用 | [Transforms](https://github.com/cline/cline/discussions/743) |
| **Multi-modal** | 支持 Vision（图片）、Audio、Video、PDF 输入 | ⚠️ **路由层**：提供统一接口并筛选支持的模型，实际处理由 Provider 完成 | [Multimodal](https://openrouter.ai/docs/features/multimodal/overview) |
| **KV Cache** | 透传底层 Provider 的 Context Caching 功能 | 🔵 **透传**：通过粘性路由让请求命中同一 Provider 的缓存 | [Provider Routing](https://openrouter.ai/docs/features/provider-routing) |

**0G Router 对应实现：**

| 功能 | 实现方案 | OpenRouter 控制方式 | 0G Router 差异点 | 优先级 |
| --- | --- | --- | --- | --- |
| **预设配置** | Dashboard 功能，保存常用配置，方便用户测试模型 | ✅ 自己实现 | 类似 | P2 |
| **工具调用** | 确保兼容 OpenAI 的 Function Calling 格式，透传支持 | ⚠️ 适配层 | **重要**：非常关键的功能 | P1 |
| **结构化输出** | 依赖底层 Provider 支持 JSON Schema 的模型 | ⚠️ 筛选 | 筛选并标注支持的 Provider | P1 |
| **响应修复** | 实现 JSON 语法修复层（可选的 Plugin 功能） | ✅ 自己实现 | 可作为可选的高级功能 | P2 |
| **消息转换** | 实现 Middle-out 等压缩策略，节省用户费用 | ✅ 自己实现 | 可选功能，帮助用户降低成本 | P2 |
| **多模态支持** | 透传支持，取决于底层 Provider 能力 | ⚠️ 路由层 | 相同 | P2 |
| **KV Cache** | 粘性路由实现（相同 Prompt 路由到相同 Provider） | 🔵 透传 | **链路优化** | P2 |

---

## 4. 参考资料

- [OpenRouter API 文档](https://openrouter.ai/docs)
- [OpenRouter 模型列表](https://openrouter.ai/models)
- [OpenRouter 路由机制](https://openrouter.ai/docs#model-routing)
- [OpenRouter OAuth 集成](https://openrouter.ai/docs#oauth)