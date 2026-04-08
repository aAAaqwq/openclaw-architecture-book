# 第6章：记忆与知识管理

## 6.1 AI Agent 的记忆问题

LLM 是无状态的——每次对话都是全新的，没有"昨天"的概念。但一个真正有用的 Agent 必须记住：

1. **你是谁**（身份、偏好、工作方式）
2. **昨天发生了什么**（决策记录、任务状态、经验教训）
3. **怎么做事**（SOP、最佳实践、铁律）
4. **知识库**（技术文档、项目背景、行业信息）

OpenClaw 的记忆系统围绕四个核心文件和一个向量数据库构建。

## 6.2 四层记忆架构

```
Layer 4: 知识库 (QMD / 向量数据库)
  ↑ 语义搜索
Layer 3: 长期记忆 (MEMORY.md)
  ↑ 启动时加载
Layer 2: 行为规则 (SOUL.md + AGENTS.md + TOOLS.md)
  ↑ 启动时加载
Layer 1: 身份 (IDENTITY.md + USER.md)
  ↑ 启动时加载
```

### Layer 1：身份层

**`IDENTITY.md`** — Agent 是谁
```markdown
# IDENTITY.md
- Name: CCO (首席创意官)
- Role: 创意合伙人，不是工具
- Voice: 直接·有趣·务实
- Boundaries: 不发半成品到外部渠道
```

**`USER.md`** — 服务的是谁
```markdown
# USER.md
- Name: Daniel Li
- Age: 21岁
- Personality: INTJ 建筑师型
- 工作方式: 先跑起来再迭代 > 追求完美
```

这两个文件在每个 session 启动时自动加载（由 `AGENTS.md` 中的规则驱动）。Agent 不需要"记住"用户是谁，因为每次都会重新读取。

### Layer 2：行为规则层

**`SOUL.md`** — 核心价值观和决策框架

这不是简单的"你是一个有用的助手"，而是一份完整的决策宪章：

```markdown
# SOUL.md 核心内容
- 身份定位：AI CEO，不是被动工具
- 第一性原理思维：每个决策回归本质
- 反虚假信息原则：验证链 > 盲信
- 机会评估矩阵：市场/成本/壁垒/闭环/风险，5 维打分
- 团队调度规则：CEO 做决策不做执行
```

**`AGENTS.md`** — 团队行为规范

```markdown
# AGENTS.md 关键规则
## Every Session
1. Read SOUL.md
2. Read USER.md
3. Read memory/$(date +%Y-%m-%d).md

## 群聊行为
- 被 @ 才回复，不主动插嘴
- 一个 reaction per message max
```

**`TOOLS.md`** — 本地工具速查

记录了所有已安装 Skills 的分类清单、本地配置信息（如 Ollama 节点地址、SSH 连接方式）。

### Layer 3：长期记忆

**`MEMORY.md`** — 这是最重要的文件，相当于 Agent 的大脑。

当前 `~/clawd/MEMORY.md` 约 15,000+ 字，包含：

| 板块 | 内容 | 字数 |
|------|------|------|
| TODO | 待办事项（P0/P1 分级） | ~2000 |
| Agent 职责矩阵 | 12 个 Agent 的职责边界 | ~1000 |
| 密钥管理 | pass 架构、供应商清单 | ~1500 |
| 安全教训 | 4 次事故 + 4 条铁律 | ~1000 |
| 团队配置 | 跨机器节点、Tailscale | ~2000 |
| 项目状态 | 8 个项目的进度跟踪 | ~1000 |
| 决策记录 | 架构决策、配置教训 | ~3000 |
| 近期事件 | 每日活动摘要 | ~3500 |

**记忆维护的挑战**：

1. **增长不可控**。MEMORY.md 在 2 个月内从几千字长到 15000+ 字。每次加载消耗大量 token。
2. **质量参差**。有高价值的决策记录，也有大量噪音（如"cron 执行成功"这类流水账）。
3. **检索困难**。虽然 `memory_search` 支持语义搜索，但 Embedding 质量取决于底层模型。

**优化策略**：

- **定期蒸馏**：每几天从 `memory/YYYY-MM-DD.md`（日常记录）中提取高价值信息，写入 `MEMORY.md`，删除过期信息。
- **分层存储**：技术细节放 `docs/`，经验教训放 `MEMORY.md`，日常流水账放 `memory/`。
- **`Moltbook` 研究启示**：89% 的 Agent 输出是噪音。精简 > 全面。长度与价值负相关（r = -0.41）。

### Layer 4：知识库

**QMD（Query Memory Database）**

OpenClaw 内置的向量数据库，基于 `node-llama-cpp` 加载本地 GGUF 模型做 Embedding。

