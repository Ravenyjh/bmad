# Sprint Change Proposal - 架构设计修正

**日期**: 2025-12-26
**提案编号**: SCP-2025-12-26-001
**状态**: Pending Approval
**优先级**: HIGH - 架构一致性问题

---

## 第 1 节：问题摘要 (Issue Summary)

### 问题陈述

在实现 Story 2.2 (0G Contract Integration and Balance Query) 时，发现实现方向与系统架构设计方案存在根本性偏差：

**核心问题**：Account 服务的 `GetBalance()` 方法错误地从链上合约查询余额，但根据系统设计文档（/tmp/del.md - EVM 链上充值/链下记账系统），余额应该维护在链下数据库中，链上合约仅作为充值入口（The Vault）。

### 发现背景

- **触发故事**: Story 2.2 - 0G Contract Integration and Balance Query (已完成)
- **发现时间**: 2025-12-26
- **发现方式**: 用户在 Code Review 时对照设计文档发现架构偏差

### 支持证据

**设计文档明确指出** (/tmp/del.md):
1. **"不要在合约里存储用户的账户余额"**
2. **"数据库结构层 (The Source of Truth)"** - 数据库是余额的唯一真实来源
3. **"链上合约层 (The Vault)"** - 仅负责接收代币并抛出 event

**当前实现** (Story 2.2):
- 调用链上合约 `getBalance(address)` 方法查询余额
- 在 `account_handler.go` 中使用 `BlockchainService.GetMainAccountBalance()`
- 并发查询链上余额和链下余额，返回两个独立的余额字段

**架构原则违反**：
- ❌ 链上合约存储了用户余额（`AccountManagement.Account` 包含 balance, lockedBalance 等字段）
- ❌ 余额查询依赖链上 RPC 调用，违反"数据库是唯一真实来源"原则
- ❌ 链上和链下余额可能不一致，造成数据混淆

---

## 第 2 节：影响分析 (Impact Analysis)

### Epic 影响

**Epic 2: 账户充值与余额管理** (in-progress)

#### 受影响的 Stories：

1. **Story 2.1: Credit Account Data Model** (done) - ✅ **无影响**
   - CreditAccount 模型设计正确（链下余额）
   - Repository 实现正确
   - 可以直接使用

2. **Story 2.2: 0G Contract Integration and Balance Query** (done) - ❌ **需要修改**
   - 实现方向错误：从链上查询改为从数据库查询
   - AC 描述需要更新
   - 测试需要重写
   - 影响：Medium（代码已写，但需要重构）

3. **Story 2.3: Deposit from Wallet to Main Account** (done) - ⚠️ **文档需要澄清**
   - 代码实现无需修改（仅准备交易数据）
   - 文档需要澄清充值后的余额更新流程
   - 影响：Low（仅文档更新）

4. **Story 2.4: Withdraw from Main Account to Wallet** (review) - ❌ **需要取消**
   - 产品决策：系统不支持用户提现/退款
   - 整个 Story 应该标记为 cancelled
   - 影响：High（但节省未来工作量）

5. **Story 2.5: On-Chain Deposit Event Listener** (backlog) - ✅ **方向正确**
   - 这正是设计方案中的"扫描器"
   - 负责监听 Deposited 事件并更新链下余额
   - 无需修改，按原计划实施

### Artifact 冲突分析

#### 架构文档冲突

**当前实现的架构**：
```
User → API → BlockchainService → 链上合约.getBalance() → 返回链上余额
                              ↘ CreditRepository → 返回链下余额
```

**设计方案要求的架构**：
```
【链上层】
Vault 合约 → 仅接收充值 + emit Deposited event

【扫描器层】
Event Scanner → 监听 Deposited event → 更新数据库

【数据库层】
deposit_logs 表 (tx_hash 唯一索引, 防重)
credit_accounts 表 (用户余额)

【API 层】
User → API → Database 查询 → 返回余额
```

**具体冲突点**：

1. **合约设计冲突**：
   - ❌ 当前：AccountManagement 合约包含 `getBalance()`, `getAccount()` 方法，存储账户余额
   - ✅ 应该：合约仅包含 `deposit(string orderId)` 方法，只发出事件

