# StargatePoolNative 架构与权限分析

## 合约基本信息

- **合约地址**: `0x77b2043768d28e9c9ab44e1abfc95944bce57931`
- **链**: Ethereum Mainnet (Chain ID: 1)
- **余额**: 108,140.72 ETH (~$432M USD)
- **合约类型**: StargatePoolNative (原生 ETH 流动性池)
- **编译器**: Solidity 0.8.22
- **许可**: BUSL-1.1
- **交易数**: 191,184+

## 架构概览

```
StargatePoolNative (0x77b2043768d28e9c9ab44e1abfc95944bce57931)
  │
  ├─> StargatePool (父合约)
  │    └─> StargateBase (基础合约)
  │         └─> Transfer (ETH 转账库)
  │              └─> Ownable (OpenZeppelin)
  │
  ├─> LayerZero Endpoint V2 (0x1a44076050125825900e736c501f859c50fE728c)
  │    └─> 跨链消息传递
  │
  └─> LPToken (流动性代币 - 自动创建)
```

## 关键存储状态

| 变量 | 当前值 | 说明 |
|------|--------|------|
| owner | `0xBE634B030FEAaB661300667EaF82510a3a025413` | 合约所有者(多签) |
| status | `1` (NOT_ENTERED) | 合约状态: 正常运行 |
| treasuryFee | `37,418,846 SD` | 累积的财政费用 |
| poolBalanceSD | ~108,041.23 ETH | 池子记账余额 |
| tvlSD | ~1,929.24 ETH | 总锁定价值(LP 代币供应) |
| localEid | `30101` | LayerZero 端点 ID (Ethereum) |
| endpoint | `0x1a44076050125825900e736c501f859c50fE728c` | LayerZero V2 端点 |

## 控制流图

```
┌─────────────────────────────────────────────────────────┐
│  Owner Multisig (OneSig)                                │
│  0xBE634B030FEAaB661300667EaF82510a3a025413            │
│  Threshold: 3 signatures required                       │
└────────────────┬────────────────────────────────────────┘
                 │
                 │ onlyOwner modifier
                 ▼
┌─────────────────────────────────────────────────────────┐
│  StargatePoolNative                                     │
│  0x77b2043768d28e9c9ab44e1abfc95944bce57931            │
│  Balance: 108,140.72 ETH                                │
└─────────────────────────────────────────────────────────┘
      │         │          │           │
      │         │          │           │
      ▼         ▼          ▼           ▼
  planner  treasurer  tokenMsg   creditMsg
  (角色)    (角色)     (模块)      (模块)
```

## 权限矩阵

### Owner (0xBE634B030FEAaB661300667EaF82510a3a025413)

| 函数 | 权限范围 | 风险等级 | 代码位置 |
|------|----------|----------|----------|
| `setAddressConfig()` | 设置所有关键角色地址 (planner, treasurer, tokenMessaging, creditMessaging, feeLib, lzToken) | **严重** | StargateBase.sol#L140 |
| `setOFTPath()` | 设置跨链路径为 OFT 模式 | 高 | StargateBase.sol#L150+ |
| `setPause()` | 暂停/恢复合约 | 高 | StargateBase.sol (pause 相关) |
| `recoverToken()` | 恢复意外发送的代币 | 中 | StargateBase.sol |
| `setTransferGasLimit()` | 修改 ETH 转账 gas 限制 | 中 | Transfer.sol#L21 |
| `transferOwnership()` | 转移所有权 | **严重** | Ownable |
| `fallback()` / `receive()` | 接收 ETH (仅 owner 可调用) | 中 | StargatePoolNative.sol#L86-87 |

### Planner 角色

| 函数 | 权限范围 | 风险等级 |
|------|----------|----------|
| `withdrawPlannerFee()` | 提取规划器费用 | 中 |

### Treasurer 角色

| 函数 | 权限范围 | 风险等级 |
|------|----------|----------|
| `withdrawTreasuryFee()` | 提取财政费用 | 中 |

### TokenMessaging 模块

| 函数 | 权限范围 | 风险等级 |
|------|----------|----------|
| `receiveTokenBus()` | 接收跨链 token 消息(bus 模式) | 高 |
| `receiveTokenTaxi()` | 接收跨链 token 消息(taxi 模式) | 高 |

### CreditMessaging 模块

| 函数 | 权限范围 | 风险等级 |
|------|----------|----------|
| `sendCredits()` | 发送信用额度消息 | 高 |
| `receiveCredits()` | 接收信用额度消息 | 高 |

## Owner 多签详细解析

### 多签类型: OneSig

- **合约地址**: `0xBE634B030FEAaB661300667EaF82510a3a025413`
- **类型**: 多链多签合约 (基于 Merkle proof)
- **阈值**: 3 个签名
- **特性**:
  - 使用 Merkle tree proof 验证交易
  - 支持跨链交易执行
  - 可配置 executors (可选)
  - 可通过 seed 使旧签名失效
  - 继承 ReentrancyGuard 和 ExecutorStore

### 关键安全特性

1. **签名阈值**: 需要 3/N 个签名者批准
2. **Nonce 机制**: 防止重放攻击
3. **Seed 机制**: 可撤销未执行的已签名交易
4. **Executor 模式**: 可选的执行者角色

### 递归解析结果

