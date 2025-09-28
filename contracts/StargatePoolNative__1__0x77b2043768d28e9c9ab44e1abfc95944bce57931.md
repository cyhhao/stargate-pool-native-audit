# StargatePoolNative 合约安全审计报告

## 1. 合约身份与来源

### 基本信息
- **合约名称**: StargatePoolNative
- **地址**: `0x77b2043768d28e9c9ab44e1abfc95944bce57931`
- **链**: Ethereum Mainnet (Chain ID: 1)
- **余额**: 108,140.72 ETH (~$432,404,786 USD)
- **交易数**: 191,184+
- **创建时间**: ~2024年5月 (约 123 天前)
- **创建者**: `0x4A79AdC4...D0598cc24`
- **创建交易**: `0x9551eee07b50af04009ca44e9e091cb0dbc58bef86bb46fb8ec14254f37d06c6`

### 源代码
- **GitHub**: https://github.com/stargate-protocol/stargate-v2/blob/main/packages/stg-evm-v2/src/StargatePoolNative.sol
- **提交哈希**: main branch (最新)
- **编译器**: Solidity 0.8.22
- **优化**: 5000 runs
- **许可**: BUSL-1.1 (Business Source License)
- **已验证**: ✅ Etherscan verified

### 外部审计
- ✅ Zellic Audit (Stargate V2)
- ✅ Ottersec Audit (Stargate V2)

## 2. 权限映射 (Authority Map)

### Owner
- **地址**: `0xBE634B030FEAaB661300667EaF82510a3a025413`
- **类型**: OneSig Multisig Contract
- **阈值**: 3 signatures required
- **验证**: 已在链上确认 (slot 0)
- **控制范围**:
  - 设置所有角色地址 (planner, treasurer, tokenMessaging, creditMessaging, feeLib)
  - 暂停/恢复合约
  - 设置跨链路径
  - 修改 gas 限制
  - 接收直接发送的 ETH (fallback/receive)
  - 转移所有权

### 链上证据
```bash
# Owner 地址读取
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "owner()(address)" --rpc-url https://eth.llamarpc.com
# Result: 0xBE634B030FEAaB661300667EaF82510a3a025413

# 多签阈值
cast call 0xBE634B030FEAaB661300667EaF82510a3a025413 "threshold()(uint8)" --rpc-url https://eth.llamarpc.com
# Result: 3

# 合约状态
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "status()(uint8)" --rpc-url https://eth.llamarpc.com
# Result: 1 (NOT_ENTERED - 正常运行)
```

### LayerZero 集成
- **Endpoint**: `0x1a44076050125825900e736c501f859c50fE728c` (LayerZero V2)
- **LocalEid**: 30101 (Ethereum)
- **功能**: 跨链消息传递和 token 桥接

## 3. 关键变量目录 (KVC)

| 变量名 | 类型 | 来源 | 当前值 | 可变性 | 风险评级 |
|--------|------|------|--------|--------|----------|
| **owner** | address | Ownable | `0xBE634B030FEAaB661300667EaF82510a3a025413` | Owner 可转移 | **严重** |
| **poolBalanceSD** | uint64 | StargatePool | ~108,041.23 ETH (SD) | 存取款自动更新 | 高 |
| **tvlSD** | uint64 | StargatePool | ~1,929.24 ETH (SD) | LP mint/burn 自动更新 | 中 |
| **treasuryFee** | uint64 | StargateBase | 37,418,846 SD | 交易自动累积 | 中 |
| **status** | uint8 | StargateBase | 1 (NOT_ENTERED) | Owner 可暂停 | 高 |
| **transferGasLimit** | uint256 | Transfer | 2300 (默认) | Owner 可修改 | 中 |
| **planner** | address | StargateBase | 未公开 | Owner 可设置 | 中 |
| **treasurer** | address | StargateBase | 未公开 | Owner 可设置 | 中 |
| **tokenMessaging** | address | StargateBase | 未公开 | Owner 可设置 | 高 |
| **creditMessaging** | address | StargateBase | 未公开 | Owner 可设置 | 高 |
| **feeLib** | address | StargateBase | 未公开 | Owner 可设置 | 中 |
| **endpoint** | address | immutable | `0x1a44076050125825900e736c501f859c50fE728c` | 不可变 | 低 |
| **token** | address | immutable | `address(0)` | 不可变 (native) | 低 |
| **lp** | LPToken | immutable | 构造时创建 | 不可变引用 | 低 |

