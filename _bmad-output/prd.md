---
stepsCompleted: [1, 2, 3, 4, 6, 7, 8, 9, 10, 11]
inputDocuments:
  - '/home/raven/workspace/bmad/router-design.md'
  - '/home/raven/workspace/bmad/router-requirements.md'
documentCounts:
  briefs: 0
  research: 0
  brainstorming: 0
  projectDocs: 2
workflowType: 'prd'
lastStep: 11
completed: true
completedDate: '2025-12-25'
project_name: 'bmad'
user_name: 'Raven'
date: '2025-12-25'
---

# Product Requirements Document - bmad

**Author:** Raven
**Date:** 2025-12-25

## Executive Summary

### Product Vision

0G Router 是 0G Serving 生态系统的统一 API 网关，作为用户与去中心化 Provider 网络之间的桥梁。它提供 OpenAI API 兼容的接口，让开发者能够无缝接入去中心化的推理服务网络。

**核心职责：**
- 统一接入：用户只需对接 Router，无需关心底层 Provider
- 费用代收：用户向 Router 付费，Router 管理与各 Provider 的结算
- 智能路由：根据价格、延迟、可用性等因素选择最优 Provider

### What Makes This Special

**去中心化推理网络的创新与挑战：**

0G Router 挑战了传统推理服务的中心化模式。与 OpenRouter 等平台依赖精选的少数供应商不同，0G Router 的 Provider 来自 0G Compute Network —— 理论上任何拥有 GPU 的个人都可以加入网络成为 Provider。这种开放性带来了更多的供应和潜在的价格优势。

**核心差异化特征：**

1. **去中心化准入** - Provider 通过链上注册加入，无需平台审核，降低准入门槛
2. **TEE 可验证推理** - 使用 TEE (Trusted Execution Environment) 硬件级保证推理结果可信，数据安全
3. **透明路由与计费** - Response Trace 提供完整的 Provider 信息和计费明细，用户可验证每次请求的路由决策
4. **签名式认证** - 钱包签名生成 API Key，可验证、可追溯、可撤销
5. **链上结算** - 与 Provider 的结算通过链上合约，透明可审计

**核心挑战：TEE 门槛与去中心化的平衡**

项目面临一个根本性的权衡：
- **无 TEE Provider**：准入门槛低，能吸引更多 Provider，但难以验证可信度，数据安全无保障
- **TEE Provider**：提供硬件级可信保证，数据安全有保障，但 TEE 门槛高（硬件要求、技术复杂度），限制了潜在 Provider 数量

当前设计选择了**仅接入 TEE Provider** (`teeSignerAcknowledged=true`)，优先保证可信度和数据安全，而非最大化去中心化程度。

**成功愿景：**

如果 0G Router 成功，用户将体验到：
- **价格下降** - 更多 Provider 加入带来竞争，推理成本降低
- **数据安全保证** - TEE 硬件级隐私保护，比中心化平台的"承诺不记录"更可信
- **透明可验证** - 每次请求的路由、计费、结果都可以独立验证

## Project Classification

**Technical Type:** API Backend
**Domain:** Blockchain/Web3
**Complexity:** High
**Project Context:** 新系统实现（基于详细设计文档）

**技术栈：**
- OpenAI API 兼容接口
- 0G 链上合约（Provider 注册、TEE 认证）
- 链下数据库（Credit 管理）
- TEE (SGX) 签名验证
- Web3 钱包集成（MetaMask/WalletConnect）

**复杂度因素：**

作为 Blockchain/Web3 领域的高复杂度项目，需要特别关注：
- 链上合约设计与交互
- TEE 集成与验证机制
- 加密签名与钱包集成
- Gas 优化
- 安全审计要求
- 链上链下数据同步
- 分布式系统的一致性保证

## Success Criteria

### User Success

**核心用户价值：**

1. **无痛迁移** - 开发者从 OpenAI API 迁移只需改 2 行代码
   - 完全兼容 OpenAI API 核心参数（messages, temperature, max_tokens, stream, tools 等）
   - 现有代码无需重写
   - 成功标准：支持所有主流 OpenAI SDK

2. **成本优势** - 推理成本比中心化平台更低
   - 更多 Provider 加入带来价格竞争
   - 透明的计费明细（Response Trace）
   - 成功标准：价格具有竞争力，用户感受到成本下降

3. **数据安全保证** - TEE 硬件级数据安全
   - 每个响应都有 TEE 签名可验证
   - 数据在 TEE 环境中安全处理
   - 成功标准：100% 推理请求由 TEE Provider 处理并签名

### Business Success

**MVP 验证阶段（先验证可行性，不设具体数字目标）：**

- **可行性验证** - 证明去中心化推理网络模式能够运作
- **早期采用者** - 获得早期开发者反馈，验证产品市场契合度
- **网络启动** - 建立初始的 TEE Provider 网络，验证认证流程
- **用户留存** - 早期用户持续使用，而非仅仅试用后离开

**核心业务指标：**
- **用户数** - 接入 0G Router 的开发者/项目数量
- **请求量** - 每日推理请求总数
- **Provider 数量** - 网络中活跃的 TEE Provider 节点数

**网络效应：**
- Provider 增加 → 价格降低 → 用户增长 → 更多 Provider 加入

### Technical Success

**性能要求：**
- 单实例 QPS >= 1000
- 路由决策延迟 < 10ms
- 端到端延迟增加 < 50ms
- 连接池复用率 > 80%

**可用性要求：**
- 服务可用性 >= 99.9%
- 故障转移时间 < 1s
- 支持水平扩展（无状态设计）
- 支持平滑重启（不丢失请求）

**安全要求：**
- 所有 API 需要认证
- 支持 HTTPS
- TEE 签名验证通过率 100%
- 敏感数据不落盘

**功能完整性：**
- OpenAI API 完全兼容
- 智能路由和故障转移正常工作
- Credit 计费系统准确无误（事务保证原子性）
- Provider 健康监控有效（主动 + 被动）

### Measurable Outcomes

