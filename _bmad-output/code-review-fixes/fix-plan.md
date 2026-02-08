# 代码审查修复计划 - Stories 2-1, 2-2, 2-3, 2-5

**创建日期**: 2026-01-09
**审查员**: BMAD Code Reviewer
**发现问题总数**: 36个 (13 Critical, 16 Medium, 7 Low)

---

## 🎯 修复策略

### Phase 1: P0 Critical (立即修复 - 会导致资金损失或系统故障)
修复顺序按影响严重程度排序

### Phase 2: P1 Medium (本周修复 - 影响可靠性)
### Phase 3: P2 Low (下个Sprint - 改进)

---

## 📋 Phase 1: P0 Critical Issues (13个)

### ✅ 问题 #26: Deposit事件签名已验证
- **状态**: ✅ 已解决
- **修复**: 创建了真实合约 `contracts/AccountManagement.sol`
- **验证**:
  - 事件签名: `Deposit(address,uint256,uint256)`
  - Keccak256 Topic: `0xbc381691bfbff8cc54f249849017c7776e3e63ae876a9718f3d5c65a3027cd17`
  - ABI方法ID: `0xd0e30db0`

### ✅ 问题 #17: deposit()方法ABI编码已验证
- **状态**: ✅ 已解决
- **修复**: 合约中`deposit()`函数无参数，ABI编码为`0xd0e30db0`（正确）

### 🔧 问题 #2: 并发更新缺少事务隔离级别
**Story**: 2-1
**文件**: `internal/repository/credit_account_repository.go`

**修复代码**:
```go
// 添加悲观锁方法
func (r *creditAccountRepository) UpdateBalanceWithLock(
    tx *gorm.DB,
    accountID int64,
    amountChange decimal.Decimal,
) error {
    var account model.CreditAccount

    // 使用 SELECT FOR UPDATE 悲观锁
    err := tx.Clauses(clause.Locking{Strength: "UPDATE"}).
        Where("id = ?", accountID).
        First(&account).Error
    if err != nil {
        return err
    }

    // 计算新余额
    newBalance := account.Balance.Add(amountChange)

    // 验证业务规则
    if newBalance.LessThan(account.FrozenBalance) {
        return errors.New("balance cannot be less than frozen_balance")
    }

    // 更新余额
    return tx.Model(&account).
        Update("balance", newBalance).
        Update("updated_at", time.Now()).Error
}
```

**更新Story文件**: `2-1-credit-account-data-model.md` 添加此方法到Repository接口

---

### 🔧 问题 #3: CreditTransaction.Amount使用float64
**Story**: 2-1
**文件**: `internal/model/credit_transaction.go`

**修复代码**:
```go
type CreditTransaction struct {
    ID        int64           `gorm:"primaryKey;autoIncrement" json:"id"`
    UserID    int64           `gorm:"index;not null" json:"user_id"`
    AccountID int64           `gorm:"index;not null" json:"account_id"`
    Amount    decimal.Decimal `gorm:"type:decimal(20,8);not null" json:"amount"` // ✅ 改为decimal.Decimal
    Type      string          `gorm:"type:varchar(20);not null" json:"type"`
    RequestID string          `gorm:"type:varchar(100);index" json:"request_id"`
    Status    string          `gorm:"type:varchar(20);not null" json:"status"`
    Metadata  json.RawMessage `gorm:"type:json" json:"metadata"` // ✅ 改为json
    CreatedAt time.Time       `gorm:"autoCreateTime" json:"created_at"`
    UpdatedAt time.Time       `gorm:"autoUpdateTime" json:"updated_at"`
}
```

---

### 🔧 问题 #18: tx_hash更新机制缺失
**Story**: 2-3
**文件**: 新建 `internal/handler/deposit_handler.go`

**修复**: 添加新的API端点

