# 交付检查清单

结束任务前用这份清单检查。

## 1. 调研输出

- 写清目标链的 transaction、finality 和 event 模型。
- 写清节点访问方式：RPC、REST、websocket、SDK、是否依赖索引服务。
- 写清签名和 sequence 模型。
- 写清 token 标准和 decimals 来源。

## 2. 能力映射

每项 connector 能力都要标成：

- `native`
- `adapted`
- `emulated`
- `unsupported`

至少覆盖：

- `tx-send`
- `tx-query`
- `address-balance`
- `latest-block`
- `token-supply`
- `token-balance`
- `tx-subscribe`
- `address-subscribe`
- rollback or cancellation callback
- token registry
- contract registry

## 3. Gap 分析

- 解释当前哪些 EVM 假设在新链上不成立。
- 解释 `ChainTx` 字段如何映射。
- 解释 `ChainEvent` 字段如何映射。
- 解释 recheck 或 rollback 如何工作。
- 解释新链上的 “address” 是否还是同样的含义。

## 4. 架构

- 保持 `controller`、`service`、`store`、`models`、`config` 分层清晰。
- 尽可能把链特定代码隔离在接口之后。
- 解释任何 schema 变更以及为什么有必要。
- 解释任何路由变化，以及它如何对齐 `references/connector-contract.md`。

## 5. 代码

- 确保 connector 能编译通过。
- 确保链特定逻辑不是无理由地散落在不相关文件里。
- 确保 decimals 转换和事件归一化是显式的。
- 确保 `contract` 或 `program` 配置变更会登记正确的订阅。
- 确保后台 refresh 路径整体是连贯的。

## 6. 测试

增加或更新这些测试：

- normalization of tx query output
- event decoding and business event mapping
- balance or token amount conversion
- subscription discovery
- callback 的 retry 或 recheck 逻辑
- rollback or finality edge cases

如果没法做 live integration test，要说明原因，并用 `mocks` 或 `fixtures` 覆盖对应逻辑。

## 7. 最终汇报

- 总结已经实现了什么。
- 总结哪些能力是有意不支持的。
- 总结运行风险和后续工作。
- 指出任何 `references/connector-contract.md` 与真实链语义仍然存在张力的地方。
