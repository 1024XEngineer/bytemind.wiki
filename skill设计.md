# Skill / MCP Design Wiki

## 1. 背景

当前系统已经具备基础 agent 能力，但 `skill` 模块的定义尚不清晰，容易与 slash command、tool、prompt、resource、provider 配置等概念混在一起。为了避免后续实现继续发散，需要先把 **skill 在产品层与 MCP 层的定位** 讲清楚，再进入具体编码。

本文只讨论 **skill 层设计**，不展开 provider、模型路由、TUI/Web UI 细节，也不展开完整的工具执行框架。

---

## 2. 设计目标

### 2.1 目标

我们希望 skill 满足以下目标：

1. **作为用户可感知的能力单元**

   * 用户可以理解“这是什么 skill、什么时候用、用了之后 agent 会怎么做”。
   * skill 应该是产品层概念，而不是暴露底层 prompt 拼接细节。

2. **与 MCP 对齐，但不被 MCP 细节绑死**

   * skill 需要能够映射到 MCP 的 `prompt`、`resource`、`tool`。
   * 但 skill 本身不直接等于某一种 MCP primitive。

3. **支持项目级与全局级复用**

   * skill 可以由项目携带。
   * skill 也可以由用户全局安装。

4. **支持渐进演进**

   * V1 先支持“指令 + 资源绑定”。
   * V2 再支持“工具白名单 / 工具集合 / 参数化模板”。

5. **适配 coding agent 场景**

   * skill 首先服务 coding workflow，例如 code review、PR 分析、repo onboarding、issue triage、debug 等。

### 2.2 非目标

以下内容不在本文范围内：

* provider 类型设计
* API key / config 存储方案
* TUI slash 面板的完整交互细节
* Web UI 呈现方式
* 通用 memory 设计
* 多 agent 编排

---

## 3. 核心结论

### 3.1 skill 不是 prompt，也不是 tool

**skill 是产品层的“能力包（capability bundle）”。**

一个 skill 可以包含：

* 一段面向 agent 的高层行为说明
* 若干可引用的资源
* 若干 prompt 模板
* 一组允许使用的 MCP tools 或本地工具
* 可选的参数定义与默认值

因此：

* `prompt` 是 skill 的一部分，不是 skill 本身。
* `tool` 是 skill 可能关联的执行能力，不是 skill 本身。
* `resource` 是 skill 可能携带或暴露的上下文，不是 skill 本身。

### 3.2 MCP 是协议层，skill 是产品层

MCP 负责标准化以下能力：

* `prompts`：用户显式触发的提示模板
* `resources`：可被客户端读取、注入上下文的数据
* `tools`：可被模型调用的工具能力

而 skill 负责解决的是产品问题：

* 用户如何理解一组能力
* agent 在某类任务中采用怎样的默认工作方式
* 哪些上下文与工具应该被成组暴露

因此推荐的抽象关系是：

* **MCP primitive = 协议原语**
* **skill = 面向用户和 agent 的组合能力包**

即：

> skill 可以编译/映射为若干 MCP prompts、resources、tools 的组合配置。

---

## 4. 术语定义

### 4.1 Skill

一个可被显式激活的能力包，用于让 agent 在某个场景下采用一组特定行为、上下文和工具权限。

示例：

* `review`
* `github-pr`
* `repo-onboarding`
* `bug-investigation`
* `write-rfc`

### 4.2 Skill Manifest

skill 的声明文件，用于描述 skill 的元信息、依赖资源、提示模板、工具策略和参数。

### 4.3 Active Skill

当前会话中已被用户选择并生效的 skill 实例。一个会话可支持：

* 单 skill 激活（V1 推荐）
* 多 skill 叠加（V2 可选）

### 4.4 MCP Prompt

MCP 里的 prompt template，是用户可显式选择的模板化消息入口。

### 4.5 MCP Resource

MCP 里的资源对象，是宿主/客户端可按需读取并注入给模型的数据。

### 4.6 MCP Tool

MCP 里的工具能力，是模型可以请求调用的执行能力。

---

## 5. 设计原则

### 5.1 用户显式激活，模型按约束执行

skill 应优先是 **user-controlled activation**：

