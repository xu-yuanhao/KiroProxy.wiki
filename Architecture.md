# 架构说明

## 项目结构

kiro_proxy/ ├── init.py # 版本信息 ├── config.py # 配置和模型映射 ├── models.py # 数据模型 (Account, State) ├── kiro_api.py # Kiro API 调用封装 ├── converters.py # 协议转换器 ├── handlers/ │ ├── anthropic.py # Anthropic 协议处理 (支持工具调用) │ ├── openai.py # OpenAI 协议处理 │ ├── gemini.py # Gemini 协议处理 │ └── admin.py # 管理 API ├── web/ │ └── html.py # Web UI HTML └── main.py # FastAPI 应用入口


## 工作流程

┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │ Claude Code │────▶│ KiroProxy │────▶│ Kiro API │ │ Codex CLI │◀────│ (转换协议) │◀────│ │ │ Gemini CLI │ └─────────────┘ └─────────────┘ └─────────────┘


1. 客户端发送请求 (OpenAI/Anthropic/Gemini 格式)
2. KiroProxy 识别协议，转换为 Kiro API 格式
3. 选择可用账号，调用 Kiro API
4. 将响应转换回客户端期望的格式

## 多账号机制

### 账号选择策略

1. **会话粘性**: 同一 `conversation_id` 60秒内使用同一账号
2. **负载均衡**: 新会话轮询选择账号
3. **故障转移**: 429/403 错误自动切换账号

### 状态管理

```python
@dataclass
class Account:
    id: str
    name: str
    token_path: str
    enabled: bool = True
    request_count: int = 0
    error_count: int = 0
    rate_limited_until: float = None
协议转换
OpenAI → Kiro
messages[].role: user/assistant/system
messages[].content: string
Anthropic → Kiro
messages[].role: user/assistant
messages[].content: string | content_block[]
system: string (单独字段)
tools: tool[] (工具定义)
工具调用
KiroProxy 完整支持 Claude 的工具调用流程：

转发工具定义到 Kiro API
解析 tool_use 响应
转发 tool_result 回 Kiro API