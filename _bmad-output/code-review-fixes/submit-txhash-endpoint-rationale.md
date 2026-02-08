# SubmitTxHash 端点设计说明

**问题 #18**: tx_hash 更新机制缺失
**相关 Story**: Story 2-3 (Deposit from Wallet)
**端点**: `POST /v1/account/deposit/:id/submit`

---

## 问题背景

### 原始设计的流程缺陷

在 Story 2-3 的原始设计中，充值流程如下：

```
1. 用户调用 API: POST /v1/account/deposit {"amount": "100"}
   ↓
2. 后端返回未签名交易数据:
   {
     "transaction": {
       "to": "0xContract...",
       "data": "0xd0e30db0",
       "value": "100000000000000000000",
       "gas_limit": 100000,
       "chain_id": "16600"
     },
     "deposit_record": {
       "id": 123,
       "status": "pending"
     }
   }
   ↓
3. 前端用户在 MetaMask/其他钱包 签名并发送交易
   ↓
4. ❌ 【问题】后端不知道交易哈希是什么！
   deposit_transactions 表中的 tx_hash 字段仍然是 NULL
   ↓
5. Worker 监听到区块链 Deposit 事件:
   Deposit(user: 0xUser..., amount: 100, timestamp: 1234567890)
   tx_hash: 0xabc123...
   ↓
6. ❌ 【问题】Worker 无法关联这个事件和 deposit_record #123
   因为数据库中的 deposit_transaction 记录没有 tx_hash！
```

### 为什么会有这个问题？

**关键原因**: 交易是在**用户的钱包**中签名和发送的，不是在后端发送的。

```
传统中心化充值流程（后端发送交易）:
用户请求 → 后端签名 → 后端发送交易 → 后端知道 tx_hash ✅

去中心化充值流程（用户钱包发送交易）:
用户请求 → 后端返回未签名交易 → 用户在钱包签名 → 用户发送 → 后端不知道 tx_hash ❌
```

---

## 解决方案：SubmitTxHash 端点

### 完整充值流程（修复后）

```
1. 用户调用: POST /v1/account/deposit {"amount": "100"}
   ↓
2. 后端创建 deposit_transaction 记录:
   id: 123
   user_id: 1
   amount: 100
   status: "pending"
   tx_hash: NULL  ← 暂时为空
   ↓
3. 后端返回未签名交易数据给前端
   ↓
4. 前端用户在 MetaMask 签名并发送交易
   MetaMask 返回: { hash: "0xabc123..." }
   ↓
5. ✅ 【新增】前端调用: POST /v1/account/deposit/123/submit
   {
     "tx_hash": "0xabc123..."
   }
   ↓
6. 后端更新 deposit_transaction 记录:
   UPDATE deposit_transactions
   SET tx_hash = '0xabc123...'
   WHERE id = 123 AND tx_hash IS NULL
   ↓
7. Worker 监听到区块链 Deposit 事件:
   Deposit(user: 0xUser..., amount: 100, ...)
   tx_hash: 0xabc123...
   ↓
8. ✅ Worker 查询数据库找到匹配的 deposit_transaction:
   SELECT * FROM deposit_transactions
   WHERE tx_hash = '0xabc123...' AND status = 'pending'
   ↓
9. ✅ Worker 更新用户余额并标记为 confirmed
```

---

## SubmitTxHash 端点的作用

### 主要功能

1. **关联链上交易和数据库记录**
   ```
   前端视角: deposit_record.id ←→ tx_hash ←→ 区块链交易
   后端视角: deposit_transaction ←→ deposit_event (worker创建)
   ```

2. **防止用户错误提交**
   - 验证 deposit_id 属于当前用户
   - 验证 status 是 "pending"
   - 验证 tx_hash 格式 (0x + 64 hex)
   - 防止重复提交（tx_hash 已存在则返回 409）

3. **防止恶意攻击**
   - 同一个 tx_hash 不能用于多个 deposit_record（UNIQUE 约束）
   - 只能提交自己的 deposit_record（ownership 检查）

### 安全验证

```go
// internal/handler/account_handler_submit_txhash.go

func (h *AccountHandler) SubmitTxHash(c *gin.Context) {
    // 1. 认证检查
    user := middleware.GetUser(c)
    if user == nil {
        return 401 // 未登录
    }

    // 2. 格式验证
    if !strings.HasPrefix(req.TxHash, "0x") || len(req.TxHash) != 66 {
        return 400 // 格式错误
    }

    // 3. 权限验证
    deposit := getDepositByID(depositID)
    if deposit.UserID != user.ID {
        return 403 // 不是你的 deposit
    }

    // 4. 状态验证
    if deposit.Status != "pending" {
        return 400 // 状态不对
    }

    // 5. 幂等性验证
    if deposit.TxHash != nil && *deposit.TxHash != "" {
        return 409 // 已经提交过了
    }

    // 6. UNIQUE 约束验证（数据库层面）
    // 如果这个 tx_hash 已经被其他 deposit 使用，返回 409

    // 7. 更新 tx_hash
    updateTxHash(depositID, req.TxHash)
    return 200
}
```