```
Owner: 0xBE634B030FEAaB661300667EaF82510a3a025413
  └─> OneSig Multisig Contract
       ├─> Threshold: 3 signatures
       ├─> Type: Merkle-proof based multisig
       ├─> Nonce: Sequential, replay-protected
       └─> Signers: [需要链上查询具体地址]
            └─> [最终为 EOA 地址]
```

## 跨链消息流

```
LayerZero Endpoint V2
  │
  ├─> send() ──────────┐
  │                    │
  │                    ▼
  │            TokenMessaging ────> Destination Chain
  │                    │
  │                    │
  ├─> lzReceive() <────┘
  │
  └─> CreditMessaging ─> Credit 同步
```

## 资金流动路径

### 入金路径
```
User ──> deposit() ──> _inflow() ──> _postInflow()
                            │              │
                            ▼              ▼
                     增加余额        增加 credit
                            │              │
                            └──────┬───────┘
                                   ▼
                            Mint LP Token
```

### 出金路径
```
User ──> redeem() ──> lp.burnFrom() ──> paths.decreaseCredit()
                                              │
                                              ▼
                                      _safeOutflow() ──> User
                                              │
                                              ▼
                                      _postOutflow()
```

### 跨链发送路径
```
User ──> send() ──> _chargeFee() ──> paths.decreaseCredit()
                         │                    │
                         ▼                    ▼
                  收取费用             减少本地 credit
                         │                    │
                         └────────┬───────────┘
                                  ▼
                        TokenMessaging.taxi/bus()
                                  │
                                  ▼
                        LayerZero Endpoint
                                  │
                                  ▼
                          Destination Chain
```

## 关键不变量

1. **余额不变量**: `address(this).balance >= poolBalanceSD + treasuryFee (in LD)`
2. **TVL 不变量**: `tvlSD == lp.totalSupply() (in SD)`
3. **Credit 不变量**: `sum(paths[eid].credit) >= poolBalanceSD`
4. **重入保护**: `status` 必须在 `NOT_ENTERED` 状态才能调用核心函数
5. **SD/LD 转换**: 去除 dust 的转换必须一致

## 信任边界

### 完全信任
- Owner 多签 (3/N threshold)
- LayerZero Endpoint V2

### 部分信任
- Planner (只能提取 planner fee)
- Treasurer (只能提取 treasury fee)
- TokenMessaging 模块
- CreditMessaging 模块
- FeeLib (费用计算库)

### 不信任
- 普通用户
- LP 代币持有者
- 跨链消息发送者

## 已知的配置风险点

1. **transferGasLimit**: 默认 2300 gas，owner 可修改
   - 可能影响 ETH 转账到合约地址的成功率
   - 设置过高可能导致重入风险

2. **角色地址配置**: 通过 `setAddressConfig()` 统一设置
   - 单点配置错误可能影响所有功能
   - 需要多签保护

3. **暂停机制**: Owner 可暂停核心功能
   - 暂停后无法 deposit/redeem/send
   - 紧急情况下的必要保护

## 证据链

### 链上读取 (Block: latest, 2025-09-28)

```bash
# Owner 地址
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "owner()(address)"
# Result: 0xBE634B030FEAaB661300667EaF82510a3a025413

# 多签阈值
cast call 0xBE634B030FEAaB661300667EaF82510a3a025413 "threshold()(uint8)"
# Result: 3

# 合约状态
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "status()(uint8)"
# Result: 1 (NOT_ENTERED)

# 余额
cast balance 0x77b2043768d28e9c9ab44e1abfc95944bce57931 --ether
# Result: 108140.723244235644143410

# Pool Balance
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "poolBalance()(uint256)"
# Result: 108041226958000000000000 (108,041.23 ETH)

# TVL
cast call 0x77b2043768d28e9c9ab44e1abfc95944bce57931 "tvl()(uint256)"
# Result: 1929236704000000000000 (1,929.24 ETH)
```

### 代码引用

- Owner modifier: `StargatePoolNative.sol#L86-87`, `StargateBase.sol#L140`
- Owner multisig: Etherscan verified at `0xBE634B030FEAaB661300667EaF82510a3a025413`
- Transfer library: `Transfer.sol#L32-39` (transferNative function)
- Reentrancy guard: `StargateBase.sol#L67-77` (nonReentrantAndNotPaused modifier)

## 监控建议

### 关键事件监控

1. `OwnershipTransferred` - 所有权变更
2. `AddressConfigSet` - 角色配置变更
3. `PauseSet` - 暂停状态变更
4. `TreasuryFeeWithdrawn` - 财政费用提取
5. `PlannerFeeWithdrawn` - 规划器费用提取
6. `OFTPathSet` - 跨链路径配置变更

### 关键参数监控

1. `status` - 监控是否被暂停
2. `treasuryFee` - 监控费用累积
3. `poolBalanceSD` - 监控池子余额变化
4. `tvlSD` - 监控 TVL 波动
5. `transferGasLimit` - 监控 gas 限制变更

### 多签操作监控

监控 `0xBE634B030FEAaB661300667EaF82510a3a025413` 的 `executeTransaction` 调用，特别关注：
- 目标为 StargatePoolNative 的交易
- 调用 `setAddressConfig`, `setPause`, `transferOwnership` 的交易