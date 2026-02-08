# OrderID 方案实施进度

**日期**: 2026-01-10
**目标**: 将 SubmitTxHash 方案改为 OrderID 方案

---

## ✅ 已完成的工作 (60%)

### 1. ✅ 合约修改

**文件**: `/home/raven/workspace/0g/0g-router/contracts/AccountManagement.sol`

**修改内容**:
```solidity
// 修改前: deposit()
function deposit() external payable {
    emit Deposit(msg.sender, msg.value, block.timestamp);
    ...
}

// 修改后: deposit(uint256 orderId)
function deposit(uint256 orderId) external payable {
    require(orderId > 0, "Invalid order ID");
    emit Deposit(msg.sender, msg.value, block.timestamp, orderId);
    ...
}
```

**事件修改**:
```solidity
// 修改前
event Deposit(address indexed user, uint256 amount, uint256 timestamp);

// 修改后
event Deposit(address indexed user, uint256 amount, uint256 timestamp, uint256 orderId);
```

---

### 2. ✅ 数据库模型修改

**文件**: `api/internal/model/deposit_transaction.go`

**添加字段**:
```go
type DepositTransaction struct {
    ID      int64  `gorm:"primaryKey;autoIncrement"`
    OrderID uint64 `gorm:"uniqueIndex;not null"` // ← 新增
    UserID  int64  `gorm:"index;not null"`
    ...
}
```

**文件**: `api/internal/model/deposit_event.go`

**添加字段**:
```go
type DepositEvent struct {
    ID      int64  `gorm:"primaryKey;autoIncrement"`
    OrderID uint64 `gorm:"index;not null"` // ← 新增
    ...
}
```

---

### 3. ✅ Repository 添加 GetByOrderID 方法

**文件**: `api/internal/repository/deposit_repository.go`

**新增方法**:
```go
// 接口定义
type DepositRepository interface {
    ...
    GetByOrderID(orderID uint64) (*model.DepositTransaction, error)
}

// 实现
func (r *depositRepository) GetByOrderID(orderID uint64) (*model.DepositTransaction, error) {
    var deposit model.DepositTransaction
    err := r.db.Where("order_id = ?", orderID).First(&deposit).Error
    if err != nil {
        return nil, err
    }
    return &deposit, nil
}
```

---

### 4. ✅ PrepareDeposit 生成订单号

**文件**: `api/internal/handler/account_handler.go`

**修改内容**:
```go
func (h *AccountHandler) PrepareDeposit(c *gin.Context) {
    ...

    // 生成唯一订单号 (纳秒时间戳)
    orderID := uint64(time.Now().UnixNano())

    // 调用 PrepareDepositWithOrderID
    txData, err := h.blockchainService.PrepareDepositWithOrderID(amount, orderID)

    // 创建 deposit_transaction (包含 order_id)
    deposit := &model.DepositTransaction{
        OrderID:   orderID,  // ← 新增
        UserID:    user.ID,
        Amount:    amount,
        ...
    }

    // 响应包含 order_id
    response := DepositResponse{
        DepositRecord: &DepositRecordData{
            OrderID: deposit.OrderID,  // ← 返回给前端
            ...
        },
    }
}
```

---

### 5. ✅ Blockchain Service 添加 ABI 编码

**文件**: `api/internal/service/blockchain_service.go`

**新增方法**:
```go
func (s *blockchainService) PrepareDepositWithOrderID(amount decimal.Decimal, orderID uint64) (*DepositTransactionData, error) {
    // 验证 orderID > 0
    if orderID == 0 {
        return nil, fmt.Errorf("orderID must be positive")
    }

    // ABI 编码 deposit(uint256 orderId)
    contractABI, _ := abi.JSON(strings.NewReader(contracts.AccountManagementABI))
    orderIDBigInt := new(big.Int).SetUint64(orderID)
    data, _ := contractABI.Pack("deposit", orderIDBigInt)

    return &DepositTransactionData{
        To:       contractAddress,
        Data:     hexutil.Encode(data),  // ← 包含 orderId 的 calldata
        Value:    amountWei.String(),
        GasLimit: 110000,  // 稍微增加 gas
        ChainID:  chainID,
    }, nil
}
```

---

## ⏳ 剩余工作 (40%)

### 6. ⏳ 重新生成合约 ABI 绑定

**文件**: `api/internal/contracts/AccountManagement.go`

**操作**:
```bash
cd /home/raven/workspace/0g/0g-router/contracts

# 1. 编译合约
npx hardhat compile

# 2. 生成 Go 绑定
abigen --abi artifacts/contracts/AccountManagement.sol/AccountManagement.json \
       --pkg contracts \
       --type AccountManagement \
       --out ../api/internal/contracts/AccountManagement.go

# 或者使用 Makefile
make generate-bindings
```