**用户层面：**
- 用户能在 10 分钟内完成从 OpenAI API 到 0G Router 的迁移
- 用户能验证每次推理请求的 TEE 签名
- 用户能在 Dashboard 查看详细的计费明细和使用统计

**技术层面：**
- 99.9% 的请求在故障转移后成功完成
- 路由决策准确性：选择的 Provider 成功率 > 95%
- 健康检查准确性：标记为健康的 Provider 可用率 > 98%

**业务层面：**
- 早期用户留存率和活跃度
- Provider 网络规模和稳定性
- 平台交易量和增长趋势

## Product Scope

### MVP - Minimum Viable Product

**Phase 1 核心功能（必须工作才有用）：**

**服务发现与路由：**
- 从链上合约同步 Provider 列表
- 只路由到 TEE 认证的 Provider (`teeSignerAcknowledged=true`)
- 基础负载均衡（轮询策略）
- 请求转发和故障重试（5xx/超时自动重试）

**API 接口：**
- `/v1/chat/completions` - OpenAI 兼容的推理接口
- `/v1/models` - 获取可用模型列表
- `/v1/account/balance` - 查询用户余额
- 支持流式输出（SSE）

**认证与计费：**
- 签名式 API Key 认证（钱包签名生成）
- 链下 Credit 系统（数据库管理）
- 0G Token 直接充值（监听链上事件）
- 实时扣费（按 Token 数计费）
- Provider 结算

**健康监控：**
- 被动健康检查（根据请求结果）
- 连续失败后熔断机制

**Web Dashboard：**
- 钱包连接登录
- 余额查询
- API Key 管理（创建、查看、撤销）

### Growth Features (Post-MVP)

**Phase 2 增强功能（让它更有竞争力）：**

**高级路由策略：**
- 延迟优先路由
- 价格优先路由
- 加权路由策略
- 用户可指定路由偏好

**增强监控：**
- 主动健康检查（定期探测 Provider）
- TEE 心跳验证
- 监控指标（Prometheus）
- 链上状态同步（监听 Provider 注册/注销事件）

**验证与可见性：**
- TEE 签名验证
- Response Trace（完整的路由和计费明细）
- 使用统计（Dashboard）

**扩展充值方式：**
- Payment Layer 集成
- 支持多种支付方式

**多模态支持：**
- text-to-image 服务
- speech-to-text 服务

### Vision (Future)

**Phase 3 高级功能与生态（梦想版本）：**

**开发者生态：**
- 官方 TypeScript/Python SDK
- OAuth PKCE 授权（用户代付模式）
- Provisioning API（企业多租户管理）

**高级功能：**
- 粘性路由（KV Cache 优化）
- 地理位置路由
- 模型变体支持（`:nitro`, `:extended`）
- 工具调用适配层
- 响应修复（JSON Healing）
- 消息转换（Middle-out）

**用户体验增强：**
- OAuth 登录（GitHub/Google）+ 托管钱包
- 申请提现功能
- 详细的使用分析和洞察

## User Journeys

### Journey 1: 李明 - 寻找可持续的 AI 成本方案

李明的 AI 聊天应用刚刚获得了一些早期用户的喜爱，DAU 从 500 涨到了 5000。但每月 OpenAI API 账单已经从 $500 飙升到 $5000，吞噬了几乎所有营收。他开始担心：如果继续增长，API 成本会压垮整个业务。深夜，他在寻找替代方案时发现了 0G Router。

他看到"OpenAI API 完全兼容"这几个字，决定试试。第二天早上，他花了不到 10 分钟：连接钱包，充值了一些 0G Token，创建了 API Key，然后修改代码——只改了 2 行（baseURL + apiKey）。测试请求发出，返回成功。

关键时刻来了：他打开 Response Trace，看到了完整的计费明细——每个请求的 input tokens、output tokens、单价、总费用，以及选中的 Provider 地址。这种透明度让他第一次真正理解自己的 API 成本构成。更重要的是，他发现同样的请求，成本只有原来的 70%。

运行一周后，他确认了这个数字：成本降低了 30%。三个月后，他的 DAU 增长到 15000，但 API 成本只从 $5000 增长到 $7500，而不是预期的 $15000。这让他有足够的现金流继续投入产品开发。李明终于找到了可持续的增长路径。

### Journey 2: Sarah - 医疗数据的硬件级隐私保证

Sarah 的医疗科技公司正在开发一个 AI 辅助诊断系统，需要处理大量敏感的患者数据。现有的 API 服务商虽然声称"不记录数据"，但她的法务团队不满意这种"承诺式"的隐私保护。HIPAA 合规审计要求可验证的数据安全机制——她需要一个技术上可证明的解决方案。

在评估 0G Router 时，Sarah 的安全团队首先验证了技术架构。他们提取了一个推理请求的完整响应，包含 TEE 签名。使用 0G Router 提供的验证工具，他们从链上合约获取了 Provider 的 TEE 公钥，验证了签名的真实性——签名匹配，证明推理确实在 TEE 环境中执行，数据没有被外部访问。

这个技术验证成为了转折点。在 HIPAA 审计中，Sarah 能够向审计员展示：每个 API 请求都有硬件级的隐私保护，而不仅仅是服务商的"承诺"。审计员查看了技术文档、验证了几个样本签名，认可了这种基于 TEE 的数据保护机制。

六个月后，Sarah 的诊断系统通过了 HIPAA 审计，正式上线。她终于可以安心地扩展服务，知道患者数据在技术层面得到了可验证的保护。更重要的是，她为医疗 AI 行业树立了一个新的隐私保护标准。

### Journey 3: 张伟 - 监控自动化流程并处理异常

张伟是 0G Router 的运维工程师，负责确保整个平台的稳定运行。某天下午，他收到告警：**Router 的自动充值流程失败了**。系统本应自动给 3 个高流量 Provider 充值，但由于 **Main Account 余额不足**，充值失败了。

