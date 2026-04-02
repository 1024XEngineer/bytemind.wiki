## **结论** 

ByteMind 已具备核心闭环（多轮会话、工具调用、Plan/Build、workspace 边界、shell 审批、预算停止），

但与 OpenCode / Claude Code 的主要**差距**集中在：

- 可操作一致性
- 权限可信度
- 恢复能力
- 生态扩展

## **当前已具备**  

- 会话与恢复：支持 session 持久化与 `/resume`。  
- 工具闭环：读写文件、replace、apply_patch、shell、update_plan。  
- 运行控制：Plan/Build 模式、迭代预算、重复工具调用保护。  

## <span id = "menu">**关键差距（按优先级）**</span>

- P0：CLI/TUI 命令面不一致

  > 用户学习成本高，操作预期不稳定，容易“这个界面能做，另一个不能做”
  >
  > [[CLI 和 TUI 支持的命令不一致](https://github.com/1024XEngineer/bytemind/wiki/_new#p1)](#p1)

- P0：权限仍是启发式审批，缺少动作级 allow/ask/deny 与会话记忆

  > [[权限仍是启发式审批](https://github.com/1024XEngineer/bytemind/wiki/_new#p2)](#p2)

- P0：缺少结构化 report（goal/changes/commands/verification/risks/next_action）-待定

  > [[缺少结构化 report](https://github.com/1024XEngineer/bytemind/wiki/_new#p4)](#p4)

- P0：语义工具链偏弱

  > [[语义工具链偏弱（LSP 等）](https://github.com/1024XEngineer/bytemind/wiki/_new#p7)](#p7)





- P1：[MCP 尚未接入（建议先只读）](https://github.com/1024XEngineer/bytemind/wiki/_new#p5)

  > [MCP 尚未接入（建议先只读）](#p5)

- P1：扩展入口未成型（profile/skills/agent/plugin 接线不足）

  > [[扩展入口未成型（profile/skills/agent/plugin 接线不足）](https://github.com/1024XEngineer/bytemind/wiki/_new#p6)](#p6)

- P2：缺少 checkpoint/undo，恢复能力偏弱

  > [[缺少 checkpoint/undo，恢复能力偏弱](https://github.com/1024XEngineer/bytemind/wiki/_new#p3)](#p3)

**TODO**  

1. 统一命令面：`/help /session /sessions /resume /new /quit /mode /report /undo`。  
2. 权限模型 v2：`read/write/shell/network/git-destructive` + `deny/ask/allow`。  
3. Checkpoint + `/undo` MVP：覆盖 `write_file/replace_in_file/apply_patch`。  
4. 结构化 Report 对象：每轮自动沉淀并可 `/report` 查看。  
5. MCP 只读接入：可列资源、读资源，写动作拒绝并提示。  
6. 扩展打桩：本地 profile/skills 加载接线。  
7. 回归与 e2e：覆盖命令一致性、权限策略、undo、resume/report、MCP 只读。

**验收标准（DoD）**  

- 同一 workspace 下 CLI/TUI 命令行为一致。  
- 高危命令强阻断，三态授权结果可预测。  
- 多文件改动可一键回滚。  
- 重启后 `/resume` 可恢复 plan + report + next_action。  
- `go test ./...` 通过，关键 e2e 全绿。

**本期不做**  

- 多代理编排全量化。  
- 插件市场化分发。  
- 全量 LSP 工具链。  

---





# 附页

## <span id="p1">CLI/TUI 命令面不一致</span>

### 概述

**进入 ByteMind 后，同样的 /命令 在两个入口里能力和语义不一样**。会让用户记不住规则，后续功能持续分叉。

同一个产品有两套命令系统，且没有统一路由层。

同名命令不同义、部分命令一边有一边没有

---

### 实况

CLI 命令定义在 main.go (line 36)，包含 /help /session /sessions /resume /new /quit

~~~go
var slashCommands = []slashCommand{
	{Name: "/help", Usage: "/help", Description: "Show available commands"},
	{Name: "/session", Usage: "/session", Description: "Show the current session"},//多余
	{Name: "/sessions", Usage: "/sessions [limit]", Description: "List recent sessions"},//与下一个·重叠
	{Name: "/resume", Usage: "/resume <id>", Description: "Resume a recent session by id or prefix"},
	{Name: "/new", Usage: "/new", Description: "Start a new session in the current workspace"},
	{Name: "/quit", Usage: "/quit", Description: "Exit the CLI"},
}
~~~



TUI 命令列表在 model.go (line 106)，只有 /help /session /new /quit-**已修改**

~~~go
var commandItems = []commandItem{
	{Name: "/help", Usage: "/help", Description: "Show usage and supported commands.", Kind: "command"},
	{Name: "/session", Usage: "/session", Description: "Open the session list and select to resume.", Kind: "command"},
	{Name: "/new", Usage: "/new", Description: "Start a fresh session in this workspace.", Kind: "command"},
	{Name: "/quit", Usage: "/quit", Description: "Exit the current TUI window.", Kind: "command"},
}
~~~



添加一个**文件候选（@）**的功能



CLI 里 /session 是“显示当前会话”，在 main.go (line 194)
CLI 里 /sessions 是“列出最近会话”，在 main.go (line 197)

~~~go
case "/session":
		printCurrentSession(stdout, current)
		return current, false, true, nil
case "/sessions":
		limit, err := parseOptionalLimit(fields)
		if err != nil {
			return current, false, true, err
		}
		if err := printSessions(stdout, store, current.ID, limit); err != nil {
			return current, false, true, err
		}
		return current, false, true, nil
~~~



TUI 里 /session 实际是“打开会话列表”，在 model.go (line 1371)

~~~go
case "/session":
		m.sessionsOpen = true
		m.statusNote = "Opened recent sessions."
		return nil
~~~

/session 在两边语义冲突

[[返回](https://github.com/1024XEngineer/bytemind/wiki/_new#menu)](#menu)

---



## <span id="p2">权限仍是启发式审批</span>

### 概述

**现在的权限是“猜这个命令危险不危险”**，而不是“按动作类型做统一授权策略”

### 实况

**全局**只有一个 approval_policy，可选 always / on-request / never，见 config.go (line 151)

~~~go
switch cfg.ApprovalPolicy {
	case "", "on-request":
		cfg.ApprovalPolicy = "on-request"
	case "always", "never":
	default:
		return errors.New("approval_policy must be one of always, on-request, never")
	}
~~~



主要**审批逻辑**集中在 run_shell，通过命令字符串规则判断风险（isReadOnlyCommand / isBlockedCommand / isApprovalCommand），见 run_shell.go (line 265) 和 run_shell.go (line 404)

~~~go
func assessCommandSegment(segment string) shellAssessment {
	segment = strings.TrimSpace(segment)
	if segment == "" {
		return shellAssessment{Risk: shellRiskSafe}
	}
	if hasWriteRedirection(segment) {
		return shellAssessment{Risk: shellRiskApproval, Reason: "uses shell redirection"}
	}

	fields := splitCommandFields(segment)
	if len(fields) == 0 {
		return shellAssessment{Risk: shellRiskSafe}
	}

	command := strings.ToLower(fields[0])
	if isBlockedCommand(command, fields) {
		return shellAssessment{Risk: shellRiskBlocked, Reason: fmt.Sprintf("blocked dangerous shell command: %s", strings.TrimSpace(segment))}
	}
	if isReadOnlyCommand(command, fields) {
		return shellAssessment{Risk: shellRiskSafe}
	}
	if isApprovalCommand(command, fields) {
		return shellAssessment{Risk: shellRiskApproval, Reason: fmt.Sprintf("may modify files or environment: %s", fields[0])}
	}
	return shellAssessment{Risk: shellRiskApproval, Reason: fmt.Sprintf("requires approval for non-read-only command: %s", fields[0])}
}
~~~

~~~go
func isBlockedCommand(command string, fields []string) bool {
	switch command {
	case "rm", "rmdir", "del", "erase", "remove-item", "ri", "rd", "format", "diskpart", "mkfs", "dd", "shutdown", "reboot", "halt", "poweroff":
		return true
	case "git":
		return isBlockedGit(fields)
	default:
		return false
	}
}
~~~



**审批请求对象**也只有 Command + Reason，没有“动作类型/资源范围”字段，见 approval.go (line 3)

~~~go
type ApprovalRequest struct {
	Command string
	Reason  string
}
~~~



**文件写工具**（write_file / replace_in_file / apply_patch）直接执行写入/删除，没有统一权限引擎拦截，见 write_file.go (line 61)、replace_in_file.go (line 81)、apply_patch.go (line 119)

~~~go
if err := os.WriteFile(path, []byte(args.Content), 0o644); err != nil {
	return "", err
}
~~~

~~~go
if err := os.WriteFile(path, []byte(updated), 0o644); err != nil {
	return "", err
}
~~~

~~~go
if err := os.Remove(resolved); err != nil {
	return "", err
}
~~~



Session 里没有权限覆盖记忆字段（如 permission_overrides），见 store.go (line 24)

~~~go
type Session struct {
	ID        string            `json:"id"`
	Workspace string            `json:"workspace"`
	CreatedAt time.Time         `json:"created_at"`
	UpdatedAt time.Time         `json:"updated_at"`
	Messages  []llm.Message     `json:"messages"`
	Mode      planpkg.AgentMode `json:"mode,omitempty"`
	Plan      planpkg.State     `json:"plan,omitempty"`
}
~~~



**工具添加一个危险等级字段，低危险等级放行，高危险等级拦截，拦截需要用户审批**



[[返回](https://github.com/1024XEngineer/bytemind/wiki/_new#menu)](#menu)

---



## <span id="p3">缺少 checkpoint/undo，恢复能力偏弱</span>-优先级下降

### 概述

**一旦出现误改或错误批量写入，当前实现没有内建的“执行前快照 + 一键回退”机制**。用户主要依赖手工回改或外部 Git，自恢复成本高。

### 实况

CLI 命令定义中没有 `/undo`，见 main.go (line 36)

~~~go
var slashCommands = []slashCommand{
	{Name: "/help", Usage: "/help", Description: "Show available commands"},
	{Name: "/session", Usage: "/session", Description: "Show the current session"},
	{Name: "/sessions", Usage: "/sessions [limit]", Description: "List recent sessions"},
	{Name: "/resume", Usage: "/resume <id>", Description: "Resume a recent session by id or prefix"},
	{Name: "/new", Usage: "/new", Description: "Start a new session in the current workspace"},
	{Name: "/quit", Usage: "/quit", Description: "Exit the CLI"},
}
~~~



TUI 命令定义中也没有 `/undo`，见 model.go (line 106)

~~~go
var commandItems = []commandItem{
	{Name: "/help", Usage: "/help", Description: "Show usage and supported commands.", Kind: "command"},
	{Name: "/session", Usage: "/session", Description: "Open the recent session list.", Kind: "command"},
	{Name: "/new", Usage: "/new", Description: "Start a fresh session in this workspace.", Kind: "command"},
	{Name: "/quit", Usage: "/quit", Description: "Exit the current TUI window.", Kind: "command"},
}
~~~



默认工具注册只有 8 个基础工具，没有 checkpoint/undo 相关工具，见 registry.go (line 34)

~~~go
func DefaultRegistry() *Registry {
	r := &Registry{tools: map[string]Tool{}}
	r.Add(ListFilesTool{})
	r.Add(ReadFileTool{})
	r.Add(SearchTextTool{})
	r.Add(WriteFileTool{})
	r.Add(ReplaceInFileTool{})
	r.Add(ApplyPatchTool{})
	r.Add(UpdatePlanTool{})
	r.Add(RunShellTool{})
	return r
}
~~~



在 `cmd/` 与 `internal/` 全量 `.go` 文件中检索 `undo|checkpoint|snapshot`，结果为 0。

[[返回](https://github.com/1024XEngineer/bytemind/wiki/_new#menu)](#menu)

---



## <span id="p4">缺少结构化</span>

### 概述

**当前输出以自然语言回复为主，缺少稳定、可复用、可机器消费的 Report 对象**。这会影响汇报一致性与会话恢复后的信息可追溯性。

**参考codex的日志**

### 实况

CLI/TUI 命令面中均没有 `/report` 命令入口，见 main.go (line 36) 与 model.go (line 106)。



Session 数据结构只保存 `messages/mode/plan`，没有 `report` 字段，见 store.go (line 24)

~~~go
type Session struct {
	ID        string            `json:"id"`
	Workspace string            `json:"workspace"`
	CreatedAt time.Time         `json:"created_at"`
	UpdatedAt time.Time         `json:"updated_at"`
	Messages  []llm.Message     `json:"messages"`
	Mode      planpkg.AgentMode `json:"mode,omitempty"`
	Plan      planpkg.State     `json:"plan,omitempty"`
}
~~~



Plan 状态字段只覆盖 `goal/summary/steps/next_action`，未形成独立 Report 结构，见 types.go (line 55)

~~~go
type State struct {
	Goal        string    `json:"goal,omitempty"`
	Summary     string    `json:"summary,omitempty"`
	Phase       Phase     `json:"phase,omitempty"`
	UpdatedAt   time.Time `json:"updated_at,omitempty"`
	Steps       []Step    `json:"steps,omitempty"`
	NextAction  string    `json:"next_action,omitempty"`
	BlockReason string    `json:"block_reason,omitempty"`
}
~~~



Runner 的暂停总结是拼接字符串并作为 assistant message 保存，不是结构化 report 对象，见 runner.go (line 426)

~~~go
func (r *Runner) buildStopSummary(sess *session.Session, reason string, executedToolNames []string) string {
	var builder strings.Builder
	builder.WriteString("Paused before a final answer.\n")
	builder.WriteString(reason)
	...
	return builder.String()
}
~~~



### 关键设计点

- 原始日志层：RawRecord（保留原始 JSONL 行，便于回放和审计）types.go:48

~~~go
type RawRecord struct {
	LineNo    int64           `json:"line_no,omitempty"`
	Timestamp time.Time       `json:"timestamp"`
	Type      TopLevelType    `json:"type"`
	Payload   json.RawMessage `json:"payload"`
}
~~~



- 结构化 payload 层：SessionMetaPayload、TurnContextPayload、EventMessagePayload、ResponseItemPayload、CompactedPayload（对齐你这份日志里的 top-level/subtype）types.go:56

~~~go
type SessionMetaPayload struct {
	ID                    string          `json:"id"`
	ForkedFromID          string          `json:"forked_from_id,omitempty"`
	Timestamp             time.Time       `json:"timestamp"`
	CWD                   string          `json:"cwd,omitempty"`
	Originator            string          `json:"originator,omitempty"`
	CLIVersion            string          `json:"cli_version,omitempty"`
	Source                string          `json:"source,omitempty"`
	ModelProvider         string          `json:"model_provider,omitempty"`
	BaseInstructions      TextPayload     `json:"base_instructions,omitempty"`
	DynamicTools          []DynamicTool   `json:"dynamic_tools,omitempty"`
	RealtimeActive        bool            `json:"realtime_active,omitempty"`
	Effort                string          `json:"effort,omitempty"`
	Summary               string          `json:"summary,omitempty"`
	DeveloperInstructions string          `json:"developer_instructions,omitempty"`
	TruncationPolicy      PolicyPayload   `json:"truncation_policy,omitempty"`
	CollaborationMode     json.RawMessage `json:"collaboration_mode,omitempty"`
}

……
~~~



- 规范化事件层：CanonicalEvent + Query/QueryResult + SessionProjection（支持检索、统计、UI/监控聚合）types.go:190

~~~go
type CanonicalEvent struct {
	SessionID    string            `json:"session_id,omitempty"`
	TurnID       string            `json:"turn_id,omitempty"`
	ThreadID     string            `json:"thread_id,omitempty"`
	Sequence     int64             `json:"sequence,omitempty"`
	Timestamp    time.Time         `json:"timestamp"`
	TopLevelType TopLevelType      `json:"top_level_type"`
	Subtype      string            `json:"subtype,omitempty"`
	Category     EventCategory     `json:"category"`
	Role         string            `json:"role,omitempty"`
	Phase        string            `json:"phase,omitempty"`
	Status       string            `json:"status,omitempty"`
	CallID       string            `json:"call_id,omitempty"`
	ToolName     string            `json:"tool_name,omitempty"`
	Message      string            `json:"message,omitempty"`
	Payload      json.RawMessage   `json:"payload,omitempty"`
	Tags         map[string]string `json:"tags,omitempty"`
}

……
~~~



- 核心接口层：Decoder、Normalizer、Repository、TelemetrySink、Recorder（解耦采集、归一化、存储、指标）types.go:242

~~~go
// Decoder is responsible for parsing JSONL lines into RawRecord + typed payloads.
type Decoder interface {
	DecodeLine(line []byte, lineNo int64) (RawRecord, error)
	DecodePayload(record RawRecord, out any) error
}

// Normalizer projects raw Codex events into canonical events for search/metrics.
type Normalizer interface {
	Normalize(sessionID string, record RawRecord) ([]CanonicalEvent, error)
}

// Repository is the primary storage interface for session observability.
type Repository interface {
	AppendRaw(ctx context.Context, sessionID string, record RawRecord) error
	AppendCanonical(ctx context.Context, events ...CanonicalEvent) error
	Query(ctx context.Context, query Query) (QueryResult, error)
	Projection(ctx context.Context, sessionID string) (SessionProjection, error)
}

// TelemetrySink receives ingestion/storage/query metrics.
type TelemetrySink interface {
	Count(ctx context.Context, metric string, delta int64, labels map[string]string) error
	Gauge(ctx context.Context, metric string, value float64, labels map[string]string) error
	ObserveDuration(ctx context.Context, metric string, value time.Duration, labels map[string]string) error
}

// Recorder glues decoder + normalizer + repository for end-to-end ingestion.
type Recorder interface {
	IngestLine(ctx context.Context, sessionID string, lineNo int64, line []byte) error
	Flush(ctx context.Context) error
}
~~~



[[返回](https://github.com/1024XEngineer/bytemind/wiki/_new#menu)](#menu)

---



## <span id="p5">MCP 尚未接入</span>

### 概述

**当前运行时仍局限在本地工作区与内置工具，尚未形成 MCP 资源接入链路**（server 发现、resource 列取、resource 读取、权限边界）。

### 实况

在 `cmd/` 与 `internal/` 全量 `.go` 文件中检索 `mcp|MCP|list_mcp|read_mcp`，结果为 0。



默认工具集合中没有 MCP 相关工具定义（如 `list_mcp_resources/read_mcp_resource`），见 registry_test.go (line 41)

~~~go
want := []string{
	"apply_patch",
	"list_files",
	"read_file",
	"replace_in_file",
	"run_shell",
	"search_text",
	"update_plan",
	"write_file",
}
~~~



当前 `internal/` 模块目录仅有 `agent/config/llm/plan/provider/session/tools/tui`，未看到 `mcp` 子模块。

[[返回](https://github.com/1024XEngineer/bytemind/wiki/_new#menu)](#menu)

---



## <span id="p6">扩展入口未成型（profile/skills/agent/plugin 接线不足）</span>

### 概述

**代码里已有 skills 的提示词占位，但缺少从配置到运行时的完整扩展接线**，包括 profile、skills registry、plugin 入口。

### 实况

配置结构仅包含 provider、审批、会话目录等基础项，没有 profile/skills/plugin 配置字段，见 config.go (line 12)

~~~go
type Config struct {
	Provider       ProviderConfig `json:"provider"`
	ApprovalPolicy string         `json:"approval_policy"`
	MaxIterations  int            `json:"max_iterations"`
	SessionDir     string         `json:"session_dir"`
	Stream         bool           `json:"stream"`
}
~~~



提示词输入里虽有 `Skills` 字段，但属于模板能力占位，见 prompt.go (line 43)

~~~go
type PromptInput struct {
	Workspace        string
	ApprovalPolicy   string
	ProviderType     string
	Model            string
	MaxIterations    int
	Mode             string
	Platform         string
	Now              time.Time
	Plan             planpkg.State
	RepoRulesSummary string
	Skills           []PromptSkill
	OutputContract   string
}
~~~



Runner 组装 system prompt 时没有注入 Skills 数据来源（`PromptInput` 仅传入 workspace/plan/mode 等），见 runner.go (line 112)

~~~go
Content: systemPrompt(PromptInput{
	Workspace:      r.workspace,
	ApprovalPolicy: r.config.ApprovalPolicy,
	ProviderType:   r.config.Provider.Type,
	Model:          r.config.Provider.Model,
	MaxIterations:  r.config.MaxIterations,
	Mode:           mode,
	Plan:           planpkg.CloneState(sess.Plan),
}),
~~~



CLI/TUI 命令面中也没有 `/skills`、`/mcp`、`/plugin` 入口命令。

[[返回](https://github.com/1024XEngineer/bytemind/wiki/_new#menu)](#menu)

---



## <span id="p7">语义工具链偏弱（LSP 等）</span>

### 概述

**当前工具能力以文件级与文本级为主，缺少符号级、语义级代码理解能力**（如 definition/references/diagnostics/workspace symbols）。

### 实况

默认工具清单只覆盖文件与命令执行基础能力，不包含语义分析工具，见 registry_test.go (line 41)

~~~go
want := []string{
	"apply_patch",
	"list_files",
	"read_file",
	"replace_in_file",
	"run_shell",
	"search_text",
	"update_plan",
	"write_file",
}
~~~



**工具语义对模型的影响**



`search_text` 的实现是逐行 `strings.Contains` 文本匹配，不是语义索引，见 search_text.go (line 105)

~~~go
if strings.Contains(haystack, needle) {
	matches = append(matches, match{
		Path: filepath.ToSlash(mustRel(execCtx.Workspace, path)),
		Line: lineNumber,
		Text: text,
	})
}
~~~



在 `cmd/` 与 `internal/` 全量 `.go` 文件中检索 `lsp|diagnostic|references|workspace symbol`，未发现对应实现入口。

[[返回](https://github.com/1024XEngineer/bytemind/wiki/_new#menu)](#menu)