# 第9章：内容工厂流水线

## 9.1 内容工厂的定位

内容生产是 OPC 模式下最成熟的业务场景之一。我们的目标是：**Daniel 每天只做 3 件事（选题、审稿、确认发布），其余全部自动化。**

每日产出目标：每平台至少 3 篇高质量内容（≥9 篇/天）。

发布时段：主要 21:00-23:00 / 备用 12:00-13:00。

## 9.2 内容工厂架构

### 整体流水线

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌─────────────┐
│  热点采集    │ →  │  选题推荐     │ →  │  内容生成    │ →  │  平台发布    │
│  小data     │    │  小content    │    │  小content   │    │  多平台 Skill │
│  08/12/20h  │    │  09:30        │    │  21-22h      │    │  21-22h      │
└─────────────┘    └──────────────┘    └─────────────┘    └─────────────┘
       ↓                   ↓                   ↓                   ↓
   hotpool/          topic-picks/       content-output/      platform draft
   YYYY-MM-DD.json   YYYY-MM-DD.md      YYYY-MM-DD.md
```

### 团队分工

```
小data:    热点采集 + 数据清洗 + 数据源维护
小research: 话题深度调研 + 素材收集
小content: 内容生成 + 文案优化 + 平台适配
小pm:      流程协调 + 质量验收
小market:  发布策略 + 渠道优化
```

## 9.3 热点采集系统

### content-source-aggregator

位置：`~/clawd/skills/content-source-aggregator/`

主脚本：`scripts/fetch_all.py`

数据源优先级：

**科技类（≥70%）**
- Reddit → GitHub Trending → HackerNews → ArXiv → YouTube
- 关键词加权：AI、LLM、AGI、GPU、模型、开源、Agent

**非科技类（≤30%）**
- Reddit → 微博 → 知乎 → 头条

**输出格式**：`~/clawd/workspace/content-pipeline/hotpool/YYYY-MM-DD.json`

```json
[
  {
    "source": "hackernews",
    "title": "OpenAI releases GPT-5 with reasoning capabilities",
    "url": "https://...",
    "score": 892,
    "category": "tech",
    "fetched_at": "2026-04-08T08:00:00+08:00"
  }
]
```

### Cron 调度

热点采集每天执行 3 次（08:00、12:00、20:00），对应信息报的午版和晚版。

```json
{
  "name": "📰 每日热点信息报（午/晚）",
  "schedule": {"expr": "0 8,12,20 * * *"},
  "timeoutSeconds": 1200
}
```

采集完成后，数据同时用于：
1. 生成热点信息报（推送到 DailyNews 群）
2. 作为选题推荐的素材池

## 9.4 内容生成流程

### 选题推荐（09:30）

基于热点池数据，content agent 生成 Top 5 选题建议：

```
📋 今日选题推荐 | 04-08
━━━━━━━━━━━━━━━━━━

1. [科技] GPT-5 推理能力实测：与 Opus 4.6 对比
   热度：⭐⭐⭐⭐⭐ | 来源：HackerNews
   角度：实际 benchmark 数据 + 成本分析

2. [科技] 开源模型 Qwen3.5 部署指南
   热度：⭐⭐⭐⭐ | 来源：GitHub Trending
   角度：8GB Mac 可跑的实用教程
```

Daniel 看到 09:30 的选题推荐后，决定今天写什么。

### 内容生成（21:00-22:00）

根据 Daniel 确认的选题，content agent 依次生成：

1. **小红书图文**（21:00）— 短图文，适合快速传播
2. **公众号长文**（21:30）— 深度文章，适合 SEO
3. **抖音短视频脚本**（22:00）— 视频脚本 + 字幕

### Prompt 模板设计

每个平台有专属的 content-style-guide 和模板：

```
~/clawd/skills/xhs-smart-publisher/
├── templates/
│   ├── tech-news.md        # 科技新闻模板
│   ├── tutorial.md         # 教程模板
│   ├── opinion.md          # 观点模板
│   ├── comparison.md       # 对比评测模板
│   ├── daily-tip.md        # 每日技巧模板
│   └── story.md            # 故事模板

~/clawd/skills/wechat-mp-publisher/
├── templates/
│   ├── deep-dive.md        # 深度分析模板
│   └── weekly-review.md    # 周报模板
```

**模板核心要素**：

以小红书模板为例：
```markdown
# 科技新闻模板

## 标题公式
[数字/冲突词] + [核心关键词] + [情绪钩子]
示例：「5分钟看懂GPT-5，这次真的不一样」

