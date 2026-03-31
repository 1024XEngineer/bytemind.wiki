## 1. 背景与目标

ByteMind 是一个以 Go 实现的 AI Coding CLI，当前核心能力包括：

- `chat` / `run` 两类入口
- 多轮 session 持久化与恢复
- provider 适配层
- agent tool loop
- 文件读写、搜索、补丁、shell 执行等工具能力
- TUI 交互界面

本设计的目标使团队在后续开发中能够：

- 尽早发现关键回归
- 在 PR 阶段拦住明显问题
- 在主分支阶段保证整体稳定
- 将已修复问题沉淀为自动化回归测试
- 让测试体系随着产品演进持续增强

基于 Codex 和 OpenCode 当前公开 workflow 的观察，本设计主要参考其两个核心思路：

- 重视 CI 分层，而不是把所有检查堆在一次流水线里
- 重视关键链路可运行性，而不是只依赖总覆盖率数字

结合 ByteMind 当前阶段，本项目更适合采用：

- `Go` 原生命令作为测试执行基础
- `GitHub Actions` 作为 CI 执行与门禁平台
- “测试分层 + CI 分层 + 分阶段落地”的测试验证方案

## 2. 设计原则

本设计遵循以下原则：

1. 关键路径优先  
优先保护 `CLI -> agent -> tool -> provider` 主链路。

2. 高风险模块优先  
优先补强 `provider`、`agent`、`tools`，因为这些模块最容易影响持续迭代质量。

3. 快慢分离  
快的检查前移到 PR，重的检查放到主分支，降低开发阻力。

4. 回归优先于数字  
测试的首要价值是防止问题复发，而不是仅追求总体覆盖率好看。

5. 分阶段落地  
测试设计应结合当前仓库实际情况逐步推进，而不是一次性上过重门槛。

## 3. 测试目标

针对 ByteMind 当前产品形态，测试验证的核心目标如下：

### 3.1 核心主链路稳定

以下能力在持续迭代中不能轻易被改坏：

- `bytemind chat`
- `bytemind run -prompt "..."`
- tool loop 执行与收口
- session 保存、列出与恢复
- 审批与 shell 执行流程

### 3.2 外部协议适配稳定

provider 适配层需要在后续接入新模型、调整协议、修改 streaming 时保持稳定，包括：

- OpenAI-compatible completion / streaming
- Anthropic message 转换
- tool call / tool result 协议兼容

### 3.3 高风险操作边界稳定

文件写入、精确替换、补丁应用、shell 执行等能力具有明显风险，测试需要保证：

- 不越出 workspace
- 错误场景有明确反馈
- 审批机制不被绕过

### 3.4 质量问题可自动暴露

当团队继续迭代时，测试体系应能帮助自动发现：

- 旧问题复发
- 高风险逻辑未被保护
- 并发隐患
- 关键链路失效

## 4. 风险模块识别

测试目标需要落到具体模块上。结合当前仓库结构，可将模块风险划分如下：

| 模块 | 主要职责 | 风险等级 | 风险原因 | 推荐测试类型 |
| --- | --- | --- | --- | --- |
| `internal/provider` | 模型协议适配 | 高 | 外部协议多、streaming 复杂、当前覆盖低 | 单元测试、contract test、smoke |
| `internal/agent` | 主循环与事件流 | 高 | 串联主流程、状态机复杂 | 单元测试、模块集成测试 |
| `internal/tools` | 文件/命令/计划能力 | 高 | 涉及真实操作与边界控制 | 单元测试、边界测试、集成测试 |
| `cmd/bytemind` | CLI 入口与装配 | 高 | 用户入口、参数与 session 装配 | 入口测试、smoke |
| `internal/tui` | 交互与视图渲染 | 中 | 用户感知强，但部分问题较易暴露 | 行为测试、少量快照 |
| `internal/session` | 会话持久化 | 中 | 数据正确性和恢复规则重要 | 单元测试 |
| `internal/config` | 配置加载与校验 | 中 | 启动依赖、边界清晰 | 单元测试 |
| `internal/llm` | 类型定义 | 低 | 逻辑少，变化低频 | 基础测试或不优先 |