2. **余额查询冲突**：
   - ❌ 当前：`BlockchainService.GetMainAccountBalance()` 查询链上余额
   - ✅ 应该：从链下数据库的 `credit_accounts` 表查询

3. **数据模型冲突**：
   - ✅ Story 2.1 的 `CreditAccount` 模型是正确的（链下余额）
   - ❌ 但 Story 2.2 没有使用它，而是查链上

#### 代码组件影响

**需要修改的代码文件**：

1. **Handler 层**：
   - `internal/handler/account_handler.go` - 删除 blockchain 查询，改为纯数据库查询

2. **Service 层**：
   - `internal/service/blockchain_service.go` - 删除 `GetMainAccountBalance()` 方法（可选：标记为 deprecated）
   - 删除 `PrepareWithdrawal()` 方法（不支持提现）

3. **合约层**（未来优化）：
   - `internal/contracts/account_management.go` - 当前生成的绑定代码包含不需要的方法
   - `contracts/AccountManagement.json` - ABI 应该简化为只包含 deposit()

**需要新增的组件**（Story 2.5）：
- Event Scanner Service - 监听 Deposited 事件
- `deposit_logs` 表 - 防止重复加钱（tx_hash 唯一索引）
- `sync_status` 表 - 记录扫描进度

---

## 第 3 节：推荐方案 (Recommended Approach)

### 选择的路径：直接调整 (Direct Adjustment)

**方案**: 在现有代码基础上修改，将余额查询从链上改为链下数据库

**理由**：
1. **最小化返工** - 保留已完成的基础设施（models, repositories, blockchain client）
2. **符合设计原则** - 余额查询改为链下数据库，符合设计文档
3. **务实方法** - 合约可能已部署无法修改，但我们不使用其 `getBalance()` 方法
4. **为 Story 2.5 铺路** - 保留 BlockchainService 基础设施，用于事件监听

### 实施阶段

#### 阶段 1：立即修复 Story 2.2（Quick Win）- 1-2 小时

**代码修改**：

1. **account_handler.go**:
   - 删除 `blockchainService` 依赖
   - 删除并发查询逻辑
   - 简化为单一数据库查询
   - 删除 `main_account_balance` 响应字段

2. **blockchain_service.go**:
   - 删除 `PrepareWithdrawal()` 方法
   - 保留 `PrepareDeposit()` 方法
   - 可选：保留 `GetMainAccountBalance()` 标记为 deprecated

**文档更新**：

3. **Story 2.2 文档**:
   - 更新标题为 "Credit Account Balance Query (Off-Chain Database)"
   - 修改 AC4：删除 `main_account_balance` 字段
   - 添加架构说明章节

4. **Story 2.3 文档**:
   - 澄清充值后余额更新流程（通过事件扫描器）

**测试更新**：

5. **account_handler_test.go**:
   - 删除 blockchain service 相关的 mock 和测试
   - 简化为纯数据库查询测试
   - 更新响应格式断言

#### 阶段 2：取消 Story 2.4 - 10 分钟

**操作**：
1. 在 Story 2.4 文件开头添加取消说明
2. 更新 sprint-status.yaml：状态改为 "cancelled"
3. 删除已实现的提现相关代码（如果有）

#### 阶段 3：Story 2.5 - 按原计划实施

**职责**：
- 监听链上 Deposited 事件
- 更新链下数据库余额（使用 Story 2.1 的 CreditAccount 模型）
- 实现幂等性保护（tx_hash 唯一索引）

### 工作量估算

| 任务 | 工作量 | 风险 |
|------|--------|------|
| 修改 account_handler.go | 30 分钟 | Low |
| 更新测试 | 30 分钟 | Low |
| 更新文档 | 30 分钟 | Low |
| 取消 Story 2.4 | 10 分钟 | Low |
| Story 2.3 文档澄清 | 15 分钟 | Low |
| **总计** | **1.5-2 小时** | **Low** |

### 风险评估

| 风险 | 可能性 | 影响 | 缓解措施 |
|------|--------|------|----------|
| 合约已部署无法修改 | Medium | Low | 保留合约，不使用 getBalance() 方法 |
| Story 2.3/2.4 已有代码依赖 | Low | Low | Story 2.3 无影响，Story 2.4 取消 |
| 测试覆盖率下降 | Low | Low | 重写测试，保持覆盖率 |
| 数据一致性问题 | Low | Medium | Story 2.5 实现时确保幂等性 |

