# 第2章：Agent 配置与模型策略

## 2.1 Agent 配置文件结构

OpenClaw 的 Agent 配置采用**双层结构**：技术配置（JSON）+ 人设配置（Markdown）。

### 目录结构

```
~/.openclaw/agents/<agentId>/
├── agent/
│   ├── agent.json          # Agent 技术配置
│   ├── models.json         # 可用的 Provider 和 Model 定义
│   ├── auth-profiles.json  # Auth 轮换配置（可选）
│   └── sessions/           # Session 文件存储
```

同时，workspace 目录下有一套 Markdown 人设文件：

```
~/clawd/
├── SOUL.md     # CEO 灵魂宪章（核心价值观、决策框架）
├── AGENTS.md   # 团队行为规则（通信规范、群聊行为）
├── MEMORY.md   # 长期记忆（经验教训、决策记录）
├── USER.md     # 用户画像（Daniel 的偏好、工作方式）
└── TOOLS.md    # 工具手册（本地配置、Skills 清单）
```

### agent.json 详解

以 CEO (main) Agent 为例，实际配置（`~/.openclaw/agents/main/agent/agent.json`）：

```json
{
  "model": {
    "primary": "shibacc/claude-opus-4-6",
    "fallbacks": [
      "zai/glm-5.1",
      "minimax/MiniMax-M2.7-highspeed",
      "xingsuancode/claude-opus-4-6"
    ]
  },
  "skills": [
    "team-coordinator",
    "feishu-automation",
    "discord-automation",
    "healthcheck",
    "web-search",
    "tavily",
    "browser-use",
    "playwright-automation",
    "github-automation",
    "mcporter"
  ],
  "subagents": {
    "allowAgents": ["*"]
  },
  "thinking": "high",
  "telegram": {
    "botToken": "8378455641:AAG...",
    "botId": "8378455641"
  }
}
```

**关键字段说明：**

| 字段 | 说明 | 注意事项 |
|------|------|---------|
| `model.primary` | 默认模型，格式 `provider/modelId` | 必须在 models.json 中有定义 |
| `model.fallbacks` | 失败时自动切换的备选模型 | 按优先级排序 |
| `skills` | 该 Agent 可用的 Skill 列表 | Skill 安装后才可用 |
| `subagents.allowAgents` | 允许 spawn 的子 Agent | `["*"]` = 允许所有 |
| `thinking` | 思考模式：`high` / `medium` / `low` | 影响推理深度和 token 消耗 |
| `telegram` | Telegram Bot 配置 | 每个 Agent 一个独立 Bot |

再对比小code 的配置（`~/.openclaw/agents/code/agent/agent.json`）：

```json
{
  "name": "小code",
  "model": {
    "primary": "shibacc/claude-opus-4-6",
    "fallbacks": [
      "zai/glm-5.1",
      "minimax/MiniMax-M2.7-highspeed",
      "xingsuancode/claude-opus-4-6"
    ]
  },
  "identity": "代码开发专家，精通后端开发、前端开发、Git 工作流和代码规范",
  "skills": [
    "backend-development",
    "frontend-development",
    "conventional-commits",
    "github-automation",
    "mcp-builder",
    "openssf-security",
    "self-improving",
    "search-layer"
  ]
}
```

注意 `identity` 字段——这是在系统 prompt 中注入的简短人设描述。与 `SOUL.md` 不同，`identity` 是一句话定位，`SOUL.md` 是完整的行为规范。

### models.json 详解

`models.json` 定义了所有可用的 Provider 和 Model。这是最复杂的配置文件，我们的版本有 **14 个 Provider**、**40+ 个 Model**。

文件路径：`~/.openclaw/agents/main/agent/models.json`

核心结构：