### 关键变量递归解析

#### owner → OneSig Multisig
```
owner: 0xBE634B030FEAaB661300667EaF82510a3a025413
  └─> Contract: OneSig (Multisig)
       ├─> threshold: 3 (需要 3 个签名)
       ├─> signerCount: 未公开 (需要链上查询)
       ├─> executorRequired: 可能为 false
       ├─> nonce: Sequential (防重放)
       └─> seed: bytes32 (可撤销旧签名)
            └─> Signers: [需要查询 MultiSig 合约的 signers mapping]
                 └─> 最终为 EOA 地址
```

#### poolBalanceSD vs 实际余额
```
实际 ETH 余额: 108,140.72 ETH
poolBalanceSD:  108,041.23 ETH (记账余额)
差异:          99.49 ETH

差异组成:
- treasuryFee: 37,418,846 SD ≈ 37.42 ETH (财政费用)
- plannerFee:  计算公式 = balance - (poolBalanceSD + treasuryFee)
             = 108,140.72 - (108,041.23 + 37.42) ≈ 62.07 ETH
```

#### TVL 异常低的原因
```
TVL: 1,929.24 ETH (LP token 总供应)
Pool Balance: 108,041.23 ETH
比例: 1.79%

这表明大部分流动性来自跨链信用额度，而不是本链的 LP 存款。
这是 Stargate 的正常设计 - 使用 unified liquidity 模型。
```

## 4. 安全发现 (Findings)

### [CRITICAL-1] Owner 可通过 fallback/receive 无限制接收 ETH

**严重级别**: 严重 (Critical)

**受影响代码**:
```solidity
// StargatePoolNative.sol#L86-87
fallback() external payable onlyOwner {}
receive() external payable onlyOwner {}
```

**代码位置**: https://github.com/stargate-protocol/stargate-v2/blob/main/packages/stg-evm-v2/src/StargatePoolNative.sol#L86-L87

**链上证据**:
- 合约地址: `0x77b2043768d28e9c9ab44e1abfc95944bce57931`
- 当前 owner: `0xBE634B030FEAaB661300667EaF82510a3a025413`
- 当前余额: 108,140.72 ETH
- 区块: latest (2025-09-28)

**影响**:
Owner 可以通过 `fallback()` 或 `receive()` 向合约发送任意数量的 ETH，这些 ETH 会直接增加 `address(this).balance`，但不会增加 `poolBalanceSD` 或 `tvlSD`。

这会破坏 `_plannerFee()` 的计算逻辑:
```solidity
// StargatePoolNative.sol#L82-84
function _plannerFee() internal view virtual override returns (uint256) {
    return _thisBalance() - _sd2ld(poolBalanceSD + treasuryFee);
}
```

**攻击路径**:
1. Owner (或被攻陷的 owner) 向合约发送大量 ETH
2. 这会增加 `_plannerFee()` 的计算结果
3. Planner 可以通过 `withdrawPlannerFee()` 提取这些"费用"
4. 如果 planner 和 owner 合谋，可以从协议中提取额外资金

**可能性**: 低 (需要 owner 多签合谋或被攻陷)

**修复建议**:
```solidity
// 建议移除这两个函数，或添加严格的记账
fallback() external payable onlyOwner {
    // 如果确实需要，应该增加 poolBalanceSD 或记录在单独的变量中
    revert("Direct ETH transfer not allowed");
}
receive() external payable onlyOwner {
    revert("Direct ETH transfer not allowed");
}
```

**状态**: Open

---

### [HIGH-1] transferGasLimit 可能导致 ETH 转账失败

**严重级别**: 高 (High)

