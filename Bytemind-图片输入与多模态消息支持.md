# 1. 核心原则
1. 内部消息模型统一为 Message + Part，Provider 只做映射，不反向污染领域层。
2. 图片永不直接写入会话正文，timeline只存 image_ref。
3. 发送前再展开二进制，发送后不再保留长生命周期引用（由 GC 回收）。
4. 同一条消息允许多 Part（text + image_ref + tool_* + thinking）。
5. 所有入口统一走校验器与错误码映射。

# 2. 架构分层
1. 领域层：统一内部模型（Message/Part/Tool）。
2. 资源层：二进制资产管理（图片不直接写入会话正文）。
3. Provider 层：官方 Go SDK 适配（OpenAI/Anthropic）。
4. 适配层：统一 InternalRequest/StreamEvent/ErrorCode 协议。
5. 存储层：Conversation{meta,timeline,assets} 持久化。

# 3. 统一领域模型
type Role string
const (
    RoleSystem    Role = "system"
    RoleUser      Role = "user"
    RoleAssistant Role = "assistant"
)

type PartType string
const (
    PartText       PartType = "text"
    PartImageRef   PartType = "image_ref"
    PartToolUse    PartType = "tool_use"
    PartToolResult PartType = "tool_result"
    PartThinking   PartType = "thinking"
)

type AssetID string

type Message struct {
    ID        string      `json:"id"`
    Role      Role        `json:"role"`
    Content   []Part      `json:"content"`
    CreatedAt string      `json:"created_at"`
    Meta      MessageMeta `json:"meta,omitempty"`
}

// one-of: 同一 Part 只允许一个 payload 非空
type Part struct {
    Type       PartType        `json:"type"`
    Text       *TextPart       `json:"text,omitempty"`
    Image      *ImagePartRef   `json:"image,omitempty"`
    ToolUse    *ToolUsePart    `json:"tool_use,omitempty"`
    ToolResult *ToolResultPart `json:"tool_result,omitempty"`
    Thinking   *ThinkingPart   `json:"thinking,omitempty"`
}

type TextPart struct {
    Value string `json:"value"`
}

// 只存“引用键”，不存图片细节
type ImagePartRef struct {
    AssetID AssetID `json:"asset_id"`
}


# 4. 会话与资产分离

type Conversation struct {
    Meta     ConversationMeta `json:"meta,omitempty"`
    Timeline []Message        `json:"timeline"`  // 只存语义
    Assets   ConversationAssets `json:"assets,omitempty"` // 本地扩展元数据，不参与模型语义
}

type ConversationAssets struct {
    Images map[AssetID]ImageAssetMeta `json:"images,omitempty"` // key=asset_id
}


type ImageAssetMeta struct {
    ImageID   int    `json:"image_id"`           // UI: [Image #N]
    MediaType string `json:"media_type"`
    FileName  string `json:"file_name,omitempty"`
    CachePath string `json:"cache_path"`         // 相对路径
    // SHA256    string `json:"sha256"`  //非必须
    ByteSize  int64  `json:"byte_size"`
    Width     int    `json:"width,omitempty"`
    Height    int    `json:"height,omitempty"`
}
规则：Timeline 中绝不出现 base64。

# 5. 统一内部适配契约
type InternalRequest struct {
    Model    string
    Messages []Message
    Tools    []ToolSpec
    Stream   bool
}

type StreamEventType string

const (
    EventTextDelta StreamEventType = "text_delta"
    EventToolUse   StreamEventType = "tool_use"
    EventThinking  StreamEventType = "thinking"
    EventDone      StreamEventType = "done"
    EventError     StreamEventType = "error"
)

type StreamEvent struct {
    Type    StreamEventType
    Text    string
    ToolUse *ToolUsePart
    Err     *ProviderError
}

type ProviderClient interface {
    Chat(ctx context.Context, req InternalRequest) (<-chan StreamEvent, error)
}

# 6. Provider 映射策略
1. OpenAI 路径固定：Chat Completions + content[]，图片映射为 image_url(data URL)。
2. Anthropic 路径固定：messages.content[]，图片映射为 image(source: base64)。
3. tool_use/tool_result/thinking 在适配层双向映射到统一 Part。
4. 上层不直接依赖 SDK 类型。

# 7. ImageStore 
type ImageStore interface {
    PutImage( ctx context.Context, in PutImageInput) (ImageMeta, error)
    GetImageByAssetID( ctx context.Context, sessionID string, assetID AssetID) (ImageBlob, error)
    DeleteSessionImages( ctx context.Context, sessionID string) error
    GC( ctx context.Context, keepSessionIDs []string, olderThan time.Time) error
}
目录规范：<config>/image-cache/<sessionId>/<imageId>.<ext>
写入规范：临时文件 + fsync + rename 原子提交。
安全规范：读取时做 clean + 前缀校验，拒绝路径穿越。

# 8. 输入链路
1. 粘贴分类器：Paste+非空、Paste+空、普通输入。
2. Paste+空 触发剪贴板读图。
3. 拖拽路径自动识别多图，生成 [Image #N] 占位符。
4. 提交前解析占位符，只发送仍被引用图片。
5. 删除占位符后自动 orphan 清理（内存引用清理，缓存延迟 GC）。

# 9. 校验器（强约束）
1. ValidatePart: one-of、字段完整性。
2. ValidateMessage: content 非空、role 合法、part 合法。
3. 角色约束：
  - system: text
  - user: text/image_ref/tool_result
  - assistant: text/tool_use/thinking
4. 图片约束：格式白名单、尺寸限制、base64 编码后上限。
5. 校验时机：入队前、落盘前、发送前。

# 10. 能力系统（ModelCapabilities）
1. SupportsVision、SupportsToolUse、SupportsThinking。
2. 来源：静态注册表 + 配置覆盖 + 运行时学习缓存。
3. 策略：优先软降级，不硬崩溃。
4. 例：模型不支持 thinking 时自动降级为普通 text。

# 11. 错误归一化（最终错误码）
1. image_too_large
2. unsupported_image
3. asset_not_found
4. clipboard_unavailable
5. image_decode_failed
6. rate_limited
7. invalid_tool_call
8. unknown
规则：UI 仅消费统一错误码和建议动作，不依赖 provider 原始文案。

# 12. 完成态验收标准
1. 一条用户消息可稳定携带 text + 多图。
2. OpenAI/Anthropic 两 provider 流式与非流式均可用。
3. 会话文件中无 base64 膨胀。
4. 图片缓存可回收、可恢复、丢失可降级。
5. 错误码统一，UI 提示一致。