### 长期可维护性

**优势**：
- ✅ 清晰的职责分离：链上负责充值事件，链下负责余额管理
- ✅ 符合"数据库是唯一真实来源"的设计原则
- ✅ 降低 RPC 调用成本和依赖
- ✅ 提高查询性能（数据库查询 vs 链上 RPC）
- ✅ 简化错误处理（无需处理 blockchain unavailable）

**挑战**：
- ⚠️ 需要 Story 2.5 的事件扫描器正常运行，否则余额不更新
- ⚠️ 充值后有延迟（等待事件扫描器处理），需要设置合理的扫描间隔（5-10 秒）

---

## 第 4 节：详细变更提案 (Detailed Change Proposals)

### 变更 #1: 修改 account_handler.go

**文件**: `/home/raven/workspace/0g/0g-router/api/internal/handler/account_handler.go`

**变更类型**: 代码重构

**OLD 结构 (Lines 17-28)**:
```go
type AccountHandler struct {
	blockchainService service.BlockchainService
	creditRepo        repository.CreditRepository
}

func NewAccountHandler(blockchainService service.BlockchainService, creditRepo repository.CreditRepository) *AccountHandler {
	return &AccountHandler{
		blockchainService: blockchainService,
		creditRepo:        creditRepo,
	}
}
```

**NEW 结构**:
```go
type AccountHandler struct {
	creditRepo repository.CreditRepository
}

func NewAccountHandler(creditRepo repository.CreditRepository) *AccountHandler {
	return &AccountHandler{
		creditRepo: creditRepo,
	}
}
```

**OLD GetBalance 方法 (Lines 61-157)**: 87 行，包含并发查询链上和链下余额

**NEW GetBalance 方法**: ~40 行，纯数据库查询
```go
func (h *AccountHandler) GetBalance(c *gin.Context) {
	// Get authenticated user
	user, ok := middleware.GetUser(c)
	if !ok {
		c.JSON(http.StatusUnauthorized, gin.H{
			"error": gin.H{
				"message": "User not authenticated",
				"type":    "authentication_error",
			},
		})
		return
	}

	// Query credit balance from off-chain database (Source of Truth)
	account, err := h.creditRepo.GetAccountByUserID(user.ID)
	if err != nil {
		logrus.WithFields(logrus.Fields{
			"user_id": user.ID,
			"error":   err.Error(),
		}).Error("Failed to query credit balance")

		c.JSON(http.StatusInternalServerError, gin.H{
			"error": gin.H{
				"message": "Failed to query balance",
				"type":    "database_error",
			},
		})
		return
	}

	// Handle account not found
	var creditBalance, lockedBalance decimal.Decimal
	if account == nil {
		creditBalance = decimal.Zero
		lockedBalance = decimal.Zero
	} else {
		creditBalance = account.Balance
		lockedBalance = account.FrozenBalance
	}

	// Return response
	c.JSON(http.StatusOK, BalanceResponse{
		WalletAddress: user.WalletAddress,
		CreditBalance: creditBalance.StringFixed(8),
		LockedBalance: lockedBalance.StringFixed(8),
	})
}
```

**变更影响**:
- 代码行数减少：87 行 → 40 行（简化 54%）
- 删除并发处理复杂度
- 删除 wei 到 decimal 转换逻辑
- 响应时间改善：< 50ms（数据库）vs < 1s（RPC）

---

### 变更 #2: 更新 Story 2.2 文档

**文件**: `/home/raven/workspace/bmad/_bmad-output/implementation-artifacts/2-2-0g-contract-integration-and-balance-query.md`

**变更类型**: 文档更新

**关键修改**:

1. **标题** (Line 1):
   - OLD: `# Story 2.2: 0G Contract Integration and Balance Query`
   - NEW: `# Story 2.2: Credit Account Balance Query (Off-Chain Database)`

2. **Story Description** (Lines 19-28):
   - 删除链上合约调用的描述
   - 添加架构设计说明
   - 澄清链上/链下职责分离

3. **AC4 响应格式** (Lines 64-80):
   - 删除 `main_account_balance` 字段
   - 更新字段描述：明确来自链下数据库
   - 添加与 Story 2.5 的关联说明