```go
// SubmitTxHashRequest 用户提交交易哈希请求
type SubmitTxHashRequest struct {
    TxHash string `json:"tx_hash" binding:"required,len=66"` // 0x + 64位hex
}

// SubmitTxHash 用户签名后提交tx_hash
// POST /v1/account/deposit/:id/submit
func (h *DepositHandler) SubmitTxHash(c *gin.Context) {
    // 获取用户信息
    user := middleware.GetUser(c)
    if user == nil {
        c.JSON(http.StatusUnauthorized, gin.H{
            "error": gin.H{
                "message": "Authentication required",
                "type":    "authentication_error",
            },
        })
        return
    }

    // 获取deposit_id
    depositID, err := strconv.ParseInt(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{
            "error": gin.H{
                "message": "Invalid deposit ID",
                "type":    "invalid_request_error",
            },
        })
        return
    }

    // 解析请求
    var req SubmitTxHashRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{
            "error": gin.H{
                "message": "Invalid request body",
                "type":    "invalid_request_error",
                "param":   "tx_hash",
            },
        })
        return
    }

    // 验证tx_hash格式
    if !strings.HasPrefix(req.TxHash, "0x") || len(req.TxHash) != 66 {
        c.JSON(http.StatusBadRequest, gin.H{
            "error": gin.H{
                "message": "Invalid tx_hash format (must be 0x + 64 hex chars)",
                "type":    "invalid_request_error",
                "param":   "tx_hash",
            },
        })
        return
    }

    // 查询deposit记录
    deposit, err := h.depositRepo.GetByID(depositID)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{
            "error": gin.H{
                "message": "Deposit record not found",
                "type":    "invalid_request_error",
            },
        })
        return
    }

    // 验证所有权
    if deposit.UserID != user.ID {
        c.JSON(http.StatusForbidden, gin.H{
            "error": gin.H{
                "message": "You can only update your own deposits",
                "type":    "permission_error",
            },
        })
        return
    }

    // 验证状态
    if deposit.Status != model.DepositStatusPending {
        c.JSON(http.StatusBadRequest, gin.H{
            "error": gin.H{
                "message": "Deposit is not in pending status",
                "type":    "invalid_request_error",
            },
        })
        return
    }

    // 更新tx_hash
    err = h.depositRepo.UpdateTxHash(depositID, req.TxHash)
    if err != nil {
        if strings.Contains(err.Error(), "duplicate") {
            c.JSON(http.StatusConflict, gin.H{
                "error": gin.H{
                    "message": "This tx_hash already exists",
                    "type":    "invalid_request_error",
                },
            })
            return
        }

        logrus.WithFields(logrus.Fields{
            "deposit_id": depositID,
            "tx_hash":    req.TxHash,
            "error":      err,
        }).Error("Failed to update tx_hash")

        c.JSON(http.StatusInternalServerError, gin.H{
            "error": gin.H{
                "message": "Failed to update tx_hash",
                "type":    "api_error",
            },
        })
        return
    }

    c.JSON(http.StatusOK, gin.H{
        "deposit_id": depositID,
        "tx_hash":    req.TxHash,
        "status":     "submitted",
        "message":    "Transaction hash submitted successfully. Balance will be updated after confirmation.",
    })
}
```

**Repository新增方法**:
```go
// UpdateTxHash 更新deposit记录的tx_hash
func (r *depositRepository) UpdateTxHash(id int64, txHash string) error {
    return r.db.Model(&model.DepositTransaction{}).
        Where("id = ? AND tx_hash IS NULL", id).
        Update("tx_hash", txHash).Error
}
```

**路由注册** (`cmd/server/main.go`):
```go
account.POST("/deposit/:id/submit", authMiddleware.Require(), depositHandler.SubmitTxHash)
```

---

### 🔧 问题 #19: tx_hash唯一约束与NULL值冲突
**Story**: 2-3
**文件**: `migrations/000005_create_deposit_transactions.up.sql`

**修复**: 添加复合唯一约束 + 修改应用层逻辑

**数据库迁移**:
```sql
-- 添加限制: 每个用户同时只能有1个pending充值请求
ALTER TABLE deposit_transactions
ADD UNIQUE INDEX idx_user_pending (user_id, status)
WHERE status = 'pending';

-- MySQL不支持部分索引,改用触发器
DELIMITER //
CREATE TRIGGER check_pending_deposits
BEFORE INSERT ON deposit_transactions
FOR EACH ROW
BEGIN
    DECLARE pending_count INT;
    IF NEW.status = 'pending' THEN
        SELECT COUNT(*) INTO pending_count
        FROM deposit_transactions
        WHERE user_id = NEW.user_id AND status = 'pending';

        IF pending_count > 0 THEN
            SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'User already has a pending deposit request';
        END IF;
    END IF;
END//
DELIMITER ;
```

