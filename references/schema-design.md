# 表结构设计指南

这份文档定义 connector 服务应覆盖的持久化职责和建议字段族，但不强制每条链使用完全一致的表定义。

原则：

- 表结构要服务于契约和可靠性，不要机械复制某条链的实现。
- 不同链在 transaction、finality、event、address 语义上不同，表定义可以按链特性调整。
- 只要关键职责不丢，字段名、拆表方式、索引方式都可以变化。

## 最小持久化职责

一个可用的 connector 通常至少要能持久化这些信息：

1. 链上对象注册信息
2. token 映射信息
3. 交易订阅状态
4. 地址订阅状态
5. callback 投递记录
6. 写链请求或 on-chain record
7. 必要时的 signer 或 sequence 跟踪

不是每条链都必须把这些职责拆成七张表，但这些职责通常都要有落点。

## 推荐的数据实体

## 1. Contract / Program Registry

职责：

- 存储 `contract`、`program`、`mint` 或其他链上对象的业务标识与链上标识
- 保存 ABI、IDL、decoder config 或其他解码元数据
- 记录配置何时生效

建议字段族：

- 主键或业务唯一键
- `networkCode`
- 对象业务编码，如 `contractCode`
- 链上标识，如 address、programId、mint
- interface definition 或 decoder metadata
- 起始高度、起始 slot 或起始 ledger
- 创建和更新时间

## 2. Token Registry

职责：

- 存储 `tokenCode` 与链上 token 身份的映射
- 提供 decimals、symbol、显示信息等必要元数据

建议字段族：

- 主键或业务唯一键
- `networkCode`
- `tokenCode`
- 链上 token identity，如 `contract address`、`mint`、`asset id`
- `decimals`
- 可选 symbol、name、status
- 创建和更新时间

## 3. Tx Subscription

职责：

- 跟踪单笔交易的订阅生命周期
- 记录该交易当前是否已发现、已回调、已终结

建议字段族：

- 主键或业务唯一键
- `networkCode`
- `txCode`
- 状态字段
- 订阅范围终点，如 `endTimestamp` 或其他链相关截止条件
- 可选确认要求，如 confirm count、finality level
- 创建和更新时间

## 4. Address Subscription

职责：

- 跟踪地址、programId、account set 或其他地址语义对象的订阅
- 支撑从地址维度发现关联交易

建议字段族：

- 主键或业务唯一键
- `networkCode`
- address-like identity
- 起始扫描位置
- 结束扫描位置或开放式结束标记
- 下一次扫描位置
- 状态字段
- 创建和更新时间

说明：

- 起始、结束、下一次扫描位置不一定是区块高度，也可以是 slot、ledger index、cursor、sequence。
- 字段名可按链模型调整，但必须能表达“从哪里扫到哪里、下一次从哪里继续”。

## 5. Callback Record

职责：

- 持久化 callback payload
- 跟踪投递、重试、确认复查、取消或更正

建议字段族：

- 主键或业务唯一键
- `networkCode`
- 关联 `txCode`
- payload
- payload hash 或等价校验字段
- 投递状态
- 复查状态
- 重试次数
- 下一次重试时间
- 最后错误信息
- 创建和更新时间

## 6. On-Chain Record

职责：

- 跟踪写链请求及其生命周期
- 支撑提交、失败、重试、重签或重发

建议字段族：

- 主键或业务唯一键
- 业务幂等键
- `networkCode`
- on-chain type
- 状态字段
- 原始请求数据
- 响应数据
- 关联 `txCode`
- signer 或提交者信息
- nonce、sequence 或等价概念
- 错误信息
- 重试次数
- 创建和更新时间

## 7. Signer / Sequence Tracking

职责：

- 跟踪 signer 的 nonce、sequence 或等价提交序号

建议字段族：

- signer identity
- `networkCode`
- current nonce / sequence
- 同步时间
- 创建和更新时间

说明：

- 不是每条链都需要独立表。
- 如果链没有 nonce / sequence 概念，可以不实现这一实体。

## 宽松设计原则

- 不要求所有链都共用完全一致的字段名。
- 不要求所有链都保留完全一致的表数量。
- 允许把多个职责合并，只要不会牺牲可理解性和可靠性。
- 允许新增链特有字段，例如 `commitment`、`slot`、`cursor`、`program set`、`event source`。
- 如果链需要 indexer cursor、checkpoint 或分片扫描状态，应单独增加字段或表。

## 必须满足的约束

- 能恢复订阅扫描位置。
- 能判断 callback 是否已经发过、是否需要重试、是否需要更正。
- 能把业务 `tokenCode` 映射到链上 token identity。
- 能追踪写链请求与对应链上交易。
- 能在链回滚或晚到补数时找到历史已投递数据。

## 设计输出要求

在开始建表前，至少产出：

1. 实体列表
2. 每个实体的职责
3. 每个实体的核心字段族
4. 哪些字段是链无关的，哪些是链特有的
5. 哪些索引或唯一约束是必要的
