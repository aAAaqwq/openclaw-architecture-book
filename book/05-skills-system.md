# 第5章：Skills 系统深度实践

## 5.1 Skill 是什么

在 OpenClaw 生态中，**Skill 是 Agent 能力的最小可复用单元**。一个 Skill 就是：

1. 一个 `SKILL.md` 文件（描述何时触发、如何执行）
2. 零个或多个脚本文件（Python/Bash/JS）
3. 零个或多个模板文件（Markdown 模板、配置模板）

```
~/.openclaw/skills/weather/
├── SKILL.md              # 入口：描述 + 触发词 + 执行步骤
└── scripts/
    └── fetch-weather.sh  # 实际执行脚本
```

这比 LangChain 的 Tool 或 AutoGen 的 Function Call 高一层：Skill 不只是"调 API"，而是包含了**完整的任务流程**——从理解用户意图到执行到输出格式化。

## 5.2 Skill 的三层来源

### ClawHub（社区市场）

ClawHub（https://clawhub.ai）是 OpenClaw 官方 Skill 注册表，目前收录约 3425 个 Skills + 602 个 Plugins。

安装方式：
```bash
# 搜索
npx molthub@latest search "web scraping"

# 安装到全局
clawdhub install web-scraping-automation

# 如果 ClawHub rate limit（经常遇到）
git clone https://github.com/henryfcb/<skill-name>.git ~/.openclaw/skills/<skill-name>
```

**踩坑记录**：从 ClawHub 安装的第三方 Skill **可能自带作者的 API Key**。2026-03-14 就踩过这个雷——一个 Skill 里嵌了 Google API Key，推到 GitHub 后触发 Secret Scanning 告警。解决方案：安装任何第三方 Skill 后，必须跑一遍安全扫描：

```bash
grep -rE 'AIza|sk-|ghp_|xoxb-' ~/.openclaw/skills/<new-skill>/ --include='*.py' --include='*.js' --include='*.json'
```

### 自研 Skill

这是我们最重要的 Skill 来源。所有自研 Skill 存放在 `~/clawd/skills/`，按业务功能组织。

关键自研 Skill 清单：

| Skill | 路径 | 功能 |
|-------|------|------|
| `xhs-smart-publisher` | `~/clawd/skills/xhs-smart-publisher/` | 小红书智能发布（Playwright 自动化） |
| `wechat-mp-publisher` | `~/clawd/skills/wechat-mp-publisher/` | 公众号 API 发布 |
| `douyin-smart-publish` | `~/clawd/skills/douyin-smart-publish/` | 抖音 Playwright 发布 |
| `zsxq-publisher` | `~/clawd/skills/zsxq-publisher/` | 知识星球 API 发布 |
| `juejin-smart-publish` | `~/clawd/skills/juejin-smart-publish/` | 掘金 Playwright+API 发布 |
| `polymarket-profit` | `~/clawd/skills/polymarket-profit/` | Polymarket 交易 |
| `a-fund-monitor` | `~/clawd/skills/a-fund-monitor/` | A股基金监控 |
| `content-source-aggregator` | `~/clawd/skills/content-source-aggregator/` | 多源热点采集 |
| `relay-image-gen` | `~/.openclaw/skills/relay-image-gen/` | 中转图片生成（多 provider fallback） |
| `relay-video-gen` | `~/.openclaw/skills/relay-video-gen/` | 中转视频生成 |
| `key-rotation` | `~/.openclaw/skills/key-rotation/` | 密钥轮换 |
| `pre-push-security-scan` | `~/clawd/skills/pre-push-security-scan/` | 推送前安全扫描 |
| `api-quota-monitor` | `~/.openclaw/skills/api-quota-monitor/` | API 余额监控 |

### Agent 内置 Skill

每个 Agent 可以有自己的 Skill（通过 `agent.json` 中的 `skills` 数组声明）。但实际上，当前我们 13 个正式 Agent 的 `skills` 数组**全部为空**——能力边界主要靠 `AGENTS.md` 文档约束，而非配置声明。

这是一个已知的技术债务（详见 `reports/agent-config-audit.md`），后续需要逐步补齐。

## 5.3 自研 Skill 的工程模式

### 模式一：API 调用型

最简单的 Skill 类型：读配置 → 调 API → 格式化输出。

以 `a-fund-monitor`（A股基金监控）为例：

