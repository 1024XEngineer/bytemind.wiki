## 1. 背景与问题
当前版本已支持配置加载与会话持久化，但存在 3 个主要问题：

默认会话目录在项目内（<workspace>/.bytemind/sessions），容易污染仓库。
配置发现逻辑偏“单文件命中”，缺少清晰的分层覆盖模型。
会话平铺存储（sessions/*.json）在会话增多后不利于管理和迁移。

## 2. 目标
首次运行“零手动配置”，自动创建所需目录。
建立稳定的配置优先级：CLI > 环境变量 > 项目配置 > 用户配置 > 默认值。
会话改为按日期分层：sessions/YYYY/MM/DD/*.json。
保持兼容：旧配置、旧会话可自动迁移或继续读取。

## 3. 总体方案（三层存储）
用户全局层（长期状态，默认不进 Git）
路径示例（Windows）：%AppData%/bytemind/
存储：config.json、sessions/、logs/、cache/、auth/、migrations/

项目层（项目定制）
路径：<workspace>/.bytemind/project.json（新推荐）
兼容读取：config.json、.bytemind/config.json、bytemind.config.json

运行时层（临时态）
临时文件放系统临时目录，退出可清理。

## 4. 关键设计细节
### 4.1 用户目录解析
目录解析优先级：

BYTEMIND_HOME（显式指定）
Windows：%AppData%/bytemind
Linux/macOS：$XDG_CONFIG_HOME/bytemind 或 ~/.config/bytemind
兼容回退：~/.bytemind

### 4.2 配置加载与覆盖
加载流程：

Default() 生成默认配置。
读取用户全局配置（若存在）。
读取项目配置（按既定候选顺序）。
应用环境变量覆盖。
应用 CLI 参数覆盖（-config/-model/-stream/-max-iterations）。
normalize() 做校验与路径归一化。
说明：-config 仍保持最高优先，且显式文件不存在时直接报错（兼容现有行为）。

### 4.3 会话目录分层
目标结构：
~~~text
sessions/
  2026/
    04/
      03/
        20260403-143012-abcd1234.json
~~~
实现规则：

Session.ID 继续使用现有格式（时间戳+随机后缀）。
Save() 根据 CreatedAt 计算年月日目录并 MkdirAll。
Load(id) 优先按 id 推导路径定位；找不到时回退旧平铺路径与递归查找。
List(limit) 改为递归扫描 sessions 下所有 .json 后按 UpdatedAt 排序。

### 4.4 迁移策略（一次性、幂等）
迁移场景：

旧平铺会话：sessions/*.json -> sessions/YYYY/MM/DD/*.json
旧用户目录：~/.bytemind -> 新规范目录（如 %AppData%/bytemind）
迁移原则：

启动时自动检测并执行。
仅在“目标不存在或为空”时迁移，避免覆盖。
写迁移标记（例如 migrations/state.json）。
迁移失败不阻塞主流程，但输出可见告警。