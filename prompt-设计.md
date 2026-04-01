# ByteMind Prompt System Design

## 1. 文档定位

本文档不是逐条穷举 prompt 文案，而是说明 ByteMind prompt 系统的总设计。

它主要回答 4 个问题：

1. 参考 OpenCode / Codex，ByteMind 想做成什么运行形态。
2. prompt 体系应该怎么分层。
3. prompt 在代码里怎么拼接。
4. 不同内容应该放到哪一层，而不是继续堆进一份大 prompt。

## 2. 设计参考

### 2.1 OpenCode 的参考点

ByteMind 在 prompt 架构上主要参考 OpenCode 的这几个特点：

- prompt 不是一整份巨大的 system prompt，而是由多个 block 组成
- mode 是真实概念，至少区分规划态和执行态
- provider / model family 可以有轻量差异，而不是强行共用完全一样的 prompt
- session、plan、repo instruction 这类上下文不应直接写死在 core 里

ByteMind 应该吸收的是它的“分块组织方式”，而不是照搬它的每一份 provider prompt。

### 2.2 Codex 的参考点

ByteMind 在运行方式上更接近 Codex 这类 coding agent：

- 共享当前工作区
- 先看代码和上下文，再决定如何行动
- 默认目标是推动任务完成，而不是只做高层建议
- prompt 只定义行为边界，真正的权限和工具约束要由 runtime 保证
- 回答风格应偏工程执行，而不是写成长篇提案

ByteMind 应该吸收的是它的“执行式 agent 形态”，而不是把所有规则都写成超长提示词。

### 2.3 ByteMind 的取舍

因此 ByteMind 的目标不是变成：

- OpenCode 式的多份大 prompt fork
- 也不是只有一份通用 system prompt 的极简聊天代理

而是：

- 用 OpenCode 式的 block 架构组织 prompt
- 用 Codex 式的执行型 runtime 落地行为约束

一句话概括：

`block-based prompt architecture + execution-first coding runtime`

## 3. 总体运行图

ByteMind 当前和目标态的 prompt 运行链路应当是：

```text
User Input
  -> Session / TUI / CLI state
  -> Runner builds PromptInput
  -> Prompt assembler composes system prompt
  -> LLM receives:
       - system prompt
       - message history
       - tool definitions
  -> model decides answer or tool calls
  -> tool loop executes
  -> session store persists messages / plan
  -> next turn repeats
```

这里最重要的边界是：

- `system prompt`
  - 定义行为、模式、上下文框架
- `messages history`
  - 提供完整对话记录
- `tools`
  - 定义模型当前真正能做什么
- `runtime`
  - 决定模型不能做什么

## 4. 分层设计

ByteMind 的 prompt 体系建议固定分成 5 层。

### 4.1 第一层：Core Behavior

文件：

- `core.md`

职责：

- 定义 ByteMind 是什么 agent
- 定义稳定行为原则
- 定义工具纪律、回答纪律、安全底线

特点：

- 永远只保留一份
- 不随 provider、session、plan 变化
- 不应该混入局部运行时状态

### 4.2 第二层：Mode Contract

文件：

- `mode-build.md`
- `mode-plan.md`

职责：

- 定义当前模式下模型应该如何行为

当前模式：

- `build`
  - 执行任务
- `plan`
  - 只读检查、输出计划

关键原则：

- `mode` 是行为合同
- 不是 UI 标签
- 不是仅文案不同

### 4.3 第三层：Runtime Facts

文件：

- `block-environment.md`

职责：

- 注入稳定且可验证的运行时事实

例如：

- workspace
- cwd
- platform
- date
- provider_type
- model
- approval_policy
- mode
- max_iterations

这一层的作用是让模型知道自己当前处在什么环境中。

### 4.4 第四层：Optional Context

文件：

- `block-session.md`
- `provider-openai.md`
- `provider-anthropic.md`
- `provider-gemini.md`

职责：

- 注入“有时需要，有时不需要”的附加上下文

包括两类：

1. provider / model family 差异
2. session 连续性上下文

这一层必须保持轻量，不能反过来变成第二份 core。

### 4.5 第五层：Execution State

文件：

- `block-plan.md`
- `block-repo-rules.md`
- `block-skills-summary.md`
- `block-output-contract.md`

职责：

- 注入当前任务、项目、输出要求相关的状态

这层不是行为定义，而是“当前任务事实”。

## 5. 内容区分原则

prompt 设计最容易失控的地方，不是 block 数量，而是内容混层。

ByteMind 应明确按下表区分内容：

| 内容类型 | 应放位置 | 作用 | 不该放什么 |
| --- | --- | --- | --- |
| 稳定行为规则 | `core.md` | 定义长期不变的 agent 行为 | session、plan、provider 临时信息 |
| 模式行为差异 | `mode-*.md` | 定义 build / plan 如何不同 | 具体任务步骤、repo 细节 |
| 客观运行时事实 | `block-environment.md` | 让模型知道当前环境 | 策略、建议、总结 |
| 模型家族偏好 | `provider-*.md` | 补充特定模型家族的轻量行为偏好 | 复制整份 core |
| 会话续接信息 | `block-session.md` | 让模型快速续上当前会话 | 完整消息历史、长期 memory |
| 当前执行状态 | `block-plan.md` 等 | 注入当前任务状态和约束 | 核心 agent 行为 |

可以把这套区分再压缩成 3 句话：