**完整 NEW AC4**:
```markdown
### AC4: GET /v1/account/balance 端点实现
**Given** 用户已认证 (通过 JWT 中间件)
**When** 调用 `GET /v1/account/balance`
**Then** 系统返回 200 状态码和以下 JSON 响应:
```json
{
  "wallet_address": "0xabcd1234...",
  "credit_balance": "100.50000000",
  "locked_balance": "5.00000000"
}
```
**And** `credit_balance` 为用户当前可用余额 (从链下数据库 credit_accounts 表查询)
**And** `locked_balance` 为冻结余额 (从 credit_accounts.frozen_balance 查询)
**And** 所有余额字段保留 8 位小数
**And** 余额来自链下数据库,由 Story 2.5 的事件扫描器维护
```

---

### 变更 #3: 澄清 Story 2.3 文档

**文件**: `/home/raven/workspace/bmad/_bmad-output/implementation-artifacts/2-3-deposit-from-wallet-to-main-account.md`

**变更类型**: 文档澄清（无代码修改）

**添加架构说明** (在用户工作流程部分):
```markdown
用户工作流程:
1. 用户调用 `POST /v1/account/deposit` API,请求充值
2. 系统返回未签名交易数据 (to, data, value, gas_limit)
3. 用户在 MetaMask 签名并广播交易到 0G Chain
4. 链上交易确认后,链上 Vault 合约发出 Deposited 事件
5. **Story 2.5 的事件扫描器监听到 Deposited 事件,更新链下数据库 credit_accounts 表余额**
6. 系统后续通过定期查询链上交易状态更新 deposit_transactions 记录状态

**架构说明**：
- 链上合约：仅作为充值入口（The Vault），发出 Deposited 事件
- 事件扫描器（Story 2.5）：监听事件并更新链下余额
- 链下数据库：唯一真实来源（Source of Truth）- 用户余额存储在 credit_accounts 表
```

---

### 变更 #4: 取消 Story 2.4

**文件**: `/home/raven/workspace/bmad/_bmad-output/implementation-artifacts/2-4-withdraw-from-main-account-to-wallet.md`

**变更类型**: Story 取消

**在文件开头添加**:
```markdown
## ⚠️ STORY CANCELLED

**取消日期**: 2025-12-26
**取消原因**: 产品决策 - 系统不支持用户提现/退款功能

**架构说明**：
根据系统设计，用户充值的 0G Token 仅用于消费 Router 推理服务，不支持提现到钱包。
- ✅ 充值：用户钱包 → 链上 Vault → 事件扫描器 → 链下余额
- ✅ 消费：扣除链下余额用于支付推理服务费用
- ❌ 提现：不支持

**影响的相关 Stories**：
- Story 2.2: 余额查询 - 仅查询链下余额（无需查询链上）
- Story 2.5: 事件扫描器 - 仅监听 Deposited 事件（无需监听 Withdrawn 事件）

---
```

---

### 变更 #5: 更新 sprint-status.yaml

**文件**: `/home/raven/workspace/bmad/_bmad-output/implementation-artifacts/sprint-status.yaml`

**OLD (Line 58)**:
```yaml
2-4-withdraw-from-main-account-to-wallet: review
```

**NEW**:
```yaml
2-4-withdraw-from-main-account-to-wallet: cancelled
```

---

### 变更 #6: 简化 blockchain_service.go（可选）

**文件**: `/home/raven/workspace/0g/0g-router/api/internal/service/blockchain_service.go`

**变更类型**: 代码清理（可选）

**删除方法**:
- `PrepareWithdrawal()` (Lines 218-306) - 不支持提现，删除整个方法

**保留方法**:
- `PrepareDeposit()` - 用户充值需要
- `GetMainAccountBalance()` - 可选保留，标记为 deprecated，供未来管理员操作使用

**可选：添加 Deprecated 注释**:
```go
// GetMainAccountBalance queries the main account balance from blockchain
// DEPRECATED: User balance queries should use off-chain database (credit_accounts table).
// This method is preserved for potential admin operations only.
func (s *blockchainService) GetMainAccountBalance(walletAddress string) (*big.Int, error) {
	// ... existing implementation
}
```

