# 调研模板

在设计代码前先填写这个模板。内容必须是链相关事实，不要靠猜测。

## 1. 链概览

- 目标链：
- 资料来源链接或本地参考：
- 链家族：
- 执行模型：
- 账户模型：
- finality 模型：

## 2. Transaction 模型

- 交易标识：
- 提交前是否能确定标识：
- 重提后标识是否会变化：
- nonce 或 sequence 概念：
- 手续费模型：
- simulation 或 preflight 要求：
- 成功与失败信号：

## 3. Block 与 Finality

- block 或 slot 概念：
- 可映射到 `blockNumber` 的标准高度字段：
- 时间戳来源：
- reorg 或 rollback 行为：
- finality 或确认规则：
- 是否需要 cancellation callback：

## 4. 资产与 Token 模型

- 原生 token symbol：
- 同质化 token 标准：
- token identity 原语：
- decimals 来源：
- total supply 查询路径：
- balance 查询路径：
- token 元数据风险：

## 5. Contract 或 Program 模型

- `contract`、`program`、`script` 或 account 抽象：
- ABI、IDL、metadata 或 decoder 来源：
- deploy 或 registration 模型：
- 该链上与 `contract registry` 对应的能力：

## 6. Event 与 Subscription 模型

- 原始事件来源：
- address-level subscription 可行性：
- transaction-level subscription 可行性：
- 过滤粒度：
- 事件解码来源：
- 已知索引缺口或数据延迟问题：

## 7. Connector 字段映射

每个字段都要显式映射：

- `tx.code`:
- `tx.networkCode`:
- `tx.blockNumber`:
- `tx.timestamp`:
- `tx.status`:
- `tx.from`:
- `tx.to`:
- `tx.amount`:
- `tx.fee`:
- `txEvents.code`:
- `txEvents.timestamp`:
- `txEvents.type`:
- `txEvents.data`:

## 8. 风险与不支持项

- 与 `references/connector-contract.md` 的硬冲突：
- 需要通过模拟实现的能力：
- 应标记为 `unsupported` 的能力：
- 运行风险：
- 可测试性风险：

## 9. 建议结论

- 是否建议继续：
- 最小可交付范围：
- 后续扩展范围：