**应用层验证** (`internal/handler/deposit_handler.go`):
```go
// PrepareDeposit 方法开头添加检查
func (h *DepositHandler) PrepareDeposit(c *gin.Context) {
    user := middleware.GetUser(c)
    // ...

    // 检查是否有pending请求
    pendingDeposits, err := h.depositRepo.GetPendingByUserID(user.ID)
    if err != nil {
        // 记录错误但继续
        logrus.Warn("Failed to check pending deposits", "error", err)
    } else if len(pendingDeposits) > 0 {
        c.JSON(http.StatusConflict, gin.H{
            "error": gin.H{
                "message": "You already have a pending deposit request. Please complete it first.",
                "type":    "invalid_request_error",
                "pending_deposit_id": pendingDeposits[0].ID,
            },
        })
        return
    }

    // 继续原有逻辑...
}
```

---

### 🔧 问题 #27: Worker单例模式缺少分布式锁
**Story**: 2-5
**文件**: `cmd/worker/main.go`

**修复**: 添加Redis分布式锁

**新增配置** (`.env`):
```bash
# Redis配置(用于分布式锁)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
```

**分布式锁实现** (`internal/util/distributed_lock.go`):
```go
package util

import (
    "context"
    "fmt"
    "time"

    "github.com/go-redis/redis/v8"
    "github.com/sirupsen/logrus"
)

type DistributedLock struct {
    client    *redis.Client
    lockKey   string
    lockValue string
    ttl       time.Duration
}

func NewDistributedLock(client *redis.Client, lockKey string, ttl time.Duration) *DistributedLock {
    return &DistributedLock{
        client:    client,
        lockKey:   lockKey,
        lockValue: fmt.Sprintf("%d", time.Now().UnixNano()), // 唯一值
        ttl:       ttl,
    }
}

// TryAcquire 尝试获取锁
func (l *DistributedLock) TryAcquire(ctx context.Context) (bool, error) {
    success, err := l.client.SetNX(ctx, l.lockKey, l.lockValue, l.ttl).Result()
    if err != nil {
        return false, fmt.Errorf("failed to acquire lock: %w", err)
    }
    return success, nil
}

// Release 释放锁
func (l *DistributedLock) Release(ctx context.Context) error {
    // 使用Lua脚本确保只删除自己的锁
    script := `
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        else
            return 0
        end
    `
    _, err := l.client.Eval(ctx, script, []string{l.lockKey}, l.lockValue).Result()
    return err
}

// KeepAlive 定期续期锁
func (l *DistributedLock) KeepAlive(ctx context.Context) {
    ticker := time.NewTicker(l.ttl / 2)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            logrus.Info("Lock keep-alive stopped")
            return
        case <-ticker.C:
            // 续期锁
            err := l.client.Expire(ctx, l.lockKey, l.ttl).Err()
            if err != nil {
                logrus.Error("Failed to renew lock", "error", err)
            } else {
                logrus.Debug("Lock renewed", "key", l.lockKey)
            }
        }
    }
}
```

**Worker main.go集成**:
```go
func main() {
    log.Info("Starting 0G Router Deposit Listener Worker...")

    // 初始化Redis客户端
    redisClient := redis.NewClient(&redis.Options{
        Addr:     fmt.Sprintf("%s:%s", cfg.RedisHost, cfg.RedisPort),
        Password: cfg.RedisPassword,
        DB:       cfg.RedisDB,
    })
    defer redisClient.Close()

    // 测试Redis连接
    ctx := context.Background()
    if err := redisClient.Ping(ctx).Err(); err != nil {
        log.Fatalf("Failed to connect to Redis: %v", err)
    }
    log.Info("Connected to Redis")

    // 创建分布式锁
    lock := util.NewDistributedLock(
        redisClient,
        "worker:deposit_listener:lock",
        30*time.Second,
    )

    // 尝试获取锁
    acquired, err := lock.TryAcquire(ctx)
    if err != nil {
        log.Fatalf("Failed to acquire distributed lock: %v", err)
    }
    if !acquired {
        log.Fatal("Another worker instance is running. Exiting.")
    }
    log.Info("Distributed lock acquired")

    // 启动锁续期goroutine
    lockCtx, cancelLock := context.WithCancel(context.Background())
    defer cancelLock()
    go lock.KeepAlive(lockCtx)

    // 确保退出时释放锁
    defer func() {
        cancelLock()
        if err := lock.Release(context.Background()); err != nil {
            log.Error("Failed to release lock", "error", err)
        } else {
            log.Info("Distributed lock released")
        }
    }()

    // 继续原有Worker逻辑...
}
```

