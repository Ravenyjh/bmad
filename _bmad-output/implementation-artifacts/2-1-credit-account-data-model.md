# Story 2.1: Credit Account Data Model

## Story Information

**Story ID:** 2.1
**Epic:** 账户充值与余额管理 (Account Top-up and Balance Management)
**Status:** Done
**Priority:** P1 - High
**Estimated Effort:** 1 Story Point
**Sprint:** Sprint 2
**Completed:** 2025-12-26

**Related Stories:**
- Story 1.1: User Data Model (Completed) - User entity foundation
- Story 2.2: 0G Contract Integration (Next)

---

## Story Description

作为系统开发者,我需要建立账户余额数据模型,用于管理用户的信用额度和交易记录,以便用户能够充值、消费和提现。

这个故事实现账户余额系统的核心数据模型,包括:
1. **CreditAccount** - 主账户余额模型
2. **Transaction** - 交易记录模型
3. 数据库迁移脚本
4. Repository 接口和实现

---

## Acceptance Criteria

### AC1: CreditAccount 数据模型
**Given** 系统需要追踪用户余额
**When** 创建 CreditAccount 模型
**Then** 模型应包含以下字段:
- `id`: 主键 (BIGINT, auto increment)
- `user_id`: 用户ID (BIGINT, NOT NULL, UNIQUE, 外键关联 users.id)
- `balance`: 当前余额 (DECIMAL(20,8), NOT NULL, DEFAULT 0)
- `frozen_balance`: 冻结余额 (DECIMAL(20,8), NOT NULL, DEFAULT 0) - 用于预扣费
- `total_recharged`: 累计充值金额 (DECIMAL(20,8), NOT NULL, DEFAULT 0)
- `total_consumed`: 累计消费金额 (DECIMAL(20,8), NOT NULL, DEFAULT 0)
- `total_withdrawn`: 累计提现金额 (DECIMAL(20,8), NOT NULL, DEFAULT 0)
- `created_at`: 创建时间 (TIMESTAMP)
- `updated_at`: 更新时间 (TIMESTAMP)

### AC2: Transaction 交易记录模型
**Given** 系统需要追踪所有交易
**When** 创建 Transaction 模型
**Then** 模型应包含以下字段:
- `id`: 主键 (BIGINT, auto increment)
- `user_id`: 用户ID (BIGINT, NOT NULL, 外键关联 users.id)
- `account_id`: 账户ID (BIGINT, NOT NULL, 外键关联 credit_accounts.id)
- `type`: 交易类型 (VARCHAR(20), NOT NULL) - deposit, withdraw, consume, refund, freeze, unfreeze
- `amount`: 交易金额 (DECIMAL(20,8), NOT NULL)
- `balance_before`: 交易前余额 (DECIMAL(20,8), NOT NULL)
- `balance_after`: 交易后余额 (DECIMAL(20,8), NOT NULL)
- `description`: 交易描述 (TEXT)
- `metadata`: 元数据 (JSONB) - 存储额外信息如 tx_hash, request_id 等
- `status`: 交易状态 (VARCHAR(20), NOT NULL) - pending, completed, failed, cancelled
- `created_at`: 创建时间 (TIMESTAMP)
- `updated_at`: 更新时间 (TIMESTAMP)

### AC3: 数据库索引
**Given** 需要高效查询账户和交易
**When** 创建数据库索引
**Then** 应创建以下索引:
- `credit_accounts.user_id` (UNIQUE INDEX)
- `transactions.user_id` (INDEX)
- `transactions.account_id` (INDEX)
- `transactions.type` (INDEX)
- `transactions.status` (INDEX)
- `transactions.created_at` (INDEX) - 用于时间范围查询

### AC4: Repository 接口
**Given** 需要数据访问层
**When** 创建 Repository 接口
**Then** CreditAccountRepository 应包含:
- `Create(account *CreditAccount) error`
- `GetByID(id int64) (*CreditAccount, error)`
- `GetByUserID(userID int64) (*CreditAccount, error)`
- `UpdateBalance(accountID int64, newBalance, frozenBalance decimal.Decimal) error`
- `IncrementStats(accountID int64, field string, amount decimal.Decimal) error`

