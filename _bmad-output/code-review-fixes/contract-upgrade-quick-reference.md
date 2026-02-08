# 合约升级快速参考

## 🚨 关键破坏性变更

### 1. 构造函数参数变化
```solidity
// ❌ 旧版本
constructor(address _vault)

// ✅ 新版本
constructor(address _vault, address _initialOwner)
```

**部署时必须传入管理员地址！**

---

### 2. OrderId 变为 Indexed

```solidity
// ❌ 旧版本
event Deposit(address indexed user, uint256 amount, uint256 timestamp, uint256 orderId);
// orderId 在 Data 中

// ✅ 新版本
event Deposit(address indexed user, uint256 amount, uint256 indexed orderId, uint256 timestamp);
// orderId 在 Topics[2] 中
```

**Worker 解析逻辑已更新！**

---

### 3. 直接转账会失败

```solidity
// ❌ 旧版本：接受直接转账（危险）
receive() external payable {
    // 转发到 vault，但无 Event
}

// ✅ 新版本：拒绝直接转账（安全）
receive() external payable {
    revert DirectDepositsNotAllowed();
}
```

**用户必须调用 deposit(orderId) 充值！**

---

## 📦 部署前准备

### 1. 安装 OpenZeppelin
```bash
cd /home/raven/workspace/0g/0g-router/contracts
npm install @openzeppelin/contracts
```

### 2. 编译合约
```bash
npx hardhat compile
```

### 3. 准备部署参数
- **Vault 地址** (收款冷钱包): `0x...`
- **Owner 地址** (管理员): `0x...`

---

## 🚀 部署步骤

```javascript
// Hardhat deployment script
const AccountManagement = await ethers.getContractFactory("AccountManagement");
const contract = await AccountManagement.deploy(
    "0xVaultAddress",  // vault
    "0xOwnerAddress"   // initialOwner
);

await contract.deployed();
console.log("Contract deployed to:", contract.address);
```

---

## ✅ 部署后验证

```bash
# 1. 检查 owner
cast call <CONTRACT> "owner()" --rpc-url <RPC>

# 2. 检查 vault
cast call <CONTRACT> "vault()" --rpc-url <RPC>

# 3. 检查是否暂停
cast call <CONTRACT> "paused()" --rpc-url <RPC>
# 应该返回 false
```

---

## 🛠️ 管理函数

### 暂停充值（紧急情况）
```bash
cast send <CONTRACT> "pause()" --private-key <ADMIN_KEY>
```

### 恢复充值
```bash
cast send <CONTRACT> "unpause()" --private-key <ADMIN_KEY>
```

### 更换收款地址
```bash
cast send <CONTRACT> "setVault(address)" <NEW_VAULT> --private-key <ADMIN_KEY>
```

### 救险提款（极端情况）
```bash
cast send <CONTRACT> "rescueFunds()" --private-key <ADMIN_KEY>
```

---

## 📊 事件解析变化

### 旧版本（orderId non-indexed）
```go
// Topics[1]: user
// Data: amount, timestamp, orderId

var event struct {
    Amount    *big.Int
    Timestamp *big.Int
    OrderId   *big.Int  // ← 在 Data 中
}
abi.UnpackIntoInterface(&event, "Deposit", vLog.Data)
```

### 新版本（orderId indexed）
```go
// Topics[1]: user
// Topics[2]: orderId ← 移到这里
// Data: amount, timestamp

orderIdBigInt := new(big.Int).SetBytes(vLog.Topics[2].Bytes())

var event struct {
    Amount    *big.Int
    Timestamp *big.Int
    // OrderId 不再在 Data 中
}
abi.UnpackIntoInterface(&event, "Deposit", vLog.Data)
```

**文件位置：** `api/internal/service/deposit_poller_service.go:280-321`

---

## 🔐 安全特性

| 特性 | 旧版本 | 新版本 |
|------|--------|--------|
| 直接转账 | ✅ 允许（危险） | ❌ 拒绝（安全） |
| Vault 升级 | ❌ 不可改 | ✅ 可更换 |
| 紧急暂停 | ❌ 无法暂停 | ✅ 可暂停 |
| 权限控制 | ❌ 无 | ✅ Ownable |
| 救险提款 | ❌ 无 | ✅ rescueFunds |

---

## 📈 Gas 成本

| 操作 | 旧版本 | 新版本 | 差异 |
|------|--------|--------|------|
| 部署 | ~800k | ~850k | +6% |
| deposit() | ~65k | ~66k | +1.5% |
| revert | ~23k | ~21k | -9% |

**总体：** 成本略增，但安全性大幅提升 ✅

---

## 🚨 常见错误

### DirectDepositsNotAllowed
**原因：** 用户尝试直接往合约地址转账
**解决：** 提示用户使用前端调用 deposit() 函数

### InvalidOrderId
**原因：** orderId = 0
**解决：** 检查前端生成 orderId 逻辑

### InvalidAmount
**原因：** msg.value = 0
**解决：** 检查用户输入金额

### EnforcedPause
**原因：** 合约已暂停
**解决：** 联系管理员调用 unpause()

---

## 📝 环境变量更新

```bash
# 更新合约地址
ACCOUNT_MANAGEMENT_CONTRACT_ADDRESS=<NEW_CONTRACT_ADDRESS>

# 管理员私钥（用于管理函数）
ADMIN_PRIVATE_KEY=<ADMIN_KEY>
```

---

## 🔄 回滚方案

### 方案1：暂停新合约
```bash
cast send <NEW_CONTRACT> "pause()" --private-key <ADMIN_KEY>
```

### 方案2：回滚前端配置
```bash
# 恢复旧合约地址
ACCOUNT_MANAGEMENT_CONTRACT_ADDRESS=<OLD_CONTRACT_ADDRESS>
```

### 方案3：完全回滚代码
```bash
git revert <commit-hash>
./deploy.sh
```

---

## 🎯 测试检查清单

部署前必须完成：

- [ ] 安装 OpenZeppelin 依赖
- [ ] 合约编译成功
- [ ] 单元测试通过
- [ ] 准备好 vault 和 owner 地址
- [ ] 测试网部署验证
- [ ] Worker 正确解析 indexed orderId
- [ ] 直接转账被拒绝
- [ ] 管理函数权限正确
- [ ] pause/unpause 功能正常

---

## 📞 紧急联系

如遇到问题：
1. 立即调用 `pause()` 暂停充值
2. 检查事件日志
3. 验证 Worker 解析逻辑
4. 查看 `production-grade-contract-upgrade.md` 详细文档

---

**快速链接：**
- [完整技术文档](./production-grade-contract-upgrade.md)
- [OrderID 实现总结](./orderid-implementation-complete.md)
- 合约文件：`/home/raven/workspace/0g/0g-router/contracts/AccountManagement.sol`
- ABI 文件：`/home/raven/workspace/0g/0g-router/contracts/AccountManagement.abi.json`
- Worker 代码：`/home/raven/workspace/0g/0g-router/api/internal/service/deposit_poller_service.go`