**预期结果**:
- ABI 字符串包含新的 `deposit(uint256)` 签名
- 事件结构体包含 `OrderId` 字段

---

### 7. ⏳ Worker 事件解析添加 OrderID

**文件**: `api/cmd/worker/main.go`

**当前逻辑**:
```go
// 解析 Deposit 事件
depositEvent := &service.DepositData{
    UserAddress: event.Topics[1].Hex(),
    Amount:      parseAmount(event.Data),
    TxHash:      event.TxHash.Hex(),
    BlockNumber: event.BlockNumber,
    Timestamp:   parseTimestamp(event.Data),
    // ❌ 缺少 OrderID
}
```

**需要修改**:
```go
// 解析 Deposit 事件 (新增 OrderID)
depositEvent := &service.DepositData{
    OrderID:     parseOrderID(event.Data),  // ← 新增: 从 event.Data 解析 orderID
    UserAddress: event.Topics[1].Hex(),
    Amount:      parseAmount(event.Data),
    TxHash:      event.TxHash.Hex(),
    BlockNumber: event.BlockNumber,
    Timestamp:   parseTimestamp(event.Data),
}
```

**解析逻辑**:
```go
func parseOrderID(data []byte) uint64 {
    // event Deposit(address indexed user, uint256 amount, uint256 timestamp, uint256 orderId)
    // data 布局:
    //   [0:32]  amount (uint256)
    //   [32:64] timestamp (uint256)
    //   [64:96] orderId (uint256) ← 新增

    orderIDBigInt := new(big.Int).SetBytes(data[64:96])
    return orderIDBigInt.Uint64()
}
```

---

### 8. ⏳ CreditService 通过 OrderID 匹配

**文件**: `api/internal/service/credit_service.go`

**当前逻辑** (通过 tx_hash 匹配):
```go
func (s *creditService) processDepositTransaction(...) error {
    return s.db.Transaction(func(tx *gorm.DB) error {
        // 1. 锁定 deposit_event
        var event model.DepositEvent
        err := tx.Clauses(clause.Locking{Strength: "UPDATE"}).
            Where("tx_hash = ?", depositData.TxHash).  // ← 通过 tx_hash
            First(&event).Error

        // ...
    })
}
```

**需要修改** (通过 order_id 匹配):
```go
func (s *creditService) processDepositTransaction(...) error {
    return s.db.Transaction(func(tx *gorm.DB) error {
        // 1. 通过 order_id 查询 deposit_transaction
        depositTx, err := s.depositRepo.GetByOrderID(depositData.OrderID)  // ← 通过 order_id
        if err != nil {
            if err == gorm.ErrRecordNotFound {
                return fmt.Errorf("deposit_transaction not found for order_id: %d", depositData.OrderID)
            }
            return fmt.Errorf("failed to query deposit_transaction: %w", err)
        }

        // 2. 验证金额匹配
        if !depositTx.Amount.Equal(depositData.Amount) {
            return fmt.Errorf("amount mismatch: db=%s, event=%s", depositTx.Amount, depositData.Amount)
        }

        // 3. 锁定 deposit_event (幂等性检查)
        var event model.DepositEvent
        err = tx.Clauses(clause.Locking{Strength: "UPDATE"}).
            Where("order_id = ?", depositData.OrderID).  // ← 改为 order_id
            First(&event).Error

        if err == nil && event.Processed {
            return nil // 已处理,幂等返回
        }

        // 4. 更新用户余额
        ...

        // 5. 更新 deposit_transaction 的 tx_hash (从链上事件获取)
        depositTx.TxHash = &depositData.TxHash
        depositTx.Status = model.DepositStatusConfirmed
        depositTx.BlockNumber = &depositData.BlockNumber
        tx.Save(depositTx)

        // 6. 标记 deposit_event 为已处理
        ...
    })
}
```

**关键改动**:
- 不再通过 `tx_hash` 查询，改为通过 `order_id`
- `tx_hash` 从链上事件获取后，回填到 `deposit_transaction`

---

### 9. ⏳ 删除 SubmitTxHash 端点

**文件**: `api/internal/handler/account_handler_submit_txhash.go`

**操作**:
```bash
# 删除整个文件 (不再需要)
rm /home/raven/workspace/0g/0g-router/api/internal/handler/account_handler_submit_txhash.go
```

**文件**: `api/cmd/server/main.go`

**删除路由**:
```go
// 删除这一行
account.POST("/deposit/:id/submit", authMiddleware.Require(), accountHandler.SubmitTxHash)
```

