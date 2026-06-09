# API 面清单

这份文档定义一个新的 ProjectC connector 服务至少应考虑暴露哪些 HTTP API。

原则：

- API 面服务于统一 connector 契约，而不是某条链的原生接口集合。
- 不要求每条链 100% 支持全部能力，但必须显式判断每个接口是支持、适配、模拟还是不支持。
- 如果某条链无法合理支持某个接口，必须在能力映射和最终交付中明确说明。

## 基础接口

这些接口通常应存在：

- `/ping`
- `/version`
- `/-/reload`
- `/swagger/*any`

说明：

- `/ping` 用于健康检查
- `/version` 用于服务版本确认
- `/-/reload` 用于配置热重载触发重启
- `/swagger/*any` 用于查看 API 文档

## Connector 核心接口

至少要评估并设计以下接口族：

### 1. 交易发送

- `POST /inner/chain-invoke/{networkCode}/common/tx-send`

职责：

- 接收签名后的交易或链特定提交载荷
- 返回统一的 `txCode`

### 2. 交易查询

- `POST /inner/chain-data/{networkCode}/common/tx-query`

职责：

- 查询单笔交易
- 返回统一的 `tx`
- 返回统一的 `txEvents`

### 3. 地址余额查询

- `POST /inner/chain-data/{networkCode}/common/address-balance`

职责：

- 查询地址或地址等价对象的原生资产余额

### 4. 最新高度查询

- `POST /inner/chain-data/{networkCode}/common/latest-block`

职责：

- 返回最新 block、slot、ledger 或可映射的高度信息

### 5. Token 总量查询

- `POST /inner/chain-data/{networkCode}/common/token-supply`

### 6. Token 余额查询

- `POST /inner/chain-data/{networkCode}/common/token-balance`

### 7. Token Registry

- `POST /inner/chain-data/{networkCode}/common/token-add`
- `POST /inner/chain-data/{networkCode}/common/token-delete`
- `POST /inner/chain-data/{networkCode}/common/token-get`
- `POST /inner/chain-data/{networkCode}/common/token-list`

职责：

- 维护 `tokenCode` 到链上 token identity 的映射

### 8. Tx Subscribe

- `POST /inner/chain-data-subscribe/{networkCode}/tx-subscribe`
- `POST /inner/chain-data-subscribe/{networkCode}/tx-subscribe-cancel`

### 9. Address Subscribe

- `POST /inner/chain-data-subscribe/{networkCode}/address-subscribe`
- `POST /inner/chain-data-subscribe/{networkCode}/address-subscribe-cancel`

职责：

- 从地址维度发现交易
- 从交易维度推进生命周期与 callback

## 可选接口族

根据业务和链特性评估：

### 1. 钱包或辅助上链能力

- faucet
- native charge
- signer related operations

### 2. Contract / Program Registry

- contract list
- contract config push
- contract config apply
- web3 contract info or equivalent

说明：

- 如果目标链更适合 `program registry` 或 `asset registry`，可以改名或重构，但职责要保留。

## API 设计要求

- 路径中必须保留 `networkCode` 语义。
- 请求和响应应尽量使用统一的 DTO 风格。
- 成功响应和错误响应应符合契约摘要中的通用格式。
- 任何链特定扩展都不应破坏统一字段的含义。

## 设计输出要求

在开始实现 `controller` 和 `routes` 前，至少产出：

1. 本服务要实现的 API 列表
2. 每个 API 的支持状态
3. 每个 API 的请求与响应是否沿用统一 DTO
4. 哪些 API 是链特定扩展