* 用户选择一个 skill
* 客户端装配 skill 对应的上下文和策略
* agent 在运行期基于 skill 约束执行

不建议把 skill 设计成“模型自行发现然后自动切换”的隐式机制，否则：

* 用户难以理解当前 agent 处于什么模式
* 容易导致行为漂移
* 很难做权限边界和调试

### 5.2 skill 默认不直接携带可执行逻辑

skill 首先是 **配置和约束层**，不是脚本包。

V1 推荐 skill 主要包含：

* 行为说明
* 资源引用
* prompt 模板
* 工具选择策略

如果需要复杂自动化逻辑，应放到：

* MCP server tools
* 本地 tool registry
* 专门的 helper code

而不是把复杂逻辑直接硬编码进 skill 本身。

### 5.3 skill 内容尽量声明式

推荐 skill 用声明式结构表达，而不是把语义散落在 Go 常量、UI 逻辑和 prompt 拼接代码里。

这样做的好处：

* 易审阅
* 易迁移
* 易兼容其他 agent 生态
* 易做 discovery / indexing / lint

### 5.4 先保证单 skill 清晰，再考虑多 skill 叠加

V1 只支持一个 active skill，理由：

* 冲突处理更简单
* prompt 注入更稳定
* 用户心智更清楚
* 权限边界更清晰

V2 若支持多 skill，需要显式定义：

* 合并顺序
* 冲突解决
* 工具权限并集/交集策略
* prompt 合成策略

---

## 6. Skill 与 MCP 的映射

### 6.1 总体映射

| Skill 内元素 | MCP 对应物                               | 作用                      |
| --------- | ------------------------------------- | ----------------------- |
| skill 元信息 | prompt / resource / tool 的组合描述        | 帮客户端发现、展示与装配            |
| 行为说明      | prompt messages                       | 告诉 agent 在该 skill 下如何工作 |
| 参考资料      | resources                             | 给 agent 注入上下文           |
| 可执行能力边界   | tools allowlist / profiles            | 限制或引导 agent 可用工具        |
| 参数        | prompt arguments / resource selectors | 让 skill 支持场景化复用         |

### 6.2 推荐解释

推荐把 skill 看作：

> 一个面向会话的配置单元，被激活后，会把若干 prompt、resource、tool 策略统一装配给 agent。

换句话说：

* MCP 定义能力原语。
* skill 定义原语如何被打包给某类任务使用。

### 6.3 为什么不要把 skill 直接等同于 MCP prompt

虽然很多 skill 会以 slash command 入口出现，但 skill 不应只等于一个 prompt，因为：

1. skill 往往还需要绑定资源
2. skill 往往还需要限定工具边界
3. skill 往往需要持续影响整段会话，而不仅是一条消息
4. skill 可能需要参数和默认上下文

因此：

* “slash command” 可以是 **激活 skill 的入口**
* 但 skill 本体不是 slash command

---

## 7. Skill 作用域与存放位置

### 7.1 作用域

推荐支持三层作用域：

1. **Built-in**

   * 产品内置 skill
   * 用于官方维护的高频能力

2. **User-global**

   * 用户全局 skill
   * 跨项目复用

3. **Project-local**

   * 项目内 skill
   * 随仓库协作、共享与版本化

### 7.2 推荐目录

```text
internal/skills/<skill-name>/...
~/.bytemind/skills/<skill-name>/...
<project>/.bytemind/skills/<skill-name>/...
```

如需兼容外部生态，可在后续增加兼容发现路径，例如其他 agent 的技能目录，但不建议在 V1 同时做太多兼容逻辑。

### 7.3 覆盖优先级

推荐优先级：

```text
project-local > user-global > built-in
```

原因：

* 项目上下文最具体
* 用户全局配置次之
* 内置默认最弱

若同名 skill 出现在多个层级：

* 仅保留最高优先级版本
* 在诊断信息中显示覆盖来源

---

## 8. Skill 包结构

V1 推荐目录结构：

```text
<skill-name>/
  skill.json
  SKILL.md
  resources/
  prompts/
```

### 8.1 `skill.json`

结构化 manifest，供程序读取。

示例：