```bash
# 目录结构
~/clawd/skills/a-fund-monitor/
├── SKILL.md
├── config.json       # 监控的基金代码列表
└── scripts/
    └── monitor.sh    # 主执行脚本
```

`SKILL.md` 核心：
```markdown
# A股基金监控

## 触发词
基金监控、A股监控、fund monitor

## 执行步骤
1. 读取 config.json 获取基金代码列表
2. 调用天天基金 API 获取实时净值
3. 计算涨跌幅、持仓收益
4. 通过 newsbot_send.py 推送到 DailyNews 群
```

### 模式二：Playwright 浏览器自动化型

需要登录态的平台（小红书、抖音、掘金）用 Playwright 自动化。

以 `xhs-smart-publisher` 为例：

```
~/clawd/skills/xhs-smart-publisher/
├── SKILL.md          # 3.3KB，触发词+执行流程
├── scripts/
│   └── publish.py    # 221 行，Playwright 自动化
├── templates/        # 6 个内容模板
└── auth/             # Cookie 管理配置
```

**关键设计**：
1. **草稿模式**：所有发布先到平台草稿箱，Daniel 审核后才正式发布。
2. **Cookie 持久化**：通过 Playwright 的 `storageState` 保存登录态，避免每次都扫码。
3. **Chrome 清理**：脚本结束时必须 `browser.close()` + `pkill -f chrome`，否则内存泄漏。

```python
# publish.py 关键片段
async def main():
    browser = await playwright.chromium.launch(headless=True)
    context = await browser.new_context(storage_state=AUTH_STATE_PATH)
    page = await context.new_page()

    try:
        # 发布逻辑...
        await page.goto("https://creator.xiaohongshu.com/publish/publish")
        # ... 填写标题、正文、标签 ...
    finally:
        await browser.close()
        # 强制清理残留进程
        os.system("pkill -f 'chrome.*xiaohongshu' 2>/dev/null || true")
```

### 模式三：多 Provider Fallback 型

中转生成类 Skill 需要处理多个 API provider 的 fallback。

以 `relay-image-gen` 为例：

```
~/.openclaw/skills/relay-image-gen/
├── SKILL.md
└── providers/
    ├── boluobao.py    # 优先：boluobao Gemini 3 Pro
    ├── gemini.py      # 备选：Google AI Studio Imagen
    └── xingjiabi.py   # 兜底：xingjiabi（常饱和）
```

Fallback 逻辑：
```python
providers = [
    ("boluobao", call_boluobao),
    ("gemini", call_gemini),
    ("xingjiabi", call_xingjiabi),
]

for name, fn in providers:
    try:
        result = fn(prompt, **kwargs)
        if result:
            return result
    except Exception as e:
        log(f"{name} failed: {e}")
        continue

raise AllProvidersFailed("所有图像生成 provider 均失败")
```

### 模式四：Cron 集成型

很多 Skill 被设计为 cron 任务的具体执行者。`SKILL.md` 中包含完整的 cron prompt：

```markdown
# Position Monitor

## 触发词
仓位监控、止盈止损、position monitor

## Cron 集成
此 Skill 被 cron 任务「仓位监控+止盈止损(每1h)」调用。
Cron payload 会先 `cat SKILL.md`，然后按步骤执行。
```

这种模式的好处是：**Skill 和 Cron 解耦**。Skill 定义"做什么"，Cron 定义"什么时候做"。修改执行逻辑只改 Skill，不用动 cron 配置。

## 5.4 5 个平台发布 Skill 的架构

这是我们最复杂的自研 Skill 系统——覆盖小红书、公众号、抖音、知识星球、掘金 5 个平台。

### 统一架构

```
内容生成（小content agent）
    ↓ 产出 Markdown + 封面图
平台适配 Skill
    ├── xhs-smart-publisher   → Playwright → 小红书草稿箱
    ├── wechat-mp-publisher   → API        → 公众号草稿箱
    ├── douyin-smart-publish   → Playwright → 抖音草稿箱
    ├── zsxq-publisher         → API        → 知识星球直接发布
    └── juejin-smart-publish   → Playwright+API → 掘金草稿箱
```

**总计**：39 个文件，8 个 Python 脚本（1943 行），18 个模板。

### 为什么分两种发布模式