他立即打开监控 Dashboard 检查：
- Main Account 余额：只剩 5 0G（低于最低阈值 100 0G）
- 3 个 Provider 的 Sub-Account 余额告急，即将无法提供服务
- 自动充值队列中有 3 笔待处理的充值请求处于失败状态

张伟快速做出决策：从 Router 的冷钱包紧急转账 1000 0G 到 Main Account。15 分钟后，充值到账。他验证自动充值流程自动重试成功，3 个 Provider 的 Sub-Account 成功充值。路由服务恢复正常，用户 API 请求成功率回升到 99.9%。

这次事件后，张伟调整了运维策略：将 Main Account 余额预警阈值从 100 0G 提高到 500 0G，给团队更多反应时间。他还优化了每日消耗预测模型，并建立了冷钱包余额的二级监控，确保永远不会再因资金问题影响服务。

### Journey Requirements Summary

**这些用户旅程揭示了 0G Router 需要的核心能力：**

**API 层 - 开发者体验（Journey 1 & 2）：**
- OpenAI API 完全兼容（`/v1/chat/completions`, `/v1/models` 等）
- 极简迁移流程（只需修改 2 行代码）
- Web Dashboard：钱包连接、充值、API Key 管理
- Response Trace：透明的计费明细（tokens、单价、Provider 信息）
- TEE 签名验证：每个响应包含可验证的 TEE 签名
- 验证工具/SDK：从链上获取 TEE 公钥并验证签名
- 技术文档：支持合规审计（HIPAA 等）

**路由与服务保障（Journey 1 & 3）：**
- 智能路由：根据价格、延迟、健康状态选择 Provider
- 故障转移：5xx/超时自动重试
- 被动健康检查：根据请求结果更新 Provider 状态
- 熔断机制：连续失败后暂停路由

**账户与资金管理（Journey 3）：**

Router 服务自动化：
- Provider Sub-Account 余额自动监控
- 自动充值机制（余额低于阈值时从 Main Account 转账）
- Main Account 余额预警
- 余额消耗预测和计划

运维管理界面：
- 监控 Dashboard：
  - Main Account 余额和历史
  - 所有 Provider Sub-Account 余额状态
  - 自动充值记录和失败日志
- 告警系统：
  - Main Account 余额不足告警
  - 自动充值失败告警
  - Provider Sub-Account 余额危险告警
- 管理工具：
  - 手动触发充值
  - 调整充值阈值和策略
  - 从冷钱包补充 Main Account
- 服务健康监控：
  - API 性能指标（QPS、延迟、错误率）
  - 数据库性能
  - 链上同步状态

**计费与结算（Journey 1 & 3）：**
- 用户 Credit 系统（链下数据库管理）
- 实时扣费（按 Token 数计费）
- Router 作为用户向 Provider 结算
- 事务保证计费准确性

## Innovation & Novel Patterns

### Detected Innovation Areas

0G Router 引入了多个突破性创新，重新定义了推理服务的基础架构：

1. **去中心化推理网络架构**
   - 打破中心化平台对 Provider 的垄断
   - 理论上任何拥有 GPU 的个人都可以成为 Provider
   - 通过链上注册和 0G 官方审查机制保证准入质量
   - 创新点：平衡去中心化开放性与服务质量保证

2. **TEE 硬件级可验证推理**
   - 超越"承诺不记录"的软保证，提供硬件级证明
   - Provider 在 TEE 中生成 key pair，private key 签名每个 response
   - 用户可以用 public key 验证签名，无需完整 attestation report
   - 创新点：为推理服务建立新的隐私保护标准，特别适用于医疗等敏感领域

3. **透明路由与计费机制**
   - Response Trace 提供完整的路由决策和计费明细
   - 用户可以验证每次请求被路由到哪个 Provider
   - 打破传统 API 服务的黑盒模式
   - 创新点：将 Web3 的透明度理念引入 AI 推理服务

4. **签名式认证协议**
   - 钱包签名生成 API Key，取代传统随机字符串
   - 可验证来源、可追溯使用、可撤销访问
   - 创新点：将 Web3 身份体系与 API 认证融合

5. **链上链下混合架构**
   - Provider 注册和审查在链上（去中心化、透明）
   - 服务计费和路由在链下（高性能、低延迟）
   - Router 作为用户与 Provider 间的桥梁，自动管理账户充值
   - 创新点：平衡去中心化理念与实际性能需求

### Market Context & Competitive Landscape

**现有解决方案的局限：**
- **OpenAI API**：完全中心化，价格无竞争，数据隐私依赖信任
- **OpenRouter**：中心化平台，精选供应商，无硬件级隐私保证
- **自建推理服务**：成本高，需要 GPU 硬件和运维能力

**0G Router 的差异化：**
- 去中心化 Provider 网络 → 价格竞争 → 成本下降
- TEE 硬件级保证 → 合规审计可验证 → 适用敏感领域
- 透明路由计费 → 用户可审计 → 建立信任

**核心假设需要市场验证：**
- TEE 门槛是否会限制 Provider 数量？
- 用户是否真的关心透明度和可验证性？
- 去中心化是否真的能带来成本优势？

### Validation Approach

**MVP 阶段的市场验证策略：**

由于创新的本质，许多假设需要通过实际市场反馈来验证，而非理论推导。MVP 阶段将通过以下方式获得早期信号：

**1. 早期采用者反馈**
- 成本敏感用户（如李明）：验证价格优势假设
- 合规需求用户（如 Sarah）：验证 TEE 可审计性假设
- 通过用户留存率判断产品市场契合度

**2. 关键指标观察**
- **Provider 数量增长**：TEE 门槛是否真的阻碍加入？
- **价格竞争效果**：更多 Provider 是否真的带来价格下降？
- **用户行为**：有多少用户真的去验证 TEE 签名？透明度是否被重视？
- **API 迁移摩擦**：开发者迁移的实际难度和意愿

**3. 网络效应验证**
- 观察 Provider 增加 → 价格降低 → 用户增长 的飞轮是否启动
- 监控早期 Provider 的留存率和活跃度

### Risk Mitigation