```json
{
  "name": "github-pr",
  "version": "0.1.0",
  "title": "GitHub PR Review",
  "description": "用于分析 Pull Request、review comment 和变更风险。",
  "scope": "project",
  "entry": {
    "slash": "/github-pr"
  },
  "prompts": [
    {
      "id": "default",
      "path": "prompts/default.md"
    }
  ],
  "resources": [
    {
      "id": "repo-rules",
      "uri": "resource://repo/rules",
      "optional": true
    }
  ],
  "tools": {
    "policy": "allowlist",
    "items": ["github.fetch_pr", "github.fetch_comments", "git.diff"]
  },
  "args": [
    {
      "name": "pr_number",
      "type": "number",
      "required": false,
      "description": "可选的 PR 编号"
    }
  ]
}
```

### 8.2 `SKILL.md`

给人看，也给 agent 读的高层说明文档。

建议包含：

* 什么时候使用这个 skill
* agent 应优先做什么
* 不要做什么
* 输出格式偏好
* 一个最小示例

### 8.3 `prompts/`

存放模板化 prompt 片段。

### 8.4 `resources/`

存放本地静态资源，或资源描述文件。

---

## 9. Skill 数据模型

V1 推荐内部统一数据模型如下：

```go
type SkillScope string

const (
    SkillScopeBuiltin SkillScope = "builtin"
    SkillScopeUser    SkillScope = "user"
    SkillScopeProject SkillScope = "project"
)

type Skill struct {
    Name        string
    Version     string
    Title       string
    Description string
    Scope       SkillScope
    SourceDir   string
    Entry       SkillEntry
    Prompts     []SkillPromptRef
    Resources   []SkillResourceRef
    ToolPolicy  SkillToolPolicy
    Args        []SkillArg
}

type SkillEntry struct {
    Slash string
}

type SkillPromptRef struct {
    ID   string
    Path string
}

type SkillResourceRef struct {
    ID       string
    URI      string
    Optional bool
}

type SkillToolPolicy struct {
    Policy string   // allowlist / denylist / inherit
    Items  []string
}

type SkillArg struct {
    Name        string
    Type        string
    Required    bool
    Description string
    Default     string
}
```

说明：

* `Skill` 是统一装配单元
* `PromptRef` / `ResourceRef` / `ToolPolicy` 只表达绑定关系
* 真正的 prompt 内容、resource 内容、tool 实现由其他层提供

这样可以避免把 skill 变成一个巨大的 all-in-one 对象。

---

## 10. Discovery 与加载流程

### 10.1 Discovery

启动时扫描以下目录：

1. built-in dir
2. user global dir
3. project local dir

每个目录下以子目录为一个 skill 单元，要求至少存在：

* `skill.json` 或 `SKILL.md`

若只有 `SKILL.md`，则允许进入降级模式：

* 从目录名推导 `name`
* 从文档前几行提取标题和简介
* 默认无资源、无显式工具策略

### 10.2 Validation

加载时校验：

* 名称是否唯一
* 名称是否合法
* manifest 是否可解析
* 引用的 prompt 路径是否存在
* 引用的本地资源描述是否存在
* tool 名称是否符合注册表格式

校验失败时：

* 该 skill 标记为 invalid
* 不阻塞其他 skill 加载
* 在诊断输出中展示错误

### 10.3 Resolution

发现多个同名 skill 时按优先级覆盖，并记录：

* 被覆盖来源
* 最终生效来源

---

## 11. 激活与运行时语义

### 11.1 激活

激活一个 skill 时，系统应生成一个 `ActiveSkill`：

```go
type ActiveSkill struct {
    Skill       Skill
    Args        map[string]any
    ActivatedAt time.Time
}
```

### 11.2 激活后的运行时影响

激活 skill 后，客户端/宿主应完成以下装配：

1. 把 skill 的高层说明注入系统上下文
2. 把 skill prompt 模板转为可拼接消息
3. 把资源引用注册为候选上下文
4. 把工具策略交给 tool gate / permission layer
5. 把参数解析结果注入 prompt arguments

### 11.3 作用边界

skill 激活后应影响：

* 当前 session
* 或当前 task

V1 推荐默认作用于 **当前 session**，直到显式清除。

后续可以支持：