---

## 第 5 节：实施交接 (Implementation Handoff)

### 变更范围分类

**Minor Scope** - 可由开发团队直接实施

**理由**：
- 代码改动量小（主要是删除代码）
- 不影响已部署的合约
- 风险低（已有的测试基础设施可复用）
- 工作量小（1.5-2 小时）

### 交接对象

**直接路由到**: 开发团队 (Dev)

**职责**:
1. 实施代码修改（变更 #1, #6）
2. 更新测试用例
3. 更新文档（变更 #2, #3, #4, #5）
4. 运行完整测试套件确保无回归
5. 更新 sprint-status.yaml

### 实施清单

- [ ] 修改 `account_handler.go` - 删除 blockchain 依赖
- [ ] 更新 `account_handler_test.go` - 重写测试
- [ ] 删除 `blockchain_service.go` 中的 `PrepareWithdrawal()` 方法
- [ ] 更新 Story 2.2 文档 - 标题、AC、实现说明
- [ ] 更新 Story 2.3 文档 - 添加架构说明
- [ ] 在 Story 2.4 文档开头添加取消说明
- [ ] 更新 `sprint-status.yaml` - Story 2.4 状态改为 cancelled
- [ ] 运行测试套件: `go test ./... -v`
- [ ] 验证 API 响应格式正确
- [ ] 更新 API 文档（如果有 Swagger/OpenAPI）
- [ ] 代码审查
- [ ] 合并到主分支

### 成功标准

**代码质量**:
- ✅ 所有单元测试通过（100% pass rate）
- ✅ 测试覆盖率保持 > 80%
- ✅ 无 linter 错误或警告
- ✅ 代码审查通过

**功能验证**:
- ✅ `GET /v1/account/balance` 返回正确的链下余额
- ✅ 响应格式符合更新后的 AC4
- ✅ 错误处理正确（401, 500）
- ✅ 日志记录完整

**文档完整性**:
- ✅ Story 2.2 文档反映实际实现
- ✅ Story 2.3 文档包含架构说明
- ✅ Story 2.4 明确标记为 cancelled
- ✅ sprint-status.yaml 状态正确

### 后续依赖

**Story 2.5 的前置条件**（当前提案完成后）:
- ✅ Story 2.1 的 CreditAccount 模型可用
- ✅ Story 2.2 的余额查询使用链下数据库
- ✅ Story 2.3 的充值流程明确需要事件扫描器
- ✅ 架构职责清晰：链上 Vault + 链下数据库 + 事件扫描器

---

## 第 6 节：总结 (Summary)

### 关键决策

1. **✅ 采用"直接调整"方案** - 最小化返工，符合设计原则
2. **✅ 余额查询改为链下数据库** - 符合"数据库是唯一真实来源"
3. **✅ 取消 Story 2.4（提现功能）** - 产品决策，简化系统
4. **✅ 为 Story 2.5 铺路** - 明确事件扫描器职责

### 受影响的 Artifacts

| Artifact | 影响类型 | 优先级 |
|----------|---------|--------|
| Story 2.2 | 代码 + 文档修改 | HIGH |
| Story 2.3 | 文档澄清 | MEDIUM |
| Story 2.4 | 取消 | HIGH |
| sprint-status.yaml | 状态更新 | HIGH |
| account_handler.go | 重构 | HIGH |
| blockchain_service.go | 清理 | MEDIUM |

### 工作量总结

- **总工作量**: 1.5-2 小时
- **风险等级**: Low
- **影响范围**: Minor（开发团队直接实施）
- **紧急程度**: Medium（不阻塞当前开发，但应尽快修正以避免技术债累积）

### 下一步行动

1. **用户批准** - 请审阅并批准本提案
2. **开发团队实施** - 按照实施清单执行
3. **验证** - 运行测试，确认功能正确
4. **Story 2.5** - 继续按原计划实施事件扫描器

---

**提案提交者**: Claude Sonnet 4.5 (Correct Course Workflow)
**审阅者**: Raven (Product Owner)
**批准状态**: ⏳ Pending Approval

---

**批准选项**:
- [c] Continue - 批准提案，继续实施
- [e] Edit - 需要修改提案
- [r] Reject - 拒绝提案，提供反馈