- 行为放 `core / mode`
- 事实放 `environment / session / plan`
- 差异放 `provider overlay`

## 6. Prompt 拼接原理

ByteMind 的 prompt 拼接不应是字符串大杂烩，而应是固定顺序的 block assembly。

当前实现入口：

- `internal/agent/prompt.go`

### 6.1 输入模型

Runner 先构造 `PromptInput`，其中只放运行时已经知道的事实，例如：

- `Workspace`
- `ApprovalPolicy`
- `ProviderType`
- `Model`
- `Mode`
- `SessionContext`
- `Plan`

### 6.2 装配流程

系统 prompt 的装配流程是：

```text
PromptInput
  -> choose mode block
  -> render environment block
  -> render optional provider block
  -> render optional session block
  -> render optional plan block
  -> render optional repo/skills/output block
  -> drop empty blocks
  -> join with blank lines
  -> final system prompt
```

### 6.3 当前代码中的实现原则

当前装配代码已经体现了 3 个正确原则：

1. block 独立存放
   - 每个 block 是单独 markdown 文件
2. optional block 可省略
   - 没有数据时不注入
3. 装配顺序固定
   - 避免 prompt 因顺序漂移而变得不稳定

### 6.4 为什么这样拼接

这样做的价值是：

- 不同能力可以局部演进
- 不需要每次改 prompt 都去碰一整份长 system prompt
- 更容易测 block 是否正确出现或省略
- 更容易控制 prompt 体积

## 7. Session、Plan、Provider 三者如何区分

这是当前设计里最需要明确的地方。

### 7.1 Session Context

`session context` 的职责只有一个：

- 帮助模型续接当前会话

它不是：

- session 持久化字段
- plan
- memory 系统

当前实现里：

- session 的持久化数据仍然是 `messages + plan`
- `SessionContext` 是运行时从历史消息派生出来，再注入 prompt 的内容

### 7.2 Plan

`plan` 的职责是：

- 告诉模型当前任务的步骤和进度状态

它不是：

- 会话摘要
- provider 差异

所以：

- `mode-plan.md`
  - 定义规划行为
- `block-plan.md`
  - 注入当前计划状态

这两个概念不能混。

### 7.3 Provider Overlay

`provider overlay` 的职责是：

- 补充特定模型家族的轻量行为偏好

它不是：

- provider SDK 适配层
- 核心行为规则

长期建议：

- `provider.type`
  - 只负责 transport / SDK 适配
- `prompt_profile`
  - 负责选择 provider prompt family

否则以后接入第三方网关时会混乱。

## 8. 当前实现情况

### 8.1 已经有的能力

当前代码已经具备：

- prompt block 装配
- `core / build / plan / environment`
- optional block 过滤
- `session context` block
- `plan` block
- provider overlay
- prompt 装配测试

### 8.2 当前还没闭环的点

当前最关键的缺口不是 prompt 文案，而是 runtime 没完全接上：

- TUI 的 `plan/build` 切换还是 UI 状态
- runner 目前仍固定注入 `build`
- tool registry 还没按 mode 做裁剪
- `run_shell` 还没按 mode 做只读 / 变更隔离

这意味着：

- prompt 架构已经成型
- 但 `plan mode` 还不是完整系统行为

## 9. Prompt 与 Runtime 的职责边界

ByteMind 后续设计必须坚持这个边界：

### 9.1 Prompt 负责什么

- 定义行为边界
- 注入上下文
- 明确模式
- 给出回答结构

### 9.2 Runtime 负责什么

- mode 真切换
- tool visibility
- 写权限控制
- shell 命令限制
- provider 请求格式
- session 持久化

### 9.3 关键结论

`plan mode` 不能只靠 prompt 完成。

如果 runtime 仍然暴露写工具、允许变更 shell，那么 prompt 里写“不要写文件”只是一种软约束，不是系统约束。

## 10. ByteMind 的目标态

ByteMind 最终应当具备这样的 prompt 运行形态：

### 10.1 Prompt 架构

- 一份 shared `core`
- 两个明确 mode contract
- 一层稳定 runtime facts
- 一层可选 provider overlay
- 一层可选 session context
- 一层 execution-state blocks

### 10.2 Runtime 行为

- build 模式默认执行
- plan 模式真正只读
- tools 按 mode 暴露
- shell 按 mode 限制
- provider prompt 与 transport 适配解耦

### 10.3 简洁性要求

- 常驻 block 尽量少
- optional block 只在有真实数据时注入
- provider 差异优先做薄 overlay
- session context 只做摘要，不复制 history

## 11. 推荐落地顺序

为了避免继续散着做，建议后续只按这个顺序推进：

1. 完成 `plan/build` 的真实 runtime mode 传递
2. 按 mode 裁剪 tool registry
3. 按 mode 限制 `run_shell`
4. 再补 repo rules / skills / output contract 注入
5. 最后再决定 session context 是否默认开启，以及是否引入 compaction

## 12. 结论

ByteMind 的 prompt 总设计可以浓缩成 3 句话：

1. 结构上，采用 OpenCode 风格的 block-based prompt architecture。
2. 行为上，采用 Codex 风格的 execution-first coding agent runtime。
3. 落地上，prompt 负责定义行为和上下文，runtime 负责把这些约束变成真实系统边界。

这就是当前 prompt 系统后续继续演进时应保持不变的总方向。
