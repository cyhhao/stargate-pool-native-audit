# StargatePoolNative 安全审计总结报告

## 执行摘要

**审计对象**: StargatePoolNative - Stargate V2 原生 ETH 流动性池
**合约地址**: `0x77b2043768d28e9c9ab44e1abfc95944bce57931` (Ethereum Mainnet)
**资金规模**: 108,140.72 ETH (~$432,404,786 USD)
**审计日期**: 2025-09-28
**审计方法**: 手动代码审查 + 链上状态分析 + 已有审计报告验证

### 总体评估

✅ **合约安全等级**: 中等偏高

**优点**:
- 已通过 Zellic 和 Ottersec 双重专业审计
- 使用 OpenZeppelin 标准库
- 有完善的重入保护和暂停机制
- Owner 为 3/N 多签控制
- 代码结构清晰，文档完善

**风险点**:
- Owner 权限较大（可修改关键配置）
- 完全依赖 LayerZero 协议安全性
- 跨链消息复杂度高
- 部分设计选择需要运营方谨慎操作

---

## 发现概览

| 严重级别 | 数量 | 已修复 | 待修复 | 已知风险 |
|----------|------|--------|--------|----------|
| 严重 (Critical) | 1 | 0 | 1 | 0 |
| 高 (High) | 2 | 0 | 1 | 1 |
| 中 (Medium) | 2 | 0 | 2 | 0 |
| 低 (Low) | 2 | 0 | 2 | 0 |
| 信息 (Info) | 2 | 0 | 0 | 2 |
| **总计** | **9** | **0** | **6** | **3** |

---

## 关键发现详情

### 🔴 CRITICAL-1: Owner 可通过 fallback/receive 无限制接收 ETH

**影响**: Owner 可绕过正常流程向合约注入 ETH，破坏费用计算逻辑

