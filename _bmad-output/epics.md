---
stepsCompleted: [1, 2, 3, 4]
inputDocuments:
  - '/home/raven/workspace/bmad/_bmad-output/prd.md'
  - '/home/raven/workspace/bmad/_bmad-output/architecture.md'
lastUpdated: '2025-12-26'
totalEpics: 7
totalStories: 43
validationStatus: 'passed'
validationDate: '2025-12-26'
---

# 0G Router - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for 0G Router, decomposing the requirements from the PRD and Architecture requirements into implementable stories.

## Requirements Inventory

### Functional Requirements

**1. AI 推理服务能力 (FR1-FR5)**
- FR1: 用户可以通过 OpenAI 兼容的 `/v1/chat/completions` 接口请求 AI 推理服务
- FR2: 用户可以通过 `/v1/models` 接口查询可用的模型列表
- FR3: 用户可以使用流式输出 (SSE) 接收推理响应
- FR4: 系统返回标准 OpenAI 格式的响应 (包含 id, choices, usage)
- FR5: 用户可以在响应中获得 Token 使用量统计 (prompt_tokens, completion_tokens, total_tokens)

**2. 账户与钱包管理能力 (FR6-FR12)**
- FR6: 用户可以通过 MetaMask 连接钱包进行身份验证
- FR7: 用户可以查看当前连接的钱包地址
- FR8: 用户可以从钱包向 Main Account 充值 0G Token
- FR9: 用户可以从 Main Account 提现 0G Token 到钱包
- FR10: 用户可以查询 Main Account 的当前余额
- FR11: 系统可以监听链上充值事件并更新用户 Main Account 余额
- FR12: 用户可以在 Main Account 余额低于阈值时收到预警通知 (邮件/Webhook)

**3. 认证与授权能力 (FR13-FR19)**
- FR13: 用户可以使用钱包签名生成 Signature-based API Key
- FR14: 用户可以列出自己账户下的所有 API Keys
- FR15: 用户可以撤销指定的 API Key
- FR16: 系统可以验证 API Key 的有效性和过期状态
- FR17: API Key 可以设置过期时间 (默认 90 天)
- FR18: 所有 AI 推理请求必须通过有效的 API Key 进行认证
- FR19: 系统可以拒绝使用无效或过期 API Key 的请求

**4. 路由与 Provider 管理能力 (FR20-FR28)**
- FR20: 系统可以从 0G 链上合约同步 Provider 注册列表
- FR21: 系统只将请求路由到 TEE 认证的 Provider (`teeSignerAcknowledged=true`)
- FR22: 系统可以查询 Provider 的详细信息 (地址、TEE 公钥、状态)
- FR23: 系统可以使用负载均衡策略 (轮询) 选择 Provider
- FR24: 系统可以在 Provider 请求失败时自动故障转移到其他 Provider
- FR25: 系统可以重试失败的请求 (5xx 或超时)
- FR26: 系统可以根据请求结果进行被动健康检查
- FR27: 系统可以在 Provider 连续失败时触发熔断机制
- FR28: 系统可以管理 Provider 状态 (健康/故障/熔断)

**5. 透明度与追溯能力 (FR29-FR35)**
- FR29: 用户可以通过 chat_id 查询请求的详细 trace 信息
- FR30: 系统返回的 trace 信息包含 Provider ID 和地址
- FR31: 系统返回的 trace 信息包含路由决策路径 (候选 Provider 列表)
- FR32: 系统返回的 trace 信息包含详细计费拆分 (tokens 使用、费用、provider_fee、router_margin)
- FR33: 系统可以记录每个推理请求的 TEE 签名
- FR34: 系统可以在 trace 信息中返回 TEE 签名 (供用户后验)
- FR35: 系统可以提供 Provider 的 TEE 公钥信息 (通过合约查询)

**6. 计费与结算能力 (FR36-FR46)**
- FR36: 系统可以维护用户的 Credit 余额 (链下数据库)
- FR37: 系统可以根据 Token 使用量实时扣除用户 Credit
- FR38: 系统可以在用户 Credit 余额不足时拒绝请求并返回错误
- FR39: 系统可以保证计费事务的原子性 (避免超扣或漏扣)
- FR40: 系统可以为每个 Provider 创建独立的 Sub-Account
- FR41: 系统可以在 Sub-Account 余额低于阈值时自动从 Main Account 充值
- FR42: 系统可以计算动态充值金额 (基于预估使用量)
- FR43: 系统可以在 Sub-Account 连续 30 天无使用时自动触发 Refund
- FR44: 系统可以调用链上合约进行 Sub-Account 充值和 Refund 操作
- FR45: 系统可以执行每日批量对账 (比对链下 Credit 扣费与链上 Provider 扣费)
- FR46: 系统可以在发现对账差异时生成告警日志

**7. 用户界面能力 (FR47-FR50)**
- FR47: 用户可以通过 Web 界面连接钱包登录
- FR48: 用户可以在 Dashboard 中查看 Main Account 余额
- FR49: 用户可以在 Dashboard 中创建、列出和撤销 API Keys
- FR50: 用户可以在 Dashboard 中访问基础使用说明和 API 文档链接

### Non-Functional Requirements

**Performance (性能)**
- NFR-P1: `/v1/chat/completions` 端点的路由决策延迟必须 < 10ms (p99)
- NFR-P2: 端到端延迟增加 (Router 引入的额外延迟) 必须 < 50ms (p99)
- NFR-P3: 系统单实例必须支持 >= 1000 QPS (每秒查询数)
- NFR-P4: 连接池复用率必须 > 80% (减少与 Provider 的握手开销)
- NFR-P5: Web Dashboard 页面加载时间必须 < 2 秒 (首次内容绘制)
- NFR-P6: 钱包连接和签名操作响应时间 < 5 秒

**Security (安全性)**
- NFR-S1: 所有 API 端点必须要求认证 (API Key 或钱包签名)
- NFR-S2: 所有通信必须通过 HTTPS 加密
- NFR-S3: 敏感数据 (私钥、签名) 禁止持久化到磁盘
- NFR-S4: 用户密码和 API Keys 必须使用行业标准加密 (如 bcrypt, Argon2)
- NFR-S5: 系统记录的 TEE 签名验证通过率必须 = 100% (所有记录的签名都必须有效)
- NFR-S6: 系统必须拒绝来自非 TEE 认证 Provider 的响应
- NFR-S7: 用户只能访问自己的账户数据和 API Keys
- NFR-S8: 无效或过期的 API Key 必须在 100ms 内被拒绝
- NFR-S9: 系统必须防护常见 Web 攻击 (SQL 注入、XSS、CSRF)
- NFR-S10: 与 0G 智能合约的交互必须经过 gas 限制保护 (防止无限 gas 消耗)
- NFR-S11: 钱包签名必须在前端生成,私钥永不传输到服务器

**Reliability (可靠性)**
- NFR-R1: 系统整体可用性必须 >= 99.9% (每月停机时间 < 43 分钟)
- NFR-R2: Provider 故障转移时间必须 < 1 秒 (用户无感知)
- NFR-R3: 系统必须支持平滑重启 (不丢失进行中的请求)
- NFR-R4: 系统必须支持无状态设计 (任何实例可随时重启)
- NFR-R5: Credit 扣费必须具有事务原子性 (全部成功或全部失败,无部分扣费)
- NFR-R6: Sub-Account 充值操作必须具有幂等性 (重复调用不会重复扣费)
- NFR-R7: 链上链下对账差异必须在 24 小时内被检测和报警
- NFR-R8: 所有 5xx 和超时错误必须自动重试 (最多 3 次)
- NFR-R9: 系统必须在所有 Provider 不可用时返回明确的错误信息 (503 Service Unavailable)
- NFR-R10: 所有关键错误必须记录到日志系统 (包含请求 ID、时间戳、错误详情)

**Scalability (可扩展性)**
- NFR-SC1: 系统必须支持水平扩展 (增加实例线性提升 QPS)
- NFR-SC2: 系统必须支持 10x 用户增长,性能下降 < 10%
- NFR-SC3: 单个 Provider 故障不应影响整体系统吞吐量 > 20%
- NFR-SC4: 系统必须支持动态添加 Provider (无需重启服务)
- NFR-SC5: 系统必须支持至少 100 个并发活跃 Provider
- NFR-SC6: Credit 数据库必须支持分片或读写分离 (应对高并发)
- NFR-SC7: 对账任务必须支持并行处理 (缩短对账时间)