---

### 🔧 问题 #28: 幂等性检查的TOCTOU竞态
**Story**: 2-5
**文件**: `internal/service/credit_service.go`

**修复**: 依赖UNIQUE约束

```go
func (s *creditService) ProcessDeposit(ctx context.Context, depositData *DepositData) error {
    // 直接尝试插入deposit_event,依赖UNIQUE约束防止重复
    depositEvent := &model.DepositEvent{
        UserAddress: strings.ToLower(depositData.UserAddress),
        Amount:      depositData.Amount,
        AmountWei:   depositData.AmountWei.String(),
        TxHash:      depositData.TxHash,
        BlockNumber: depositData.BlockNumber,
        Timestamp:   depositData.Timestamp,
        Processed:   false,
    }

    err := s.depositEventRepo.Create(depositEvent)
    if err != nil {
        // 检查是否是重复键错误
        if isDuplicateKeyError(err) {
            log.Info("Deposit already processed (idempotency)",
                "tx_hash", depositData.TxHash)
            return nil // 幂等性 - 返回成功
        }
        return fmt.Errorf("failed to create deposit event: %w", err)
    }

    // 继续处理余额更新...
    // (以下逻辑不变)
}

// isDuplicateKeyError 检查是否是重复键错误
func isDuplicateKeyError(err error) bool {
    if err == nil {
        return false
    }
    errMsg := strings.ToLower(err.Error())
    return strings.Contains(errMsg, "duplicate") ||
           strings.Contains(errMsg, "unique constraint") ||
           strings.Contains(errMsg, "duplicate key")
}
```

---

### 🔧 问题 #29: 用户未注册的deposit事件无法重新处理
**Story**: 2-5
**文件**: 新建 `internal/service/deposit_retry_service.go`

**修复**: 添加定时任务

```go
package service

import (
    "context"
    "time"

    "github.com/sirupsen/logrus"
    "myproject/internal/model"
    "myproject/internal/repository"
)

type DepositRetryService interface {
    Start(ctx context.Context) error
}

type depositRetryService struct {
    depositEventRepo repository.DepositEventRepository
    userRepo         repository.UserRepository
    creditService    CreditService
    retryInterval    time.Duration
    batchSize        int
}

func NewDepositRetryService(
    depositEventRepo repository.DepositEventRepository,
    userRepo repository.UserRepository,
    creditService CreditService,
    retryInterval time.Duration,
    batchSize int,
) DepositRetryService {
    return &depositRetryService{
        depositEventRepo: depositEventRepo,
        userRepo:         userRepo,
        creditService:    creditService,
        retryInterval:    retryInterval,
        batchSize:        batchSize,
    }
}

// Start 启动重试服务
func (s *depositRetryService) Start(ctx context.Context) error {
    logrus.Info("Deposit retry service started",
        "retry_interval", s.retryInterval,
        "batch_size", s.batchSize)

    ticker := time.NewTicker(s.retryInterval)
    defer ticker.Stop()

    for {
        select {
        case <-ticker.C:
            if err := s.retryUnprocessedDeposits(ctx); err != nil {
                logrus.Error("Failed to retry unprocessed deposits", "error", err)
            }
        case <-ctx.Done():
            logrus.Info("Deposit retry service stopped")
            return ctx.Err()
        }
    }
}

// retryUnprocessedDeposits 重试未处理的充值事件
func (s *depositRetryService) retryUnprocessedDeposits(ctx context.Context) error {
    // 获取未处理的deposit事件
    events, err := s.depositEventRepo.GetUnprocessedEvents(s.batchSize)
    if err != nil {
        return err
    }

    if len(events) == 0 {
        return nil
    }

    logrus.Info("Found unprocessed deposits to retry", "count", len(events))

    successCount := 0
    failCount := 0

    for _, event := range events {
        // 检查用户是否已注册
        user, err := s.userRepo.FindByWalletAddress(event.UserAddress)
        if err != nil {
            // 用户仍未注册,跳过
            logrus.Debug("User not registered yet, skipping",
                "user_address", event.UserAddress,
                "tx_hash", event.TxHash)
            continue
        }

        // 用户已注册,重新处理
        depositData := &DepositData{
            UserAddress: event.UserAddress,
            Amount:      event.Amount,
            AmountWei:   new(big.Int),
            TxHash:      event.TxHash,
            BlockNumber: event.BlockNumber,
            Timestamp:   event.Timestamp,
        }
        depositData.AmountWei.SetString(event.AmountWei, 10)

        err = s.creditService.ProcessDeposit(ctx, depositData)
        if err != nil {
            logrus.Error("Failed to retry deposit",
                "tx_hash", event.TxHash,
                "error", err)
            failCount++
        } else {
            logrus.Info("Successfully retried deposit",
                "tx_hash", event.TxHash,
                "user_address", event.UserAddress,
                "amount", event.Amount.String())
            successCount++
        }
    }

    logrus.Info("Deposit retry completed",
        "success", successCount,
        "failed", failCount,
        "skipped", len(events)-successCount-failCount)

    return nil
}
```

