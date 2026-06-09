# 能力矩阵

在完成调研、开始架构设计之前填写这张矩阵。

状态只能取以下四种之一：

- `native`
- `adapted`
- `emulated`
- `unsupported`

每一行的每一列都必须填完整。

| 能力 | 状态 | 链原语或数据来源 | 归一化规则 | 主要代码区域 | 风险 / 备注 |
| --- | --- | --- | --- | --- | --- |
| `tx-send` |  |  |  |  |  |
| `tx-query` |  |  |  |  |  |
| `address-balance` |  |  |  |  |  |
| `latest-block` |  |  |  |  |  |
| `token-supply` |  |  |  |  |  |
| `token-balance` |  |  |  |  |  |
| token registry |  |  |  |  |  |
| contract registry |  |  |  |  |  |
| `tx-subscribe` |  |  |  |  |  |
| `address-subscribe` |  |  |  |  |  |
| callback retry |  |  |  |  |  |
| rollback or cancellation callback |  |  |  |  |  |
| wallet or faucet flow |  |  |  |  |  |

## 决策规则

如果超过两个核心能力被标记为 `unsupported`，就先暂停实现，解释为什么这个链上的 connector 可能无法在不调整 ProjectC 契约的前提下成立。

核心能力包括：

- `tx-send`
- `tx-query`
- `address-balance`
- `tx-subscribe`
- `address-subscribe`

## 架构收束

填完表后，再总结：

- 哪些部分可以复用 EVM 时代已有抽象
- 哪些部分必须变成链特定实现
- 哪些部分需要 schema 变更
- 哪些用户可见行为会发生变化