当前风险最高、应优先补强的模块为：

- `internal/provider`
- `internal/agent`
- `internal/tools`

## 5. 测试分层设计

### 5.1 L0 单元测试

目标：验证单个函数或模块内部逻辑正确性。

覆盖内容：

- 配置解析
- session 存取
- provider 请求/响应转换
- tools 参数与边界行为
- agent 辅助逻辑

适用模块：

- `internal/config`
- `internal/session`
- `internal/provider`
- `internal/tools`
- `internal/agent`

价值：

- 反馈快
- 成本低
- 是回归保护和覆盖率提升的基础

### 5.2 L1 模块集成测试

目标：验证相邻模块组合后的行为是否正确。

覆盖内容：

- `bootstrap` 是否正确装配 config / session / provider / runner
- `RunPrompt` 的最小 tool loop
- tool 执行结果是否写回 session
- provider 响应是否被正确转换为内部消息结构

适用模块：

- `cmd/bytemind`
- `internal/agent`
- `internal/provider`
- `internal/tools`

价值：

- 能发现“单个函数没问题，但组合后出错”的问题
- 对主链路保护价值高

### 5.3 L2 集成 smoke 测试

目标：验证关键用户路径从入口到输出能否走通。

建议保留少量但高价值场景：

- `run` 成功返回最终结果
- provider 返回 tool call 后，agent 能继续执行工具
- 达到预算上限后，返回暂停总结而不是直接失败
- shell 审批被拒绝后，流程正确收口

价值：

- 直接验证产品还“活着”
- 非常适合作为主分支稳定性护栏

### 5.4 L3 非功能校验

目标：检查非功能性风险。

包括：

- 覆盖率检查
- race 检查
- `go vet`
- 后续可选的 lint 和稳定快照测试

价值：

- coverage 判断保护网是否变薄
- race 发现并发问题
- vet 发现明显工程错误

## 6. 职责划分

### 6.1 CI 负责

- 自动执行测试
- 在 PR 和主分支按规则触发检查
- 失败时输出具体失败位置和错误日志
- 持续记录门槛是否达标

## 7. CI 分层设计

这里的“CI 分层”指的不是代码模块分层，而是将不同目的的检查放在不同阶段执行。

### 7.1 PR 快速校验

触发时机：

- `pull_request`

目标：

- 快速发现明显错误
- 拦住主链路回归
- 保障新增改动具备基本测试保护

建议执行：

- `go test ./...`
- `go test ./cmd/bytemind ./internal/agent ./internal/tools ./internal/provider -cover`
- `go vet ./...`

可选：

- `golangci-lint run`

不建议在 PR 必跑中一开始就加入：

- `go test -race ./...`
- 全平台矩阵
- 大量 smoke
- 长时间 fuzz

原因：

- PR 阶段重点是快速反馈
- 过重的检查会显著增加日常开发阻力

### 7.2 Main 完整校验

触发时机：

- `push` 到 `main`
- 可选 `workflow_dispatch`

目标：

- 保证主分支整体稳定
- 验证关键链路仍可运行
- 暴露并发与平台差异问题

建议执行：

- `go test ./... -coverprofile=coverage.out`
- `go test -race ./...`
- Windows 上执行 `go test ./...`
- 2 到 4 条 smoke / integration test

## 8. 覆盖率与关键包门槛

参考 Codex / OpenCode 的 CI 分层思路，ByteMind 当前更适合：

- 不把覆盖率作为唯一质量依据
- 但把覆盖率作为“保护网厚度”的辅助门槛

当前推荐的实现方式：

- 使用 Go 原生命令生成覆盖率
- 在 GitHub Actions 中解析覆盖率结果
- 先在 main 落地，再逐步前移到 PR

### 8.1 阶段一门槛

以下数值为当前阶段的推荐初始目标，不作为长期固定标准。其设置依据是：

- 当前仓库整体覆盖率基线约为 `51.6%`
- `provider`、`tools`、`agent` 是当前最高风险模块
- 目标需要既能提供约束，又不至于在短期内阻断全部落地
- 后续应在第一批关键测试补齐并稳定运行后，根据真实执行结果进行校准

