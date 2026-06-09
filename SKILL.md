---
name: projectc-new-chain-connector
description: 基于内置 gin-apiserver-web3-connector 模板构建新的 ProjectC 区块链 connector 服务。适用于在空白目录中从模板启动一个新的 connector 服务，并按“调研目标链、能力映射、差异与 gap 分析、架构设计、代码实现、测试验证”的流程完成 Solana、Tron、XRPL、Cosmos、BTC 等新链接入。
---

# ProjectC New Chain Connector

## 概述

使用这个 skill 在空白目录中启动并实现新的 ProjectC connector 服务，同时保持本 skill 内定义的统一 API 契约和分层实现风格。

把这项工作视为完整交付流程，而不是简单移植：调研 -> 能力映射 -> 差异与 gap -> 架构 -> 代码 -> 测试。

这个 skill 只支持一种模式：

- `greenfield mode`：从空白目录开始，基于 `assets/gin-apiserver-web3-connector` 启动一个新的 connector 服务

## 开始前先做

1. 先读 `references/connector-contract.md`，把它视为产品契约，覆盖 API 语义、回调语义、事件语义和统一数据结构。
2. 读 `references/api-surface.md`，明确服务最小 API 面。
3. 读 `references/research-template.md`，并用它产出第一版调研结论。
4. 读 `references/capability-matrix.md`，在设计实现前先填能力映射矩阵。
4. 编写测试前先读 `references/test-strategy.md`，并按其中要求补齐单元测试和集成测试。
5. 先读 `references/service-bootstrap.md` 再创建文件。
6. 设计实现前读 `references/architecture-rules.md`。
7. 设计表结构前读 `references/schema-design.md`。
8. 设计订阅推进前读 `references/subscription-state-machine.md`。
9. 收尾前读 `references/delivery-checklist.md`，检查交付是否完整。

## 模式

这个 skill 只用于 `greenfield mode`。

也就是说：

1. 在空白目录或接近空白目录中开始。
2. 使用 `assets/gin-apiserver-web3-connector` 作为启动模板。
3. 使用 `references/service-bootstrap.md` 完成模板复制、重命名、清理和改造成目标 connector。
4. 脚手架完成后，继续按相同流程推进：调研 -> 能力映射 -> gap -> 架构 -> 代码 -> 测试。

## 必须产出的内容

在实现前，必须在回复或工作记录中产出：

1. 使用 `references/research-template.md` 的调研总结
2. 使用 `references/capability-matrix.md` 的能力矩阵
3. 明确的 gap 清单
4. 架构决策摘要
5. 明确当前工作目录和目标服务名

实现后，必须产出：

1. 修改了哪些代码区域
2. 测试覆盖摘要
3. 明确不支持的项
4. 剩余风险
5. 说明复制了什么、重命名了什么、删除了什么、新增了什么

## 工作流

按这个顺序推进：

1. 用 `references/research-template.md` 完成目标链调研。
2. 用 `references/api-surface.md` 确定服务最小 API 面。
3. 用 `references/capability-matrix.md` 完成能力映射并写出 gap 清单。
4. 用 `references/service-bootstrap.md` 从模板启动服务并清理模板残留。
5. 用 `references/architecture-rules.md` 约束分层、链差异处理、RabbitMQ 和状态推进设计。
6. 用 `references/schema-design.md` 设计持久化模型。
7. 用 `references/subscription-state-machine.md` 设计订阅与 callback 推进。
8. 完成代码实现后，用 `references/test-strategy.md` 补齐单元测试和集成测试。
9. 最后用 `references/delivery-checklist.md` 自检并输出最终交付说明。

## 参考文档使用方式

- 用 `references/connector-contract.md` 看稳定的契约摘要。
- 用 `references/api-surface.md` 确定服务应暴露的接口集合。
- 用 `references/research-template.md` 组织初始目标链调研。
- 用 `references/capability-matrix.md` 组织能力映射。
- 用 `references/architecture-rules.md` 约束架构和实现边界。
- 用 `references/schema-design.md` 设计表结构。
- 用 `references/subscription-state-machine.md` 设计订阅推进和 callback 状态流转。
- 用 `references/test-strategy.md` 组织单元测试和集成测试覆盖。
- 从模板启动全新服务时，用 `references/service-bootstrap.md`。
- 用 `references/delivery-checklist.md` 做收尾检查和自审。
- 一旦实现开始偏离产品契约，回头重新读 `references/connector-contract.md`。

## 完成标准

- 产出目标链调研总结。
- 产出能力映射和明确的 gap 清单。
- 在代码修改之前或同时解释架构选择。
- 按本 skill 约定的分层风格实现 connector。
- 必须从内置模板启动服务并清掉模板残留。
- 补齐归一化、订阅、失败或回滚路径的单元测试与集成测试。
- 明确说明改了哪些文件或包，以及原因。
- 显式指出剩余不支持能力和运行风险。