**识别的创新风险与备选方案：**

1. **风险：TEE Provider 数量不足**
   - **备选方案（待评估）**：考虑混合模式，允许 non-TEE Provider 但明确标注，让用户选择
   - **当前策略**：先验证市场对 TEE 的真实需求

2. **风险：钱包连接门槛阻碍用户**
   - **备选方案**：Phase 2 OAuth + 托管钱包（已规划）
   - **验证指标**：MVP 阶段观察钱包连接的转化率和流失率

3. **风险：透明度和可验证性无人关心**
   - **应对**：即使用户不主动验证，透明机制本身也是市场差异化点
   - **验证指标**：早期采用者的反馈和留存

4. **风险：去中心化未能带来成本优势**
   - **应对**：需要足够的 Provider 规模才能产生竞争效应
   - **最小规模假设**：至少需要 5-10 个活跃 Provider 才能启动价格竞争

**实用主义原则：**
许多创新风险无法在开发前完全消除，需要通过实际市场投放和快速迭代来验证和调整。MVP 的目标是以最小成本验证核心假设。

## API Backend + Blockchain/Web3 Specific Requirements

### Project-Type Overview

0G Router 是一个**混合架构项目**,结合了传统 API Backend 的 OpenAI 兼容接口和 Blockchain/Web3 的去中心化支付/账户管理。核心技术栈包括:

- **API Layer**: RESTful API,OpenAI 协议兼容,JSON 数据格式
- **Blockchain Layer**: 0G Chain 智能合约,钱包集成 (MetaMask 优先)
- **Hybrid Architecture**: Off-chain Credit 系统 + On-chain 账户结算

### Technical Architecture Considerations

#### API 架构决策

**1. 端点规格 (Endpoint Specifications)**

核心端点 (MVP 完整列表):

**AI 服务端点:**
- `POST /v1/chat/completions` - OpenAI 兼容的聊天补全接口
- `GET /v1/models` - 可用模型列表查询

**账户管理端点:**
- `POST /accounts/deposit` - 从钱包充值到 Main Account
- `POST /accounts/withdraw` - 从 Main Account 提现到钱包
- `GET /accounts/balance` - 查询 Main Account 和各 Provider Sub-Account 余额
- `POST /accounts/transfer` - Main Account 向 Sub-Account 转账 (内部使用)

**认证管理端点:**
- `POST /auth/apikey/create` - 创建新的 Signature-based API Key
- `GET /auth/apikey/list` - 列出当前用户所有 API Keys
- `DELETE /auth/apikey/revoke` - 撤销指定 API Key

**健康监控端点 (内部):**
- `GET /providers/health` - Provider 健康状态查询
- `GET /metrics/usage` - 使用量统计 (为账单和自动充值提供数据)

**2. 认证与授权模型 (Authentication Model)**

**用户认证 - Signature-based API Key:**
- 生成方式: 用户用钱包私钥签名特定消息生成 API Key
- 验证方式: Router 通过公钥验证签名有效性
- 特性:
  - ✅ 支持多个 API Key (每个用户可创建多个,方便不同应用隔离)
  - ✅ 过期策略: 默认 90 天过期,可配置 (30/90/180/365 天)
  - ✅ 可撤销: 用户可随时删除 API Key
  - ✅ 链上可验证: 与钱包地址绑定,透明可追溯

**Router 与 Provider 认证:**
- 基于 0G Compute Network 的 Account Management 系统
- Router 为每个 Provider 维护独立的 Sub-Account
- 每次请求时 Provider 从对应 Sub-Account 扣费

**3. 数据格式与协议 (Data Schemas)**

**请求格式 (OpenAI 兼容):**
```json
{
  "model": "gpt-4",
  "messages": [{"role": "user", "content": "Hello"}],
  "temperature": 0.7,
  "max_tokens": 100
}
```

**响应格式 (增强版 OpenAI 格式):**
```json
{
  "id": "chatcmpl-xxx",
  "object": "chat.completion",
  "created": 1234567890,
  "model": "gpt-4",
  "choices": [...],
  "usage": {...},

  "trace": {
    "provider_id": "0x1234...abcd",
    "routing_path": ["candidate_1", "candidate_2", "selected"],
    "tee_signature": "0xabc...",
    "billing": {
      "tokens_used": 150,
      "cost_in_credits": 0.003,
      "provider_fee": 0.0025,
      "router_margin": 0.0005
    }
  }
}
```

**Response Trace 策略:**
- ✅ 默认每次都返回 (无需额外参数)
- 包含完整的路由决策、TEE 签名、计费明细
- 支持用户验证 Provider 的 TEE 签名 (通过公钥验证)

**4. 错误码标准 (Error Codes)**

遵循 OpenAI 错误码标准 + 扩展 0G 特定错误:

| 错误码 | HTTP Status | 说明 |
|--------|-------------|------|
| `invalid_api_key` | 401 | API Key 无效或已过期 |
| `insufficient_balance` | 402 | 账户余额不足 |
| `rate_limit_exceeded` | 429 | 超出速率限制 (基于余额的动态限制) |
| `provider_unavailable` | 503 | 所有 Provider 不可用 |
| `tee_verification_failed` | 500 | TEE 签名验证失败 (可选验证模式) |
| `model_not_found` | 404 | 请求的模型不存在 |

**5. 速率限制策略 (Rate Limits)**

**基于账户余额的动态限制:**
- 不是传统的 "每分钟 N 次请求"
- 而是根据账户余额动态计算可用请求量
- 算法: `max_requests = min(balance / avg_request_cost, 1000)` (上限 1000 并发)
- 当余额接近 0 时,自动降低速率限制并通知用户充值

**背后的 Provider 容量限制:**
- Router 智能路由会考虑 Provider 的健康状态和容量
- 当 Provider 过载时自动切换到其他 Provider

**6. API 版本管理 (Versioning)**