**Worker main.go集成**:
```go
// 初始化重试服务
depositRetryService := service.NewDepositRetryService(
    depositEventRepo,
    userRepo,
    creditService,
    1*time.Hour,  // 每小时重试一次
    100,          // 每次处理100条
)

// 启动重试服务(独立goroutine)
go func() {
    if err := depositRetryService.Start(ctx); err != nil && err != context.Canceled {
        log.Error("Deposit retry service failed", "error", err)
    }
}()
```

---

### 🔧 问题 #1: SQLite CHECK约束无效
**Story**: 2-1
**文件**: `internal/repository/credit_account_repository.go`

**修复**: 应用层验证

```go
// UpdateBalance 更新余额时验证约束
func (r *creditAccountRepository) UpdateBalance(
    accountID int64,
    amountChange decimal.Decimal,
) error {
    return r.db.Transaction(func(tx *gorm.DB) error {
        var account model.CreditAccount

        // 锁定行
        err := tx.Clauses(clause.Locking{Strength: "UPDATE"}).
            Where("id = ?", accountID).
            First(&account).Error
        if err != nil {
            return err
        }

        // 计算新余额
        newBalance := account.Balance.Add(amountChange)

        // 应用层验证约束
        if newBalance.LessThan(account.FrozenBalance) {
            return errors.New("balance cannot be less than frozen_balance")
        }
        if newBalance.LessThan(decimal.Zero) {
            return errors.New("balance cannot be negative")
        }

        // 更新余额
        return tx.Model(&account).
            Updates(map[string]interface{}{
                "balance":    newBalance,
                "updated_at": time.Now(),
            }).Error
    })
}
```

---

### 🔧 问题 #9: Credit查询失败的优雅降级误导用户
**Story**: 2-2
**文件**: `internal/handler/account_handler.go`

**修复**: 添加状态字段

```go
type BalanceResponse struct {
    MainAccount   *MainAccountBalance   `json:"main_account"`
    CreditAccount *CreditAccountBalance `json:"credit_account"`
}

type MainAccountBalance struct {
    Balance string `json:"balance"`
    Status  string `json:"status"` // "available" | "unavailable"
}

type CreditAccountBalance struct {
    Balance       *string `json:"balance"`        // null if unavailable
    FrozenBalance *string `json:"frozen_balance"` // null if unavailable
    Status        string  `json:"status"`         // "available" | "unavailable"
    ErrorMessage  string  `json:"error_message,omitempty"`
}

// GetBalance handler修改
func (h *AccountHandler) GetBalance(c *gin.Context) {
    // ...并行查询...

    response := BalanceResponse{
        MainAccount: &MainAccountBalance{
            Balance: mainBalanceStr,
            Status:  "available",
        },
        CreditAccount: &CreditAccountBalance{},
    }

    if creditErr != nil {
        // Credit查询失败
        response.CreditAccount.Status = "unavailable"
        response.CreditAccount.ErrorMessage = "Database temporarily unavailable"
        logrus.WithFields(logrus.Fields{
            "user_id": user.ID,
            "error":   creditErr,
        }).Warn("Credit account query failed")
    } else {
        // Credit查询成功
        balanceStr := creditAccount.Balance.StringFixed(8)
        frozenStr := creditAccount.FrozenBalance.StringFixed(8)
        response.CreditAccount.Balance = &balanceStr
        response.CreditAccount.FrozenBalance = &frozenStr
        response.CreditAccount.Status = "available"
    }

    c.JSON(http.StatusOK, response)
}
```

---

### 🔧 问题 #10: 并行查询goroutine panic未处理
**Story**: 2-2
**文件**: `internal/handler/account_handler.go`

