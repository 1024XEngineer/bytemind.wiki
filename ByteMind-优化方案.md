# ByteMind 优化方案

## 1. 概述 

本次优化以**兼容迁移**为原则，在保留现有功能与使用路径的前提下，引入 Claude 风格的项目结构、分层配置、统一可观测体系，并完成 LLM Provider 模块重构，实现多模型协议的标准化接入。 

核心目标： 

- 配置体系：分层、可覆盖、向下兼容 
- 可观测：统一 OTel 管线，结构化日志、指标、链路
- Provider：统一接口 + 多协议适配，支持流式/非流式/工具调用

---

## 2. 核心改造范围

1. **配置系统迁移**：分层配置 + 旧配置兼容
2. **可观测系统迁移**：从 Observer 升级为标准 OTel 体系
3. **LLM Provider 重构**：统一协议层 + 四种格式适配器
4. **协作规范**：关键模块修改前必须对齐并记录 checkpoint

~~~mermaid
graph TD
    A[Agent 运行事件] --> B[双分发 Observer]
    
    B --> C[TUI 界面渲染]
    C --> C1[聊天窗口]
    C --> C2[进度/状态]
    C --> C3[给用户看]
    
    B --> D[可观测系统]
    D --> D1[日志 Logs]
    D --> D2[指标 Metrics]
    D --> D3[链路 Traces]
    D --> D4[给排查/监控用]
    
    style C fill:#e1f5fe
    style D fill:#f3e5f5
~~~

---

**Trace（链路）**：一次 chat/run 从头到尾怎么走的，哪一步慢

**Metrics（指标）**：耗时、调用次数、token 消耗、成功率

**Logs（日志）**：结构化日志，带 session_id、run_id、provider、model

~~~mermaid
graph LR
    A[ByteMind 运行事件] --> B[OTel 统一采集]
    B --> C[Trace 链路]
    B --> D[Metrics 指标]
    B --> E[Logs 日志]
    
    C --> F[输出到监控/控制台]
    D --> F
    E --> F
    
    style B fill:#e5f6ff
    style F fill:#f0ffee
~~~

---

## 3. 实施变更（Implementation Changes）

### 3.1 协作门禁

**代码合并前的强制 “对齐关卡”**

- 新增 `docs/sync/checkpoints.yaml` 和 `docs/sync/sync-log.md`
- 凡修改 `internal/config`、`internal/provider`、`internal/observability`，必须先完成 checkpoint 记录
- CI 自动检查，无记录则不允许合入

~~~mermaid
graph TD
    A[要改 config/provider/observability]
    A --> B[先组内对齐]
    B --> C[写 checkpoint 记录]
    C --> D[提交代码]
    D --> E{CI 检查有无记录}
    E -->|有记录| F[允许合并]
    E -->|无记录| G[拦截，不让合入]
~~~

---

### 3.2 配置系统重构（Claude 风格分层）

- 新增三层配置：

  - 用户级：`~/.bytemind/settings.json`
  - 项目级：`.bytemind/settings.json`
  - 本地级：`.bytemind/settings.local.json`（gitignore）

  

- 配置优先级：

  `managed > CLI > env > local > project > user`

- 完全兼容旧配置文件（`config.json` 等），启动时给出兼容提示与迁移建议

- 新配置采用 `model: "provider/model"` 引用格式，支持多 provider 注册

### 3.3 可观测系统迁移

- 新增统一包：`internal/observability`

- 统一管理 logger、meter、tracer

- 标准化事件：

  `run_started`，`assistant_delta`，`tool_call_started/completed`，`run_finished`

- 标准化字段：

  `session_id`，`run_id`，`workspace`，`provider`，`model`，`tool_name`，`status`,`latency_ms`，`input_tokens`，`session_id`，`output_tokens`

- 默认 no-op，不影响现有逻辑

### 3.4 Provider 模块重构（核心）

- 三层架构：**协议层 → 格式适配层 → 传输层**

- 统一对外接口，内部支持四种格式：

  1. openai_responses
  2. openai_chat_completions
  3. anthropic_messages
  4. gemini_generate_content

  

- 统一流式处理框架，公共层负责拼接、去重、合并

- 统一错误模型 `ProviderError` + 可重试策略

- Gemini OpenAI 兼容模式作为 chat_completions 变体，不重复实现

### 3.5 分阶段发布

- Phase A：配置迁移
- Phase B：可观测接入
- Phase C：Provider 协议层 + OpenAI Chat 实现
- Phase D：Anthropic、Gemini、Responses 实现
- 每个阶段开始前必须完成 sync checkpoint

---

## 4. 接口与类型变更（API/Types）

- `config.Config` → `config.Settings`（兼容旧结构）

- `provider.NewClient` 支持传入 `ModelRef` + 多 `ProviderSpec` + 观测钩子

- `llm.Message` 升级为支持多模态、工具调用 / 结果的分段结构

- 新增核心接口 `provider.Adapter`:

  - BuildRequest
  - ParseResponse
  - ParseStreamEvent
  - NormalizeUsage
  - NormalizeError

  

- `agent.Observer` 保留并扩展为双事件分发（UI + 可观测）

---

## 5. 测试计划（Test Plan）

1. 配置迁移测试：新旧配置兼容、覆盖优先级、兼容提示正确
2. Provider 契约测试：非流式 / 流式 / 工具调用 / 用量统计
3. 异常测试：429/5xx / 超时 / 断流，分类、重试、降级符合预期
4. 可观测测试：事件埋点、字段、关闭后行为符合预期
5. CLI 集成测试：chat/run 在新旧配置下均可正常执行
6. 协作门禁测试：无 checkpoint 时 CI 拦截

---

## 6. 约束

- 工程：bytemind 主仓库，Go 1.24.x
- 风格：结构参考 Claude，品牌保持 ByteMind
- 可观测：OTel/OTLP，本地默认 no-op
- Provider：优先支持四大格式，暂不接入 Bedrock/OpenRouter 原生
- 所有关键改动必须遵循 “先对齐再开发” 原则

---

### 参考依据

- [[Claude Code settings](https://docs.anthropic.com/en/docs/claude-code/settings)](https://docs.anthropic.com/en/docs/claude-code/settings)
- [[Claude Code memory / CLAUDE.md](https://docs.anthropic.com/en/docs/claude-code/memory)](https://docs.anthropic.com/en/docs/claude-code/memory)
- [[OpenAI Responses API](https://platform.openai.com/docs/api-reference/responses/compact?api-mode=responses)](https://platform.openai.com/docs/api-reference/responses/compact?api-mode=responses)
- [[OpenAI Chat Completions API](https://platform.openai.com/docs/api-reference/chat/create-chat-completion)](https://platform.openai.com/docs/api-reference/chat/create-chat-completion)
- [[Anthropic Messages API](https://docs.anthropic.com/en/api/messages)](https://docs.anthropic.com/en/api/messages)
- [[Anthropic Streaming Messages](https://docs.anthropic.com/claude/reference/messages-streaming)](https://docs.anthropic.com/claude/reference/messages-streaming)
- [[Gemini OpenAI compatibility](https://ai.google.dev/gemini-api/docs/openai)](https://ai.google.dev/gemini-api/docs/openai)
- [[Gemini generateContent / streamGenerateContent](https://ai.google.dev/api)](https://ai.google.dev/api)
- [[OpenCode config](https://opencode.ai/docs/config/)](https://opencode.ai/docs/config/)