**版本策略:**
- 当前版本: `/v1/`
- 升级原则: **向后兼容** (Backward Compatible)
  - 新增字段不影响旧客户端 (旧客户端忽略新字段)
  - 废弃字段保留至少 6 个月,提前通知用户
  - Breaking changes 发布新版本 `/v2/`,同时维护 `/v1/` 至少 12 个月

**版本切换策略:**
- 通过 URL 路径区分版本 (`/v1/`, `/v2/`)
- 提供 `X-API-Version` header 支持同一端点的版本协商 (可选)

**7. SDK 需求 (SDK Support)**

**MVP 阶段:**
- ❌ 不提供官方 SDK
- ✅ 提供详细的 HTTP API 文档 (OpenAPI 3.0 规范)
- ✅ 提供 cURL 和代码示例 (Python/JavaScript/Go)

**Post-MVP (Growth Phase):**
- 根据用户反馈决定是否开发官方 SDK
- 优先级: Python > JavaScript/TypeScript > Go

---

### Blockchain/Web3 Technical Requirements

#### 链架构决策

**1. 链选择 (Chain Specifications)**

**主链: 0G Chain (唯一支持)**
- 网络: 0G Mainnet / Testnet
- 原因:
  - 0G Compute Network 原生支持
  - Provider 注册合约部署在 0G Chain
  - 账户管理智能合约在 0G Chain
- 未来扩展: MVP 阶段不考虑多链,根据市场需求评估

**依赖的 0G 基础设施:**
- 0G Compute Network (Provider 网络)
- 0G 官方智能合约 (Provider 注册、Account Management)
- 0G 节点 RPC 服务

**2. 钱包集成 (Wallet Support)**

**MVP 支持 (Phase 1):**
- ✅ **MetaMask** (优先级 1)
  - 实现方式: `window.ethereum` API
  - 用途: 钱包连接、签名生成 API Key、账户充值/提现
  - 覆盖场景: 桌面浏览器用户 (主要开发者群体)

**Growth 支持 (Phase 2):**
- ⏳ **WalletConnect v2** (优先级 2)
  - 用途: 移动端钱包连接,支持 200+ 钱包 app
  - 覆盖场景: 移动端用户,非 MetaMask 用户

**技术实现建议:**
- 使用 `wagmi` 或 `web3-react` 库统一处理钱包连接
- 便于后续扩展支持更多钱包 (Coinbase Wallet, Rainbow 等)

**3. 智能合约接口 (Smart Contract Integration)**

**Router 依赖的合约 (由 0G 提供):**

**Provider Registry Contract:**
- 功能: 查询已注册的 Provider 列表及其 TEE 状态
- Router 调用: 定期同步 Provider 列表,过滤 0G 官方认证的 TEE Provider
- 关键方法:
  - `getProviderList()` - 获取所有 Provider
  - `getProviderInfo(address)` - 获取单个 Provider 详情 (包含 TEE 公钥)
  - `isProviderActive(address)` - 检查 Provider 是否活跃

**Account Management Contract:**
- 功能: Main Account 和 Sub-Account 管理
- Router 调用: 充值、提现、创建 Sub-Account、转账、Refund
- 关键方法:
  - `deposit()` - 用户充值到 Main Account
  - `withdraw(uint256 amount)` - 从 Main Account 提现到钱包
  - `createSubAccount(address provider)` - 为 Provider 创建 Sub-Account
  - `transfer(address subAccount, uint256 amount)` - Main Account → Sub-Account 转账
  - `refund(address subAccount)` - Sub-Account → Main Account (24 小时锁定期)
  - `getBalance(address account)` - 查询余额

**4. Gas 优化策略 (Gas Optimization)**

**动态充值策略 (核心优化):**
- 不是每次请求都充值,而是**按使用量动态批量充值**
- 算法:
  ```
  if (sub_account_balance < threshold) {
    top_up_amount = estimated_daily_usage * 3  // 充值 3 天用量
    transfer(main_account -> sub_account, top_up_amount)
  }
  ```
- 优势: 减少链上交易次数,降低 gas 成本

**自动 Refund 机制 (长期未使用):**
- 使用 Provider SDK 提供的自动 refund 功能
- 策略: 当 Sub-Account **连续 30 天无使用记录**,自动触发 refund
- 流程:
  ```
  1. 检测到 30 天无活动
  2. 调用 refund(sub_account)
  3. 24 小时锁定期后,资金自动返回 Main Account
  ```
- 优势: 避免资金在闲置 Sub-Account 中沉淀

**批量操作支持 (未来优化):**
- 如果 0G 合约支持,考虑批量创建 Sub-Account 或批量转账
- 进一步降低 gas 成本

**5. 安全审计计划 (Security Audit)**

**合约审计:**
- 0G 提供的智能合约由 **0G 团队负责审计**
- Router 团队依赖 0G 官方审计报告
- 如果 Router 需要部署自定义合约 (如 Credit 系统的链上部分),则需进行**第三方安全审计**

**审计重点领域:**
- 账户管理逻辑 (充值/提现/转账/refund)
- 权限控制 (确保只有账户拥有者可操作)
- Reentrancy 攻击防护
- 整数溢出/下溢保护
- Gas 限制攻击防护

**审计时间表:**
- MVP 上线前: 依赖 0G 官方审计
- Post-MVP (如有自定义合约): 联系 CertiK/OpenZeppelin 等审计机构

---

### Implementation Considerations

**1. 混合架构挑战:**
- Off-chain Credit 系统 (数据库) + On-chain Account 系统 (智能合约)
- 需确保两者数据一致性:
  - Credit 扣费 (off-chain) 必须对应实际的 Provider 扣费 (on-chain)
  - 定期对账机制,检测差异并报警

**2. TEE 验证的两层机制:**
- **入网审查** (由 0G 官方): Router 信任合约中的 Provider 列表
- **运行时验证** (用户可选): Router 提供 TEE 签名,用户自行验证
  - 不强制,用户根据数据敏感度决定是否验证
  - 验证失败时,用户可向 Router 投诉,Router 移除该 Provider