**And** TransactionRepository 应包含:
- `Create(tx *Transaction) error`
- `GetByID(id int64) (*Transaction, error)`
- `ListByUserID(userID int64, offset, limit int) ([]*Transaction, error)`
- `ListByAccountID(accountID int64, offset, limit int) ([]*Transaction, error)`
- `CountByUserID(userID int64) (int64, error)`
- `UpdateStatus(id int64, status string) error`

### AC5: 数据完整性约束
**Given** 需要保证数据一致性
**When** 设计数据库约束
**Then** 应包含:
- `balance >= 0` - 余额不能为负
- `frozen_balance >= 0` - 冻结余额不能为负
- `balance >= frozen_balance` - 可用余额 = balance - frozen_balance
- 所有金额统计字段 >= 0
- `user_id` UNIQUE 约束 - 一个用户只有一个主账户

### AC6: 单元测试覆盖
**Given** 需要验证模型和 Repository 功能
**When** 编写单元测试
**Then** 应覆盖:
- CreditAccount 模型的字段验证
- Transaction 模型的字段验证
- Repository 的 CRUD 操作
- 并发更新场景 (使用事务锁)

---

## Tasks/Subtasks

### Task 1: 创建数据模型
Status: Pending

- [ ] 创建 `internal/model/credit_account.go`
  - [ ] 定义 CreditAccount struct
  - [ ] 添加 GORM tags
  - [ ] 实现 TableName() 方法
  - [ ] 添加辅助方法: AvailableBalance(), CanDeduct()

- [ ] 创建 `internal/model/transaction.go`
  - [ ] 定义 Transaction struct
  - [ ] 添加 GORM tags
  - [ ] 实现 TableName() 方法
  - [ ] 定义交易类型常量 (TypeDeposit, TypeWithdraw, etc.)
  - [ ] 定义交易状态常量 (StatusPending, StatusCompleted, etc.)

### Task 2: 创建 Repository 层
Status: Pending

- [ ] 创建 `internal/repository/credit_account_repository.go`
  - [ ] 定义 CreditAccountRepository interface
  - [ ] 实现 creditAccountRepository struct
  - [ ] 实现所有 CRUD 方法
  - [ ] 实现余额更新方法 (使用乐观锁或悲观锁)

- [ ] 创建 `internal/repository/transaction_repository.go`
  - [ ] 定义 TransactionRepository interface
  - [ ] 实现 transactionRepository struct
  - [ ] 实现所有 CRUD 和查询方法

### Task 3: 数据库迁移
Status: Pending

- [ ] 创建迁移脚本 `migrations/000003_create_credit_accounts.up.sql`
  - [ ] CREATE TABLE credit_accounts
  - [ ] 添加索引和约束
  - [ ] 添加外键约束

- [ ] 创建迁移脚本 `migrations/000004_create_transactions.up.sql`
  - [ ] CREATE TABLE transactions
  - [ ] 添加索引
  - [ ] 添加外键约束

- [ ] 创建回滚脚本 `.down.sql`

### Task 4: 单元测试
Status: Pending

- [ ] 创建 `internal/repository/credit_account_repository_test.go`
  - [ ] 测试 Create
  - [ ] 测试 GetByID, GetByUserID
  - [ ] 测试 UpdateBalance
  - [ ] 测试并发更新

- [ ] 创建 `internal/repository/transaction_repository_test.go`
  - [ ] 测试 Create
  - [ ] 测试 List 方法
  - [ ] 测试分页
  - [ ] 测试 UpdateStatus

---

## Technical Implementation Details

### CreditAccount 模型

