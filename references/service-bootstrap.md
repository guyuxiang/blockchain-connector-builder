# 服务启动脚手架

这份文档只在 `greenfield mode` 下使用，也就是从空白目录或接近空白目录启动服务时使用。

内置脚手架是：

- `assets/gin-apiserver-web3-connector`

这个模板本质上是一个通用 Gin API 服务骨架，已经带了 `config`、`routing`、`controller`、`service`、MySQL、RabbitMQ、Swagger、Docker 和 deploy 文件，但它本身还不是 connector。

## 启动目标

把这个通用模板改造成 ProjectC connector 服务，至少具备：

- 正确的服务名和模块路径
- 面向 connector 的 `config`
- connector 的 `routes` 和 DTO
- 链特定 `services`
- 订阅与 callback 的持久化能力
- 测试能力

## 模板使用模式

模板 README 体现出的使用顺序是：

1. 复制模板
2. 全局替换项目名
3. 用真实业务逻辑替换示例 `todo`
4. 启动服务

遵循这个顺序，但清理力度要比模板 README 更严格。

## 启动步骤

### 1. 复制模板

把 `assets/gin-apiserver-web3-connector` 复制到目标目录，作为起始项目树。

不要直接在模板目录里改，所有工作都在新的目标目录里做。

### 2. 重命名服务

统一替换这些模板名称：

- `go.mod` 中的模块路径
- import 路径
- Swagger 标题和描述
- 配置文件名
- deployment 镜像名
- 如果保留 RabbitMQ，则同步调整 exchange 和 queue 命名

模板 README 建议对 `gin-apiserver` 做全局替换。可以把它当作第一步，但后面必须人工检查哪些名字不应该机械替换。

### 3. 清理模板残留

删除或替换这些纯模板残留：

- `.idea/`
- 示例 `todo` 的 `controller` 和 `service`
- 任何仍在描述通用模板的示例文档或 Swagger 文案

不要在最终代码里保留 `todo` 命名、`gin-apiserver` 命名或通用示例描述。

### 4. 规范项目布局

保持一个适合 connector 交付的项目布局：

- `cmd/`
- `etc/`
- `pkg/config`
- `pkg/controller`
- `pkg/models`
- `pkg/route`
- `pkg/service`
- `pkg/store`
- `pkg/mysql`
- `pkg/log`
- `pkg/middleware`
- `pkg/util`
- `docs/`
- `hack/`

如果模板里没有你需要的目录，比如 `pkg/store`，就补出来。

### 5. 决定保留什么

这些通常应保留：

- `config` 加载
- basic auth middleware
- `ping` 和 `version` 路由
- reload endpoint
- MySQL client setup
- RabbitMQ client setup
- Docker and deploy skeleton
- utility helpers

这些必须替换：

- demo business controllers
- demo services
- generic Swagger metadata
- 通用模板里的默认 `config` 名称

### 6. 补齐 connector 基础能力

脚手架落好之后，补上：

- normalized DTOs for connector requests and responses
- contract and token registry models if the connector requires them
- tx-subscribe and address-subscribe persistence
- callback delivery and recheck logic
- RabbitMQ-backed async delivery plumbing
- target-chain read or write client

### 7. 验证脚手架是否可用

在真正实现链特性之前，先确保：

- `go.mod` 和 imports 一致
- 服务可以正常启动
- `config` 加载正确
- `routes` 安装正确
- no demo `todo` code remains
- service naming is consistent

## 启动阶段关键决策

### RabbitMQ

RabbitMQ 是必选项。

它应当承担 connector 运行时中的异步职责，例如：

- callback 投递
- 重试或延迟重投
- 将状态发现流程与 callback 发布解耦

除非用户明确修改要求，否则不要把 RabbitMQ 从脚手架中移除。

### MySQL

除非用户明确指定其它持久化方案，否则保留 MySQL。这个项目的 connector 模型依赖持久化的订阅和 callback 状态。

### Swagger

保留 Swagger 支持，但应在 routes 和 DTO 稳定后再重新生成元数据。

## 启动阶段最终汇报

在 `greenfield mode` 下，最终要汇报：

- what was copied from the template
- what was renamed
- what template code was removed
- what connector-specific modules were added
- RabbitMQ 的 exchanges、queues 和 routing keys 是如何适配的