## 正文结构（5段式）
1. 钩子（1-2句，制造悬念）
2. 背景（3-5句，关键事实）
3. 核心亮点（用 emoji + 短句）
4. 对普通人的影响（实用角度）
5. 互动引导（提问/投票）

## 标签规则
- 3-5 个标签
- 1 个大标签（#AI）+ 2-3 个精准标签 + 1 个情绪标签

## AI 合规标注
文末必须加：🤖 本文由 AI 辅助创作
```

## 9.5 多平台发布

### 5 平台 Skill 矩阵

| 平台 | Skill | 发布方式 | 草稿模式 | 脚本 |
|------|-------|----------|----------|------|
| 小红书 | xhs-smart-publisher | Playwright | ✅ | publish.py (221 行) |
| 公众号 | wechat-mp-publisher | API | ✅ | api_publish.py (585 行) |
| 抖音 | douyin-smart-publish | Playwright | ✅ | publish.py (332 行) |
| 知识星球 | zsxq-publisher | API | ✅（直接发布） | 3 脚本 (448 行) |
| 掘金 | juejin-smart-publish | Playwright+API | ✅ | publish.py (357 行) |

**总计**：39 个文件，8 个 Python 脚本（1943 行），18 个模板。

### 草稿模式的工作流

```
小content 生成内容
    ↓
平台 Skill 自动上传到平台草稿箱
    ↓
Daniel 在平台草稿箱中审查
    ↓
Daniel 确认发布（手动在平台操作）
```

这个设计的关键在于：**Agent 可以写，但不能发**。最终发布权在 Daniel 手里。

### Cron 流水线时序

```
20:20  MediaClaw daily xhs cover prep   → 生成小红书封面
21:00  daily-xhs-content                → 小红书图文（announce 给 Daniel）
21:30  daily-gzh-content                 → 公众号长文（announce 给 Daniel）
22:00  daily-douyin-content               → 抖音短视频（announce 给 Daniel）
```

**已知问题**：
1. `daily-gzh-content` 频繁打满 900s timeout → 需要拆任务
2. 封面生成失败会影响后续内容发布 → 需要依赖管理
3. 21:00-22:00 三个内容任务密集 → 可能资源竞争

## 9.6 MediaClaw 架构

MediaClaw 是我们正在开发的内容生产自动化框架，目标是把散落的 Skill 和 Cron 整合成统一管线。

当前进度：R3/5，已完成基础架构和 3 个平台集成。

### 核心组件

```
MediaClaw
├── 热点采集引擎（content-source-aggregator）
├── 选题决策模块（基于热点数据 + Daniel 偏好）
├── 内容生成引擎（多平台适配 + 模板系统）
├── 封面生成（relay-image-gen + content-cover-gen）
├── 发布调度器（5 平台 Skill 编排）
└── 质量评分（待开发）
```

### 质量评分系统（计划中）

目标：对每篇生成的内容自动评分，低于阈值的自动退回修改。

评分维度（计划）：
- **信息密度**：有效信息 / 总字数
- **原创性**：与热点源的去重率
- **平台适配度**：是否符合该平台的内容风格
- **可读性**：句子长度、段落结构、emoji 使用
- **互动潜力**：标题吸引力、互动引导完整性

## 9.7 封面生成

### content-cover-gen Skill

位置：`~/clawd/skills/content-cover-gen/`

核心：
- 12 种视觉隐喻速查
- 5 要素提示词公式（主体 + 场景 + 光线 + 风格 + 尺寸）
- 7 平台规格适配

### relay-image-gen Skill

位置：`~/.openclaw/skills/relay-image-gen/`

Provider fallback 优先级：
1. **boluobao** → Gemini 3 Pro
2. **Google AI Studio** → Imagen 4.0
3. **xingjiabi** → 各种图像模型（常饱和）

## 9.8 内容工厂的关键经验

1. **流水线化是一切的基础**。没有流水线，每篇内容都是手工活，不可扩展。
2. **平台 Skill 必须用草稿模式**。自动发布是危险的——Agent 的审美判断不如人。
3. **封面和内容必须解耦**。封面生成可能失败，不能阻塞内容发布流程。
4. **Prompt 模板比模型能力更重要**。好的模板让 glm-5.1 写出好内容，差模板让 opus 写出垃圾。
5. **数据驱动的选题 > 拍脑袋选题**。热点池的数据让选题有据可依，不依赖"感觉"。
6. **平台差异要尊重**。小红书重图片和标签，公众号重深度和排版，抖音重节奏和字幕。一篇内容通吃所有平台是偷懒。

---

*下一章：[第10章：踩过的坑与经验教训](10-lessons-learned.md)*