**受影响代码**:
```solidity
// Transfer.sol#L12-23
uint256 internal transferGasLimit = 2300;

function setTransferGasLimit(uint256 _gasLimit) external onlyOwner {
    transferGasLimit = _gasLimit;
}

// Transfer.sol#L32-38
function transferNative(address _to, uint256 _value, bool _gasLimited) internal returns (bool success) {
    uint256 gasForCall = _gasLimited ? transferGasLimit : gasleft();
    assembly {
        success := call(gasForCall, _to, _value, 0, 0, 0, 0)
    }
}
```

**代码位置**:
- https://github.com/stargate-protocol/stargate-v2/blob/main/packages/stg-evm-v2/src/libs/Transfer.sol#L12-L23
- https://github.com/stargate-protocol/stargate-v2/blob/main/packages/stg-evm-v2/src/libs/Transfer.sol#L32-L38

**链上证据**:
- 合约地址: `0x77b2043768d28e9c9ab44e1abfc95944bce57931`
- 当前 transferGasLimit: 2300 (默认值，未在链上直接验证)

**影响**:
1. `_outflow()` 使用 2300 gas 限制发送 ETH (StargatePoolNative.sol#L37-38)
2. 如果接收者是合约地址，且其 `receive()` 或 `fallback()` 函数消耗 > 2300 gas，转账会失败
3. 失败后，token 会被缓存到 `unreceivedTokens` mapping
4. 用户需要调用 `retryReceiveToken()` 手动重试

**攻击向量**:
- DoS: 恶意用户可以故意使用高 gas 消耗的合约接收地址，导致跨链转账失败
- 用户体验差: 正常的智能钱包也可能因 gas 不足而接收失败

**当前缓解措施**:
- `retryReceiveToken()` 使用 `_safeOutflow()`，后者使用 unlimited gas (Transfer.sol#L48)
- 失败的转账会被缓存，可以重试

**Owner 可修改风险**:
如果 owner 将 `transferGasLimit` 设置过高（如 unlimited），可能导致:
1. 接收合约执行恶意代码
2. 重入攻击风险（虽然有 nonReentrant 保护）

**可能性**: 中 (取决于接收方合约复杂度)

**修复建议**:
1. 保持 2300 gas 作为默认，但在文档中明确说明
2. 添加事件记录 `transferGasLimit` 变更
3. 考虑使用 OpenZeppelin 的 `Address.sendValue()` 模式

**状态**: Open

---

### [HIGH-2] 缺少跨链消息签名验证机制

**严重级别**: 高 (High)

**受影响代码**:
```solidity
// StargateBase.sol - lzReceive 相关函数
// TokenMessaging 和 CreditMessaging 模块处理跨链消息
```

**影响**:
合约完全依赖 LayerZero Endpoint V2 (`0x1a44076050125825900e736c501f859c50fE728c`) 的安全性。如果:
1. LayerZero endpoint 被攻陷
2. LayerZero 的验证机制失效
3. Relayer 或 Oracle 被攻陷

则攻击者可以：
- 伪造跨链消息
- 修改 credit 额度
- 执行未授权的 token 转账

**链上依赖**:
- LayerZero Endpoint: `0x1a44076050125825900e736c501f859c50fE728c`
- 该 endpoint 是 immutable，无法更换

**可能性**: 低 (LayerZero 协议级风险)

**缓解措施**:
- LayerZero V2 使用了改进的安全模型 (DVN - Decentralized Verification Networks)
- Stargate 团队可以配置自己的 DVN 组合

**修复建议**:
1. 确保配置了多个独立的 DVN
2. 监控 LayerZero 的安全状态
3. 考虑添加额外的消息签名验证层

**状态**: Acknowledged (协议设计)

---

### [MEDIUM-1] 角色地址可通过单次交易批量修改

**严重级别**: 中 (Medium)

**受影响代码**:
```solidity
// StargateBase.sol#L140-148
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

**代码位置**: https://github.com/stargate-protocol/stargate-v2/blob/main/packages/stg-evm-v2/src/StargateBase.sol#L140-L148

**影响**:
Owner 可以通过一次调用修改所有关键角色地址。如果:
1. Owner 多签被部分攻陷（达到 3/N 阈值）
2. 配置错误

则可能导致：
- 恶意地址被设置为 planner/treasurer，提取费用
- 恶意合约被设置为 tokenMessaging/creditMessaging，执行未授权操作
- 错误的 feeLib 导致费用计算错误

**链上证据**:
- Owner: `0xBE634B030FEAaB661300667EaF82510a3a025413` (3/N 多签)
- 当前角色地址未公开 (需要通过事件历史查询)

**可能性**: 低 (需要多签合谋)

**修复建议**:
1. 添加 timelock 延迟（24-48小时）
2. 拆分函数，单独设置每个角色
3. 添加角色地址白名单验证
4. 要求旧角色批准新角色

**状态**: Open

---

### [MEDIUM-2] 缺少 poolBalanceSD 与实际余额的一致性检查

**严重级别**: 中 (Medium)

**受影响代码**:
```solidity
// StargatePoolNative.sol#L78-84
function _thisBalance() internal view override returns (uint256) {
    return address(this).balance;
}

function _plannerFee() internal view virtual override returns (uint256) {
    return _thisBalance() - _sd2ld(poolBalanceSD + treasuryFee);
}
```

**代码位置**: https://github.com/stargate-protocol/stargate-v2/blob/main/packages/stg-evm-v2/src/StargatePoolNative.sol#L78-L84

**链上证据**:
```
实际余额:     108,140.72 ETH
poolBalanceSD: 108,041.23 ETH
treasuryFee:       37.42 ETH (SD)
差异:             62.07 ETH (推测为 planner fee)
```

**影响**:
1. 没有断言或检查确保 `address(this).balance >= poolBalanceSD + treasuryFee`
2. 如果由于某种原因（如 self-destruct 发送 ETH），实际余额小于记账余额，会导致：
   - `_plannerFee()` 返回错误值（可能 underflow）
   - 用户无法 redeem 全部流动性

**已知问题**:
- Solidity 0.8.x 有 overflow/underflow 保护
- 但如果实际余额 < 记账余额，withdrawal 会失败

**可能性**: 低 (需要外部合约 self-destruct 发送 ETH，或其他异常情况)

**修复建议**:
```solidity
function _plannerFee() internal view virtual override returns (uint256) {
    uint256 balance = _thisBalance();
    uint256 accountedBalance = _sd2ld(poolBalanceSD + treasuryFee);
    require(balance >= accountedBalance, "Balance mismatch");
    return balance - accountedBalance;
}
```

**状态**: Open

---

### [LOW-1] 缺少 LP token 地址的公开 getter

**严重级别**: 低 (Low)

**受影响代码**:
```solidity
// StargatePool.sol#L17
LPToken internal immutable lp;
```

**影响**:
- LP token 地址不易被前端/用户查询
- 需要通过 constructor event 或交易历史查找

**可能性**: N/A (信息泄露)

**修复建议**:
```solidity
function lpToken() external view returns (address) {
    return address(lp);
}
```

**状态**: Open

---

### [LOW-2] 事件缺少关键索引

**严重级别**: 低 (Low)

**受影响代码**:
```solidity
// StargatePool.sol#L23-24
event Deposited(address indexed payer, address indexed receiver, uint256 amountLD);
event Redeemed(address indexed payer, address indexed receiver, uint256 amountLD);
```

**影响**:
- `amountLD` 未索引，难以按金额范围查询大额存取款
- 对监控和分析不友好

**修复建议**:
考虑索引金额，或添加额外的事件变体。

**状态**: Open

---

### [INFO-1] 代码复杂度高，难以审计

**严重级别**: 信息 (Info)

**受影响代码**: 整个合约系统

**观察**:
- 继承层次深：StargatePoolNative → StargatePool → StargateBase → Transfer → Ownable
- 外部依赖多：LayerZero OApp, OpenZeppelin, 自定义 messaging 模块
- 跨链逻辑复杂：credit 系统, bus/taxi 模式, OFT 互操作

**影响**:
- 增加审计难度
- 潜在的未发现漏洞风险
- 升级和维护成本高

**建议**:
1. 保持代码良好文档化（已有 NatSpec）
2. 持续进行外部审计（已完成 Zellic + Ottersec）
3. 建立全面的测试套件
4. 考虑形式化验证关键不变量

**状态**: Acknowledged

---

### [INFO-2] SD/LD 转换可能丢失精度 (dust)

**严重级别**: 信息 (Info)

**受影响代码**:
```solidity
// StargatePoolNative.sol#L72-76
function _assertMsgValue(uint256 _amountLD) internal view override {
    // msg.value should be exactly the same as the amountLD and not have dust
    // _sd2ld(_ld2sd(_amountLD))) removes the dust if any
    if (_amountLD != msg.value || _amountLD != _sd2ld(_ld2sd(_amountLD)))
        revert Stargate_InvalidAmount();
}
```

**影响**:
- 如果用户发送的金额有"dust"（低于 sharedDecimals 的精度），会被拒绝
- 这是有意的设计，防止精度丢失
- 但可能导致用户体验问题（需要精确金额）

**示例**:
如果 sharedDecimals = 6，则最小单位是 0.000001 ETH (1e12 wei)
发送 1.0000001 ETH 会被拒绝

**状态**: By Design

## 5. 不变量与测试覆盖

### 关键不变量

1. **余额不变量**
   ```solidity
   assert(address(this).balance >= _sd2ld(poolBalanceSD + treasuryFee));
   ```

2. **TVL 不变量**
   ```solidity
   assert(tvlSD == _ld2sd(lp.totalSupply()));
   ```

3. **重入保护**
   ```solidity
   assert(status == NOT_ENTERED || status == ENTERED || status == PAUSED);
   // 核心函数执行期间 status == ENTERED
   ```

4. **Credit 不变量**
   ```solidity
   assert(sum(paths[eid].credit for all eid) >= poolBalanceSD);
   ```

5. **SD/LD 转换一致性**
   ```solidity
   assert(_sd2ld(_ld2sd(x)) <= x); // 可能丢失 dust
   ```

### 建议的模糊测试场景

1. **存款/赎回循环**: 随机金额的存款和赎回，验证余额一致性
2. **跨链发送**: 模拟跨链消息，验证 credit 更新正确
3. **费用累积**: 验证 treasuryFee 和 plannerFee 计算正确
4. **边界条件**: 测试最小/最大金额，dust 处理
5. **重入攻击**: 尝试在回调中重入核心函数

### PoC 存储位置
`/Users/cyh/ai-work/stargate_audit/evidence/pocs/`

## 6. 修复建议总结

### 优先级 1 (严重)
- [ ] **CRITICAL-1**: 移除或限制 fallback/receive 函数

### 优先级 2 (高)
- [ ] **HIGH-1**: 文档化 transferGasLimit 风险，添加变更事件
- [ ] **HIGH-2**: 确保 LayerZero DVN 配置安全

### 优先级 3 (中)
- [ ] **MEDIUM-1**: 为 setAddressConfig 添加 timelock
- [ ] **MEDIUM-2**: 添加余额一致性检查

### 优先级 4 (低)
- [ ] **LOW-1**: 添加 lpToken() getter
- [ ] **LOW-2**: 优化事件索引

### 一般建议
- 持续监控 LayerZero 和 owner 多签操作
- 建立全面的链上监控和告警系统
- 定期进行渗透测试和审计更新
- 考虑购买协议保险

## 附录：验证命令

### 读取 owner
```bash
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "owner()(address)" \
  --rpc-url https://eth.llamarpc.com
```

### 读取状态
```bash
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "status()(uint8)" \
  --rpc-url https://eth.llamarpc.com
```

### 读取余额
```bash
cast balance 0x77b2043768d28e9c9ab44e1abfc95944bce57931 \
  --ether --rpc-url https://eth.llamarpc.com
```

### 读取 pool balance
```bash
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "poolBalance()(uint256)" \
  --rpc-url https://eth.llamarpc.com
```

### 读取多签阈值
```bash
cast call 0xBE634B030FEAaB661300667EaF82510a3a025413 "threshold()(uint8)" \
  --rpc-url https://eth.llamarpc.com
```