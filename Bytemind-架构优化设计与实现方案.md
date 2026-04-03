# Bytemind 架构优化设计与实现方案

## 1. 方案目标

1. 用户零手动配置：首次运行自动创建目录与默认配置。
2. 会话按项目归档：便于定位、恢复、清理。
3. 长期兼容优先：主存储采用稳定的业务会话模型，避免被底层实现细节绑死。
4. 平滑升级：兼容旧 `.json` 会话并支持一次性迁移。

## 2. 最终目录设计

```text
~/.bytemind/
  config.json
  sessions/
    <project-id>/
      <session-id>.jsonl
  logs/
  cache/
  auth/
  migrations/
    state.json
```

Windows 示例：

```text
C:\Users\<用户名>\.bytemind\
  sessions\
    -Users-wheat-Desktop-agents-rs-agent-aquaregia\
      20260403-143012-abcd1234.jsonl
```

设计说明：

1. 单一会话主存储：`.bytemind/sessions/<project-id>/*.jsonl`。
2. 不使用日期多级目录，不引入 `recent.json`，降低复杂度。
3. 运行日志与会话主数据分离：调试信息进入 `logs/`，不污染会话主文件。

## 3. project-id 生成规则

1. 输入：workspace 绝对路径（`Abs + Clean`）。
2. 统一分隔符：`/` 与 `\\` 都转成 `-`。
3. 非安全字符替换为 `-`，连续 `-` 折叠为单个 `-`。
4. Windows 下建议先转小写，避免同目录大小写差异导致多桶。
5. 示例：`/Users/mcell/Desktop/agents-rs/agent-aquaregia` -> `-Users-mcell-Desktop-agents-rs-agent-aquaregia`。

## 4. 会话 JSON 设计（业务会话模型）

### 4.1 存储格式

- 文件：`<session-id>.jsonl`
- 编码：UTF-8
- 规则：一行一个 JSON 对象（append-only）

### 4.2 顶层结构

```json
{
  "v": 1,
  "ts": "2026-04-03T08:10:00.100Z",
  "type": "session_meta",
  "payload": {}
}
```

字段定义：

1. `v`：事件版本，当前固定为 `1`。
2. `ts`：RFC3339Nano 时间戳（UTC）。
3. `type`：业务事件类型（见下表）。
4. `payload`：事件数据。

### 4.3 事件类型（主集）

1. `session_meta`：会话元信息（首行必有）
2. `user_message`：用户消息
3. `assistant_message`：助手消息
4. `tool_call`：工具调用请求
5. `tool_result`：工具调用结果
6. `session_state`：会话状态变化（mode/plan 等）
7. `session_end`：会话结束（可选但推荐）

### 4.4 推荐 payload 字段

- `session_meta`：`session_id`, `project_id`, `workspace`, `mode`, `provider`, `model`
- `user_message`：`message_id`, `content`
- `assistant_message`：`message_id`, `content`, `finish_reason`(optional)
- `tool_call`：`call_id`, `name`, `arguments`
- `tool_result`：`call_id`, `ok`, `output`, `error`(optional), `duration_ms`(optional)
- `session_state`：`mode`(optional), `plan`(optional)
- `session_end`：`reason`, `summary`(optional)

### 4.5 最小示例

```jsonl
{"v":1,"ts":"2026-04-03T08:10:00.100Z","type":"session_meta","payload":{"session_id":"20260403-161000-abcd1234","project_id":"-Users-wheat-Desktop-myrepo","workspace":"/Users/wheat/Desktop/myrepo","mode":"build","provider":"openai-compatible","model":"gpt-5.4-mini"}}
{"v":1,"ts":"2026-04-03T08:10:04.220Z","type":"user_message","payload":{"message_id":"u1","content":"请检查项目架构问题"}}
{"v":1,"ts":"2026-04-03T08:10:08.345Z","type":"assistant_message","payload":{"message_id":"a1","content":"我先扫描配置和会话模块。"}}
{"v":1,"ts":"2026-04-03T08:10:10.410Z","type":"tool_call","payload":{"call_id":"c1","name":"list_files","arguments":{"path":".","limit":200}}}
{"v":1,"ts":"2026-04-03T08:10:10.980Z","type":"tool_result","payload":{"call_id":"c1","ok":true,"output":"listed 126 files","duration_ms":570}}
```

说明：

1. 会话身份信息固定写在 `session_meta`，避免每行重复大量字段。
2. 业务功能（`/sessions`, `/resume`, 展示对话）只依赖上述稳定事件。
3. 调试型高频事件（token 统计、底层运行噪声）不进入主会话文件。

## 5. 配置与启动流程

配置优先级：

`CLI 参数 > 环境变量 > 项目配置 > 用户配置 > 默认值`

启动流程：

1. 解析 `BYTEMIND_HOME`，默认 `~/.bytemind`。
2. 自动创建 `sessions/logs/cache/auth/migrations`。
3. 加载并归一化配置。
4. 执行迁移检查（仅一次）。
5. 创建或恢复会话，开始写入 `.jsonl`。

## 6. 迁移方案（一次性、幂等）

迁移来源：

1. 旧平铺：`~/.bytemind/sessions/*.json`
2. 旧日期分层：`~/.bytemind/sessions/YYYY/MM/DD/*.json`
3. 项目内旧目录：`<workspace>/.bytemind/sessions/*.json`

迁移目标：

`~/.bytemind/sessions/<project-id>/<session-id>.jsonl`

迁移原则：

1. 通过 `migrations/state.json` 记录步骤，避免重复迁移。
2. 目标已存在时跳过并告警，不覆盖。
3. 迁移期支持“读旧写新”；稳定后再移除旧读取分支。

## 7. 代码实现清单

1. `internal/config/config.go`

- 支持 `BYTEMIND_HOME`
- 实现分层配置加载和路径归一化

2. `internal/session/store.go`

- 写入路径改为 `<sessionRoot>/<project-id>/<session-id>.jsonl`
- `Save/Load/List` 适配 JSONL 事件流
- 保留旧 JSON 兼容读取

3. `internal/session/migrate.go`（新增）

- 负责旧结构 -> 新结构迁移

4. `cmd/bytemind/main.go`

- 在 `bootstrap()` 接入目录初始化与迁移触发

5. 测试更新

- `internal/config/config_test.go`
- `internal/session/store_test.go`
- `cmd/bytemind/main_test.go`

6. 文档更新

- `README.md`
- `config.example.json`
- 本方案文档