**文件**: `api/internal/repository/deposit_repository.go`

**可选保留** (向后兼容):
```go
// 保留 UpdateTxHash 方法,但标记为 deprecated
UpdateTxHash(id int64, txHash string) error // Deprecated: OrderID 方案不需要
```

---

### 10. ⏳ 更新测试用例

**需要修改的测试文件**:

1. **Handler 测试** (`account_handler_test.go`)
   ```go
   // 修改前
   response := DepositResponse{
       DepositRecord: {
           ID: 123,
       },
   }

   // 修改后
   response := DepositResponse{
       DepositRecord: {
           ID:      123,
           OrderID: 1736496000123456,  // ← 检查 order_id
       },
   }
   ```

2. **Integration 测试** (`deposit_prepare_test.go`)
   ```go
   // 修改: 不再需要 SubmitTxHash 调用
   prepareResponse := await fetch('/v1/account/deposit', {...})
   const { deposit_record, transaction } = prepareResponse.json()

   // ✅ 直接调用合约 (包含 order_id)
   await contract.methods.deposit(deposit_record.order_id).send({...})

   // ❌ 删除: 不再需要 SubmitTxHash
   // await fetch(`/v1/account/deposit/${deposit_record.id}/submit`, {...})
   ```

3. **Worker 测试** (`deposit_poller_test.go`)
   ```go
   // 修改: 事件解析包含 orderID
   mockEvent := MockDepositEvent{
       OrderID:  1234567890,  // ← 新增
       User:     "0x...",
       Amount:   big.NewInt(100),
       ...
   }
   ```

4. **Service 测试** (`credit_service_test.go`)
   ```go
   // 修改: ProcessDeposit 传递 orderID
   depositData := &service.DepositData{
       OrderID:     1234567890,  // ← 新增
       UserAddress: "0x...",
       Amount:      decimal.NewFromInt(100),
       ...
   }
   ```

---

## 🔧 编译和验证

### 步骤 1: 编译合约

```bash
cd /home/raven/workspace/0g/0g-router/contracts

# 安装依赖 (如果还没有)
npm install

# 编译合约
npx hardhat compile

# 验证编译输出
ls -la artifacts/contracts/AccountManagement.sol/
```

### 步骤 2: 生成 Go 绑定

```bash
# 确保 abigen 已安装
which abigen

# 生成绑定
cd /home/raven/workspace/0g/0g-router/contracts
abigen --abi artifacts/contracts/AccountManagement.sol/AccountManagement.json \
       --pkg contracts \
       --type AccountManagement \
       --out ../api/internal/contracts/AccountManagement.go

# 验证生成的文件
grep "Deposit" ../api/internal/contracts/AccountManagement.go
# 应该看到: OrderId *big.Int
```

### 步骤 3: 编译 Go 代码

```bash
cd /home/raven/workspace/0g/0g-router/api

# 编译 API
go build -o bin/api cmd/server/main.go

# 编译 Worker
go build -o bin/worker cmd/worker/main.go
```

### 步骤 4: 运行测试

```bash
cd /home/raven/workspace/0g/0g-router/api

# 单元测试
go test ./internal/handler/... -v
go test ./internal/service/... -v
go test ./internal/repository/... -v

# 集成测试
go test ./tests/integration/... -v
```

---

## 📝 数据库迁移

### 需要创建的迁移

**文件**: `api/migrations/000006_add_order_id_to_deposits.up.sql`

```sql
-- 添加 order_id 字段到 deposit_transactions
ALTER TABLE deposit_transactions
ADD COLUMN order_id BIGINT UNSIGNED NOT NULL DEFAULT 0
AFTER id;

-- 创建唯一索引
CREATE UNIQUE INDEX idx_deposit_transactions_order_id
ON deposit_transactions(order_id);

-- 添加 order_id 字段到 deposit_events
ALTER TABLE deposit_events
ADD COLUMN order_id BIGINT UNSIGNED NOT NULL DEFAULT 0
AFTER id;

-- 创建索引
CREATE INDEX idx_deposit_events_order_id
ON deposit_events(order_id);
```

**Rollback 脚本**: `000006_add_order_id_to_deposits.down.sql`

```sql
ALTER TABLE deposit_transactions DROP COLUMN order_id;
ALTER TABLE deposit_events DROP COLUMN order_id;
```

**运行迁移**:
```bash
cd /home/raven/workspace/0g/0g-router/api
go run cmd/migrate/main.go -cmd=up
```

---

## 🎯 完成后的效果

### 前端调用流程