---

## 为什么不能用其他方案？

### ❌ 方案 1: Worker 自动匹配

**想法**: Worker 监听到 Deposit 事件后，根据 (user_address, amount, timestamp) 自动匹配 deposit_transaction

**问题**:
```
用户 A 在 1 分钟内发起 2 笔 100 元的充值：
- deposit_record #1: user_id=1, amount=100, created_at=10:00:00
- deposit_record #2: user_id=1, amount=100, created_at=10:00:30

区块链事件:
- Event 1: user=0xUser1, amount=100, timestamp=10:00:05
- Event 2: user=0xUser1, amount=100, timestamp=10:00:35

❌ Worker 无法准确匹配哪个事件对应哪个 deposit_record
```

### ❌ 方案 2: 后端轮询区块链

**想法**: 后端不停轮询区块链，查询用户地址的所有交易

**问题**:
- 性能开销巨大（需要查询所有用户的所有交易）
- RPC 限流风险（过多的 eth_getLogs 请求）
- 无法处理同一用户的多笔同金额充值
- 延迟高（轮询周期 vs 实时）

### ❌ 方案 3: 前端直接调用 Story 2-5 API

**想法**: 前端在交易确认后，直接调用 worker 的 API 通知后端

**问题**:
- Story 2-5 是 **Worker 进程**，不是 API 服务
- Worker 只监听区块链事件，不对外提供 HTTP 接口
- 架构混乱（前端不应直接与 Worker 通信）

### ✅ 方案 4: SubmitTxHash 端点（当前方案）

**优势**:
- ✅ 精确匹配：通过 tx_hash 唯一标识
- ✅ 安全：多重验证（认证、权限、格式、幂等性）
- ✅ 性能：无需轮询，事件驱动
- ✅ 架构清晰：前端 → API → Worker（单向数据流）

---

## 前端集成示例

### 完整充值流程代码

```javascript
// 1. 调用后端准备充值
const prepareResponse = await fetch('/v1/account/deposit', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${jwtToken}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({ amount: '100' })
});

const { transaction, deposit_record } = await prepareResponse.json();

// 2. 用户在 MetaMask 签名并发送交易
const txHash = await window.ethereum.request({
  method: 'eth_sendTransaction',
  params: [{
    from: userAddress,
    to: transaction.to,
    data: transaction.data,
    value: transaction.value,
    gas: `0x${transaction.gas_limit.toString(16)}`,
    chainId: transaction.chain_id
  }]
});

// 3. ✅ 提交 tx_hash 到后端
const submitResponse = await fetch(
  `/v1/account/deposit/${deposit_record.id}/submit`,
  {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${jwtToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ tx_hash: txHash })
  }
);

if (submitResponse.ok) {
  console.log('✅ 交易哈希已提交，等待区块链确认...');
  // 4. 轮询查询充值状态
  pollDepositStatus(deposit_record.id);
} else {
  console.error('❌ 提交交易哈希失败');
}

// 5. 轮询查询状态（可选）
async function pollDepositStatus(depositId) {
  const interval = setInterval(async () => {
    const status = await fetch(`/v1/account/deposit/${depositId}`, {
      headers: { 'Authorization': `Bearer ${jwtToken}` }
    }).then(r => r.json());

    if (status.status === 'confirmed') {
      clearInterval(interval);
      console.log('✅ 充值已确认，余额已到账');
      showSuccessNotification();
    } else if (status.status === 'failed') {
      clearInterval(interval);
      console.log('❌ 充值失败');
      showErrorNotification();
    }
  }, 5000); // 每 5 秒查询一次
}
```

---

## Worker 如何使用 tx_hash

### Worker 处理流程