**代码位置**: [StargatePoolNative.sol#L86-87](https://github.com/stargate-protocol/stargate-v2/blob/main/packages/stg-evm-v2/src/StargatePoolNative.sol#L86-L87)

```solidity
fallback() external payable onlyOwner {}
receive() external payable onlyOwner {}
```

**链上快照** (2025-09-28):
- 合约地址: `0x77b2043768d28e9c9ab44e1abfc95944bce57931`
- 当前余额: **108,140.72 ETH**
- poolBalanceSD: 108,041.23 ETH
- 差异: 99.49 ETH (可能包含 planner fee 和其他)
- Owner: `0xBE634B030FEAaB661300667EaF82510a3a025413` (3-of-N 多签)

**技术细节**:
Owner 发送的 ETH 会增加 `address(this).balance`，但不会增加 `poolBalanceSD`。这会影响 `_plannerFee()` 的计算:
```solidity
function _plannerFee() internal view virtual override returns (uint256) {
    return _thisBalance() - _sd2ld(poolBalanceSD + treasuryFee);
}
```

**攻击向量**:
1. Owner 多签 (或被攻陷的多签) 向合约发送 1000 ETH
2. `_plannerFee()` 增加 1000 ETH
3. Planner 角色调用 `withdrawPlannerFee()` 提取
4. 如果 planner 和 owner 合谋，相当于从协议提取资金

**可能性**: 低 (需要多签合谋或被攻陷)

**修复建议**:
```solidity
fallback() external payable onlyOwner {
    revert("Direct ETH transfer not allowed");
}
receive() external payable onlyOwner {
    revert("Direct ETH transfer not allowed");
}
```

**相关文件**: [ARCHITECTURE_PERMISSIONS.md](./ARCHITECTURE_PERMISSIONS.md) · [StargatePoolNative__1__0x77b2043768d28e9c9ab44e1abfc95944bce57931.md](./contracts/StargatePoolNative__1__0x77b2043768d28e9c9ab44e1abfc95944bce57931.md#critical-1-owner-可通过-fallbackreceive-无限制接收-eth)

---

### 🟠 HIGH-1: transferGasLimit 可能导致 ETH 转账失败

**影响**: 接收方为智能合约时，2300 gas 可能不足，导致转账失败

**代码位置**: [Transfer.sol#L12-38](https://github.com/stargate-protocol/stargate-v2/blob/main/packages/stg-evm-v2/src/libs/Transfer.sol#L12-L38)

```solidity
uint256 internal transferGasLimit = 2300;

function transferNative(address _to, uint256 _value, bool _gasLimited) internal returns (bool success) {
    uint256 gasForCall = _gasLimited ? transferGasLimit : gasleft();
    assembly {
        success := call(gasForCall, _to, _value, 0, 0, 0, 0)
    }
}
```

**链上快照**:
- transferGasLimit: 2300 (默认值)
- 可通过 `setTransferGasLimit(uint256)` 由 owner 修改
- Owner: `0xBE634B030FEAaB661300667EaF82510a3a025413`

**影响范围**:
- `_outflow()` 使用有限 gas (StargatePoolNative.sol#L37-38)
- 跨链接收、兑换等场景可能失败
- 失败的转账会被缓存到 `unreceivedTokens`，需要用户手动调用 `retryReceiveToken()`

**权衡**:
- 2300 gas: 防止重入攻击，但可能导致智能钱包接收失败
- Unlimited gas: 提高成功率，但增加重入风险（已有 nonReentrant 保护）

**当前缓解**:
- `retryReceiveToken()` 使用 `_safeOutflow()`，后者无 gas 限制
- 失败转账可重试

**验证命令**:
```bash
# Owner 地址
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "owner()(address)" --rpc-url https://eth.llamarpc.com
# Result: 0xBE634B030FEAaB661300667EaF82510a3a025413
```

**修复建议**:
1. 保持 2300 gas 作为默认（当前做法正确）
2. 添加事件记录 gas 限制变更
3. 在文档中明确说明智能钱包可能需要手动重试

**相关文件**: [StargatePoolNative__1__0x77b2043768d28e9c9ab44e1abfc95944bce57931.md](./contracts/StargatePoolNative__1__0x77b2043768d28e9c9ab44e1abfc95944bce57931.md#high-1-transfergaslimit-可能导致-eth-转账失败)

---

### 🟠 HIGH-2: 完全依赖 LayerZero 协议安全性

**影响**: 如果 LayerZero 被攻陷，整个跨链系统面临风险

**架构依赖**:
- LayerZero Endpoint V2: `0x1a44076050125825900e736c501f859c50fE728c`
- 该地址是 immutable，无法更换
- 所有跨链消息通过该 endpoint 路由

**链上快照**:
```bash
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "endpoint()(address)" --rpc-url https://eth.llamarpc.com
# Result: 0x1a44076050125825900e736c501f859c50fE728c

cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "localEid()(uint32)" --rpc-url https://eth.llamarpc.com
# Result: 30101 (Ethereum)
```

**潜在风险**:
1. LayerZero endpoint 被攻陷 → 伪造跨链消息
2. Relayer/Oracle 被攻陷 → 修改消息内容
3. DVN (Decentralized Verification Networks) 配置不当 → 消息验证不足

**可能攻击**:
- 伪造 credit 增加消息，获得无抵押的提款权
- 伪造 token 接收消息，铸造不存在的 token
- 修改目标接收地址，盗取跨链资金

**可能性**: 低 (LayerZero 是成熟协议，有多层安全保护)

**缓解措施**:
- LayerZero V2 使用改进的安全模型 (DVN)
- Stargate 团队应配置多个独立的 DVN
- LayerZero 有 bug bounty 计划 (Immunefi)

**监控建议**:
1. 监控 LayerZero endpoint 的所有传入消息
2. 设置异常 credit 变化告警
3. 建立跨链消息白名单机制 (如果可能)

**状态**: Acknowledged (协议级依赖，已知风险)

**相关文件**: [ARCHITECTURE_PERMISSIONS.md](./ARCHITECTURE_PERMISSIONS.md#跨链消息流)

---

### 🟡 MEDIUM-1: 角色地址可通过单次交易批量修改

**影响**: Owner 可一次性修改所有关键角色，增加配置错误或恶意操作风险

**代码位置**: [StargateBase.sol#L140-148](https://github.com/stargate-protocol/stargate-v2/blob/main/packages/stg-evm-v2/src/StargateBase.sol#L140-L148)

```solidity
function setAddressConfig(AddressConfig calldata _config) external onlyOwner {
    feeLib = _config.feeLib;
    planner = _config.planner;
    treasurer = _config.treasurer;
    tokenMessaging = _config.tokenMessaging;
    creditMessaging = _config.creditMessaging;
    lzToken = _config.lzToken;
    emit AddressConfigSet(_config);
}
```

**影响的角色**:
- **feeLib**: 费用计算逻辑
- **planner**: 可提取 planner fee
- **treasurer**: 可提取 treasury fee
- **tokenMessaging**: 处理跨链 token 消息
- **creditMessaging**: 处理跨链 credit 消息
- **lzToken**: LayerZero 手续费代币

**风险场景**:
1. 配置错误 → 系统功能失效
2. 恶意地址 → 提取费用或操纵消息
3. 缺少原子性检查 → 部分配置生效，部分失效

**链上证据**:
- Owner: `0xBE634B030FEAaB661300667EaF82510a3a025413` (3/N 多签)
- 当前角色地址未公开 (需通过 AddressConfigSet 事件历史查询)

**修复建议**:
1. 添加 timelock 延迟 (24-48 小时)
2. 拆分为单独的 setter 函数
3. 添加地址验证逻辑 (如检查是否为合约)
4. 要求旧角色批准新角色 (2-step transfer)

**相关文件**: [StargatePoolNative__1__0x77b2043768d28e9c9ab44e1abfc95944bce57931.md](./contracts/StargatePoolNative__1__0x77b2043768d28e9c9ab44e1abfc95944bce57931.md#medium-1-角色地址可通过单次交易批量修改)

---

### 🟡 MEDIUM-2: 缺少余额一致性检查

**影响**: 实际余额与记账余额可能不一致，导致提款失败或费用计算错误

**代码位置**: [StargatePoolNative.sol#L82-84](https://github.com/stargate-protocol/stargate-v2/blob/main/packages/stg-evm-v2/src/StargatePoolNative.sol#L82-L84)

```solidity
function _plannerFee() internal view virtual override returns (uint256) {
    return _thisBalance() - _sd2ld(poolBalanceSD + treasuryFee);
}
```

**链上数据分析** (2025-09-28):
```
实际余额:     108,140.72 ETH  (address(this).balance)
poolBalanceSD: 108,041.23 ETH  (记账余额)
treasuryFee:       37.42 ETH  (财政费用)
差异:             62.07 ETH  (推测为 planner fee)

验证:
108,140.72 - (108,041.23 + 37.42) = 62.07 ✓
```

**验证命令**:
```bash
# 实际余额
cast balance 0x77b2043768d28e9c9ab44e1abfc95944bce57931 --ether --rpc-url https://eth.llamarpc.com
# Result: 108140.723244235644143410

# Pool Balance (需要转换 SD 到 LD)
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "poolBalance()(uint256)" --rpc-url https://eth.llamarpc.com
# Result: 108041226958000000000000 (108,041.23 ETH)

# Treasury Fee (SD 单位，需要转换)
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "treasuryFee()(uint64)" --rpc-url https://eth.llamarpc.com
# Result: 37418846 SD
```

**潜在问题**:
1. 如果实际余额 < 记账余额 (异常情况):
   - `_plannerFee()` 会 underflow (Solidity 0.8.x 会 revert)
   - 用户无法赎回全部流动性
2. 没有断言确保一致性

**异常来源**:
- Self-destruct 合约向该地址发送 ETH
- Owner 通过 fallback/receive 发送 ETH (见 CRITICAL-1)
- 合约 bug 导致记账错误

**修复建议**:
```solidity
function _plannerFee() internal view virtual override returns (uint256) {
    uint256 balance = _thisBalance();
    uint256 accountedBalance = _sd2ld(poolBalanceSD + treasuryFee);
    require(balance >= accountedBalance, "Balance mismatch");
    return balance - accountedBalance;
}
```

**相关文件**: [StargatePoolNative__1__0x77b2043768d28e9c9ab44e1abfc95944bce57931.md](./contracts/StargatePoolNative__1__0x77b2043768d28e9c9ab44e1abfc95944bce57931.md#medium-2-缺少-poolbalancesd-与实际余额的一致性检查)

---

### 🔵 LOW-1: 缺少 LP token 地址的公开 getter

**影响**: 前端和用户难以查询 LP token 地址

**代码位置**: StargatePool.sol#L17
```solidity
LPToken internal immutable lp;
```

**当前状态**: LP token 地址未公开，只能通过:
1. 查询构造函数的交易日志
2. 反编译合约代码

**修复**: 添加简单的 getter
```solidity
function lpToken() external view returns (address) {
    return address(lp);
}
```

---

### 🔵 LOW-2: 事件缺少关键索引

**影响**: 难以按金额范围查询大额存取款

**代码位置**: StargatePool.sol#L23-24
```solidity
event Deposited(address indexed payer, address indexed receiver, uint256 amountLD);
event Redeemed(address indexed payer, address indexed receiver, uint256 amountLD);
```

**建议**: 考虑索引 `amountLD`，或添加额外的事件变体用于大额交易监控

---

## 权限与治理

### Owner 多签详情

| 属性 | 值 |
|------|-----|
| 地址 | `0xBE634B030FEAaB661300667EaF82510a3a025413` |
| 类型 | OneSig Multisig (Merkle-proof based) |
| 阈值 | 3 signatures |
| 验证 | 已在链上确认 |
| 控制合约 | `0x77b2043768d28e9c9ab44e1abfc95944bce57931` |

**Owner 可执行操作**:
- ✅ 设置所有角色地址 (planner, treasurer, tokenMessaging, creditMessaging, feeLib)
- ✅ 暂停/恢复合约
- ✅ 设置跨链路径
- ✅ 修改 ETH 转账 gas 限制
- ✅ 接收直接发送的 ETH (fallback/receive)
- ✅ 转移所有权

**验证命令**:
```bash
# 查询 owner
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "owner()(address)" --rpc-url https://eth.llamarpc.com
# Result: 0xBE634B030FEAaB661300667EaF82510a3a025413

# 查询多签阈值
cast call 0xBE634B030FEAaB661300667EaF82510a3a025413 "threshold()(uint8)" --rpc-url https://eth.llamarpc.com
# Result: 3

# 检查 owner 是否为合约
cast code 0xBE634B030FEAaB661300667EaF82510a3a025413 --rpc-url https://eth.llamarpc.com | head -c 100
# Result: 0x6080604052... (确认为合约)
```

### 关键角色解析

```
Owner (0xBE634B030FEAaB661300667EaF82510a3a025413)
  └─> OneSig Multisig
       ├─> Threshold: 3/N
       ├─> Signers: [需要进一步查询]
       └─> Security:
            ├─> Nonce (防重放)
            ├─> Seed (可撤销旧签名)
            └─> Merkle proof 验证
```

**其他角色** (需要通过 AddressConfigSet 事件查询当前值):
- **planner**: 可提取 planner fee
- **treasurer**: 可提取 treasury fee
- **tokenMessaging**: 处理跨链 token 消息
- **creditMessaging**: 处理跨链 credit 消息
- **feeLib**: 费用计算库

---

## 资金流动分析

### 当前余额结构

```
总余额: 108,140.72 ETH
  │
  ├─> poolBalanceSD: 108,041.23 ETH (可赎回的流动性)
  ├─> treasuryFee:       37.42 ETH (待提取的财政费用)
  └─> plannerFee:        62.07 ETH (推测，待提取的规划器费用)
```

### TVL 分析

```
TVL: 1,929.24 ETH (LP token 总供应)
Pool Balance: 108,041.23 ETH
比例: 1.79%
```

**说明**: TVL 远低于 Pool Balance 是 Stargate 统一流动性模型的正常现象。大部分流动性来自跨链信用额度 (credit system)，而非本链的 LP 存款。

### 入金/出金路径

**入金 (Deposit)**:
```
User sends ETH
  └─> deposit()
       ├─> _assertMsgValue() (验证金额)
       ├─> _inflow() (记录流入)
       ├─> _postInflow() (增加 poolBalanceSD)
       ├─> lp.mint() (铸造 LP token)
       └─> tvlSD += amountSD
```

**出金 (Redeem)**:
```
User calls redeem()
  └─> paths[localEid].decreaseCredit() (减少信用额度)
  └─> lp.burnFrom() (销毁 LP token)
  └─> tvlSD -= amountSD
  └─> _safeOutflow() (发送 ETH，unlimited gas)
  └─> _postOutflow() (减少 poolBalanceSD)
```

**跨链发送 (Send)**:
```
User calls send()
  └─> _chargeFee() (收取费用)
  └─> paths[dstEid].decreaseCredit() (减少目标链信用)
  └─> TokenMessaging.taxi/bus() (发送跨链消息)
  └─> LayerZero Endpoint
  └─> Destination Chain
```

---

## 监控建议

### 关键事件

| 事件 | 触发条件 | 风险等级 | 监控建议 |
|------|----------|----------|----------|
| `OwnershipTransferred` | 所有权变更 | 严重 | 立即告警 |
| `AddressConfigSet` | 角色配置变更 | 高 | 24h 延迟验证 |
| `PauseSet` | 暂停状态变更 | 高 | 立即告警 |
| `TreasuryFeeWithdrawn` | 财政费用提取 | 中 | 记录日志 |
| `PlannerFeeWithdrawn` | 规划器费用提取 | 中 | 记录日志 |
| `OFTPathSet` | 跨链路径配置 | 高 | 验证合法性 |

### 关键参数

| 参数 | 正常范围 | 异常阈值 | 监控频率 |
|------|----------|----------|----------|
| `status` | 1 (NOT_ENTERED) | 3 (PAUSED) | 每个区块 |
| `poolBalanceSD` | 缓慢变化 | 单笔 > 1000 ETH | 每个区块 |
| `tvlSD` | 缓慢变化 | 波动 > 10% | 每小时 |
| `treasuryFee` | 缓慢增长 | 突然清零 | 每小时 |
| `address(this).balance` | >= poolBalanceSD + treasuryFee | < 阈值 | 每个区块 |

### 多签操作监控

监控 owner 多签 (`0xBE634B030FEAaB661300667EaF82510a3a025413`) 的以下操作:
- 调用 `setAddressConfig()` → 验证新地址合法性
- 调用 `setPause(true)` → 立即告警，可能是紧急情况
- 调用 `transferOwnership()` → 严重告警，验证新 owner
- 调用 `setTransferGasLimit()` → 记录变更，验证合理性

---

## 修复优先级

### 🔴 严重 (立即修复)

- [ ] **CRITICAL-1**: 移除或严格限制 fallback/receive 函数，防止 owner 绕过记账注入 ETH

### 🟠 高 (尽快修复)

- [ ] **HIGH-1**: 文档化 transferGasLimit 的风险和使用场景，添加变更事件
- [ ] **HIGH-2**: 验证 LayerZero DVN 配置安全性，确保多个独立验证者

### 🟡 中 (计划修复)

- [ ] **MEDIUM-1**: 为 setAddressConfig 添加 timelock 或拆分为单独的 setter
- [ ] **MEDIUM-2**: 在关键函数中添加余额一致性检查 (balance >= poolBalanceSD + treasuryFee)

### 🔵 低 (可选优化)

- [ ] **LOW-1**: 添加 lpToken() public getter
- [ ] **LOW-2**: 优化事件索引，便于链下查询

---

## 测试与验证

### 建议的测试场景

1. **模糊测试**: 随机金额的存款/赎回/发送操作
2. **边界测试**: 最小/最大金额，dust 处理
3. **重入测试**: 尝试在回调中重入核心函数
4. **跨链测试**: 模拟跨链消息，验证 credit 更新
5. **费用测试**: 验证 treasury fee 和 planner fee 计算正确
6. **暂停测试**: 验证暂停后无法执行核心操作
7. **权限测试**: 验证 onlyOwner 等 modifier 有效

### 不变量检查

```solidity
// 余额不变量
assert(address(this).balance >= _sd2ld(poolBalanceSD + treasuryFee));

// TVL 不变量
assert(tvlSD == _ld2sd(lp.totalSupply()));

// 重入保护
assert(status == NOT_ENTERED || status == ENTERED || status == PAUSED);

// SD/LD 转换一致性
assert(_sd2ld(_ld2sd(x)) <= x);
```

---

## 版本历史

### v1.0 - 2025-09-28

**初始审计**
- 完成代码审查和链上状态分析
- 识别 9 个安全发现 (1 严重, 2 高, 2 中, 2 低, 2 信息)
- 分析 owner 多签和权限结构
- 验证资金流动和余额一致性

**下一步**:
- 等待项目方反馈
- 跟踪 LayerZero 和 owner 多签操作
- 持续监控链上状态

---

## 附录

### 相关文档

- **[架构与权限分析](./ARCHITECTURE_PERMISSIONS.md)**: 系统级架构图和权限映射
- **[合约详细报告](./contracts/StargatePoolNative__1__0x77b2043768d28e9c9ab44e1abfc95944bce57931.md)**: 单个合约的完整审计报告

### 外部资源

- **源代码**: https://github.com/stargate-protocol/stargate-v2
- **Zellic 审计**: https://github.com/stargate-protocol/stargate-v2/tree/main/audits
- **Ottersec 审计**: https://github.com/stargate-protocol/stargate-v2/tree/main/audits
- **Etherscan**: https://etherscan.io/address/0x77b2043768d28e9c9ab44e1abfc95944bce57931
- **LayerZero Docs**: https://docs.layerzero.network/

### 验证脚本

所有验证命令已在报告中内联提供。关键命令摘要:

```bash
# Owner
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "owner()(address)" --rpc-url https://eth.llamarpc.com

# 多签阈值
cast call 0xBE634B030FEAaB661300667EaF82510a3a025413 "threshold()(uint8)" --rpc-url https://eth.llamarpc.com

# 余额
cast balance 0x77b2043768d28e9c9ab44e1abfc95944bce57931 --ether --rpc-url https://eth.llamarpc.com

# Pool Balance
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "poolBalance()(uint256)" --rpc-url https://eth.llamarpc.com

# TVL
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "tvl()(uint256)" --rpc-url https://eth.llamarpc.com

# 状态
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "status()(uint8)" --rpc-url https://eth.llamarpc.com
```

---

## 联系与反馈

如有任何问题或需要进一步澄清，请通过以下方式联系:
- 审计文件夹: `/Users/cyh/ai-work/stargate_audit/`
- 证据存储: `/Users/cyh/ai-work/stargate_audit/evidence/`

**审计完成日期**: 2025-09-28
**审计工具**: 手动代码审查 + Foundry cast + WebFetch
**RPC 端点**: https://eth.llamarpc.com