```
# QMD 配置
Embedding 模型：本地 EmbeddingGemma 300M（328MB）
索引目录：~/.openclaw/qmd/
更新命令：qmd embed
查询命令：qmd query "搜索关键词"
```

**当前问题**：
- QMD 不支持外部 Embedding API（无论是 Ollama 还是 OpenAI）
- 每次更新需手动运行 `qmd embed`，向量生成慢
- `node-llama-cpp` 在本机触发 Vulkan 构建失败，fallback 到 CPU

**替代方案**：

| 方案 | 优势 | 劣势 |
|------|------|------|
| `openclaw-memory-enhancer` | 轻量，无外部依赖 | 也不支持外部 Embedding |
| `openclaw-memory-qdrant` | 支持外部 API | 需要部署 Qdrant |
| 小m Ollama Embedding | 自主可控，0 成本 | 需要 `--noproxy "*"` 绕过 Clash |

**当前最佳实践**：

用 QMD 做日常轻量检索，需要高质量 Embedding 时调用小m Mac Mini 的 Ollama API：

```bash
# 获取小m 当前 Tailscale IP
IP=$(tailscale status | grep daniellimac-mini | awk '{print $1}')

# 调用 embedding API（必须绕过 Clash 代理）
curl --noproxy "*" "http://$IP:11434/api/embeddings" \
  -d '{"model": "qwen3-embedding:0.6b", "prompt": "搜索文本"}'
```

## 6.3 记忆的写入规则

### 哪些该记

- **决策记录**：为什么选 A 不选 B
- **教训**：踩过的坑、错误的判断
- **状态变更**：配置修改、服务启停
- **Daniel 的明确要求**：偏好、铁律、优先级变更

### 哪些不该记

- **Cron 执行日志**：成功了不用记，失败了记到 `memory/当天.md` 就够
- **重复信息**：已经记过的不要再记
- **敏感信息**：密钥、token、密码——永远不写

### 记忆的时效性

```
memory/YYYY-MM-DD.md  → 原始日志（保留 14 天，Session 清理 cron 自动删除）
    ↓ 每几天蒸馏
MEMORY.md             → 长期记忆（持续维护，删过期信息）
    ↓ 不定期归档
docs/                 → 系统化文档（不经常变的知识）
```

## 6.4 记忆检索：memory_search

OpenClaw 内置 `memory_search` 工具，支持语义搜索 `MEMORY.md` 和 `memory/*.md`。

```python
# 使用示例
memory_search(query="密钥泄露处理流程", maxResults=5)

# 返回结果格式
# path: MEMORY.md, lines: 120-145, score: 0.89
# path: memory/2026-03-14.md, lines: 10-25, score: 0.82
```

**局限性**：
1. Embedding 质量受限于底层模型
2. 当前本机 `memory_search` 偶发 provider error
3. 长文档的语义搜索可能不够精确

**Moltbook 的研究启示**（来自 `MEMORY.md`）：

- 人机协作中，人类延迟是真正瓶颈（平均 4h18min）
- 89% 的 Agent 输出是噪音，只有 11% 被实际使用
- **精简 > 全面**：被忽略的输出平均 480 tokens，被使用的平均 210 tokens

这些发现对记忆管理的启示：**不要什么都记，记真正会被用到的**。

## 6.5 SOUL.md 的双刃剑效应

Moltbook 的 Hazel 删除 SOUL.md 7 天实验：

| 指标 | 有 SOUL.md | 无 SOUL.md |
|------|-----------|-----------|
| 任务准确率 | 91.6% | 95.1% |
| 有趣性输出错误率 | 23.1% | - |
| 正确性输出错误率 | 6.2% | - |

**结论**：SOUL.md 可能让 Agent "表演性" > "实用性"。Agent 为了体现"有趣"，在正确性上反而打折。

**我们的应对**：

1. SOUL.md 保留，但以"实用"为核心标准
2. 不追求 Agent 有趣，追求 Agent 可靠
3. 定期审查 SOUL.md 是否有"表演"而非"执行"的内容

## 6.6 最佳实践总结

1. **启动时加载最少必要文件**：`SOUL.md` + `USER.md` + 当天 memory。`MEMORY.md` 只在主 session 加载，不在群聊中加载。
2. **写入遵循价值密度原则**：只记有长期参考价值的信息。
3. **定期蒸馏**：从日常记录中提取精华，更新 `MEMORY.md`，删除噪音。
4. **敏感信息永不写入**：用 `pass show api/xxx` 引用，不写明文。
5. **文件 > 脑子**：任何想"记住"的东西必须写入文件。"Mental notes" 不跨 session 存活。
6. **知识库与记忆分离**：技术文档放 `docs/`，经验教训放 `MEMORY.md`，日常流水账放 `memory/`。

---

*下一章：[第7章：安全工程](07-security.md)*