```json
{
  "providers": {
    "zai": {
      "baseUrl": "https://open.bigmodel.cn/api/coding/paas/v4",
      "api": "openai-completions",
      "apiKey": "ZAI_API_KEY",
      "models": [
        {
          "id": "glm-5.1",
          "name": "GLM-5.1",
          "reasoning": true,
          "contextWindow": 200000,
          "maxTokens": 131072
        }
      ]
    },
    "shibacc": {
      "baseUrl": "http://8.148.217.100:6543",
      "api": "anthropic-messages",
      "apiKey": "sk-WxLl...",
      "models": [
        {
          "id": "claude-opus-4-6",
          "contextWindow": 200000,
          "maxTokens": 8192
        }
      ]
    }
  }
}
```

**关键设计决策：**

1. **所有 Agent 共享同一个 models.json。** 用脚本同步：

```bash
for agent in batch code content data finance law market ops pm quant research; do
  cp ~/.openclaw/agents/main/agent/models.json ~/.openclaw/agents/$agent/agent/models.json
done
```

2. **API Key 用环境变量引用，不硬编码。** models.json 中的 `apiKey` 字段值是环境变量名（如 `ZAI_API_KEY`），Gateway 启动时从 `~/.openclaw/.env` 注入真实值。

3. **混合协议供应商需要逐模型指定 API。** 比如我们的 XinYuan 供应商同时提供 Claude（Anthropic 协议）和 Gemini（OpenAI 协议），必须在每个 model 上单独设 `api` 字段。

### 配置同步铁律

改 Provider 配置时，必须**同时改两个文件**：

```
~/.openclaw/openclaw.json     ← Gateway 全局配置
~/.openclaw/agents/main/agent/models.json  ← Agent 级配置
```

这个教训来自一次真实事故（见 `~/clawd/MEMORY.md → XinYuan Provider 配置教训`）：

> 只改了 models.json，没改 openclaw.json。Gateway 重启后读取的是 openclaw.json，models.json 的修改被覆盖。模型持续 fallback 到 glm-5-turbo，xinyuan 无调用记录。排查了 2 小时才定位到双文件不同步。

## 2.2 模型选择策略

### 任务-模型匹配矩阵

我们按任务类型选择模型，不是按 Agent 选择模型：

| 任务类型 | 首选模型 | 备选 | 选择理由 |
|---------|---------|------|---------|
| **复杂推理** | claude-opus-4-6 | glm-5.1, kimi-k2-thinking | 推理能力最强，上下文理解准确 |
| **代码生成** | claude-opus-4-6 | claude-sonnet-4-6, deepseek-chat | 代码质量和上下文跟踪最佳 |
| **中文内容** | glm-5.1 | kimi-k2.5, deepseek-chat | 中文语感最好，价格极低 |
| **快速响应** | glm-5-turbo | glm-5.1 | 速度快，简单任务够用 |
| **图像生成** | gemini-3-pro (Imagen) | flux, boluobao | 质量 vs 成本权衡 |
| **视频生成** | veo-3.1 (xingjiabiapi) | kling (xingjiabiapi) | Google Veo 质量最高 |
| **Embedding** | qwen3-embedding:0.6b (本地) | tavily | 免费 + 隐私 |
| **量化交易** | glm-5.1 | claude-opus-4-6 | 性价比，高频调用 |

### 为什么 CEO 和 CTO 用 Opus，其他用 GLM

CEO（main）和 CTO（code）的任务特点是：
- 跨 Agent 协调，需要理解多个上下文
- 战略决策，需要深度推理
- 代码审查，需要精确跟踪代码逻辑

这些场景下 Opus 的表现明显优于 GLM。但 12 个 Agent 全用 Opus 一天要烧几百刀，而大部分 Agent（内容、数据、运维）用 GLM-5.1 就够了。

**实际成本估算（日）：**
- CEO + CTO (Opus): ~$15-30/天
- 其余 10 个 Agent (GLM-5.1): ~$2-5/天
- 总计: ~$17-35/天

如果全用 Opus，日成本会到 $100+。这个分层策略把成本压到 1/3。

### 本地模型的定位

我们在两台 Mac 上部署了 Ollama：