**3. 账户余额监控与预警:**
- Main Account 余额低于阈值 → 邮件/Webhook 通知用户充值
- Sub-Account 余额异常 (快速耗尽) → 报警,可能是 Provider 作弊或计费错误
- 自动化运维脚本监控所有账户健康状态

**4. API 兼容性测试:**
- 使用 OpenAI 官方 SDK (Python/JavaScript) 进行兼容性测试
- 确保只改 `base_url` 即可无缝迁移
- 关键测试场景: Chat Completions、Streaming、Error Handling

**5. Provider 健康监控与路由:**
- 定期 health check (每 30 秒)
- 根据响应时间、成功率、余额状态动态调整路由权重
- 故障转移: 当 Provider 失败时,自动重试其他 Provider

## Project Scoping & Phased Development

### MVP Strategy & Philosophy

**MVP Approach:** Experience MVP (体验型)

0G Router 的 MVP 专注于交付**完整的核心用户体验**,而非仅仅"能用"的最小功能。我们要让早期用户(特别是成本敏感的开发者如李明)体验到完整的价值主张:
- 无痛迁移 (2 行代码从 OpenAI 切换)
- 成本降低 (透过去中心化 Provider 网络)
- 按需透明度 (通过 `/traces/{chat_id}` 查询详细信息)

**核心设计原则:**
- **标准优先**: 100% OpenAI API 兼容,响应格式完全标准,不增加额外字段
- **按需增强**: 透明度和验证能力通过独立端点提供,不强加给所有用户
- **渐进式体验**: 普通用户得到标准体验,高级用户可以深入探索

**资源需求 (MVP):**
- **团队规模**: 2-3 后端工程师 + 1 前端工程师 + 0.5 DevOps
- **开发周期**: 8-10 周
- **关键技能**: Web3 (智能合约集成)、API 开发、React/Next.js

---

### MVP Feature Set (Phase 1)

**目标用户:** 主要服务成本敏感的开发者 (李明),部分支持运维监控需求 (张伟)

#### 核心 API 服务

**AI 推理接口:**
- `POST /v1/chat/completions` - OpenAI 完全兼容格式
- `GET /v1/models` - 可用模型列表
- 支持流式输出 (Server-Sent Events)
- 响应格式: 标准 OpenAI 格式 (包含 `id` 作为 chat_id,包含 `usage`)

**透明度查询接口 (新增):**
- `GET /v1/traces/{chat_id}` - 查询请求的详细信息
  - Provider ID 和地址
  - TEE 签名 (已记录,供后验)
  - 路由决策路径
  - 详细计费拆分

#### 智能路由与健康监控

**路由策略:**
- 基础负载均衡 (轮询策略)
- 自动故障转移 (5xx/超时重试其他 Provider)
- 被动健康检查 (根据请求结果判断)
- 连续失败熔断机制

**Provider 管理:**
- 从 0G 链上合约同步 Provider 列表
- 只路由到 TEE 认证的 Provider (`teeSignerAcknowledged=true`)
- Provider 状态管理 (健康/故障/熔断)

#### 账户与认证系统

**用户端功能:**
- 钱包连接 (MetaMask 支持)
- Signature-based API Key:
  - 创建 API Key (钱包签名生成)
  - 列出所有 API Keys
  - 撤销 API Key
  - 过期策略: 默认 90 天
- Main Account 充值/提现 (与 0G 合约交互)
- 余额查询

**Router 端功能 (自动化,无 UI):**
- 为每个 Provider 创建 Sub-Account
- 动态充值策略:
  ```
  if (sub_account_balance < threshold) {
    top_up_amount = estimated_daily_usage * 3
    transfer(main_account -> sub_account, top_up_amount)
  }
  ```
- 自动 Refund 机制 (30 天无使用)
- Main Account 余额预警 (邮件/Webhook)

#### 用户端 Web Dashboard

**基础功能:**
- 钱包连接登录
- 余额查询 (Main Account)
- API Key 管理界面
- 基础使用说明和文档链接

**不包含 (移到 Phase 2):**
- ❌ 使用统计和分析
- ❌ 详细的计费历史
- ❌ Provider 列表和状态查看

#### 计费与结算

**链下 Credit 系统:**
- 用户 Credit 管理 (数据库)
- 实时扣费 (按 Token 数)
- 事务保证 (避免超扣/漏扣)

**链上结算:**
- Router 作为用户向 Provider 支付
- Sub-Account 余额管理
- 基础对账机制 (每日批量,人工处理差异)

#### 数据记录 (供后验)

**记录但不主动验证:**
- 每个请求的 TEE 签名
- Provider 信息和 TEE 公钥
- 路由决策记录
- 详细计费记录

**验证能力延后到 Phase 2:**
- TEE 签名验证文档
- 验证示例代码
- HIPAA 合规技术文档

---

### Post-MVP Features

#### Phase 2: Growth Features (Post-MVP)

**目标:** 增强体验,支持更多用户场景 (包括 Sarah 的合规需求)

**用户体验增强:**
- 使用统计 Dashboard (请求量、费用趋势、模型分布)
- 详细计费历史和账单下载
- Provider 列表和实时状态查看

**运维能力:**
- 运维 Dashboard (UI):
  - Sub-Account 余额监控
  - 自动充值记录和失败日志
  - 告警管理界面
  - 手动充值工具
- 主动健康检查 (定期探测 Provider)
- TEE 心跳验证

**验证与合规:**
- TEE 签名验证完整文档
- 验证示例代码 (Python/JavaScript/Go)
- 验证工具/SDK
- HIPAA 合规技术文档

**路由增强:**
- 高级路由策略:
  - 延迟优先
  - 价格优先
  - 用户自定义偏好
- 加权负载均衡

**支付扩展:**
- WalletConnect v2 支持
- Payment Layer 集成 (支持更多支付方式)

#### Phase 3: Expansion (Vision)

**开发者生态:**
- 官方 SDK (Python/JavaScript/Go)
- OAuth PKCE 授权 (用户代付模式)
- Provisioning API (企业多租户)

