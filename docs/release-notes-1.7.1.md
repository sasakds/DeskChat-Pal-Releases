# DeskChat Pal 1.7.1 更新说明

## 现在可以接入更多模型接口

模型接口不再只认 OpenAI Chat Completions。DC 现在支持四套协议：

- **OpenAI Chat Completions**：大多数 OpenAI 兼容服务继续使用它，原有接口不受影响
- **OpenAI Responses**：OpenAI、xAI Grok，以及实现了 `/responses` 的兼容网关
- **Anthropic Messages**：Anthropic Claude 和 `/v1/messages` 兼容接口
- **Google Gemini（原生）**：Gemini API 的 `generateContent` 接口

每个模型接口都可以在「设置 → 模型与接口」里单独选择协议。快捷按钮新增了 Anthropic Claude、Google Gemini、xAI Grok、MiniMax、Moonshot Kimi、智谱 GLM、字节豆包（方舟）、腾讯混元、百度千帆、讯飞星火、OpenRouter、SiliconFlow、vLLM，仍保留 OpenAI、DeepSeek、通义千问、Ollama 和 LM Studio。

## 协议差异由 DC 自动处理

- 对话文本和流式输出、工具声明和工具调用、工具结果、图片输入、思考/推理内容，在各协议之间自动转换
- Claude 的签名思考块、Gemini 的 `thoughtSignature` 和工具调用 ID 会临时用于同一轮工具调用，算完后继续交给模型；这些原始内容不会写进本地会话记录
- 模型发现会尽量读取接口返回的上下文窗口和输入模态；如果服务不提供模型列表，可以按模型 ID 手工添加

## 关于 MiniMax

MiniMax 官方同时提供 OpenAI Chat Completions、OpenAI Responses 和 Anthropic Messages 兼容接口，没有必须额外实现的专有聊天协议。DC 的快捷按钮使用 OpenAI Chat Completions，地址为 `https://api.minimax.cn/v1`；如果账号使用 Anthropic 兼容接口，也可以改用 Anthropic Messages 协议。

## 注意事项

- 原有接口的协议默认是 OpenAI Chat Completions；要接入 Claude、Gemini 或 Grok 的原生协议，请在接口行里切换协议并保存
- OpenAI Responses、Anthropic Messages 和 Gemini 原生协议在接口没有返回输出上限时，单次输出默认限制为 8192 token；这样做是为了避免把过高的输出上限发给云端模型导致请求失败
- 如果模型明确拒绝 `temperature` 参数，DC 会自动去掉该参数重试一次
- 本次尚未接入各协议的“原生电脑操作工具”，也还没有用真实厂商账号逐个验收：当前环境没有可用的 OpenAI / Anthropic / Gemini / xAI 等 API Key。协议层已用本地 mock 接口验证；拿到 Key 后，建议先探测模型列表，再试一次普通对话和一次工具调用
- 兼容网关的认证方式、路径和字段可能和官方接口不同；如果某个网关在某个协议下探测失败，优先查看它的 OpenAI 兼容入口，或按供应商文档改写接口地址和协议