| 模式 | 平台 | 原因 |
|------|------|------|
| **Playwright** | 小红书、抖音、掘金 | 没有公开创作者 API，只能走浏览器自动化 |
| **API** | 公众号、知识星球 | 有官方 API，直接调用更稳定 |

Playwright 模式的缺点：
1. 依赖浏览器运行时，内存占用高
2. Cookie 会过期，需要定期维护
3. 平台前端改版可能导致脚本失效

API 模式的缺点：
1. 功能受限于 API 能力（比如公众号 API 不支持某些排版）
2. 需要申请开发者账号和 token

### 多平台发布的 cron 流水线

```
20:20  MediaClaw daily xhs cover prep  → 生成小红书封面
21:00  daily-xhs-content               → 发布小红书
21:30  daily-gzh-content                → 发布公众号
22:00  daily-douyin-content              → 发布抖音
```

这些 cron 任务之间有**隐式依赖**：封面必须在内容之前生成，内容必须等热点数据就绪。当前用时间先后保证顺序，但偶尔会出问题（封面生成 cron error → 小红书内容没封面）。

更好的方案是建一个 **pipeline orchestrator** Skill，管理任务间的依赖关系。

## 5.5 Skill 开发最佳实践

### 1. SKILL.md 要写给 Agent 看，不是给人看

Agent 读 SKILL.md 的方式和人不同：它不会"理解"上下文，只会按步骤执行。所以：

```markdown
# ❌ 不好的写法
这个 Skill 用于监控 API 余额。你应该先检查哪些 API 需要监控。

# ✅ 好的写法
## 执行步骤
1. 运行 `bash ~/.openclaw/skills/api-quota-monitor/scripts/quota-check.sh aixn --json`
2. 运行 `bash ~/.openclaw/skills/api-quota-monitor/scripts/quota-check.sh xingjiabiapi --json`
3. 将两站结果格式化为报告
4. 通过 `python3 ~/clawd/scripts/newsbot_send.py "报告内容"` 推送
```

### 2. 每个脚本都要有 timeout 和 cleanup

```python
import signal

def timeout_handler(signum, frame):
    raise TimeoutError("Script execution timeout")

signal.signal(signal.SIGALRM, timeout_handler)
signal.alarm(120)  # 120s 超时

try:
    main()
finally:
    cleanup()  # 关闭浏览器、清理临时文件
    signal.alarm(0)
```

### 3. 敏感信息永远从环境变量读取

```python
# ❌ 绝对禁止
API_KEY = "sk-xxxxx"

# ✅ 正确做法
import os
API_KEY = os.environ.get("XINGJIABIAPI_KEY")
if not API_KEY:
    raise ValueError("XINGJIABIAPI_KEY not set. Run: pass show api/xingjiabiapi")
```

### 4. 浏览器 Skill 必须清理 Chrome

这是反复踩的坑（`MEMORY.md` 中记录了多次）：

```python
# 每个 Playwright 脚本的 finally 块
finally:
    try:
        await browser.close()
    except:
        pass
    os.system("pkill -f 'chrome.*user-data-dir.*openclaw' 2>/dev/null || true")
```

### 5. Skill 之间通过文件系统通信

不同 Skill 之间不能直接调用，但可以通过文件系统传递数据：

```
content-source-aggregator/scripts/fetch_all.py
    → 输出到 ~/clawd/workspace/content-pipeline/hotpool/$(date +%Y-%m-%d).json

content agent 读取 hotpool 数据 → 生成内容 → 保存到 content-pipeline/output/
```

这种松耦合设计让每个 Skill 独立可测，不需要知道上下游的存在。

## 5.6 Skill 生态的现状与未来

### 当前问题

1. **ClawHub 不稳定**。经常遇到 rate limit，搜索功能偶发超时。
2. **社区 Skill 质量参差**。安装前必须审查代码，尤其是安全扫描。
3. **没有 Skill 变现机制**。目前 ClawHub 纯社区贡献，没有付费/变现通道。
4. **Agent 的 skills 数组全空**。13 个正式 agent 都没有显式声明可用 Skills，能力边界靠文档。

### 计划

1. 发布自研高质量 Skills 到 ClawHub（小红书发布、Polymarket 交易等）
2. 建立 Skill 版本管理和 CI 测试
3. 逐步补齐各 Agent 的 `skills` 声明
4. 探索 Skill 变现可能性

---

*下一章：[第6章：记忆与知识管理](06-memory-knowledge.md)*