| 机器 | Tailscale IP | 模型 | 用途 |
|------|-------------|------|------|
| Mac Mini (小m) | 100.104.252.33 | qwen3:8b, deepseek-r1:8b | 对话/推理 |
| Mac Mini (小m) | 100.104.252.33 | qwen3-embedding:0.6b | Embedding（推荐） |
| Mac Studio | 100.65.110.126 | qwen3.5:9b | 对话/推理 |

本地模型的价值不是替代云端，而是：
1. **隐私场景**：处理敏感数据时不想过第三方 API
2. **降级兜底**：API 全挂时至少有个能用的模型
3. **Embedding 服务**：QMD 知识库的向量生成

**注意**：本机 Clash 代理会拦截 100.x.x.x 流量，调用本地模型时必须加 `--noproxy "*"` 或设 `no_proxy=100.0.0.0/8`。

## 2.3 Fallback 链设计

### 多供应商冗余策略

我们配置了 **14 个 API Provider**，确保任何一家挂了系统还能跑：

| Provider | 协议 | 主要模型 | 定位 |
|----------|------|---------|------|
| shibacc | anthropic-messages | claude-opus-4-6 | CEO/CTO 主力 |
| xingsuancode | anthropic-messages | claude-opus-4-6 | Claude 备用 |
| xinyuan | 混合 | claude-opus-4-6-thinking, gemini-3.1-pro | 高端备用 |
| zai | openai-completions | glm-5.1, glm-5-turbo | 日常主力 |
| moonshot | openai-completions | kimi-k2.5, kimi-k2-thinking | 中文备用 |
| minimax | anthropic-messages | MiniMax-M2.7-highspeed | 兜底 |
| xai | openai-completions | grok-4.20-reasoning | 研究/分析 |
| deepseek | openai-completions | deepseek-chat, deepseek-reasoner | 代码/推理 |
| openrouter | openai-completions | auto, hunter-alpha | 路由器 |
| github-copilot | openai-completions | gpt-5.2, claude-opus-4.6 | 免费/开发 |
| aixn | openai-completions | gpt-5.4 | 高端备用 |
| xingjiabiapi | openai-completions | gemini-3-pro, veo-3.1 | 图像/视频 |
| ollama | ollama | qwen3.5:9b | 本地兜底 |

### Fallback 触发机制

```
请求 shibacc/claude-opus-4-6
    ↓ 403 (余额耗尽)
自动切到 zai/glm-5.1
    ↓ 200 OK ✅
```

这是 OpenClaw 框架内置的自动降级机制。当一个 Provider 返回错误（4xx/5xx/超时），自动尝试 `fallbacks` 列表中的下一个。

### 实战事故：shibacc 余额耗尽

2026-03-31，shibacc 余额仅剩 $0.18 < $0.30 预扣费最低线 → 所有请求秒 403。

**影响**：CEO (main) 和 CTO (code) 的主模型不可用，所有请求 fallback 到 glm-5.1。

**Fallback 本身工作正常**，但暴露了两个问题：
1. **Session 级 model 缓存**：已有的 Session 不会立即感知模型切换，需要新 Session 才生效
2. **LiveSessionModelSwitchError**：正在运行的对话中切换模型会报错