* 单次任务 skill
* 会话级 skill
* 默认 skill profile

---

## 12. Context 装配策略

推荐把 skill 对 agent 的影响拆成三层：

### 12.1 Instruction Layer

来自：

* `SKILL.md`
* prompt 模板

作用：

* 告诉 agent 应采用什么工作方式

### 12.2 Context Layer

来自：

* resources
* 项目文档
* repo rule

作用：

* 提供事实和背景

### 12.3 Capability Layer

来自：

* tool policy

作用：

* 决定 agent 可尝试调用哪些工具

最终装配顺序建议：

```text
base system prompt
+ repo / workspace rules
+ active skill instructions
+ selected resources
+ task-specific user input
+ tool policy gating
```

---

## 13. Skill 与 Tool 的边界

这是本设计里最重要的边界之一。

### 13.1 skill 不执行，tool 执行

* `skill` 定义“怎么做这类事”
* `tool` 提供“做这件事的实际能力”

例如：

* `github-pr` skill：规定 PR 分析步骤、输出结构、优先关注点
* `github.fetch_pr` tool：实际拉 PR 数据
* `github.fetch_comments` tool：实际拉 review comments

### 13.2 skill 可以限制 tool，但不应实现 tool

skill 可以声明：

* 推荐使用哪些工具
* 禁止使用哪些工具
* 某类任务下优先用哪些工具

但不建议 skill 自己承载复杂执行逻辑，否则会导致：

* 难测试
* 难治理权限
* 难兼容 MCP

---

## 14. Skill 与 Slash Command 的边界

### 14.1 slash command 是入口，不是本体

例如：

* `/review`
* `/github-pr`
* `/repo-onboarding`

这些可以是 skill 的激活入口，但 skill 本身不应等于 slash command。

### 14.2 为什么要分开

分开后：

* 同一个 skill 可以有多个入口
* skill 可以不依赖 TUI 存在
* Web、CLI、API 都能复用同一个 skill 模型

因此推荐：

* UI 层维护命令映射
* 核心层维护 skill 模型

---

## 15. 安全与权限原则

### 15.1 默认最小权限

skill 不应因为被激活，就自动拥有额外执行权限。

skill 只能：

* 提供建议工具集
* 收窄工具边界
* 请求更多能力

最终是否调用工具，仍由：

* tool gate
* 宿主权限系统
* 用户确认

共同决定。

### 15.2 资源读取边界

skill 只能引用宿主允许暴露的资源，不应自己绕过宿主权限读取任意路径。

### 15.3 Prompt 注入风险

如果 skill 可由项目仓库携带，则要考虑：

* 恶意 prompt 注入
* 诱导 agent 泄露敏感信息
* 诱导 agent 扩大工具调用范围

因此建议：

* 项目级 skill 首次加载时展示来源
* 标注其 scope 和目录位置
* 对带工具策略的 skill 增加安全提示

---

## 16. V1 / V2 演进计划

### 16.1 V1（建议先做）

能力：

* 发现 built-in / user / project 三层 skill
* 解析 `skill.json` + `SKILL.md`
* 单 skill 激活
* 绑定 prompt + resource + tool allowlist
* 向 agent 注入 active skill 指令
* 提供基础诊断信息

不做：

* 多 skill 合并
* skill 内嵌脚本
* 自动工具授权
* 复杂参数校验
* 跨 agent 目录兼容

### 16.2 V2

能力：

* 多 skill 叠加
* prompt 参数化
* 资源模板
* 兼容外部 skill 目录
* skill lint / inspect
* skill publishing / sharing

---

## 17. 推荐的首批 coding skills

为了贴近 coding agent 定位，推荐首批 skill 以以下方向为主：

1. `review`

   * 代码 review
   * 重点关注 correctness、risk、test gap、readability

2. `github-pr`

   * 分析 PR diff、review comments、CI 状态

3. `repo-onboarding`

   * 快速理解仓库结构、构建方式、关键模块

4. `bug-investigation`

   * 面向问题定位与复现路径梳理

5. `write-rfc`

   * 输出设计文档、trade-off 和 rollout plan

这些 skill 更能验证 skill 层设计是否真的服务核心产品。

---

## 18. 最终结论

本文推荐的