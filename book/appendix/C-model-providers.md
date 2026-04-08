# 附录 C：模型供应商配置清单

> 数据来源：`~/clawd/MEMORY.md` → 密钥管理，截至 2026-04-08

## 供应商总览

| 供应商 | pass 路径 | 环境变量 | API 协议 | 主要模型 | 状态 |
|--------|----------|----------|----------|---------|------|
| ZAI | `api/zai` | `ZAI_API_KEY` | openai-completions | glm-5.1, glm-5 | ✅ 主力 |
| Xingsuancode | `api/xingsuancode` | `XINGSUANCODE_KEY` | anthropic-messages | claude-opus-4-6, claude-sonnet-4-6 | ✅ Fallback |
| Xingjiabiapi | `api/xingjiabiapi` | `XINGJIABIAPI_KEY` | openai-completions | gpt-image-1, kling, veo | ✅ 图像/视频 |
| AIXN | `api/aixn` | `AIXN_API_KEY` | openai-completions | 多种 | ✅ |
| Moonshot/Kimi | `api/kimi` | `MOONSHOT_API_KEY` | openai-completions | kimi-think, kimi | ✅ 中文 |
| Minimax | `api/minimax` | `MINIMAX_API_KEY` | openai-completions | MiniMax-M2.7-highspeed | ✅ Fallback |
| xAI (Grok) | `api/xai` | `XAI_API_KEY` | openai-completions | grok-3 | ✅ |
| WoW | `api/wow` | `WOW_API_KEY` | openai-completions | 多种 | ✅ |
| XinYuan | `api/xinyuan` | `XINYUAN_API_KEY` | anthropic-messages | claude-opus-4-6-thinking | ✅ |
| OpenRouter | `api/openrouter-vip` | `OPENROUTER_API_KEY` | openai-completions | 多种 | ✅ |
| GitHub Copilot | `api/github-copilot` | `GITHUB_COPILOT_KEY` | openai-completions | copilot 模型 | ✅ |
| Google AI Studio | `api/google-ai-studio` | `GOOGLE_AI_STUDIO_KEY` | google | gemini, imagen, veo | ✅ 图像/视频 |
| Boluobao | `api/boluobao` | - | 自定义 | gemini-3-pro | ✅ 图像生成 |
| DeepSeek | `api/deepseek` | `DEEPSEEK_API_KEY` | openai-completions | deepseek-chat, deepseek-reasoner | ✅ |
| Exa | `api/exa` | `EXA_API_KEY` | 自定义 | 语义搜索 | ✅ |
| Perplexity | `api/perplexity` | `PERPLEXITY_API_KEY` | openai-completions | sonar | ✅ AI 搜索 |
| Tavily | `api/tavily` | `TAVILY_API_KEY` | 自定义 | 搜索 | ✅ 网络搜索 |
| Firecrawl | `api/firecrawl` | `FIREFRAWL_API_KEY` | 自定义 | 网页抓取 | ✅ |

## 按用途分类

### 文本对话 / 推理

| 供应商 | 首选模型 | 适用场景 |
|--------|---------|----------|
| ZAI | glm-5.1 | 日常对话、执行任务（最便宜） |
| Xingsuancode | claude-opus-4-6 | 复杂推理、代码 |
| XinYuan | claude-opus-4-6-thinking | 深度推理（thinking 模式） |
| Minimax | MiniMax-M2.7-highspeed | 快速 Fallback |
| DeepSeek | deepseek-chat | 中文、代码 |
| Moonshot | kimi-think | 中文长文、推理 |
| xAI | grok-3 | X/Twitter 相关 |

### 图像生成

| 供应商 | 模型 | 说明 |
|--------|------|------|
| Xingjiabiapi | gpt-image-1, flux | 多种图像模型 |
| Boluobao | gemini-3-pro | 中转 Gemini |
| Google AI Studio | imagen-4.0 | 高质量图像 |

### 视频生成

| 供应商 | 模型 | 说明 |
|--------|------|------|
| Google AI Studio | veo-3.0/3.1 | ⭐ 首选，质量最好 |
| Xingjiabiapi | kling | 备选，经常饱和 |

### Embedding

| 供应商 | 模型 | 说明 |
|--------|------|------|
| 本地 Ollama (小m) | qwen3-embedding:0.6b | 自主可控，0 成本 |
| 本地 QMD | EmbeddingGemma 300M | 内置，328MB |

### 搜索

| 供应商 | 用途 |
|--------|------|
| Tavily | 实时网络搜索 |
| Exa | 语义搜索 |
| Perplexity | AI 搜索 |

## 本地模型（Ollama）

### 小m Mac Mini

| 模型 | 大小 | 用途 |
|------|------|------|
| qwen3-embedding:0.6b | 639 MB | Embedding（推荐） |
| nomic-embed-text:latest | 274 MB | Embedding（英文） |
| qwen3:8b | 5.2 GB | 对话/推理 |
| deepseek-r1:8b | 5.2 GB | 推理 |

API 地址：`http://<TAILSCALE_IP>:11434`

### Daniel Mac Studio

| 模型 | 大小 | 用途 |
|------|------|------|
| qwen3.5:9b | 6.6 GB | 对话/推理 |
| qwen3:0.6b | 523 MB | 快速对话 |
| qwen3-embedding:8b | 4.7 GB | Embedding |
| qwen3-embedding:0.6b | 639 MB | Embedding |

API 地址：`http://100.65.110.126:11434`

## 模型选择速查

| 任务 | 首选 | 备选 |
|------|------|------|
| 复杂推理 | opus-4-6 | glm-5.1, kimi-think |
| 代码 | claude-sonnet-4-6 | kimi, deepseek |
| 中文内容 | kimi, deepseek | glm-5.1 |
| 快速执行 | glm-5.1 | MiniMax |
| 图像 | imagen-4.0 | flux, gemini-3-pro |
| 视频 | veo-3.0/3.1 | kling |
| Embedding | 小m qwen3-embedding:0.6b | QMD 内置 |
