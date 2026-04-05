## 1. 改动概览

本次新增并落地三项能力：

1. `Ctrl+F` 提示词历史检索
2. 新用户配置引导（启动时自动检测并分步引导）
3. 全局启动能力（安装后任意目录执行 `bytemind`）

---

## 2. 功能一：`Ctrl+F` 提示词历史检索

### 2.1 设计目标

- 解决历史输入复用效率低的问题。
- 避免只能逐条循环查找的低效交互。
- 支持检索、筛选、选择并一键回填。

### 2.2 功能设计

- 触发方式：在输入框按 `Ctrl+F`。
- 历史来源：`~/.bytemind/cache/prompt_history.jsonl`。
- 记录内容：`timestamp`、`workspace`、`session_id`、`prompt`。
- 检索方式：关键词匹配 + 过滤器。
- 过滤器：
  - `ws:<keyword>`：按工作区过滤
  - `sid:<keyword>`：按会话过滤

### 2.3 面板内操作

- `Ctrl+F` / `Down` / `j`：下一条
- `Ctrl+S` / `Up` / `k`：上一条
- `PgUp` / `PgDn`：翻页
- `Home` / `End`：首条 / 末条
- `Enter`：回填选中 prompt 到输入框
- `Esc`：关闭面板并恢复打开前输入

### 2.4 使用示例

```text
1) 按 Ctrl+F 打开历史检索
2) 输入：fix login ws:bytemind sid:20260405
3) 选择目标记录
4) Enter 回填，继续编辑或直接发送
```

### 2.5 验收标准

- 能打开历史检索面板。
- 输入检索词后结果实时变化。
- Enter 可回填选中记录。
- Esc 可恢复原输入。
- Footer 提示显示 `Ctrl+F history`。

---

## 3. 功能二：新用户配置引导

### 3.1 设计目标

- 降低首次使用门槛。
- 启动时自动检测配置是否可用。
- 检测失败时直接进入可操作的分步引导。

### 3.2 触发条件

启动进入应用后执行 provider 可用性检查，若发生以下任一情况则进入引导：

- 未配置 API Key
- API Key 无效
- 网络不可达
- endpoint/base_url 错误

### 3.3 分步引导流程（核心）

固定 4 步，按顺序输入，每步回车后自动清空输入框并进入下一步：

1. `provider`（`openai-compatible` 或 `anthropic`）
2. `base_url`（示例：`https://api.deepseek.com`）
3. `model`（示例：`deepseek-chat`）
4. `api_key`（输入后立即校验）

### 3.4 交互细节

- 标题状态：`Step x/4: set <field>`
- 输入占位：根据当前步骤动态变化
- 空输入行为：
  - 有当前值则保留当前值
  - 无当前值则按默认策略填充
- 快捷字段输入：支持 `field=value` / `field:value`
  - 示例：`model=deepseek-chat`
- API Key 清洗：自动去掉 `Bearer ` 或 `Authorization: Bearer ` 前缀
- 成功路径：校验通过后自动保存配置并退出引导
- 失败路径：停留在当前步骤并展示错误原因

### 3.5 用户示例

```text
Step 1: openai-compatible
Step 2: https://api.deepseek.com
Step 3: deepseek-chat
Step 4: 粘贴 API Key 并回车
```

### 3.6 兼容性说明

- 引导期间仍支持 `/help`、`/quit`。
- 配置文件路径会在引导面板中提示，便于手动检查。

### 3.7 验收标准

- 不可用配置会自动触发引导。
- 四步流程顺序正确。
- 每步提交后输入框清空。
- key 校验成功后可直接进入聊天。

---

## 4. 功能三：全局启动能力（任意目录执行 `bytemind`）

### 4.1 设计目标

- 解决必须在仓库目录运行 `go run ./cmd/bytemind` 的限制。
- 提供一次安装后全局可用的 CLI 启动方式。

### 4.2 新增命令

```powershell
bytemind install [-to dir] [-name binary-name] [-add-to-path=true|false]
```

### 4.3 默认行为

- 默认安装目录：`~/.bytemind/bin`
- 默认二进制名：
  - Windows：`bytemind.exe`
  - Linux/macOS：`bytemind`
- 默认自动 PATH：`-add-to-path=true`

### 4.4 PATH 自动处理策略

- Windows 下自动写入“用户级 PATH”（去重追加）。
- 若 PATH 已包含安装目录，不重复写入。
- 安装完成后提示“重开终端生效”。

### 4.5 使用方法

首次安装（在仓库目录，或用 `-C`）：

```powershell
go -C "<bytemind仓库路径>" run ./cmd/bytemind install
```

安装完成后：

```powershell
bytemind
```

### 4.6 常见问题

1. `go.mod file not found`

- 原因：在非仓库目录执行 `go run ./cmd/bytemind ...`
- 处理：使用 `go -C <repo_path> run ...` 或先进入仓库目录

2. 安装成功但同窗口 `bytemind` 不识别

- 原因：当前终端会话未刷新 PATH
- 处理：关闭并重开终端；或临时执行

```powershell
$env:Path = "$HOME\.bytemind\bin;$env:Path"
```