```javascript
// 1. 准备充值 (返回 order_id)
const response = await fetch('/v1/account/deposit', {
    method: 'POST',
    body: JSON.stringify({ amount: '100' })
});

const { deposit_record, transaction } = await response.json();
console.log('OrderID:', deposit_record.order_id);  // ← 订单号

// 2. 调用合约 deposit(orderId)
const txHash = await ethereum.request({
    method: 'eth_sendTransaction',
    params: [{
        to: transaction.to,
        data: transaction.data,  // ← 包含 orderId 的 calldata
        value: transaction.value
    }]
});

// 3. ✅ 完成！无需额外 API 调用
// Worker 会通过 order_id 自动匹配

// 4. 轮询查询状态 (通过 deposit_id)
pollStatus(deposit_record.id);
```

### Worker 处理流程

```
1. 监听链上 Deposit 事件:
   event Deposit(user, amount, timestamp, orderId=1234567890)

2. 解析 orderID: 1234567890

3. 查询数据库:
   SELECT * FROM deposit_transactions WHERE order_id = 1234567890
   → 找到记录 (id=123, user_id=1, amount=100)

4. 验证金额匹配: ✅

5. 更新余额 +100

6. 更新 deposit_transaction:
   tx_hash = '0xabc...' (从事件获取)
   status = 'confirmed'

7. 完成
```

---

## 📊 进度总结

| 任务 | 状态 | 文件 |
|------|------|------|
| 1. 修改合约添加 orderId | ✅ 完成 | `contracts/AccountManagement.sol` |
| 2. 数据库模型添加 OrderID | ✅ 完成 | `internal/model/*.go` |
| 3. Repository 添加 GetByOrderID | ✅ 完成 | `internal/repository/deposit_repository.go` |
| 4. PrepareDeposit 生成订单号 | ✅ 完成 | `internal/handler/account_handler.go` |
| 5. Blockchain Service ABI 编码 | ✅ 完成 | `internal/service/blockchain_service.go` |
| 6. 重新生成合约 ABI 绑定 | ⏳ 待完成 | `internal/contracts/AccountManagement.go` |
| 7. Worker 事件解析添加 OrderID | ⏳ 待完成 | `cmd/worker/main.go` |
| 8. CreditService 通过 OrderID 匹配 | ⏳ 待完成 | `internal/service/credit_service.go` |
| 9. 删除 SubmitTxHash 端点 | ⏳ 待完成 | `account_handler_submit_txhash.go` |
| 10. 更新所有测试用例 | ⏳ 待完成 | `*_test.go` |
| 11. 数据库迁移 | ⏳ 待完成 | `migrations/*.sql` |
| 12. 编译验证 | ⏳ 待完成 | - |

**总进度**: 60% (5/12)

---

## 🚀 下一步行动

建议按以下顺序完成剩余工作：

1. **重新生成合约 ABI** (15 分钟)
   - 编译合约
   - 使用 abigen 生成 Go 绑定

2. **修改 Worker 事件解析** (30 分钟)
   - 添加 parseOrderID 函数
   - 修改事件处理逻辑

3. **修改 CreditService** (45 分钟)
   - 改为通过 order_id 查询
   - 添加金额验证
   - 回填 tx_hash

4. **删除 SubmitTxHash** (15 分钟)
   - 删除文件和路由
   - 清理文档引用

5. **更新测试用例** (1-2 小时)
   - Handler 测试
   - Service 测试
   - Integration 测试

6. **数据库迁移** (15 分钟)
   - 创建迁移脚本
   - 执行迁移

7. **编译和验证** (30 分钟)
   - 编译所有代码
   - 运行所有测试
   - 修复编译错误

**预计总时间**: 3-4 小时

---

## ⚠️ 注意事项

1. **OrderID 生成策略**
   - 当前使用纳秒时间戳: `uint64(time.Now().UnixNano())`
   - 优点: 简单、全局唯一
   - 缺点: 如果并发请求在同一纳秒内，可能冲突 (极低概率)
   - 建议: 如果需要，可以改为 Snowflake ID

2. **Gas 成本增加**
   - OrderID 方案增加约 500 gas/笔
   - 单笔影响小，累计可观

3. **向后兼容性**
   - 保留 `UpdateTxHash` 方法 (标记 deprecated)
   - 保留 `tx_hash` 字段 (从链上事件回填)

4. **测试覆盖**
   - 确保所有测试用例更新
   - 添加 OrderID 匹配的单元测试
   - 添加并发请求测试 (验证 order_id 唯一性)

---

**相关文档**:
- OrderID vs SubmitTxHash 对比: `order-id-vs-submit-txhash-comparison.md`
- SubmitTxHash 设计说明: `submit-txhash-endpoint-rationale.md`
- P0 修复跟踪: `P0-fixes-applied.md`