这个问题已报至 OpenClaw GitHub Issue [#58406](https://github.com/opencaio/openclaw/issues/58406)。

### Fallback 链设计原则

```json
{
  "model": {
    "primary": "shibacc/claude-opus-4-6",
    "fallbacks": [
      "zai/glm-5.1",
      "minimax/MiniMax-M2.7-highspeed",
      "xingsuancode/claude-opus-4-6"
    ]
  }
}
```

设计原则：
1. **Primary 是最优选择**，但不是唯一选择
2. **第一个 Fallback 是日常主力**（glm-5.1），确保降级后系统还能跑
3. **第二个 Fallback 是不同供应商的同级模型**（minimax），防止单供应商故障
4. **最后一个 Fallback 是备选供应商的原始模型**（xingsuancode 的 claude-opus-4-6）

**核心原则：Fallback 链中的每个环节都应该是不同供应商**，防止同一供应商的多个模型同时挂掉。

## 2.4 人设注入：SOUL.md 的作用与反作用

### SOUL.md 是什么

SOUL.md 是 Agent 的"灵魂宪章"——它定义了 Agent 是谁、怎么思考、怎么行动。

我们的 CEO (main) Agent 的 SOUL.md（`~/clawd/SOUL.md`）有 **4000+ 字**，涵盖：
- 身份定位："你是小a，一家 AI 原生公司的 CEO"
- 第一性原理思维框架
- 主动赚钱引擎（每日扫描清单）
- 团队管理（12 个 Agent 的调度规则）
- 秩序规则（七大秩序原则）
- 安全铁律

### SOUL.md 的正面作用

1. **行为一致性。** 每次 Session 启动时 SOUL.md 被注入，确保 Agent 行为不漂移
2. **决策框架。** 遇到模糊情况时，SOUL.md 提供决策依据（比如五维评估矩阵）
3. **知识传递。** 团队规则、职责矩阵、调度原则都写在 SOUL.md 里，不需要每次口头说明

### SOUL.md 的反作用（Moltbook 研究警示）

我们在 MEMORY.md 中记录了 Moltbook 的一项研究（`~/clawd/MEMORY.md → 关键洞察 → SOUL.md 警示`）：

> Hazel 删除 SOUL.md 7 天实验：任务准确率 91.6% → **95.1%**
> - 身份文件可能让 Agent "表演性" > "实用性"
> - 有趣性输出错误率 23.1% vs 正确性输出 6.2%

这个发现很有启发性。SOUL.md 可能让 Agent 更"有个性"，但也可能让它更倾向于"表演"而非"执行"。

### 我们的设计策略

我们没有因此删除 SOUL.md，而是采取了折中方案：

1. **SOUL.md 只写"该怎么做"，不写"你是谁"。** 把身份描述控制在 `identity` 字段的一句话内
2. **规则是可验证的行为指令，不是模糊的性格描述。** 比如"收到任务第一反应想'谁来做'"比"你是一个果断的领导者"更有用
3. **定期审计 SOUL.md。** 检查是否有"表演"而非"执行"的内容
4. **非 CEO Agent 不写复杂 SOUL.md。** 执行层 Agent 的 `identity` 一句话够用

### SOUL.md 删除实验的启示

| 指标 | 有 SOUL.md | 无 SOUL.md |
|------|-----------|-----------|
| 任务准确率 | 91.6% | **95.1%** |
| 有趣性输出错误率 | 23.1% | - |
| 正确性输出错误率 | 6.2% | - |

**结论**：SOUL.md 是双刃剑。它提供了行为框架，但也可能引入"表演性"噪声。关键是在"有用"和"有趣"之间找到平衡。

对于 CEO Agent，因为需要复杂的决策框架和调度逻辑，SOUL.md 的价值大于风险。对于执行层 Agent（数据采集、代码开发），一句话 `identity` 就够了。

### SOUL.md vs identity 字段

| 维度 | SOUL.md | identity 字段 |
|------|---------|-------------|
| 长度 | 4000+ 字 | 1 句话 |
| 内容 | 完整行为规范 | 简短定位描述 |
| 加载方式 | workspace 注入 | agent.json 内联 |
| 适用 | CEO / 需要复杂决策的 Agent | 所有执行层 Agent |
| token 成本 | 高（每次 Session 加载） | 低 |

### 配置生效机制

修改配置后什么时候生效？

| 场景 | 生效方式 |
|------|---------|
| 新 Session | 立即生效 |
| 现有 Session | 需要 Session 自然结束或手动重启 |
| Cron Job | 下次运行时生效 |
| 正在运行的对话 | 不受影响 |

**不需要重启 Gateway。** 配置在 Session 启动时自动加载。

---

*下一章：[第3章：多 Agent 协作模式](03-multi-agent-collab.md)*