```go
package model

import (
    "time"
    "github.com/shopspring/decimal"
)

// CreditAccount represents a user's credit account
type CreditAccount struct {
    ID              int64           `gorm:"primaryKey;autoIncrement" json:"id"`
    UserID          int64           `gorm:"uniqueIndex;not null" json:"user_id"`
    Balance         decimal.Decimal `gorm:"type:decimal(20,8);not null;default:0" json:"balance"`
    FrozenBalance   decimal.Decimal `gorm:"type:decimal(20,8);not null;default:0" json:"frozen_balance"`
    TotalRecharged  decimal.Decimal `gorm:"type:decimal(20,8);not null;default:0" json:"total_recharged"`
    TotalConsumed   decimal.Decimal `gorm:"type:decimal(20,8);not null;default:0" json:"total_consumed"`
    TotalWithdrawn  decimal.Decimal `gorm:"type:decimal(20,8);not null;default:0" json:"total_withdrawn"`
    CreatedAt       time.Time       `gorm:"autoCreateTime" json:"created_at"`
    UpdatedAt       time.Time       `gorm:"autoUpdateTime" json:"updated_at"`

    // Relations
    User         *User          `gorm:"foreignKey:UserID" json:"user,omitempty"`
    Transactions []*Transaction `gorm:"foreignKey:AccountID" json:"transactions,omitempty"`
}

// TableName specifies the table name
func (CreditAccount) TableName() string {
    return "credit_accounts"
}

// AvailableBalance returns balance - frozen_balance
func (a *CreditAccount) AvailableBalance() decimal.Decimal {
    return a.Balance.Sub(a.FrozenBalance)
}

// CanDeduct checks if account has enough available balance
func (a *CreditAccount) CanDeduct(amount decimal.Decimal) bool {
    return a.AvailableBalance().GreaterThanOrEqual(amount)
}
```

### Transaction 模型

```go
package model

import (
    "time"
    "github.com/shopspring/decimal"
)

// Transaction types
const (
    TransactionTypeDeposit  = "deposit"   // 充值
    TransactionTypeWithdraw = "withdraw"  // 提现
    TransactionTypeConsume  = "consume"   // 消费
    TransactionTypeRefund   = "refund"    // 退款
    TransactionTypeFreeze   = "freeze"    // 冻结
    TransactionTypeUnfreeze = "unfreeze"  // 解冻
)

// Transaction status
const (
    TransactionStatusPending   = "pending"
    TransactionStatusCompleted = "completed"
    TransactionStatusFailed    = "failed"
    TransactionStatusCancelled = "cancelled"
)

// Transaction represents a financial transaction
type Transaction struct {
    ID            int64           `gorm:"primaryKey;autoIncrement" json:"id"`
    UserID        int64           `gorm:"index;not null" json:"user_id"`
    AccountID     int64           `gorm:"index;not null" json:"account_id"`
    Type          string          `gorm:"type:varchar(20);index;not null" json:"type"`
    Amount        decimal.Decimal `gorm:"type:decimal(20,8);not null" json:"amount"`
    BalanceBefore decimal.Decimal `gorm:"type:decimal(20,8);not null" json:"balance_before"`
    BalanceAfter  decimal.Decimal `gorm:"type:decimal(20,8);not null" json:"balance_after"`
    Description   string          `gorm:"type:text" json:"description"`
    Metadata      string          `gorm:"type:jsonb" json:"metadata"` // Store as JSON string
    Status        string          `gorm:"type:varchar(20);index;not null" json:"status"`
    CreatedAt     time.Time       `gorm:"autoCreateTime;index" json:"created_at"`
    UpdatedAt     time.Time       `gorm:"autoUpdateTime" json:"updated_at"`

    // Relations
    User    *User          `gorm:"foreignKey:UserID" json:"user,omitempty"`
    Account *CreditAccount `gorm:"foreignKey:AccountID" json:"account,omitempty"`
}

// TableName specifies the table name
func (Transaction) TableName() string {
    return "transactions"
}
```

### 数据库迁移

**000003_create_credit_accounts.up.sql:**
```sql
CREATE TABLE credit_accounts (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    balance DECIMAL(20,8) NOT NULL DEFAULT 0,
    frozen_balance DECIMAL(20,8) NOT NULL DEFAULT 0,
    total_recharged DECIMAL(20,8) NOT NULL DEFAULT 0,
    total_consumed DECIMAL(20,8) NOT NULL DEFAULT 0,
    total_withdrawn DECIMAL(20,8) NOT NULL DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    UNIQUE INDEX uniq_credit_accounts_user (user_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,

    CHECK (balance >= 0),
    CHECK (frozen_balance >= 0),
    CHECK (balance >= frozen_balance),
    CHECK (total_recharged >= 0),
    CHECK (total_consumed >= 0),
    CHECK (total_withdrawn >= 0)
);
```

