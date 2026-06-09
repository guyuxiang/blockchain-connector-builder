# Connector 契约摘要

这份文档就是本 skill 的产品契约来源。后续实现、测试和交付都应以此为准。

## 产品定位

connector 角色是：

- chain adapter layer
- unified API layer
- event-driven hub

它的职责是对上层应用屏蔽链差异，但不能对实现者掩盖真实的产品边界和能力限制。

## Connector 功能

connector 至少提供这几类能力：

| 能力 | 说明 |
| --- | --- |
| 交易发送 | 封装不同链的 tx 格式 |
| 链上查询 | 提供统一查询接口 |
| 事件监听 | 订阅合约、程序或地址相关事件 |
| 多链抽象 | 屏蔽 RPC、ABI、IDL、encoding 等差异 |

## Connector 模块划分

一个完整 connector 至少包含三个关键模块：

### 1. 链读写模块

- 作为链驱动层
- 把应用层请求转换为具体链节点调用
- 封装不同链的 RPC 或 SDK

### 2. 合约或程序信息维护模块

- 维护当前网络内部署的 contract、program、mint 或其他链上对象信息
- 维护地址、ABI、IDL 或其他解码元数据
- 当新增链上对象配置时，自动驱动订阅模块登记对应订阅

### 3. 链数据订阅模块

- 对外提供 `address-subscribe` 和 `tx-subscribe`
- 地址订阅负责发现关联交易
- 交易订阅负责推进交易生命周期状态并回调业务事件

## 不可破坏的 API 语义

除非用户明确要求修改契约，否则以下语义必须保持稳定。

- `networkCode` 是配置中的网络唯一标识。
- `tokenCode` 是业务侧 token 标识，connector 负责维护 `tokenCode` 到链上 token identity 的映射。
- 请求与响应里的金额字段必须按 token decimals 转换为人类可读值。
- `tx` 是归一化后的交易视图。
- `txEvents` 是该交易对应的归一化业务事件列表。

### `networkCode`

- 是网络唯一标识
- 由配置手动定义
- 示例：`solana`、`tron`、`xrpl`

### `tokenCode`

- 一般为业务侧 token symbol，例如 `USDC`、`USDT`、`GLUSD`
- connector 内部维护 `tokenCode` 与链上 token 身份之间的关系
- 例如 EVM 上可能映射到 token 的 `contract address`
- 例如 Solana 上可能映射到 `mint account`

### 金额字段

- 请求与响应里的金额相关字段都应返回人类可读值
- 对外表现为浮点数语义的字符串
- 必须按 token decimals 进行转换

## 归一化 `tx` 字段

每个新链实现都必须对这些字段给出明确映射：

- `code`
- `networkCode`
- `blockNumber`
- `timestamp`
- `status`
- `from`
- `to`
- `amount`
- `fee`

如果某个字段没有直接等价物，要写清楚 fallback 策略，或者解释为什么必须调整契约。

## 归一化 `txEvents`

每个输出的事件都必须具备：

- `code`
- `networkCode`
- `blockNumber`
- `timestamp`
- `type`
- `data`

只回调 ProjectC 关心的业务事件。无关的链原始事件应当忽略。

## `tx` 结构约束

```json
{
  "code": "",
  "networkCode": "polygon",
  "blockNumber": 5,
  "timestamp": 1745721784175,
  "status": "SUCCESS",
  "from": "",
  "to": "",
  "amount": "",
  "fee": ""
}
```

约束说明：

- `code`：交易在指定网络内的唯一标识
- `networkCode + code`：可在多链架构中全局唯一确定一笔交易
- `blockNumber`：整型区块高度或等价高度概念
- `timestamp`：Unix 毫秒级时间戳
- `status`：至少支持 `SUCCESS` / `FAILED`
- `from`：原生转账付款方或链上提交者地址
- `to`：原生转账收款方或被调用的链上对象地址
- `amount`：原生代币转账金额
- `fee`：交易手续费

## `txEvents` 结构约束

```json
{
  "code": "",
  "networkCode": "polygon",
  "blockNumber": 5,
  "timestamp": 1745721784175,
  "type": "xxx",
  "data": "xxx"
}
```

约束说明：

- `networkCode + code`：可在多链架构中全局唯一确定一个事件
- `type`：必须映射到受支持的业务事件类型
- `data`：必须是与 `type` 对应的业务数据

## 业务事件类型

当前约定的业务事件类型：

- `RT_MINT`
- `RT_BURN`
- `RT_TRANSFER`
- `RT_ENCASH`
- `USER_PERMISSION_SET`

不要因为目标链暴露了一个原始事件就自创业务事件类型。先判断它是否能映射到已有的 ProjectC 业务事件。

### `RT_MINT`