**高级功能:**
- 粘性路由 (KV Cache 优化)
- 地理位置路由
- 模型变体支持
- 工具调用适配层
- 响应修复 (JSON Healing)

**用户体验:**
- OAuth 登录 + 托管钱包 (降低 Web3 门槛)
- 详细的使用分析和洞察

**多模态支持:**
- text-to-image 服务
- speech-to-text 服务

---

### Risk Mitigation Strategy

#### 技术风险缓解

**链上链下一致性:**
- MVP: 每日批量对账,人工处理差异
- Phase 2: 实时对账机制和自动告警

**TEE Provider 可用性:**
- MVP: 与 0G 合作,优先接入 3-5 个稳定 Provider
- Phase 2: 扩展 Provider 网络,考虑混合模式 (TEE + non-TEE)

**0G 合约依赖:**
- 提前与 0G 团队确认合约稳定性和接口
- 开发前进行合约接口验证

#### 市场风险缓解

**透明度价值验证:**
- 监控 `/traces/{chat_id}` 调用频率
- 早期用户访谈,了解透明度是否被重视
- 即使用户不查询,透明机制本身也是营销点

**Provider 网络规模:**
- MVP 上线 3 个月后评估增长曲线
- 如果 TEE Provider 不足,Phase 2 考虑混合模式

**Web3 用户体验门槛:**
- 监控钱包连接转化率
- Phase 2 引入 OAuth + 托管钱包

#### 资源风险缓解

**最小可行团队:** 2 后端 + 1 前端 + 0.5 运维

**分阶段上线策略:**
1. Week 1-4: 核心 API + 基础路由
2. Week 5-6: 钱包集成 + 计费系统
3. Week 7-8: Dashboard + `/traces/{chat_id}`

**资源不足时的降级方案:**
- 砍掉用户端 Dashboard (用户通过 API 操作)
- 砍掉 `/traces/{chat_id}` (但保留数据记录)
- 核心保留: API + 钱包 + 认证

## Functional Requirements

### 1. AI 推理服务能力

**核心推理接口:**

- **FR1**: 用户可以通过 OpenAI 兼容的 `/v1/chat/completions` 接口请求 AI 推理服务
- **FR2**: 用户可以通过 `/v1/models` 接口查询可用的模型列表
- **FR3**: 用户可以使用流式输出 (SSE) 接收推理响应
- **FR4**: 系统返回标准 OpenAI 格式的响应 (包含 id, choices, usage)
- **FR5**: 用户可以在响应中获得 Token 使用量统计 (prompt_tokens, completion_tokens, total_tokens)

### 2. 账户与钱包管理能力

**钱包连接:**

- **FR6**: 用户可以通过 MetaMask 连接钱包进行身份验证
- **FR7**: 用户可以查看当前连接的钱包地址

**账户充值与提现:**

- **FR8**: 用户可以从钱包向 Main Account 充值 0G Token
- **FR9**: 用户可以从 Main Account 提现 0G Token 到钱包
- **FR10**: 用户可以查询 Main Account 的当前余额
- **FR11**: 系统可以监听链上充值事件并更新用户 Main Account 余额

**余额监控:**

- **FR12**: 用户可以在 Main Account 余额低于阈值时收到预警通知 (邮件/Webhook)

### 3. 认证与授权能力

**API Key 管理:**

- **FR13**: 用户可以使用钱包签名生成 Signature-based API Key
- **FR14**: 用户可以列出自己账户下的所有 API Keys
- **FR15**: 用户可以撤销指定的 API Key
- **FR16**: 系统可以验证 API Key 的有效性和过期状态
- **FR17**: API Key 可以设置过期时间 (默认 90 天)

**请求认证:**

- **FR18**: 所有 AI 推理请求必须通过有效的 API Key 进行认证
- **FR19**: 系统可以拒绝使用无效或过期 API Key 的请求

### 4. 路由与 Provider 管理能力

**Provider 发现与同步:**

- **FR20**: 系统可以从 0G 链上合约同步 Provider 注册列表
- **FR21**: 系统只将请求路由到 TEE 认证的 Provider (`teeSignerAcknowledged=true`)
- **FR22**: 系统可以查询 Provider 的详细信息 (地址、TEE 公钥、状态)

**智能路由:**

- **FR23**: 系统可以使用负载均衡策略 (轮询) 选择 Provider
- **FR24**: 系统可以在 Provider 请求失败时自动故障转移到其他 Provider
- **FR25**: 系统可以重试失败的请求 (5xx 或超时)

**健康监控:**

- **FR26**: 系统可以根据请求结果进行被动健康检查
- **FR27**: 系统可以在 Provider 连续失败时触发熔断机制
- **FR28**: 系统可以管理 Provider 状态 (健康/故障/熔断)

### 5. 透明度与追溯能力

**请求追溯:**

- **FR29**: 用户可以通过 chat_id 查询请求的详细 trace 信息
- **FR30**: 系统返回的 trace 信息包含 Provider ID 和地址
- **FR31**: 系统返回的 trace 信息包含路由决策路径 (候选 Provider 列表)
- **FR32**: 系统返回的 trace 信息包含详细计费拆分 (tokens 使用、费用、provider_fee、router_margin)

**TEE 验证支持:**

- **FR33**: 系统可以记录每个推理请求的 TEE 签名
- **FR34**: 系统可以在 trace 信息中返回 TEE 签名 (供用户后验)
- **FR35**: 系统可以提供 Provider 的 TEE 公钥信息 (通过合约查询)

### 6. 计费与结算能力

**用户计费 (链下 Credit):**

- **FR36**: 系统可以维护用户的 Credit 余额 (链下数据库)
- **FR37**: 系统可以根据 Token 使用量实时扣除用户 Credit
- **FR38**: 系统可以在用户 Credit 余额不足时拒绝请求并返回错误
- **FR39**: 系统可以保证计费事务的原子性 (避免超扣或漏扣)

**Router 与 Provider 结算 (链上 Sub-Account):**