**Integration (集成)**
- NFR-I1: `/v1/chat/completions` 必须 100% 兼容 OpenAI API 规范 (所有核心参数)
- NFR-I2: 响应格式必须与 OpenAI API 完全一致 (字段名、数据类型、结构)
- NFR-I3: 错误码必须遵循 OpenAI API 错误码标准 (如 `invalid_api_key`, `rate_limit_exceeded`)
- NFR-I4: 用户只需修改 `base_url` 和 `api_key` 即可从 OpenAI 迁移 (无需代码重构)
- NFR-I5: 系统必须每 5 分钟同步一次 Provider 列表 (保持最新状态)
- NFR-I6: 合约调用失败必须重试 (指数退避,最多 5 次)
- NFR-I7: 系统必须监听链上充值事件 (实时更新用户余额)
- NFR-I8: 必须支持 MetaMask 浏览器插件 (桌面和移动浏览器)
- NFR-I9: 钱包连接必须使用标准 EIP-1193 协议

### Additional Requirements

**技术栈与基础设施 (来自 Architecture.md):**
- Go 1.24.0 + Gin v1.10.0 Web Framework
- GORM v1.25.11 + MySQL 数据库
- go-ethereum v1.14.12 + 0G SDK 用于链上交互
- 三层架构: Handler → Ctrl → Proxy
- Logrus v1.9.3 结构化日志 + Prometheus v1.19.1 指标监控
- 项目结构参考 `/home/raven/workspace/0g/0g-serving-broker/api`

**性能优化要求 (来自 Architecture.md):**
- Provider Registry 使用纯内存缓存 (In-Memory Map + RWMutex)
- 后台 goroutine 每 5 分钟同步链上 Provider 列表
- HTTP Client 全局单例启用 KeepAlive 和连接池复用
- 路由决策使用内存数据结构 (map + slice)
- Trace 日志异步写入,不阻塞请求处理