**修复**: 添加recover

```go
func (h *AccountHandler) GetBalance(c *gin.Context) {
    // ...

    // 并行查询链上余额
    go func() {
        defer func() {
            if r := recover(); r != nil {
                logrus.Error("Main account query goroutine panicked",
                    "panic", r,
                    "stack", string(debug.Stack()))
                chainCh <- balanceResult{
                    err: fmt.Errorf("panic: %v", r),
                }
            }
        }()
        balance, err := h.blockchainSvc.GetMainAccountBalance(user.WalletAddress)
        chainCh <- balanceResult{mainBalance: balance, err: err}
    }()

    // 并行查询链下余额
    go func() {
        defer func() {
            if r := recover(); r != nil {
                logrus.Error("Credit account query goroutine panicked",
                    "panic", r,
                    "stack", string(debug.Stack()))
                dbCh <- balanceResult{
                    err: fmt.Errorf("panic: %v", r),
                }
            }
        }()
        account, err := h.creditAccountRepo.GetByUserID(user.ID)
        dbCh <- balanceResult{creditAccount: account, err: err}
    }()

    // ...
}
```

---

### 🔧 问题 #8: go-ethereum版本升级兼容性
**Story**: 2-2
**文件**: 新建 `docs/go-ethereum-upgrade-checklist.md`

**修复**: 创建升级测试清单

```markdown
# go-ethereum v1.14.12 → v1.16.7 升级测试清单

## 前置准备
- [ ] 阅读 go-ethereum v1.15.x, v1.16.x CHANGELOG
- [ ] 备份当前代码(git tag v1.14.12)
- [ ] 创建独立测试分支

## API兼容性测试
- [ ] ethclient.Dial() 连接成功
- [ ] client.BlockNumber() 正常返回
- [ ] client.BalanceAt() 查询余额成功
- [ ] client.CallContract() 合约调用成功
- [ ] client.FilterLogs() 事件查询成功
- [ ] abi.JSON() ABI解析成功
- [ ] abi.Pack() / Unpack() 编解码正确

## 性能基准测试
- [ ] BalanceAt() 响应时间 (目标: <100ms)
- [ ] FilterLogs(100块) 响应时间 (目标: <1s)
- [ ] 内存占用对比

## 回滚计划
- [ ] 如果升级失败,回滚到v1.14.12的步骤已记录

## 批准
- [ ] 测试通过
- [ ] Tech Lead批准
```

---

## 📋 Phase 2: P1 Medium Issues (16个)

(详细修复代码省略,包括问题 #4-7, #11-16, #20-25, #30-34)

主要修复点:
- #4: metadata类型改为json
- #5: 添加数据库触发器审计
- #6: IncrementStats使用gorm.Expr
- #11-16: 配置验证、wei转换范围检查、Prometheus metrics
- #20-25: Gas估算、精度验证、chain_id验证
- #30-34: safe_block_delay配置、batch_size动态调整、重试逻辑增强

---

## 📋 Phase 3: P2 Low Issues (7个)

(详细修复代码省略,包括问题 #7, #15-16, #24-25, #35-36)

主要修复点:
- #7: 外键改为软删除
- #15: 合约地址验证bytecode
- #16: HTTP重试上限提高到5-10秒
- #24-25: 数据库字段优化、前端安全提示
- #35-36: Prometheus metrics优化、连接池独立配置

---

## ✅ 修复进度追踪

| 问题 | 优先级 | Story | 状态 | 预计完成 |
|------|--------|-------|------|----------|
| #26  | P0     | 2-5   | ✅ 完成 | 2026-01-09 |
| #17  | P0     | 2-3   | ✅ 完成 | 2026-01-09 |
| #2   | P0     | 2-1   | 🔧 进行中 | 2026-01-09 |
| #3   | P0     | 2-1   | 🔧 进行中 | 2026-01-09 |
| #18  | P0     | 2-3   | 🔧 进行中 | 2026-01-09 |
| ...  | ...    | ...   | ...  | ... |

---

## 📝 修复提交计划

1. **提交1**: 合约创建 ✅
2. **提交2**: P0 Critical fixes (问题 #1-3, #8-10, #17-19, #26-29)
3. **提交3**: P1 Medium fixes
4. **提交4**: P2 Low fixes
5. **提交5**: 更新Story文档

---

**最后更新**: 2026-01-09