- **FR40**: 系统可以为每个 Provider 创建独立的 Sub-Account
- **FR41**: 系统可以在 Sub-Account 余额低于阈值时自动从 Main Account 充值
- **FR42**: 系统可以计算动态充值金额 (基于预估使用量)
- **FR43**: 系统可以在 Sub-Account 连续 30 天无使用时自动触发 Refund
- **FR44**: 系统可以调用链上合约进行 Sub-Account 充值和 Refund 操作

**对账与监控:**

- **FR45**: 系统可以执行每日批量对账 (比对链下 Credit 扣费与链上 Provider 扣费)
- **FR46**: 系统可以在发现对账差异时生成告警日志

### 7. 用户界面能力 (Web Dashboard)

**基础 Dashboard:**

- **FR47**: 用户可以通过 Web 界面连接钱包登录
- **FR48**: 用户可以在 Dashboard 中查看 Main Account 余额
- **FR49**: 用户可以在 Dashboard 中创建、列出和撤销 API Keys
- **FR50**: 用户可以在 Dashboard 中访问基础使用说明和 API 文档链接

## Non-Functional Requirements

### Performance (性能)

**API 响应性能:**

- **NFR-P1**: `/v1/chat/completions` 端点的路由决策延迟必须 < 10ms (p99)
- **NFR-P2**: 端到端延迟增加 (Router 引入的额外延迟) 必须 < 50ms (p99)
- **NFR-P3**: 系统单实例必须支持 >= 1000 QPS (每秒查询数)
- **NFR-P4**: 连接池复用率必须 > 80% (减少与 Provider 的握手开销)

**Dashboard 性能:**

- **NFR-P5**: Web Dashboard 页面加载时间必须 < 2 秒 (首次内容绘制)
- **NFR-P6**: 钱包连接和签名操作响应时间 < 5 秒

### Security (安全性)

**数据保护:**

- **NFR-S1**: 所有 API 端点必须要求认证 (API Key 或钱包签名)
- **NFR-S2**: 所有通信必须通过 HTTPS 加密
- **NFR-S3**: 敏感数据 (私钥、签名) 禁止持久化到磁盘
- **NFR-S4**: 用户密码和 API Keys 必须使用行业标准加密 (如 bcrypt, Argon2)

**TEE 验证:**

- **NFR-S5**: 系统记录的 TEE 签名验证通过率必须 = 100% (所有记录的签名都必须有效)
- **NFR-S6**: 系统必须拒绝来自非 TEE 认证 Provider 的响应

**访问控制:**

- **NFR-S7**: 用户只能访问自己的账户数据和 API Keys
- **NFR-S8**: 无效或过期的 API Key 必须在 100ms 内被拒绝
- **NFR-S9**: 系统必须防护常见 Web 攻击 (SQL 注入、XSS、CSRF)

**钱包和合约安全:**

- **NFR-S10**: 与 0G 智能合约的交互必须经过 gas 限制保护 (防止无限 gas 消耗)
- **NFR-S11**: 钱包签名必须在前端生成,私钥永不传输到服务器

### Reliability (可靠性)

**服务可用性:**

- **NFR-R1**: 系统整体可用性必须 >= 99.9% (每月停机时间 < 43 分钟)
- **NFR-R2**: Provider 故障转移时间必须 < 1 秒 (用户无感知)
- **NFR-R3**: 系统必须支持平滑重启 (不丢失进行中的请求)
- **NFR-R4**: 系统必须支持无状态设计 (任何实例可随时重启)

**数据一致性:**

- **NFR-R5**: Credit 扣费必须具有事务原子性 (全部成功或全部失败,无部分扣费)
- **NFR-R6**: Sub-Account 充值操作必须具有幂等性 (重复调用不会重复扣费)
- **NFR-R7**: 链上链下对账差异必须在 24 小时内被检测和报警

**错误处理:**

- **NFR-R8**: 所有 5xx 和超时错误必须自动重试 (最多 3 次)
- **NFR-R9**: 系统必须在所有 Provider 不可用时返回明确的错误信息 (503 Service Unavailable)
- **NFR-R10**: 所有关键错误必须记录到日志系统 (包含请求 ID、时间戳、错误详情)

### Scalability (可扩展性)

**水平扩展:**

- **NFR-SC1**: 系统必须支持水平扩展 (增加实例线性提升 QPS)
- **NFR-SC2**: 系统必须支持 10x 用户增长,性能下降 < 10%
- **NFR-SC3**: 单个 Provider 故障不应影响整体系统吞吐量 > 20%

**Provider 网络扩展:**

- **NFR-SC4**: 系统必须支持动态添加 Provider (无需重启服务)
- **NFR-SC5**: 系统必须支持至少 100 个并发活跃 Provider

**数据库扩展:**

- **NFR-SC6**: Credit 数据库必须支持分片或读写分离 (应对高并发)
- **NFR-SC7**: 对账任务必须支持并行处理 (缩短对账时间)

### Integration (集成)

**OpenAI API 兼容性:**

- **NFR-I1**: `/v1/chat/completions` 必须 100% 兼容 OpenAI API 规范 (所有核心参数)
- **NFR-I2**: 响应格式必须与 OpenAI API 完全一致 (字段名、数据类型、结构)
- **NFR-I3**: 错误码必须遵循 OpenAI API 错误码标准 (如 `invalid_api_key`, `rate_limit_exceeded`)
- **NFR-I4**: 用户只需修改 `base_url` 和 `api_key` 即可从 OpenAI 迁移 (无需代码重构)

**0G 链上合约集成:**

- **NFR-I5**: 系统必须每 5 分钟同步一次 Provider 列表 (保持最新状态)
- **NFR-I6**: 合约调用失败必须重试 (指数退避,最多 5 次)
- **NFR-I7**: 系统必须监听链上充值事件 (实时更新用户余额)

**钱包集成:**

- **NFR-I8**: 必须支持 MetaMask 浏览器插件 (桌面和移动浏览器)
- **NFR-I9**: 钱包连接必须使用标准 EIP-1193 协议