**UI 设计参考:**
- 参考 OpenRouter (https://openrouter.ai) 的用户界面设计模式和交互流程
- OpenRouter 核心特性: 简洁的仪表板、API Key 管理界面、使用统计面板、模型选择配置、清晰的文档结构
- 目标: 提供类似的用户体验,降低开发者的学习曲线

### FR Coverage Map

**Epic 1: 用户认证与 API Key 管理**
- FR6: 用户可以通过 MetaMask 连接钱包进行身份验证
- FR7: 用户可以查看当前连接的钱包地址
- FR13: 用户可以使用钱包签名生成 Signature-based API Key
- FR14: 用户可以列出自己账户下的所有 API Keys
- FR15: 用户可以撤销指定的 API Key
- FR16: 系统可以验证 API Key 的有效性和过期状态
- FR17: API Key 可以设置过期时间 (默认 90 天)
- FR18: 所有 AI 推理请求必须通过有效的 API Key 进行认证
- FR19: 系统可以拒绝使用无效或过期 API Key 的请求

**Epic 2: 账户充值与余额管理**
- FR8: 用户可以从钱包向 Main Account 充值 0G Token
- FR9: 用户可以从 Main Account 提现 0G Token 到钱包
- FR10: 用户可以查询 Main Account 的当前余额
- FR11: 系统可以监听链上充值事件并更新用户 Main Account 余额
- FR12: 用户可以在 Main Account 余额低于阈值时收到预警通知 (邮件/Webhook)

**Epic 3: 基础 AI 推理服务 (MVP)**
- FR1: 用户可以通过 OpenAI 兼容的 `/v1/chat/completions` 接口请求 AI 推理服务
- FR2: 用户可以通过 `/v1/models` 接口查询可用的模型列表
- FR3: 用户可以使用流式输出 (SSE) 接收推理响应
- FR4: 系统返回标准 OpenAI 格式的响应 (包含 id, choices, usage)
- FR5: 用户可以在响应中获得 Token 使用量统计 (prompt_tokens, completion_tokens, total_tokens)
- FR18: 所有 AI 推理请求必须通过有效的 API Key 进行认证
- FR19: 系统可以拒绝使用无效或过期 API Key 的请求
- FR20: 系统可以从 0G 链上合约同步 Provider 注册列表
- FR21: 系统只将请求路由到 TEE 认证的 Provider (`teeSignerAcknowledged=true`)
- FR22: 系统可以查询 Provider 的详细信息 (地址、TEE 公钥、状态)
- FR23: 系统可以使用负载均衡策略 (轮询) 选择 Provider
- FR36: 系统可以维护用户的 Credit 余额 (链下数据库)
- FR37: 系统可以根据 Token 使用量实时扣除用户 Credit
- FR38: 系统可以在用户 Credit 余额不足时拒绝请求并返回错误
- FR39: 系统可以保证计费事务的原子性 (避免超扣或漏扣)

**Epic 4: 高级路由与健康管理**
- FR24: 系统可以在 Provider 请求失败时自动故障转移到其他 Provider
- FR25: 系统可以重试失败的请求 (5xx 或超时)
- FR26: 系统可以根据请求结果进行被动健康检查
- FR27: 系统可以在 Provider 连续失败时触发熔断机制
- FR28: 系统可以管理 Provider 状态 (健康/故障/熔断)

**Epic 5: Provider Sub-Account 管理与结算**
- FR40: 系统可以为每个 Provider 创建独立的 Sub-Account
- FR41: 系统可以在 Sub-Account 余额低于阈值时自动从 Main Account 充值
- FR42: 系统可以计算动态充值金额 (基于预估使用量)
- FR43: 系统可以在 Sub-Account 连续 30 天无使用时自动触发 Refund
- FR44: 系统可以调用链上合约进行 Sub-Account 充值和 Refund 操作
- FR45: 系统可以执行每日批量对账 (比对链下 Credit 扣费与链上 Provider 扣费)
- FR46: 系统可以在发现对账差异时生成告警日志

**Epic 6: 请求追溯与透明度**
- FR29: 用户可以通过 chat_id 查询请求的详细 trace 信息
- FR30: 系统返回的 trace 信息包含 Provider ID 和地址
- FR31: 系统返回的 trace 信息包含路由决策路径 (候选 Provider 列表)
- FR32: 系统返回的 trace 信息包含详细计费拆分 (tokens 使用、费用、provider_fee、router_margin)
- FR33: 系统可以记录每个推理请求的 TEE 签名
- FR34: 系统可以在 trace 信息中返回 TEE 签名 (供用户后验)
- FR35: 系统可以提供 Provider 的 TEE 公钥信息 (通过合约查询)

**Epic 7: Web Dashboard 用户界面**
- FR47: 用户可以通过 Web 界面连接钱包登录
- FR48: 用户可以在 Dashboard 中查看 Main Account 余额
- FR49: 用户可以在 Dashboard 中创建、列出和撤销 API Keys
- FR50: 用户可以在 Dashboard 中访问基础使用说明和 API 文档链接
- FR14: 用户可以列出自己账户下的所有 API Keys (前端展示)
- FR15: 用户可以撤销指定的 API Key (前端操作)

---

## Epic List

### Epic 1: 用户认证与 API Key 管理
用户能够通过 MetaMask 钱包建立身份，使用钱包签名生成 API Keys，管理多个 API Keys (列出、撤销)，并为使用 AI 推理服务做好准备。系统能够验证 API Key 的有效性和过期状态，拒绝无效请求。

**FRs covered:** FR6, FR7, FR13, FR14, FR15, FR16, FR17, FR18, FR19

**NFRs addressed:**
- NFR-S1: 所有 API 端点要求认证
- NFR-S7: 用户只能访问自己的数据
- NFR-S8: 无效 API Key 在 100ms 内拒绝
- NFR-S11: 钱包签名在前端生成
- NFR-I8: 支持 MetaMask 浏览器插件
- NFR-I9: 使用标准 EIP-1193 协议

**技术要点:**
- MetaMask 钱包集成 (使用 EIP-1193 协议)
- EIP-712 钱包签名生成 API Key
- API Key 验证中间件 (Bearer Token)
- API Key 过期策略 (默认 90 天，可配置)
- SHA-256 哈希存储 API Key (高性能验证)

**依赖:** 无 (完全独立的 Epic)

---

### Epic 2: 账户充值与余额管理
用户能够从钱包向 Main Account 充值 0G Token，从 Main Account 提现到钱包，查询余额，并接收余额低于阈值时的预警通知，为持续使用服务提供资金保障。

**FRs covered:** FR8, FR9, FR10, FR11, FR12

**NFRs addressed:**
- NFR-S10: 合约交互有 gas 限制保护
- NFR-R6: 充值操作幂等性
- NFR-I6: 合约调用失败重试 (指数退避)
- NFR-I7: 监听链上充值事件

**技术要点:**
- 0G Chain Account Management 合约集成
- 链上充值/提现交易 (使用 go-ethereum)
- 链上事件监听 (deposit 事件实时更新余额)
- 余额预警通知 (邮件/Webhook)
- 幂等性保证 (事件去重机制)

**依赖:** Epic 1 (需要用户认证)

---

### Epic 3: 基础 AI 推理服务 (MVP)
用户能够使用 API Key 发起 AI 推理请求，获得 OpenAI 完全兼容的响应 (包括流式输出)。系统能够从链上同步 TEE Provider 列表，使用轮询策略路由请求，实时扣除用户 Credit，保证计费原子性。

**FRs covered:** FR1, FR2, FR3, FR4, FR5, FR18, FR19, FR20, FR21, FR22, FR23, FR36, FR37, FR38, FR39

**NFRs addressed:**
- NFR-P1: 路由决策延迟 < 10ms (p99)
- NFR-P2: 端到端延迟增加 < 50ms (p99)
- NFR-P3: 单实例 >= 1000 QPS
- NFR-P4: 连接池复用率 > 80%
- NFR-S6: 拒绝非 TEE Provider 响应
- NFR-R4: 无状态设计
- NFR-R5: Credit 扣费事务原子性
- NFR-SC1: 支持水平扩展
- NFR-SC4: 动态添加 Provider (无需重启)
- NFR-I1: 100% OpenAI API 兼容
- NFR-I2: 响应格式完全一致
- NFR-I3: 错误码遵循 OpenAI 标准
- NFR-I4: 用户只需改 base_url 和 api_key
- NFR-I5: 每 5 分钟同步 Provider 列表

**技术要点:**
- OpenAI 兼容端点: `POST /v1/chat/completions`, `GET /v1/models`
- Server-Sent Events (SSE) 流式响应
- 纯内存 Provider Registry (In-Memory Map + RWMutex)
- 后台 goroutine 每 5 分钟同步链上 Provider (只选 `teeSignerAcknowledged=true`)
- 轮询负载均衡 (Round-Robin with atomic counter)
- HTTP Client 全局单例 + 连接池 (KeepAlive)
- 链下 Credit 数据库 (GORM + MySQL)
- 实时扣费 (事务原子性，Pre-Deduct → Confirm 模式)

**依赖:** Epic 1 (API Key 认证), Epic 2 (Credit 余额)

---

### Epic 4: 高级路由与健康管理
系统能够在 Provider 请求失败时自动故障转移到其他 Provider，重试失败请求 (5xx/超时)，根据请求结果进行被动健康检查，在连续失败时触发熔断机制，管理 Provider 状态 (健康/故障/熔断)，提升服务可靠性。

**FRs covered:** FR24, FR25, FR26, FR27, FR28

**NFRs addressed:**
- NFR-R1: 系统可用性 >= 99.9%
- NFR-R2: Provider 故障转移 < 1 秒
- NFR-R8: 5xx/超时自动重试 (最多 3 次)
- NFR-R9: 所有 Provider 不可用时返回 503
- NFR-SC3: 单个 Provider 故障影响 < 20%

**技术要点:**
- 故障转移逻辑 (5xx/超时自动重试其他 Provider)
- 被动健康检查 (根据请求结果更新 Provider 状态)
- 熔断器机制 (连续 N 次失败 → 熔断 M 分钟)
- Provider 状态机: `healthy → unhealthy → circuit_open → half_open → healthy`
- 指数退避重试策略

**依赖:** Epic 3 (增强其路由可靠性)

---

### Epic 5: Provider Sub-Account 管理与结算
系统能够为每个 Provider 自动创建 Sub-Account，监控余额并在低于阈值时自动从 Main Account 充值，计算动态充值金额 (基于预估使用量)，在 30 天无使用时自动 Refund，执行每日批量对账并在发现差异时告警，降低 gas 成本并提高资金利用率。

**FRs covered:** FR40, FR41, FR42, FR43, FR44, FR45, FR46

**NFRs addressed:**
- NFR-R6: Sub-Account 充值幂等性
- NFR-R7: 对账差异 24 小时内检测和报警
- NFR-SC7: 对账任务并行处理

**技术要点:**
- Provider Sub-Account 自动创建 (0G Compute Network Account Management)
- 动态充值策略: `if balance < threshold then topup = estimated_daily_usage * 3`
- 自动 Refund 机制: 30 天无使用 → refund → 24h 锁定期 → Main Account
- 每日批量对账任务 (链下 Credit 扣费 vs 链上 Provider 扣费)
- 差异告警日志 (Prometheus Alert + 邮件/Webhook)

**依赖:** Epic 2 (Main Account 资金), Epic 3 (Provider 使用量数据)

---

### Epic 6: 请求追溯与透明度
用户能够通过 chat_id 查询请求的详细 trace 信息，包括 Provider ID/地址、路由决策路径、详细计费拆分、TEE 签名 (供后验)，以及 Provider 的 TEE 公钥 (从链上查询)，验证服务质量和计费准确性。

**FRs covered:** FR29, FR30, FR31, FR32, FR33, FR34, FR35

**NFRs addressed:**
- NFR-S5: TEE 签名验证通过率 100%
- NFR-R10: 关键错误记录到日志系统

**技术要点:**
- `GET /v1/traces/{chat_id}` 端点
- Trace 数据库表 (chat_id, provider_id, routing_path, billing, tee_signature)
- 异步 Trace 写入 (不阻塞推理请求)
- TEE 公钥查询 (从 Provider Registry 合约)
- 响应格式包含完整路由和计费明细

**依赖:** Epic 3 (推理请求生成 Trace 数据)

---

### Epic 7: Web Dashboard 用户界面
用户能够通过友好的 Web 界面连接钱包登录，查看 Main Account 余额，创建/列出/撤销 API Keys，访问基础使用说明和 API 文档链接，无需直接调用 API 即可完成账户管理。

**FRs covered:** FR47, FR48, FR49, FR50, FR14, FR15

**NFRs addressed:**
- NFR-P5: Dashboard 页面加载 < 2 秒
- NFR-P6: 钱包连接和签名 < 5 秒
- NFR-S2: HTTPS 加密
- NFR-S9: 防护 XSS, CSRF 等 Web 攻击

**技术要点:**
- Next.js 14 (App Router) + React 18 + TypeScript
- RainbowKit 2.x + wagmi 2.x 钱包连接
- 参考 OpenRouter UI 设计模式:
  - 简洁的仪表板布局
  - API Key 管理界面 (列表、创建、撤销)
  - 余额显示和充值入口
  - 清晰的文档链接
- TailwindCSS 样式
- Vercel 部署 (或 Docker 容器化)

**依赖:** Epic 1 (钱包登录, API Key 后端), Epic 2 (余额查询后端)

---

## Epic 1: 用户认证与 API Key 管理

用户能够通过 MetaMask 钱包建立身份，使用钱包签名生成 API Keys，管理多个 API Keys (列出、撤销)，并为使用 AI 推理服务做好准备。系统能够验证 API Key 的有效性和过期状态，拒绝无效请求。

### Story 1.1: 用户数据模型与钱包关联

As a developer,
I want to create the User data model and database table with wallet address support,
So that the system can store and retrieve user information linked to their wallet addresses.

**Acceptance Criteria:**

**Given** the database is accessible
**When** the User migration runs
**Then** a `users` table is created with columns: id (bigint primary key auto_increment), wallet_address (varchar(42) unique not null), created_at (timestamp), updated_at (timestamp)
**And** wallet_address has a unique index and is stored in lowercase format
**And** the User GORM model is defined with proper field mappings and `gorm:"uniqueIndex;not null"` tag on WalletAddress
**And** UserRepository interface is created with methods: CreateUser(user *User) error, GetUserByWalletAddress(walletAddress string) (*User, error), UpdateUser(user *User) error
**And** UserRepository implementation converts wallet addresses to lowercase before queries
**And** unit tests verify case-insensitive wallet address matching (0xABCD... matches 0xabcd...)

### Story 1.2: 钱包连接与用户认证

As a user,
I want to connect my MetaMask wallet and authenticate using EIP-712 signature,
So that I can securely establish my identity without passwords.

**Acceptance Criteria:**

**Given** I have a MetaMask wallet with address 0xABCD1234...
**When** I call POST /v1/auth/nonce with {"wallet_address": "0xabcd1234..."}
**Then** the system generates a 32-character hex nonce using crypto/rand
**And** the system returns {"nonce": "a1b2c3...", "timestamp": 1704067200}
**And** when I sign the EIP-712 structured message with domain {name: "0G Router", version: "1", chainId: <from config>, verifyingContract: <from config>} and message {nonce: "a1b2c3...", timestamp: 1704067200, action: "login"}
**And** I call POST /v1/auth/login with {"wallet_address": "0xabcd1234...", "nonce": "a1b2c3...", "timestamp": 1704067200, "signature": "0x..."}
**Then** the system verifies the signature using go-ethereum crypto.SigToPub and crypto.PubkeyToAddress
**And** if signature is valid and timestamp is within 5 minutes (300 seconds), the system creates a new user if not exists or updates last_login if exists
**And** the system returns 200 with {"user": {"id": 123, "wallet_address": "0xabcd1234...", "created_at": "...", "updated_at": "..."}}
**And** if signature is invalid, the system returns 401 with {"error": {"message": "Invalid signature", "type": "authentication_error"}}
**And** if timestamp difference > 300 seconds, the system returns 401 with {"error": {"message": "Nonce expired", "type": "authentication_error"}}
**And** if wallet_address in login request does not match recovered address from signature, return 401 "Address mismatch"

### Story 1.3: API Key 数据模型与存储

As a developer,
I want to create the API Key data model and database table with expiration support,
So that the system can store and manage API Keys linked to users.

**Acceptance Criteria:**

**Given** the database is accessible and users table exists
**When** the APIKey migration runs
**Then** an `api_keys` table is created with columns: id (bigint primary key), user_id (bigint foreign key references users(id)), key_hash (varchar(64) unique not null), name (varchar(255) nullable), expires_at (timestamp nullable), revoked_at (timestamp nullable), created_at (timestamp), updated_at (timestamp)
**And** indexes are created: unique index on key_hash, index on user_id, index on (user_id, revoked_at) for efficient user key lookups
**And** the APIKey GORM model is defined with User relation: `User User gorm:"foreignKey:UserID"`
**And** APIKeyRepository interface is created with methods: CreateAPIKey(tx *gorm.DB, apiKey *APIKey) error, GetAPIKeyByHash(keyHash string) (*APIKey, error), ListAPIKeysByUserID(userID int64, offset, limit int) ([]*APIKey, error), RevokeAPIKey(userID, apiKeyID int64) error
**And** foreign key constraint ensures user_id references valid users (ON DELETE CASCADE)

### Story 1.4: API Key 验证中间件

As a developer,
I want to implement API Key authentication middleware,
So that protected endpoints only accept valid, non-expired API Keys.

**Acceptance Criteria:**

**Given** an API Key "0g_abc123..." exists in database with key_hash = <sha256 of key>, user_id = 123, expires_at = future timestamp, revoked_at = null
**When** a request is made to a protected endpoint with header "Authorization: Bearer 0g_abc123..."
**Then** the middleware extracts the API Key from Bearer token, computes SHA-256 hash
**And** the middleware queries api_keys table for matching key_hash using APIKeyRepository.GetAPIKeyByHash
**And** if found and expires_at > now() and revoked_at IS NULL, the middleware loads the associated User and injects user_id and *User into gin.Context
**And** the request proceeds to the handler with user available via middleware.GetUser(c) and middleware.GetUserID(c)
**And** if API Key not found in database, return 401 with {"error": {"message": "Invalid API key", "type": "invalid_api_key"}}
**And** if expires_at <= now(), return 401 with {"error": {"message": "API key expired", "type": "invalid_api_key"}}
**And** if revoked_at IS NOT NULL, return 401 with {"error": {"message": "API key revoked", "type": "invalid_api_key"}}
**And** if Authorization header is missing, return 401 with {"error": {"message": "Missing Authorization header", "type": "authentication_error"}}
**And** if Authorization header does not start with "Bearer 0g_", return 401 with {"error": {"message": "Invalid Authorization format", "type": "authentication_error"}}
**And** the middleware validation completes within 100ms (NFR-S8)
**And** the middleware is registered as `router.Use(authMiddleware.RequireAuth())` on protected route groups

### Story 1.5: 生成 Signature-based API Key

As a user,
I want to generate a new API Key using my wallet signature,
So that I can authenticate API requests without exposing my wallet.

**Acceptance Criteria:**

**Given** I am authenticated (via middleware from Story 1.4) with user_id = 123
**When** I call POST /v1/auth/api-keys with {"name": "My App Key", "expires_at": 1735689600} (both fields optional)
**Then** the system generates a new API Key with format "0g_<32 random bytes as hex>" using crypto/rand (e.g., "0g_a1b2c3d4e5f6...")
**And** the system computes SHA-256 hash of the plain API Key
**And** the system stores a new record in api_keys table: {user_id: 123, key_hash: <sha256 hash>, name: "My App Key", expires_at: <provided or now+90days>, created_at: now, updated_at: now}
**And** the response returns 201 Created with {"api_key": "0g_a1b2c3d4e5f6..." (plain key, only shown this once), "api_key_record": {"id": 456, "name": "My App Key", "expires_at": 1735689600, "created_at": "..."}}
**And** the response does NOT include key_hash
**And** if expires_at is not provided, it defaults to time.Now().Add(90 * 24 * time.Hour)
**And** if name is not provided, it defaults to null
**And** if I call the endpoint without valid authentication, the system returns 401 Unauthorized
**And** the API Key generation completes within 100ms

### Story 1.6: API Key 管理端点

As a user,
I want to list and revoke my API Keys,
So that I can manage access to my account and revoke compromised keys.

**Acceptance Criteria:**

**Given** I am authenticated with user_id = 123 and have 3 API Keys in database: {id: 1, name: "App1", revoked_at: null}, {id: 2, name: "App2", revoked_at: null}, {id: 3, name: "Old", revoked_at: "2024-01-01"}
**When** I call GET /v1/auth/api-keys?offset=0&limit=20
**Then** the system returns 200 with {"api_keys": [{id: 1, name: "App1", key_prefix: "0g_a1b2c3d", expires_at: "...", revoked_at: null, created_at: "..."}, {id: 2, ...}, {id: 3, ...}], "total": 3}
**And** each api_key object includes key_prefix (first 10 characters of plain key, not reconstructable) but NOT the full key or key_hash
**And** the list is sorted by created_at DESC
**And** pagination works: if limit=2, only first 2 keys are returned, offset=2 returns the 3rd key
**And** when I call DELETE /v1/auth/api-keys/1
**Then** the system updates api_keys table setting revoked_at = now() WHERE id = 1 AND user_id = 123
**And** the system returns 204 No Content
**And** subsequent API requests using that API Key (id=1) receive 401 "API key revoked"
**And** if I try to revoke id=999 (does not exist or belongs to another user), return 404 with {"error": {"message": "API key not found", "type": "not_found"}}
**And** if I call GET or DELETE without valid authentication, return 401 Unauthorized
**And** if I provide invalid id format (non-integer), return 400 with {"error": {"message": "Invalid API key ID", "type": "invalid_request_error"}}

---

## Epic 2: 账户充值与余额管理

用户能够从钱包向 Main Account 充值 0G Token，从 Main Account 提现到钱包，查询余额，并接收余额低于阈值时的预警通知，为持续使用服务提供资金保障。

### Story 2.1: Credit Account 数据模型

As a developer,
I want to create the Credit Account data model and database table,
So that the system can store and manage user credit balances for service usage.

**Acceptance Criteria:**

**Given** the database is accessible and users table exists
**When** the CreditAccount migration runs
**Then** a `credit_accounts` table is created with columns: id (bigint primary key), user_id (bigint foreign key references users(id) unique), balance (decimal(20,8) not null default 0), locked_balance (decimal(20,8) not null default 0), created_at (timestamp), updated_at (timestamp)
**And** a unique index is created on user_id (one credit account per user)
**And** the CreditAccount GORM model is defined with User relation and balance precision for 0G Token (8 decimals)
**And** CreditRepository interface is created with methods: CreateAccount(account *CreditAccount) error, GetAccountByUserID(userID int64) (*CreditAccount, error), GetAccountByUserIDForUpdate(tx *gorm.DB, userID int64) (*CreditAccount, error), UpdateAccount(account *CreditAccount) error
**And** balance and locked_balance fields have CHECK constraints: balance >= 0, locked_balance >= 0, balance >= locked_balance

### Story 2.2: 0G 合约集成与余额查询

As a user,
I want to query my Main Account balance on 0G Chain,
So that I can see how much 0G Token I have available for Router services.

**Acceptance Criteria:**

**Given** I am authenticated with user_id = 123 and wallet_address = 0xABCD...
**When** I call GET /v1/account/balance
**Then** the system queries 0G Chain Account Management contract using go-ethereum client.CallContract with method getBalance(address)
**And** the system returns 200 with {"wallet_address": "0xabcd...", "main_account_balance": "100.50000000", "credit_balance": "50.25000000", "locked_balance": "5.00000000"}
**And** main_account_balance is the on-chain balance in 0G Token (18 decimals converted to human-readable)
**And** credit_balance is the off-chain credit balance from credit_accounts table
**And** locked_balance is the locked credit (reserved for pending requests)
**And** if contract call fails, retry up to 5 times with exponential backoff (NFR-I6)
**And** if all retries fail, return 503 with {"error": {"message": "Unable to query blockchain", "type": "service_unavailable"}}
**And** contract interaction has gas limit protection (NFR-S10)

### Story 2.3: 从钱包充值到 Main Account

As a user,
I want to deposit 0G Token from my wallet to my Main Account,
So that I can use Router services.

**Acceptance Criteria:**

**Given** I am authenticated with wallet_address = 0xABCD... and I have 200 0G in my wallet
**When** I call POST /v1/account/deposit with {"amount": "100.5"}
**Then** the system prepares a transaction to call AccountManagement contract deposit() method with value = 100.5 * 10^18 wei
**And** the system returns unsigned transaction data: {"to": "<contract address>", "data": "<encoded call>", "value": "100500000000000000000", "gas_limit": "100000"}
**And** I sign the transaction with my wallet (MetaMask) and broadcast to 0G Chain
**And** the transaction is recorded in deposit_transactions table with status = "pending", tx_hash, user_id, amount
**And** if amount <= 0, return 400 with {"error": {"message": "Amount must be positive", "type": "invalid_request_error"}}
**And** if amount > 10^12 (unrealistic large amount), return 400 "Amount too large"
**And** endpoint returns transaction preparation data within 500ms

### Story 2.4: 从 Main Account 提现到钱包

As a user,
I want to withdraw 0G Token from my Main Account to my wallet,
So that I can access my funds.

**Acceptance Criteria:**

**Given** I am authenticated with wallet_address = 0xABCD... and main_account_balance = 150 0G
**When** I call POST /v1/account/withdraw with {"amount": "50.75"}
**Then** the system queries current on-chain balance to verify amount <= balance
**And** the system prepares transaction to call AccountManagement contract withdraw(uint256 amount) with amount = 50.75 * 10^18
**And** the system returns unsigned transaction data for user to sign and broadcast
**And** if amount > main_account_balance, return 402 with {"error": {"message": "Insufficient balance", "type": "insufficient_balance"}}
**And** if amount <= 0, return 400 "Amount must be positive"
**And** withdrawal transaction is recorded with status = "pending"
**And** contract withdrawal includes 24-hour lock period check (as per 0G design)

### Story 2.5: 链上充值事件监听

As a system,
I want to listen for Deposit events from the 0G Account Management contract,
So that I can automatically update user credit balances when they deposit.

**Acceptance Criteria:**

**Given** a Deposit event is emitted on-chain: Deposit(address indexed user, uint256 amount, uint256 timestamp)
**When** the event listener service receives the event
**Then** the system extracts user address, amount, and transaction hash
**And** the system checks deposit_events table for duplicate tx_hash (idempotency check)
**And** if tx_hash does not exist, insert event record and proceed
**And** the system finds user by wallet_address (converted to lowercase)
**And** if user exists, get or create their CreditAccount
**And** update credit_account: balance += amount (in database transaction)
**And** insert credit_transaction record: {account_id, amount, type: "deposit", request_id: tx_hash, status: "confirmed"}
**And** if tx_hash already exists in deposit_events, skip processing (idempotency - NFR-R6)
**And** event processing is atomic (all DB operations in single transaction)
**And** if user not found, log warning but do not fail (user may register later)
**And** listener runs continuously with reconnect logic on disconnect

### Story 2.6: 余额预警通知系统

As a user,
I want to receive notifications when my credit balance is low,
So that I can top up before running out of credits.

**Acceptance Criteria:**

**Given** I am user_id = 123 with notification_email = "user@example.com" and notification_threshold = 10.0 0G
**When** a background job runs every 1 hour to check balances
**Then** the job queries all credit_accounts where (balance - locked_balance) < notification_threshold
**And** for each account below threshold, check last_notification_sent timestamp
**And** if last notification was sent > 24 hours ago or never sent, send notification
**And** notification includes: current balance, locked balance, available balance, recharge link
**And** notification is sent via email (using SMTP) or webhook (HTTP POST) based on user preferences
**And** after successful send, update last_notification_sent = now() in user_notification_settings table
**And** if notification fails, log error and retry on next scheduled run (do not block)
**And** users can configure threshold and notification method via settings endpoint (stub for now)
**And** email template is clear and actionable: "Your 0G Router balance is low: X.XX 0G available. Deposit now to continue using services."
---

## Epic 3: 基础 AI 推理服务 (MVP)

用户能够使用 API Key 发起 AI 推理请求，获得 OpenAI 完全兼容的响应 (包括流式输出)。系统能够从链上同步 TEE Provider 列表，使用轮询策略路由请求，实时扣除用户 Credit，保证计费原子性。

### Story 3.1: Provider 数据模型

As a developer,
I want to create the Provider data model and database table,
So that the system can store Provider information synced from the blockchain.

**Acceptance Criteria:**

**Given** the database is accessible
**When** the Provider migration runs
**Then** a `providers` table is created with columns: id (bigint primary key), address (varchar(42) unique not null), endpoint_url (varchar(512) not null), tee_signer_acknowledged (boolean not null default false), tee_public_key (text nullable), status (enum: 'healthy', 'unhealthy', 'circuit_open' default 'healthy'), failure_count (int default 0), last_health_check (timestamp nullable), created_at (timestamp), updated_at (timestamp)
**And** unique index on address, index on (tee_signer_acknowledged, status) for filtering
**And** the Provider GORM model is defined with proper field mappings
**And** ProviderRepository interface is created with methods: CreateProvider, GetProviderByAddress, ListActiveProviders(teeOnly bool) ([]*Provider, error), UpdateProviderStatus, IncrementFailureCount, ResetFailureCount
**And** status transitions are documented: healthy → unhealthy → circuit_open → healthy

### Story 3.2: Provider Registry 同步服务

As a system,
I want to sync the Provider list from 0G Chain contracts every 5 minutes,
So that the Router always has the latest available Providers.

**Acceptance Criteria:**

**Given** the 0G Provider Registry contract is deployed at address X
**When** a background goroutine runs every 5 minutes
**Then** the service calls contract method getAllProviders() to fetch full provider list
**And** for each provider in the response: {address, endpointUrl, teeSignerAcknowledged, teePublicKey}
**And** if provider.address does not exist in local database, insert new Provider record
**And** if provider exists, update: endpoint_url, tee_signer_acknowledged, tee_public_key, updated_at
**And** sync only includes providers where teeSignerAcknowledged = true (FR21)
**And** if contract call fails, log error and retry on next scheduled run (do not block service)
**And** after successful sync, log count: "Synced X providers, Y new, Z updated"
**And** sync completes within 30 seconds or times out with warning
**And** on service startup, run initial sync immediately before accepting requests

### Story 3.3: 基础路由引擎 (轮询策略)

As a system,
I want to implement a round-robin load balancing router,
So that inference requests are distributed evenly across healthy Providers.

**Acceptance Criteria:**

**Given** there are 3 healthy TEE Providers in memory cache: P1, P2, P3
**When** the routing engine is initialized
**Then** it loads all providers where tee_signer_acknowledged = true AND status = 'healthy' into in-memory slice
**And** a routing index (atomic uint32) is initialized to 0
**And** when SelectProvider() is called for a request
**Then** the engine atomically increments index and uses index % len(providers) to select provider
**And** first request → P1, second → P2, third → P3, fourth → P1 (round-robin)
**And** if selected provider has status != 'healthy', skip and try next in sequence
**And** if all providers are unhealthy, return error "No healthy providers available"
**And** provider list is refreshed from database every 5 minutes (after sync service updates DB)
**And** selection completes within 10ms (NFR-P1)
**And** the engine is thread-safe (uses sync.RWMutex for provider slice updates)

### Story 3.4: OpenAI 兼容的 /v1/models 端点

As a user,
I want to query available models via /v1/models endpoint,
So that I know which models I can use for inference.

**Acceptance Criteria:**

**Given** there are 2 active Providers offering models: ["gpt-4", "gpt-3.5-turbo"] and ["gpt-4", "claude-3"]
**When** I call GET /v1/models with valid API Key
**Then** the system aggregates unique models from all healthy Providers
**And** returns 200 with OpenAI-compatible response:
```json
{
  "object": "list",
  "data": [
    {"id": "gpt-4", "object": "model", "created": 1234567890, "owned_by": "0g-network"},
    {"id": "gpt-3.5-turbo", "object": "model", "created": 1234567890, "owned_by": "0g-network"},
    {"id": "claude-3", "object": "model", "created": 1234567890, "owned_by": "0g-network"}
  ]
}
```
**And** if no Providers are available, return 503 with {"error": {"message": "No providers available", "type": "service_unavailable"}}
**And** if I call without valid API Key, return 401 (middleware handles this)
**And** response completes within 500ms

### Story 3.5: OpenAI 兼容的 /v1/chat/completions 端点 (非流式)

As a user,
I want to send chat completion requests via /v1/chat/completions,
So that I can get AI-generated responses compatible with OpenAI API.

**Acceptance Criteria:**

**Given** I am authenticated with user_id = 123 and credit_balance = 100.0
**When** I call POST /v1/chat/completions with:
```json
{
  "model": "gpt-4",
  "messages": [{"role": "user", "content": "Hello"}],
  "temperature": 0.7,
  "max_tokens": 100,
  "stream": false
}
```
**Then** the system validates request (model required, messages non-empty)
**And** routing engine selects a healthy Provider using round-robin
**And** system forwards request to Provider's endpoint_url/v1/chat/completions with original body
**And** Provider responds with OpenAI-compatible response including usage: {prompt_tokens: 10, completion_tokens: 20, total_tokens: 30}
**And** system returns 200 with response body including id (generated chat_id), model, choices, usage
**And** response format matches OpenAI exactly (NFR-I1, I2):
```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1704067200,
  "model": "gpt-4",
  "choices": [{"index": 0, "message": {"role": "assistant", "content": "Hello! How can I help?"}, "finish_reason": "stop"}],
  "usage": {"prompt_tokens": 10, "completion_tokens": 20, "total_tokens": 30}
}
```
**And** if request validation fails, return 400 with OpenAI-compatible error
**And** if no Provider available, return 503 (NFR-R9)
**And** end-to-end latency increase < 50ms (NFR-P2)

### Story 3.6: 流式响应支持 (SSE)

As a user,
I want to use streaming mode (stream: true) for chat completions,
So that I can receive tokens as they are generated.

**Acceptance Criteria:**

**Given** I send POST /v1/chat/completions with stream: true
**When** the system forwards request to Provider
**Then** Provider responds with Server-Sent Events (SSE) stream: `data: {chunk}\n\n`
**And** system proxies SSE chunks to client without buffering full response
**And** each chunk format matches OpenAI stream format:
```
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1704067200,"model":"gpt-4","choices":[{"index":0,"delta":{"role":"assistant"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1704067200,"model":"gpt-4","choices":[{"index":0,"delta":{"content":"Hello"},"finish_reason":null}]}

data: [DONE]
```
**And** client receives first chunk within 200ms of request
**And** if connection breaks during stream, log warning and close cleanly
**And** usage statistics are sent in the final chunk before [DONE]
**And** system sets response headers: Content-Type: text/event-stream, Cache-Control: no-cache, Connection: keep-alive

### Story 3.7: Credit 实时扣费系统 (Pre-Deduct 模式)

As a system,
I want to implement atomic credit deduction for inference requests,
So that users are charged accurately and reliably (NFR-R5).

**Acceptance Criteria:**

**Given** user_id = 123 has credit_balance = 50.0, locked_balance = 0
**When** an inference request arrives with estimated cost = 5.0 credits
**Then** system begins database transaction
**And** SELECT FOR UPDATE on credit_accounts WHERE user_id = 123 (lock row)
**And** check available = balance - locked_balance >= 5.0
**And** if insufficient, rollback and return 402 "Insufficient balance"
**And** if sufficient, update locked_balance += 5.0, commit transaction (Pre-Deduct)
**And** insert credit_transaction: {account_id, amount: 5.0, type: "deduct", status: "pending", request_id: <chat_id>}
**And** forward request to Provider and await response
**And** when response returns with actual usage: {total_tokens: 30, cost: 3.5}
**And** begin new transaction: SELECT FOR UPDATE credit_account
**And** update: balance -= 3.5, locked_balance -= 5.0 (release lock, deduct actual)
**And** update credit_transaction: status = "confirmed", actual_amount = 3.5, commit (Confirm)
**And** if Provider request fails or times out
**Then** begin transaction: SELECT FOR UPDATE, locked_balance -= 5.0 (release lock), commit
**And** update credit_transaction: status = "rolled_back" (Rollback)
**And** credit operations are atomic (NFR-R5: all succeed or all fail)
**And** deduction logic completes within 50ms excluding Provider call

### Story 3.8: 余额不足处理和错误响应

As a user,
I want to receive clear error messages when I have insufficient credits,
So that I know to top up my account.

**Acceptance Criteria:**

**Given** I have credit_balance = 2.0, locked_balance = 0
**When** I send an inference request with estimated cost = 5.0
**Then** the Pre-Deduct check fails (available 2.0 < required 5.0)
**And** system returns 402 Payment Required with:
```json
{
  "error": {
    "message": "Insufficient credits. Required: 5.00, Available: 2.00",
    "type": "insufficient_balance",
    "param": null,
    "code": "insufficient_credits"
  }
}
```
**And** no credit_transaction record is created (request rejected before processing)
**And** response is immediate (< 100ms)
**And** error follows OpenAI error format (NFR-I3)
**And** if balance becomes insufficient during high concurrency (race condition), first requests succeed, later requests fail gracefully
---

## Epic 4: 高级路由与健康管理

系统能够在 Provider 请求失败时自动故障转移到其他 Provider，重试失败请求 (5xx/超时)，根据请求结果进行被动健康检查，在连续失败时触发熔断机制，管理 Provider 状态 (健康/故障/熔断)，提升服务可靠性。

### Story 4.1: 故障转移机制

As a system,
I want to automatically failover to another Provider when a request fails,
So that users experience minimal service disruption (NFR-R2).

**Acceptance Criteria:**

**Given** routing engine selects Provider P1 for a request
**When** the request to P1 fails with 5xx status or connection error
**Then** the system immediately selects next Provider P2 using routing algorithm
**And** forwards the same request to P2 without user intervention
**And** if P2 succeeds, return response to user (failover successful)
**And** if P2 also fails, select P3 and retry (up to 3 total attempts - NFR-R8)
**And** failover decision and execution complete within 1 second (NFR-R2)
**And** if all retries fail, return 503 "All providers unavailable" (NFR-R9)
**And** each failed Provider has its failure_count incremented (triggers health check)
**And** successful failover is logged: "Request chat_id=X failed on P1, succeeded on P2"

### Story 4.2: 请求重试逻辑

As a system,
I want to retry failed requests with exponential backoff,
So that temporary Provider issues do not cause request failures.

**Acceptance Criteria:**

**Given** a request to Provider P1 times out after 30 seconds
**When** the timeout occurs
**Then** the system waits 100ms and retries the same Provider (transient network issue)
**And** if second attempt times out, wait 200ms and try third attempt
**And** if third attempt fails, trigger failover to next Provider (Story 4.1)
**And** maximum retry attempts per Provider = 3 (NFR-R8)
**And** timeout errors are treated same as 5xx errors for retry logic
**And** 4xx errors (client errors) are NOT retried - returned immediately to user
**And** retry logic does not apply to streaming requests (SSE) - fail immediately on error
**And** total time spent on retries + failover < 10 seconds before giving up

### Story 4.3: 被动健康检查

As a system,
I want to mark Providers as unhealthy based on request failures,
So that unhealthy Providers are temporarily removed from rotation.

**Acceptance Criteria:**

**Given** Provider P1 has failure_count = 0 and status = 'healthy'
**When** a request to P1 fails (5xx, timeout, connection error)
**Then** increment P1.failure_count by 1 and update last_health_check = now()
**And** if failure_count reaches 3, update status = 'unhealthy'
**And** unhealthy Providers are excluded from routing engine selection
**And** when a request to previously-unhealthy P1 succeeds
**Then** reset failure_count = 0 and status = 'healthy'
**And** successful requests always reset failure count (recovery detection)
**And** health status changes are logged: "Provider P1 marked unhealthy (3 failures)"
**And** health checks update database in background (do not block request)

### Story 4.4: 熔断器机制

As a system,
I want to implement circuit breaker for consistently failing Providers,
So that we stop sending requests to broken Providers temporarily.

**Acceptance Criteria:**

**Given** Provider P1 has failure_count = 10 within 5-minute window
**When** the 10th consecutive failure occurs
**Then** update P1.status = 'circuit_open' and circuit_opened_at = now()
**And** routing engine excludes circuit_open Providers completely
**And** after 5 minutes, automatically transition P1 to status = 'healthy' (half-open state)
**And** if next request succeeds, P1 remains healthy (circuit closed)
**And** if next request fails, P1 returns to circuit_open for another 5 minutes
**And** circuit breaker state transitions: healthy → unhealthy → circuit_open → healthy (retry) → healthy (success) OR circuit_open (failure)
**And** circuit breaker prevents cascading failures (NFR-R1)
**And** circuit state is persisted in database (survives service restart)

### Story 4.5: Provider 状态管理

As a system administrator,
I want to monitor and manage Provider health states,
So that I can diagnose and resolve routing issues.

**Acceptance Criteria:**

**Given** there are 5 Providers with various states: 2 healthy, 1 unhealthy, 1 circuit_open, 1 disabled
**When** an internal monitoring endpoint GET /internal/providers/status is called
**Then** return JSON list of all Providers with fields: address, endpoint_url, status, failure_count, last_health_check, circuit_opened_at
**And** status summary: {healthy: 2, unhealthy: 1, circuit_open: 1, total: 5}
**And** endpoint is protected (internal-only, not exposed to public)
**And** logs include Provider state transitions with timestamps
**And** Prometheus metrics expose: provider_status_gauge{address, status}
**And** manual Provider disable/enable endpoints for admin use (stub for future)

---

## Epic 5: Provider Sub-Account 管理与结算

系统能够为每个 Provider 自动创建 Sub-Account，监控余额并在低于阈值时自动从 Main Account 充值，计算动态充值金额 (基于预估使用量)，在 30 天无使用时自动 Refund，执行每日批量对账并在发现差异时告警，降低 gas 成本并提高资金利用率。

### Story 5.1: Sub-Account 数据模型

As a developer,
I want to create the Sub-Account data model and tracking table,
So that the system can manage Router's Sub-Accounts for each Provider.

**Acceptance Criteria:**

**Given** the database is accessible
**When** the SubAccount migration runs
**Then** a `sub_accounts` table is created with columns: id (bigint primary key), user_id (bigint foreign key references users(id)), provider_address (varchar(42) not null), account_address (varchar(42) nullable), balance (decimal(20,8) default 0), last_topup_at (timestamp nullable), last_used_at (timestamp nullable), created_at (timestamp), updated_at (timestamp)
**And** unique index on (user_id, provider_address) - one sub-account per user per provider
**And** index on last_used_at for refund eligibility queries
**And** SubAccountRepository interface with methods: CreateSubAccount, GetSubAccountByProviderAddress, ListSubAccountsByUserID, UpdateBalance, UpdateLastUsed, ListInactiveSubAccounts(days int)
**And** account_address stores the on-chain Sub-Account address (created via 0G SDK)

### Story 5.2: 为 Provider 创建 Sub-Account

As a system,
I want to automatically create a Sub-Account for each Provider when first used,
So that Router can pay Providers for inference requests.

**Acceptance Criteria:**

**Given** user (Router operator) with user_id = 1 sends first request to Provider P1 (address 0xABCD...)
**When** the system prepares to forward request to P1
**Then** check if sub_account exists for (user_id=1, provider_address=0xABCD)
**And** if not exists, call 0G SDK createSubAccount(providerAddress) to create on-chain Sub-Account
**And** 0G SDK returns Sub-Account address (e.g., 0xSUB123...)
**And** insert record: {user_id: 1, provider_address: 0xABCD, account_address: 0xSUB123, balance: 0, created_at: now}
**And** Sub-Account creation is idempotent (if already exists on-chain, reuse address)
**And** if creation fails, log error and retry on next request (do not block inference)
**And** Sub-Account address is used in Provider request headers for billing

### Story 5.3: 动态充值策略实现

As a system,
I want to automatically top up Provider Sub-Accounts when balance is low,
So that inference requests do not fail due to insufficient Provider balance.

**Acceptance Criteria:**

**Given** Sub-Account for Provider P1 has balance = 2.0 0G and threshold = 10.0 0G
**When** a background job runs every 10 minutes to check Sub-Account balances
**Then** query all sub_accounts where balance < threshold AND last_used_at > (now - 30 days)
**And** for Sub-Account SA1: calculate estimated_daily_usage from last 7 days transaction history
**And** topup_amount = max(estimated_daily_usage * 3, 50.0) (at least 50 0G)
**And** verify Router Main Account balance >= topup_amount
**And** if sufficient, call 0G SDK transfer(mainAccount, subAccount, topup_amount)
**And** on success, update: balance += topup_amount, last_topup_at = now()
**And** if Main Account balance < topup_amount, send alert "Router Main Account balance low: X.XX 0G"
**And** topup transaction is recorded in topup_transactions table with tx_hash, status
**And** dynamic calculation reduces gas cost by batching topups (NFR optimization)

### Story 5.4: 自动 Refund 机制

As a system,
I want to automatically refund unused Sub-Account balances after 30 days inactivity,
So that funds are not locked in inactive accounts.

**Acceptance Criteria:**

**Given** Sub-Account SA1 has balance = 25.0 0G and last_used_at = 40 days ago
**When** a daily background job checks for inactive Sub-Accounts
**Then** query sub_accounts where last_used_at < (now - 30 days) AND balance > 0
**And** for each inactive Sub-Account, call 0G SDK refund(subAccountAddress)
**And** refund initiates 24-hour lock period (per 0G design)
**And** after 24 hours, funds automatically return to Router Main Account
**And** update sub_account: balance = 0, refund_initiated_at = now()
**And** refund transaction is recorded with status = "pending", transitions to "completed" after 24h
**And** if refund fails (e.g., contract error), log error and retry next day
**And** refund process runs at low-traffic time (e.g., 3 AM UTC) to minimize impact

### Story 5.5: 每日对账任务

As a system,
I want to reconcile off-chain credit deductions with on-chain Provider payments daily,
So that I can detect and resolve billing discrepancies (NFR-R7).

**Acceptance Criteria:**

**Given** yesterday's credit_transactions show total deductions = 500.0 credits for Provider P1
**When** daily reconciliation job runs at 1 AM
**Then** query sum(amount) from credit_transactions where type='deduct' AND provider_id=P1 AND date=yesterday
**And** query on-chain transactions from Sub-Account SA1 to Provider P1 for yesterday
**And** calculate diff = off_chain_total - on_chain_total
**And** if abs(diff) < 0.01 (negligible rounding), mark reconciliation as "success"
**And** if abs(diff) >= 0.01, create reconciliation_report: {date, provider, off_chain, on_chain, diff, status: "discrepancy"}
**And** log warning: "Reconciliation discrepancy for Provider P1: off-chain 500.00, on-chain 498.50, diff +1.50"
**And** reconciliation runs in parallel for all Providers (NFR-SC7)
**And** reports are stored in reconciliation_reports table for audit

### Story 5.6: 对账差异告警

As a system administrator,
I want to receive alerts when reconciliation discrepancies occur,
So that I can investigate and resolve billing issues promptly.

**Acceptance Criteria:**

**Given** reconciliation job detects discrepancy: Provider P1 diff = +5.0 credits
**When** the discrepancy exceeds threshold (abs(diff) > 1.0)
**Then** system sends alert via email to admin@example.com and/or webhook
**And** alert includes: provider address, date, off-chain total, on-chain total, diff, reconciliation_report_id
**And** alert subject: "[URGENT] 0G Router Reconciliation Discrepancy: Provider P1 (+5.00 credits)"
**And** alert is sent within 1 hour of detection (NFR-R7: 24 hours detection window)
**And** if diff is negative (on-chain > off-chain), flag as "Provider overcharged" (critical)
**And** if diff is positive (off-chain > on-chain), flag as "Provider undercharged" (investigate)
**And** admin dashboard displays reconciliation status and unresolved discrepancies

---

## Epic 6: 请求追溯与透明度

用户能够通过 chat_id 查询请求的详细 trace 信息，包括 Provider ID/地址、路由决策路径、详细计费拆分、TEE 签名 (供后验)，以及 Provider 的 TEE 公钥 (从链上查询)，验证服务质量和计费准确性。

### Story 6.1: Trace 数据模型

As a developer,
I want to create the Trace data model and database table,
So that the system can store detailed request trace information.

**Acceptance Criteria:**

**Given** the database is accessible
**When** the Trace migration runs
**Then** a `traces` table is created with columns: id (bigint primary key), chat_id (varchar(64) unique not null), user_id (bigint foreign key), provider_address (varchar(42)), routing_path (json), request_model (varchar(255)), tokens_used (int), cost_credits (decimal(20,8)), provider_fee (decimal(20,8)), router_margin (decimal(20,8)), tee_signature (text nullable), created_at (timestamp)
**And** unique index on chat_id, index on (user_id, created_at) for user trace queries
**And** routing_path JSON stores: [{"provider": "0xP1", "attempted": true, "succeeded": false}, {"provider": "0xP2", "attempted": true, "succeeded": true}]
**And** TraceRepository interface with methods: CreateTrace, GetTraceByChatID, ListTracesByUserID

### Story 6.2: 推理请求 Trace 记录

As a system,
I want to record trace information for every inference request,
So that users can later query request details (FR29-32).

**Acceptance Criteria:**

**Given** an inference request with chat_id = "chatcmpl-abc123" is processed
**When** the request completes (success or failure)
**Then** create trace record with fields populated:
- chat_id: "chatcmpl-abc123"
- user_id: 123
- provider_address: "0xPROV1" (selected Provider)
- routing_path: JSON array of attempted Providers
- request_model: "gpt-4"
- tokens_used: 30 (from Provider response usage)
- cost_credits: 3.5 (actual charged amount)
- provider_fee: 3.0 (amount paid to Provider)
- router_margin: 0.5 (Router profit)
- tee_signature: "0xSIGNATURE..." (from Provider response header)
- created_at: now()
**And** trace insertion is asynchronous (does not block response to user - NFR performance)
**And** if trace insertion fails, log error but do not affect user response
**And** routing_path captures full failover history for debugging

### Story 6.3: GET /v1/traces/{chat_id} 端点

As a user,
I want to query detailed trace information for my requests,
So that I can verify routing decisions and billing accuracy.

**Acceptance Criteria:**

**Given** I am authenticated with user_id = 123 and there exists a trace with chat_id = "chatcmpl-abc123" for my user
**When** I call GET /v1/traces/chatcmpl-abc123
**Then** the system returns 200 with:
```json
{
  "chat_id": "chatcmpl-abc123",
  "provider": {
    "address": "0xPROV1",
    "endpoint": "https://provider1.example.com"
  },
  "routing_path": [
    {"provider": "0xPROV0", "attempted": true, "succeeded": false, "error": "timeout"},
    {"provider": "0xPROV1", "attempted": true, "succeeded": true}
  ],
  "model": "gpt-4",
  "billing": {
    "tokens_used": 30,
    "cost_credits": 3.5,
    "provider_fee": 3.0,
    "router_margin": 0.5
  },
  "tee_signature": "0xSIGNATURE...",
  "created_at": "2024-01-01T12:00:00Z"
}
```
**And** if chat_id does not exist or belongs to another user, return 404
**And** if I am not authenticated, return 401
**And** response includes full routing history (transparency - FR31)
**And** response includes billing breakdown (transparency - FR32)

### Story 6.4: TEE 签名记录

As a system,
I want to extract and store TEE signatures from Provider responses,
So that users can verify inference integrity (FR33-34).

**Acceptance Criteria:**

**Given** Provider P1 returns inference response with custom header X-TEE-Signature: 0xABC123...
**When** the system proxies response to user
**Then** extract tee_signature from response header
**And** store in traces table for this chat_id
**And** TEE signature is included in trace query response (Story 6.3)
**And** if Provider does not include TEE signature, store as null (log warning)
**And** signature extraction does not impact response latency
**And** all Provider responses should include TEE signature (FR21: only TEE Providers)

### Story 6.5: TEE 公钥查询

As a user,
I want to query a Provider's TEE public key,
So that I can verify TEE signatures offline (FR35).

**Acceptance Criteria:**

**Given** Provider P1 has tee_public_key stored in providers table (synced from contract)
**When** I call GET /v1/providers/{provider_address}/tee-public-key
**Then** the system returns 200 with:
```json
{
  "provider_address": "0xPROV1",
  "tee_public_key": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBg...\n-----END PUBLIC KEY-----",
  "tee_signer_acknowledged": true,
  "last_synced": "2024-01-01T12:00:00Z"
}
```
**And** if provider_address does not exist, return 404
**And** if provider has tee_signer_acknowledged = false, return 403 "Provider not TEE-certified"
**And** public key is sourced from on-chain Provider Registry contract (synced in Story 3.2)
**And** endpoint is public (no authentication required - verification is public good)
**And** response is cached for 1 hour (reduce contract queries)

---

## Epic 7: Web Dashboard 用户界面

用户能够通过友好的 Web 界面连接钱包登录，查看 Main Account 余额，创建/列出/撤销 API Keys，访问基础使用说明和 API 文档链接，无需直接调用 API 即可完成账户管理。

### Story 7.1: Next.js 项目初始化与基础布局

As a developer,
I want to set up a Next.js 14 project with App Router and TailwindCSS,
So that I have a modern foundation for the Dashboard UI.

**Acceptance Criteria:**

**Given** Node.js 18+ is installed
**When** I run `npx create-next-app@latest 0g-router-dashboard` with options: TypeScript, App Router, TailwindCSS, no src/ directory
**Then** a Next.js 14 project is created with:
- app/ directory structure (App Router)
- TypeScript configured (tsconfig.json)
- TailwindCSS configured (tailwind.config.ts, globals.css)
- Basic layout component in app/layout.tsx
**And** create base layout with: navigation bar (logo, wallet connect button), main content area, footer
**And** navigation uses clean, minimal design inspired by OpenRouter (NFR: UI Design 参考)
**And** responsive design: mobile-first with breakpoints (sm, md, lg, xl)
**And** color scheme: dark mode primary, light mode optional toggle (future)
**And** run `npm run dev` successfully serves app at localhost:3000

### Story 7.2: 钱包连接功能 (RainbowKit + wagmi)

As a user,
I want to connect my MetaMask wallet via the Dashboard,
So that I can access my account without API calls.

**Acceptance Criteria:**

**Given** the Dashboard is loaded in browser
**When** I click "Connect Wallet" button
**Then** RainbowKit modal opens with wallet options (MetaMask, WalletConnect, Coinbase Wallet)
**And** I select MetaMask and approve connection
**Then** my wallet address is displayed in navigation bar (truncated: 0xABCD...1234)
**And** Dashboard calls GET /v1/auth/me with wallet signature to verify user
**And** if user does not exist in backend, display "Please register" message
**And** wallet connection persists across page refreshes (localStorage)
**And** "Disconnect" button allows user to disconnect wallet
**And** wagmi hooks (useAccount, useConnect, useDisconnect) manage wallet state
**And** RainbowKit is configured for 0G Chain (chainId from config)
**And** connection completes within 5 seconds (NFR-P6)

### Story 7.3: 余额查询与展示

As a user,
I want to see my Main Account and Credit balances on the Dashboard,
So that I know my available funds.

**Acceptance Criteria:**

**Given** I am connected with wallet and authenticated
**When** the Dashboard loads the home page
**Then** call GET /v1/account/balance
**And** display balance card with:
  - Main Account Balance: "100.50000000 0G" (on-chain)
  - Credit Balance: "50.25000000 Credits" (off-chain)
  - Locked Balance: "5.00000000 Credits" (reserved)
  - Available Balance: "45.25000000 Credits" (credit - locked)
**And** balances are formatted with 8 decimals and thousand separators
**And** "Deposit" button opens deposit flow (links to Story 2.3 endpoint)
**And** "Withdraw" button opens withdraw flow (links to Story 2.4 endpoint)
**And** balances auto-refresh every 30 seconds
**And** if balance query fails, display "Unable to load balance" with retry button

### Story 7.4: API Key 管理界面 (列表、创建、撤销)

As a user,
I want to manage my API Keys through the Dashboard,
So that I can easily create and revoke keys.

**Acceptance Criteria:**

**Given** I am authenticated and on /dashboard/api-keys page
**When** the page loads
**Then** call GET /v1/auth/api-keys and display table:
| Name | Key Prefix | Created | Expires | Status | Actions |
|------|------------|---------|---------|--------|---------|
| My App | 0g_a1b2c3d | Jan 1 | 90 days | Active | [Revoke] |
| Old Key | 0g_x9y8z7w | Dec 1 | Expired | Revoked | - |
**And** "Create New API Key" button opens modal
**And** modal has fields: Name (optional), Expires At (dropdown: 30/90/180/365 days or custom)
**And** on submit, call POST /v1/auth/api-keys
**And** display the full API Key in a copy-to-clipboard field with warning "This is shown only once"
**And** after user confirms, close modal and refresh key list
**And** "Revoke" button confirms action ("Are you sure?") then calls DELETE /v1/auth/api-keys/:id
**And** revoked keys are grayed out in the table
**And** table is sortable by Created date and paginated (20 per page)

### Story 7.5: 文档链接和使用说明

As a user,
I want to access API documentation and quick start guide,
So that I can learn how to use the Router.

**Acceptance Criteria:**

**Given** I am on the Dashboard home page
**When** I scroll down
**Then** I see "Quick Start" section with steps:
1. Connect your wallet and deposit 0G tokens
2. Create an API Key
3. Use the API Key in your code (show code snippet)
**And** code snippet example (copyable):
```typescript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://router.0g.ai/v1",
  apiKey: "0g_your_api_key_here"
});

const response = await client.chat.completions.create({
  model: "gpt-4",
  messages: [{role: "user", content: "Hello"}]
});
```
**And** "API Documentation" link to external docs (e.g., /docs or Gitbook)
**And** "Support" link to Discord/Telegram community
**And** section uses clean, minimal design matching OpenRouter style

### Story 7.6: 响应式设计与 OpenRouter 风格优化

As a user,
I want the Dashboard to work seamlessly on mobile and desktop,
So that I can manage my account on any device.

**Acceptance Criteria:**

**Given** the Dashboard is fully functional on desktop
**When** I access it on mobile (375px width)
**Then** navigation collapses to hamburger menu
**And** balance cards stack vertically
**And** API key table scrolls horizontally or shows condensed view
**And** all buttons and interactive elements have touch-friendly size (min 44px)
**And** modals are full-screen on mobile
**And** font sizes scale appropriately (16px base on mobile)
**And** when I access on tablet (768px), layout uses 2-column grid
**And** when I access on desktop (1280px+), layout uses 3-column grid
**And** design matches OpenRouter aesthetic: clean, minimal, functional
**And** page load time < 2 seconds (NFR-P5)
**And** HTTPS enabled, XSS/CSRF protection implemented (NFR-S2, S9)