阶段一门槛建议仅在以下前提下启用：

- 第一批关键测试已补齐
- 主分支完整校验已稳定运行
- 团队对当前门槛含义达成一致

阶段一初期建议只在 `main` 完整校验中生效，不作为 PR 阶段的阻断条件。

- 整体覆盖率不低于 `55%`
- `internal/provider` 不低于 `45%`
- `internal/tools` 不低于 `65%`
- `internal/agent` 不低于 `65%`

### 8.2 阶段二门槛

阶段二门槛适用于：

- 阶段一门槛已稳定执行一段时间
- 关键包测试已明显补强
- smoke、race、Windows 校验已进入常规流程

- 整体覆盖率不低于 `65%`
- `internal/provider` 不低于 `70%`
- `internal/tools` 不低于 `75%`
- `internal/agent` 不低于 `75%`
- `cmd/bytemind` 不低于 `65%`

说明：

- 关键包门槛比整体门槛更重要
- 不建议当前阶段对 `internal/tui` 设过高覆盖率要求
- 覆盖率门槛应视仓库演进情况按阶段复核，而不是长期写死不变

## 9. 第一批必须补的测试

第一批以“降低核心回归风险”为目标，优先级如下：

### 9.1 Provider 层

- `internal/provider/openai_test.go`
- `internal/provider/anthropic_test.go`

重点覆盖：

- 正常响应
- 空响应
- 错误响应
- streaming delta 拼接
- tool call 解析
- 协议转换与默认值逻辑

### 9.2 Tools 层

- `internal/tools/registry_test.go`
- `internal/tools/list_files_test.go`
- `internal/tools/search_text_test.go`
- `internal/tools/write_file_test.go`
- `internal/tools/replace_in_file_test.go`
- `internal/tools/update_plan_test.go`

重点覆盖：

- 正常路径
- 参数与边界错误
- workspace 边界
- 默认注册与稳定顺序

### 9.3 Agent / CLI 层

- 扩展 `internal/agent/runner_test.go`
- 新增 `cmd/bytemind` 的最小 smoke

重点覆盖：

- streaming
- 多 tool call
- `update_plan`
- observer 事件顺序
- 预算耗尽与审批拒绝的收口

## 10. 分阶段落地方案

### 阶段一：先建立最低质量护栏

目标：

- 先把当前最危险的模块保护起来

工作项：

- 补 `provider` 测试
- 补关键 `tools` 测试
- 扩展 `agent` 主链路测试
- 拆分 PR / main CI

### 阶段二：形成稳定回归体系

目标：

- 让质量护栏从“基础可用”提升到“支撑持续迭代”

工作项：

- 增加 smoke 测试
- 落地 coverage 与关键包门槛
- 增加 race
- 增加 Windows 校验

### 阶段三：增强工程化质量能力

目标：

- 进一步提升可视化和稳定性

工作项：

- 可选接入更细粒度覆盖率展示
- 视 TUI 稳定度引入少量快照测试
- 补充发布前校验

## 11. 回归测试机制

为了确保已修复问题不复发，建议引入以下规则：

1. 修 bug 时必须补一条可复现该 bug 的自动化测试。
2. 改 provider 协议时必须补对应的 contract test。
3. 改默认工具注册或行为时必须补工具级回归测试。
4. 改主链路时必须至少补一个模块集成测试或 smoke。

回归测试的意义是：

- 把“踩过的坑”变成自动防线
- 将经验沉淀到 CI 中，而不是依赖个人记忆

## 12. 预期效果

通过本方案，ByteMind 的测试体系将逐步达到以下效果：

- PR 阶段能快速发现明显回归
- 主分支能保持关键链路稳定
- 高风险模块在重构时更不容易静默失效
- 旧 bug 不容易反复出现
- 团队能以较低成本持续提升质量护栏

## 13. 结论

针对 ByteMind 当前阶段，采用：

- 测试分层
- CI 分层
- 风险优先
- 分阶段落地