```json
{
  "bid": "",
  "tokenCode": "",
  "recipient": "",
  "amount": 1.0
}
```

### `RT_BURN`

```json
{
  "bid": "",
  "tokenCode": "",
  "owner": "",
  "amount": 1.0
}
```

### `RT_TRANSFER`

```json
{
  "tokenCode": "",
  "from": "",
  "to": "",
  "amount": 1.0
}
```

### `RT_ENCASH`

```json
{
  "bid": "",
  "tokenCode": "",
  "encasher": "",
  "amount": "",
  "encashStatus": "",
  "extension": ""
}
```

### `USER_PERMISSION_SET`

```json
{
  "bid": "",
  "tokenCode": "",
  "issuer": "",
  "user": "",
  "permission": 9999999
}
```

## 订阅语义

回调模型是 tx-centric 的。

- `tx-subscribe`：跟踪一笔交易，直到达到终态或订阅结束
- `address-subscribe`：从 address-like 输入发现关联交易，再推进该交易生命周期的 callback

“address” 的实际含义可以随链变化：

- EVM：通常是配合 `eth_getLogs` 使用的 `contract address`
- 类 Solana 链：通常是 `programId` 或 account set
- 类 XRPL 链：可能需要扫描并筛选每一笔交易

这种差异是允许的，但不允许悄悄改变 callback 的语义。

补充约束：

- `address-subscribe` 的入参字段名固定为地址语义
- 在 EVM 上通常传 contract address
- 在 Solana 类链上通常传 `programId`
- 模块应先通过地址订阅发现关联交易，再统一下沉到交易维度推进状态
- `tx-subscribe` 应接收交易标识，并持续回调该交易生命周期状态

## 回调与主链一致性

- 回调消息以交易维度为主
- 回调中包含交易生命周期状态以及该交易内的业务事件
- 当链分叉或回滚导致已回调数据失效时，应发送交易撤销或更正回调
- connector 需要维护已同步并已回调的数据，并通过确认或复查机制保证与主链一致

## URL 与通用响应规范

URL 约定：

- 格式：`/inner/xxx/networkCode/xxx`
- `networkCode` 为区块链网络名，例如 `solana`、`tron`、`xrpl`

通用成功响应：

```json
{
  "code": "200",
  "message": "ok",
  "data": {}
}
```

通用错误响应：

```json
{
  "code": "400",
  "message": "错误信息"
}
```

或：

```json
{
  "code": "500",
  "message": "服务器内部错误"
}
```

## RabbitMQ 使用规范

RabbitMQ 是 connector 服务的必选运行组件之一。

它的职责不是替代数据库状态，而是和持久化状态一起支撑异步处理与可靠投递。

## RabbitMQ 的最小职责

至少要覆盖以下一种或多种异步场景：

- callback 投递
- 重试或延迟重投
- rollback 或 correction 消息传播
- 将发现流程与 callback 发布解耦

## 设计原则

- 数据库负责持久化事实状态。
- RabbitMQ 负责异步传递工作和投递事件。
- 不要只依赖 MQ 内消息存在与否来判断业务状态。
- 任何需要重试、复查、取消、更正的关键行为，都应有数据库依据。

## 推荐的消息分类

不强制固定 exchange 或 queue 命名，但至少要区分这些语义：

- tx callback 消息
- rollback 或 correction 消息
- retry 或 delayed delivery 消息

如果服务实现里还需要内部扫描、补偿或分发消息，也可以继续拆分。

## RabbitMQ 与 callback 的关系

- 当 `tx-subscribe` 形成规范化 payload 后，应有明确的 MQ 发布动作或等价异步交付动作。
- 当投递失败时，应能通过 MQ 或调度机制触发重试。
- 当确认复查后发现 payload 改变时，应能发出更正消息。
- 当链上结果失效时，应能发出取消或回滚消息。

## RabbitMQ 与表结构的关系

MQ 使用规范必须与持久化设计配套：

- callback record 要能记录是否已发布、已投递、需重试、已更正或已取消
- 不应把 MQ 当成唯一消息历史来源
- 当消费者重启、消息重复或投递失败时，服务仍应保持幂等

## 实现输出要求

在开始接入 RabbitMQ 前，至少说明：

1. 哪几类消息会进入 MQ
2. 每类消息的生产时机
3. 每类消息的消费结果如何落库
4. 失败重试和延迟重投策略
5. 更正或回滚消息如何触发

## 回滚与确认规则

如果链可能发生 reorg、回滚，或者后续改变交易解释结果：

- 持久化已投递 payload
- 在确认数或 finality 阈值满足后复查
- 当已投递数据失效时，发出取消或替换 callback

如果链具备确定性 finality，可以简化实现，但仍然要显式定义确认规则。