```go
// cmd/worker/main.go (主 poller)

// 1. 监听区块链 Deposit 事件
depositEvents := client.FilterLogs(ctx, query)

for _, event := range depositEvents {
    // 2. 解析事件数据
    depositData := &service.DepositData{
        UserAddress: event.Topics[1].Hex(),
        Amount:      decimal.NewFromBigInt(event.Data[0:32], 0),
        TxHash:      event.TxHash.Hex(), // ← 这里拿到链上 tx_hash
        BlockNumber: event.BlockNumber,
        Timestamp:   time.Unix(int64(event.Data[64:96]), 0),
    }

    // 3. 调用 credit_service 处理
    err := creditService.ProcessDeposit(ctx, depositData)
}

// internal/service/credit_service.go

func (s *creditService) ProcessDeposit(depositData *DepositData) error {
    // 4. 创建 deposit_event 记录（UNIQUE 约束在 tx_hash）
    depositEvent := &model.DepositEvent{
        TxHash:    depositData.TxHash, // ← 这里用 tx_hash
        Processed: false,
        ...
    }
    err := s.depositEventRepo.Create(depositEvent)

    // 5. 查询用户
    user := s.userRepo.GetByWalletAddress(depositData.UserAddress)

    // 6. 更新余额（在 processDepositTransaction 中）
    // 这里会匹配 deposit_transaction 记录：
    // SELECT * FROM deposit_transactions
    // WHERE tx_hash = depositData.TxHash AND status = 'pending'
    //
    // 如果用户提交了 SubmitTxHash，tx_hash 就能匹配上！
    // 如果用户没提交，tx_hash 是 NULL，无法匹配
}
```

### 关联逻辑

```
deposit_transactions 表:
+----+---------+--------+----------+-------------+
| id | user_id | amount | status   | tx_hash     |
+----+---------+--------+----------+-------------+
| 123| 1       | 100    | pending  | 0xabc123... | ← SubmitTxHash 更新
+----+---------+--------+----------+-------------+

deposit_events 表:
+----+-------------+--------+-----------+
| id | tx_hash     | amount | processed |
+----+-------------+--------+-----------+
| 1  | 0xabc123... | 100    | true      | ← Worker 创建
+----+-------------+--------+-----------+

关联：两个表通过 tx_hash 字段关联
```

---

## 与其他修复的关系

### FIX #19: 防止重复 pending

```go
// PrepareDeposit 检查
pendingDeposits := h.depositRepo.GetPendingByUserID(user.ID)
if len(pendingDeposits) > 0 {
    return 409 Conflict // 你已经有一个 pending 的充值了
}

// 问题：如果没有 SubmitTxHash 端点
// 用户调用 PrepareDeposit → 创建 deposit_record (status=pending, tx_hash=NULL)
// 用户忘记发送交易 → deposit_record 永远是 pending
// 用户无法再次充值（被 FIX #19 阻止）
// ❌ 用户被卡住了！

// 解决：SubmitTxHash + 超时机制
// - 用户必须在 PrepareDeposit 后 15 分钟内调用 SubmitTxHash
// - 超时的 pending deposit 自动标记为 expired
// - 或者提供 Cancel 端点让用户取消 pending deposit
```

### FIX #28: 幂等性

```go
// SubmitTxHash 提供额外的幂等性保护
if deposit.TxHash != nil && *deposit.TxHash != "" {
    return 409 // 已经提交过了，不能重复提交
}

// UNIQUE 约束防止同一个 tx_hash 用于多个 deposit
CREATE UNIQUE INDEX idx_tx_hash ON deposit_transactions(tx_hash)
WHERE tx_hash IS NOT NULL;
```

---

## 总结

### SubmitTxHash 端点的必要性

| 方面 | 没有 SubmitTxHash | 有 SubmitTxHash |
|------|-------------------|-----------------|
| **关联能力** | ❌ 无法关联 deposit_record 和链上交易 | ✅ 通过 tx_hash 精确关联 |
| **多笔充值** | ❌ 同金额、同时间充值无法区分 | ✅ 每笔充值都有唯一 tx_hash |
| **安全性** | ❌ Worker 只能盲目增加余额 | ✅ 验证 deposit_record 存在 + pending 状态 |
| **用户体验** | ❌ 无法查询充值进度 | ✅ 可以通过 deposit_id 查询状态 |
| **审计追溯** | ❌ 无法追溯哪个 deposit_record 对应哪个交易 | ✅ 完整的审计链路 |

### 关键点

1. **这不是可选功能，而是架构必需**
   - 去中心化钱包签名 → 后端无法知道 tx_hash
   - Worker 需要 tx_hash 来关联记录

2. **前端必须调用此端点**
   - MetaMask 发送交易后立即调用
   - 否则充值永远不会到账

3. **提供多层安全保障**
   - 用户权限验证
   - 幂等性保护
   - UNIQUE 约束

---

**相关文档**:
- FIX #18 实现: `account_handler_submit_txhash.go`
- FIX #19: 防止重复 pending
- Story 2-3: Deposit from Wallet
- Story 2-5: Deposit Event Listener