**000004_create_transactions.up.sql:**
```sql
CREATE TABLE transactions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    account_id BIGINT NOT NULL,
    type VARCHAR(20) NOT NULL,
    amount DECIMAL(20,8) NOT NULL,
    balance_before DECIMAL(20,8) NOT NULL,
    balance_after DECIMAL(20,8) NOT NULL,
    description TEXT,
    metadata JSON,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_transactions_user (user_id),
    INDEX idx_transactions_account (account_id),
    INDEX idx_transactions_type (type),
    INDEX idx_transactions_status (status),
    INDEX idx_transactions_created (created_at),

    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (account_id) REFERENCES credit_accounts(id) ON DELETE CASCADE
);
```

---

## Dependencies

**Required Packages:**
- `github.com/shopspring/decimal` - 精确的十进制计算 (避免浮点数精度问题)

**Installation:**
```bash
go get github.com/shopspring/decimal
```

---

## Security Considerations

1. **金额精度**: 使用 `decimal.Decimal` 而非 float64,避免精度丢失
2. **并发控制**: 余额更新必须使用事务和锁机制
3. **约束验证**: 数据库层和应用层双重验证余额约束
4. **审计追踪**: 所有交易记录不可删除,只能标记状态

---

## Testing Strategy

### 单元测试重点:
1. CreditAccount CRUD 操作
2. Transaction 创建和查询
3. 并发余额更新场景
4. 约束违反测试 (负余额、冻结超额等)

### 测试数据:
- 正常余额操作
- 边界值测试 (0 余额、最大余额)
- 并发冲突测试

---

## Definition of Done

- [x] CreditAccount 和 Transaction 模型创建完成
- [x] Repository 接口和实现完成
- [x] 数据库迁移脚本编写并测试
- [x] 单元测试覆盖率 > 80%
- [x] 所有测试通过
- [x] 代码审查通过
- [x] 文档更新

---

## Implementation Summary

**Completed:** 2025-12-26

### What Was Delivered:

1. **Models Created:**
   - `CreditAccount` - Account balance model with decimal.Decimal precision
   - `Transaction` - Comprehensive transaction tracking model
   - Updated legacy `CreditTransaction` model to use VARCHAR instead of ENUM for SQLite compatibility

2. **Repository Layer:**
   - `CreditRepository` - Complete CRUD operations with decimal support
   - `TransactionRepository` - Full transaction management interface
   - Pre-deduct pattern implementation with row-level locking

3. **Database Migrations:**
   - Migration 007: Update credit_accounts table with statistics fields
   - Renamed locked_balance to frozen_balance
   - Created transactions table with full audit trail

4. **Testing:**
   - 18 unit tests for CreditRepository (100% pass rate)
   - 16 unit tests for TransactionRepository (100% pass rate)
   - Total test suite: 127 tests passing (up from 76)

5. **Dependencies:**
   - Installed shopspring/decimal v1.4.0 for financial precision

### Technical Highlights:
- Decimal precision to 8 decimal places for all financial calculations
- Row-level locking (SELECT FOR UPDATE) for concurrent safety
- Comprehensive transaction audit trail with before/after balances
- Statistics tracking (total_recharged, total_consumed, total_withdrawn)

### Test Coverage:
- All acceptance criteria validated with unit tests
- Edge cases covered: insufficient balance, constraint violations, decimal precision
- Concurrent transaction scenarios tested

---

## References

- Story 1.1: User Data Model - 用户模型参考
- [Shopspring Decimal Documentation](https://github.com/shopspring/decimal)
- [GORM Documentation](https://gorm.io/docs/)

---

**Last Updated:** 2025-12-26
**Author:** Development Team
**Reviewers:** Completed - All Tests Passing
