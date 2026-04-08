# 附录 D：Skills 安装清单

> 数据来源：`~/clawd/TOOLS.md`、`~/clawd/MEMORY.md`，截至 2026-04-08

## 按功能分类

### 🧠 记忆与认知

| Skill | 来源 | 功能 | 路径 |
|-------|------|------|------|
| openclaw-memory-enhancer | OpenClaw | RAG 语义搜索，长期记忆增强 | `~/.openclaw/skills/` |
| self-improving | OpenClaw | 自我反思 + 自我提升 | `~/.openclaw/skills/` |
| self-reflection | ClawHub | 自我反思模式 | `~/.openclaw/skills/` |

### 🔍 搜索与研究

| Skill | 来源 | 功能 | 路径 |
|-------|------|------|------|
| brave-search | ClawHub | Brave Search API | `~/.openclaw/skills/` |
| summarize | ClawHub | 总结 URLs/PDFs/视频 | `~/.openclaw/skills/` |
| find-skills | ClawHub | 发现更多 skills | `~/.agents/skills/` |

### 📅 生产效率

| Skill | 来源 | 功能 | 路径 |
|-------|------|------|------|
| gog | ClawHub | Google Workspace (Gmail, Calendar, Drive) | `~/.openclaw/skills/` |
| notion | ClawHub | Notion API | `~/.openclaw/skills/` |
| agent-browser | ClawHub | 浏览器自动化 | `~/.openclaw/skills/` |
| weather | OpenClaw | 天气查询 | `~/.openclaw/skills/` |
| healthcheck | OpenClaw | 安全检查 | `~/.openclaw/skills/` |

### ✍️ 内容创作

| Skill | 来源 | 功能 | 路径 |
|-------|------|------|------|
| humanizer | ClawHub | 反 AI 味文案重构器 | `~/.agents/skills/` |
| poster-design-generation | ClawHub | 海报设计生成 | `~/.agents/skills/` |
| content-cover-gen | 自研 | 12 种视觉隐喻 + 5 要素提示词 | `~/clawd/skills/` |
| xhs-writing-coach | 自研 | 爆款 5 段式故事模板 | `~/clawd/skills/` |

### 📕 小红书 XHS（4 个核心 Skill）

| Skill | 路径 | 功能 |
|-------|------|------|
| xhs-smart-publisher | `~/clawd/skills/xhs-smart-publisher/` | 智能发布（Playwright） |
| xhs-writing-coach | `~/clawd/skills/xhs-writing-coach/` | 写作教练 |
| xiaohongshu-workflow | `~/clawd/skills/xiaohongshu-workflow/` | 账号配置、Cookie 管理 |
| xiaohongshu-growth | `~/.agents/skills/` | 运营增长综合 |

### 📢 多平台发布（5 个）

| Skill | 路径 | 发布方式 | 脚本行数 |
|-------|------|----------|---------|
| xhs-smart-publisher | `~/clawd/skills/xhs-smart-publisher/` | Playwright | 221 |
| wechat-mp-publisher | `~/clawd/skills/wechat-mp-publisher/` | API | 585 |
| douyin-smart-publish | `~/clawd/skills/douyin-smart-publish/` | Playwright | 332 |
| zsxq-publisher | `~/clawd/skills/zsxq-publisher/` | API | 448 |
| juejin-smart-publish | `~/clawd/skills/juejin-smart-publish/` | Playwright+API | 357 |

### 🖼️ 图像与视频

| Skill | 来源 | 功能 | 路径 |
|-------|------|------|------|
| relay-image-gen ⭐ | 自研 | 中转图片生成（多 provider fallback） | `~/.openclaw/skills/` |
| relay-video-gen ⭐ | 自研 | 中转视频生成（异步轮询） | `~/.openclaw/skills/` |
| nano-banana-pro | OpenClaw | 图片生成 (Gemini 3 Pro) | `~/.openclaw/skills/` |
| openai-whisper | OpenClaw | 本地语音转文字 | `~/.openclaw/skills/` |

### 💻 开发工具

| Skill | 来源 | 功能 | 路径 |
|-------|------|------|------|
| github | OpenClaw | GitHub CLI 操作 | `~/.openclaw/skills/` |
| coding-agent | OpenClaw | 代码开发 agent | `~/.openclaw/skills/` |
| cli-developer | ClawHub | CLI 开发工具 | `~/.agents/skills/` |

### 🔧 系统运维

| Skill | 来源 | 功能 | 路径 |
|-------|------|------|------|
| key-rotation | 自研 | 密钥轮换 | `~/.openclaw/skills/` |
| pre-push-security-scan | 自研 | 推送前安全扫描 | `~/clawd/skills/` |
| api-quota-monitor | 自研 | API 余额监控 | `~/.openclaw/skills/` |
| skill-config-checker | 自研 | Skills 配置检索 | `~/clawd/skills/` |
| mcporter | OpenClaw | 跨机器通信 | `~/.openclaw/skills/` |
| node-connect | OpenClaw | 节点连接 | `~/.openclaw/skills/` |
| tailscale-operator | 自研 | Tailscale 操作 | `~/.openclaw/skills/` |

### 📊 数据采集

| Skill | 来源 | 功能 | 路径 |
|-------|------|------|------|
| content-source-aggregator | 自研 | 多源热点采集 | `~/clawd/skills/` |
| polymarket-profit | 自研 | Polymarket 交易 | `~/clawd/skills/` |
| a-fund-monitor | 自研 | A股基金监控 | `~/clawd/skills/` |
| ssh-manager | 自研 | SSH 远程执行 | `~/clawd/skills/` |

## 各 Agent Skills 分配

| Agent | Skills 数 | 关键 Skills |
|-------|----------|-------------|
| ops | 4 | linux-service-triage, sysadmin-toolbox, healthcheck, docker-essentials |
| code | 6 | backend-dev, frontend-dev, github-automation, mcp-builder |
| quant | 13 | polymarket-profit, browser-use, crypto-signal, arbitrage-finder |
| research | 8 | arxiv, web-scraping, content-research, tavily, deep-research |
| finance | 5 | xlsx, polymarket-profit, financial-calculator, billing-automation |
| data | 7 | xlsx, pdf, web-scraping, firecrawl, tavily, data-analyst |
| market | 7 | seo, twitter, media-publisher, content-research, paid-ads |
| pm | 2 | project-management, project-planner |
| content | 8 | content-creator, copywriting, viral-content, xhs-coach, content-factory |
| law | 11 | legal-advisor, contract-reviewer, gdpr, pci, customs-trade |
| product | 5 | brand-guidelines, canvas-design, competitor-teardown, self-improving |
| sales | 5 | company-analyzer, competitive-ads, competitor-alternatives, self-improving |

## 安装方式

```bash
# ClawHub 安装
clawdhub install <skill-name>

# ClawHub 限流时用 Git
git clone https://github.com/henryfcb/<skill-name>.git ~/.openclaw/skills/<skill-name>

# 搜索
npx molthub@latest search "关键词"

# 配置检查
python3 ~/clawd/skills/skill-config-checker/scripts/check_configs.py
```
