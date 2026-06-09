# 测试策略

用这份文档让测试范围与 connector 风险对齐，而不是只停留在能编译通过。

## 测试层次

这个 skill 产出的服务，必须同时具备：

- 单元测试
- 集成测试

两类测试缺一不可。单元测试负责验证归一化、映射、状态推进等局部逻辑；集成测试负责验证模块之间、基础设施之间和服务对外行为之间的真实联动。

推荐组合如下：

- 纯归一化单元测试
- 基于 mock 链响应的 `service` 测试
- 基于数据库状态流转的持久化测试
- callback 工作流测试
- 基于可控节点、fixture、mock server 或容器依赖的集成测试

核心逻辑优先使用低波动、确定性的测试。集成测试也应尽量运行在可控环境里，而不是依赖公网节点。

## 单元测试要求

单元测试必须覆盖：

- DTO 和字段归一化
- event 到业务事件的映射
- token / amount 精度转换
- 单个 `service` 的核心决策逻辑
- 订阅状态推进中的纯逻辑部分
- callback payload 构造与 `hash` 或幂等判断

## 集成测试要求

集成测试必须覆盖至少以下一类完整链路，且建议覆盖多类：

- HTTP API -> `controller` -> `service` -> `store`
- `service` -> MySQL
- `service` -> RabbitMQ
- subscription refresh -> callback record -> delivery flow
- token / contract registry -> subscription registration
- on-chain write record -> tx tracking -> callback update

如果目标链暂时没有可运行的本地节点，也必须提供可控的集成测试替代方案，例如：

- 本地 mock RPC server
- 固定 fixture 数据驱动的 fake node
- Docker 中启动的依赖服务
- 可重放的链响应录制

不能因为链节点难以本地部署，就完全跳过集成测试。

## 最低测试覆盖要求

## 1. Transaction 归一化

验证：

- chain transaction maps correctly into `ChainTx`
- `status` 对 `success`、`failure`、`pending` 的映射正确
- `amount` 和 `fee` 的格式化正确
- 缺失的链原生字段被有意识地处理

## 2. Event 归一化

验证：

- raw chain event decodes successfully
- 只输出受支持的 ProjectC 业务事件类型
- 无关的原始事件会被忽略
- `data` payload 结构稳定

## 3. Token 与金额处理

验证：

- decimals 应用正确
- 能按业务 `tokenCode` 查询 token registry
- 能按 address、mint 或 asset 查询 token identity

## 4. Subscription 发现流程

验证：

- `address-subscribe` discovers the right tx set
- `tx-subscribe` progresses through expected states
- 重复发现不会造成不一致的 callback 行为

## 5. Callback 可靠性

验证：

- callback payload 结构符合 connector 预期
- 投递失败时能触发 retry
- confirmation 或 finality 的复查逻辑有效
- payload 变化时会触发 replay 或 correction
- 当链模型要求时，失效交易会触发 cancellation

## 6. 写链状态机

如果 connector 支持写链流程，验证：

- initial record creation
- submit success path
- 如果链上存在等价 sequence 冲突，能覆盖 retry 或 resign 路径
- terminal success and failure transitions

## 7. HTTP 与基础设施集成

验证：

- HTTP 路由、参数绑定、响应格式是否符合契约
- MySQL 持久化后的查询与状态推进是否一致
- RabbitMQ 消息发布、消费、重试或延迟投递逻辑是否正确
- callback 记录与消息投递结果是否一致

## 集成测试环境建议

优先使用以下方式构建集成测试环境：

- `httptest` 或等价方式启动本地 HTTP 服务
- 测试数据库或容器化 MySQL
- 测试用 RabbitMQ 实例或容器
- 本地 mock RPC server 或 fixture replay

目标是让集成测试在开发机和 CI 中都可以重复执行。

## Fixture 指南

优先：

- RPC 响应的 JSON fixtures
- 已解码事件的 fixtures
- 表驱动归一化测试
- 接口后的显式 fake client

避免：

- 依赖公网节点的测试
- 在可以直接断言状态流转时，仍依赖真实时钟的测试
- 只验证进程启动、但不验证真实链路的测试

## 最终测试汇报

结束任务前要汇报：

- 新增或修改了哪些测试文件
- 覆盖了哪些场景
- 新增了哪些单元测试
- 新增了哪些集成测试
- 还有哪些未覆盖，以及原因
