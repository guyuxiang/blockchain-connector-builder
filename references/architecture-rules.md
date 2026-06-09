# 架构与实现规则

在完成调研和能力映射之后、开始正式编码之前阅读这份文档。

## 分层规则

除非有明确理由，否则保持以下分层：

- `controller`
  - 负责 HTTP 请求绑定、参数校验、响应格式化
  - 不承载复杂业务决策
- `service`
  - 负责链交互、事件解码、状态推进、订阅推进、回调投递
- `store`
  - 负责持久化模型和迁移
- `models`
  - 负责请求、响应、领域 DTO
- `config`
  - 负责网络、节点、回调、钱包、RabbitMQ 等配置

## 设计决策规则

- 只有在产品契约不变、差异仅发生在链侧实现时，才复用现有 DTO。
- 当链传输方式、事件模型或签名模型与 EVM 差异明显时，应引入链专属 `client` 或 `service`。
- 当现有表结构无法正确表达语义或会丢失关键状态时，必须演进 schema。
- 只有在目标链无法以可接受正确性支持更宽语义时，才允许缩窄 `address-subscribe` 的含义，并且必须显式说明。
- 优先做增量式抽象，让共享契约稳定、链实现可替换，而不是围绕单条链重写整套结构。

## 运行时约束

实现应兼容以下运行模型：

- MySQL 持久化状态
- RabbitMQ 异步投递链路
- 单进程后台定时刷新循环
- 已持久化的订阅与 callback 状态

如果目标链需要 websocket streaming、indexer 或额外消费模型，也要把它纳入这套可靠性框架，而不是绕开持久化和复查。

## 代码落点检查表

开始编码前，先明确会改到哪些区域：

- routes
- controllers
- models
- chain read or write services
- registry services
- subscription services
- callback delivery services
- store models and migration
- config
- docs

## 编码顺序建议

除非目标链要求不同顺序，否则按以下顺序推进：

1. 调整或定义请求、响应 `models`
2. 补充 `config`
3. 实现链读写 `client` 或 `service`
4. 实现事件解码与业务事件映射
5. 实现 token registry / contract registry
6. 实现 subscription refresh、rollback / recheck 逻辑
7. 接入 RabbitMQ 异步投递
8. 接入 `controller` 和 `routes`
9. 在行为稳定后更新 Swagger

## 实现边界

- 金额返回值必须按 token decimals 转成人类可读字符串。
- `networkCode` 必须与配置、路由和 payload 保持一致。
- 只有在映射逻辑充分成立时，才输出 ProjectC 业务事件。
- 忽略无关原始链事件，不要直接泄漏到底层统一 API。
- 回调模型必须保持 tx-centric。
- 交易回调、重试、取消、更正应具备持久化依据。
- 当链可能回滚、重排或晚到补数时，必须保留确认或复查逻辑。
