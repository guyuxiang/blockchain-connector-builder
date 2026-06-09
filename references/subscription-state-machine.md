# 订阅与推进状态机

这份文档定义订阅和 callback 推进的最小语义，不强制每条链采用同一套状态名或推进算法。

原则：

- 订阅推进必须服务于 tx-centric callback 契约。
- 状态机可以按链特性调整。
- 区块、slot、ledger、cursor、checkpoint 都可以作为推进位置。
- 关键不是状态名完全一致，而是生命周期语义完整。

## 需要覆盖的三类流程

1. `address-subscribe`
2. `tx-subscribe`
3. callback 的 delivery / retry / recheck / cancel-or-correct

## 1. Address Subscribe

最小语义：

- 接收一个 address-like 输入
- 从某个起始位置开始扫描
- 发现关联交易
- 将关联交易下沉到 `tx-subscribe`
- 记录扫描进度

推荐状态类别：

- `active`
- `paused`
- `completed`
- `cancelled`
- `failed`

说明：

- 不要求所有链都使用这些状态名
- 但必须能表达“正在推进、已暂停、已完成、已取消、异常待处理”

推进时至少要解决：

- 从哪里开始扫
- 一次扫多大范围
- 扫完后如何更新 checkpoint
- 发现重复交易如何去重
- 开放式订阅如何持续推进
- 有终点的订阅如何结束

## 2. Tx Subscribe

最小语义：

- 跟踪一笔交易从发现到终态
- 查询链上状态或等待异步结果
- 生成规范化 tx 和 txEvents
- 推动 callback

推荐状态类别：

- `waiting`
- `discovered`
- `onchain`
- `delivered`
- `confirmed`
- `cancelled`
- `failed`

说明：

- 有些链可能没有 “pending -> onchain” 的清晰分界
- 有些链可能在第一次观察到时就接近 final
- 状态可精简或扩展，但要保留生命周期表达能力

## 3. Callback Record

最小语义：

- 保存已投递或待投递 payload
- 记录是否需要重试
- 记录是否需要确认后复查
- 当链上数据失效时，支持取消或更正

推荐状态类别：

- `pending`
- `delivered`
- `retrying`
- `checked`
- `corrected`
- `cancelled`
- `failed`

## 典型推进流程

一个宽松但常见的推进顺序如下：

1. `address-subscribe` 扫描到新交易
2. 创建或激活对应 `tx-subscribe`
3. `tx-subscribe` 查询链上结果并归一化
4. 生成 callback payload
5. 投递到 RabbitMQ 或下游 callback 流程
6. 记录投递结果
7. 达到确认条件后复查
8. 若 payload 改变则更正或重放
9. 若交易失效则取消
10. 若结果稳定则结束

不是每条链都必须按这个顺序逐步命名，但语义应可映射到这条链路。

## 链差异适配点

在设计推进模型时，明确这些差异：

- 最小推进单位是 block、slot、ledger 还是 cursor
- finality 是概率性的还是确定性的
- 事件数据是否会晚到
- 同一交易是否可能多次补充信息
- 地址订阅是否能直接过滤，还是要先扫大范围数据再筛选
- 交易是否可能在不同阶段拥有不同标识

## 宽松设计要求

- 允许不同链使用不同的 checkpoint 字段。
- 允许不同链定义不同的状态名称。
- 允许将某些推进步骤合并，只要不丢失幂等、重试、复查能力。
- 允许在高 finality 链上简化确认逻辑。
- 允许在高吞吐链上增加分片扫描、批量推进或并行 worker。

## 不能缺失的能力

- 幂等地发现和处理交易
- 持久化扫描进度
- 持久化 callback payload 和投递状态
- 可重试
- 可复查
- 在需要时可取消或更正已回调结果

## 设计输出要求

在实现订阅模块前，至少产出：

1. address 维度推进图
2. tx 维度推进图
3. callback 推进图
4. 每种推进所依赖的 checkpoint / cursor 定义
5. 每种推进的终止条件
6. 每种推进的异常与补偿策略
