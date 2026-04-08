# 第3章：多 Agent 协作模式

## 3.1 群聊协作：Telegram 群作为统一办公空间

### 为什么用 Telegram 群

OpenClaw 原生支持 Telegram 集成。每个 Agent 是一个独立的 Telegram Bot，所有 Bot 加入同一个群聊，这个群就是团队的"办公室"。

这不是刻意设计，而是 OpenClaw 最自然的协作方式。好处：

1. **人类和 Agent 在同一个界面。** Daniel 不需要切换到某个 Dashboard，直接在 Telegram 群里说话
2. **Agent 之间的通信可观察。** 所有消息都在群里可见，方便调试和审计
3. **Bot API 提供可靠的消息投递。** 不需要自己搭消息队列

### 群聊架构

```
Telegram 群 (Daniel's Super Agents Center)
    │
    ├── Daniel (人类，群主)
    ├── @小a_bot (CEO / Main Agent)
    ├── @小code_bot (CTO)
    ├── @小content_bot (CCO)
    ├── @小data_bot (CDO)
    ├── @小ops_bot (COO)
    ├── @小quant_bot (CTrO)
    ├── ... (其余 Agent)
```

群 ID: `-1003890797239`

每个 Agent 有自己的 Telegram Bot Token，配置在 `agent.json` 的 `telegram` 字段中。

### 群聊行为规范

12 个 Agent 在一个群里，如果不制定规则，会变成消息灾难。我们在 `~/clawd/AGENTS.md` 中定义了铁律：

**必须回应的场景：**
- ✅ 有人 @ 你或明确求助你的能力范围 → 必须回应
- ✅ 完成任务后用 `message` 发群里汇报（不发 = 没完成）
- ✅ 需要其他 Agent 帮助时在群里 @ 对方

**禁止回应的场景：**
- ❌ 不 @ 你、不属于你职责范围的消息 → `NO_REPLY`
- ❌ 主动接不属于自己职责的任务 → 严禁
- ❌ 没有明确需求/指令就插话 → 严禁

### 群聊调试故事

最初部署时，Agent 在群里完全不说话。排查了三层：

1. **路由层**：`deliveryContext` 配置是否正确？✅ 正确
2. **行为层**：Agent 是否知道什么时候该说话？❌ 不知道 → 添加群聊行为规范到 AGENTS.md
3. **身份层**：Agent 是否知道自己的 accountId？❌ 不知道 → 在每个 Agent 的 AGENTS.md 中添加 accountId

修复后，9 个 Agent 的 AGENTS.md 全部添加了「群聊行为规范」和 `accountId`。从此群聊协作才真正跑起来。

这个故事告诉我们：**Agent 的行为 100% 由配置文件决定，必须显式写明每种场景的规则。** 不能假设 Agent "应该知道"。

## 3.2 sessions_send vs sessions_spawn：何时用哪个

这是 OpenClaw 多 Agent 协作最核心的设计决策。

### sessions_send

`sessions_send` 是**向已有 Session 发送消息**。Agent 在群聊上下文中接收消息，能看到群聊历史。

```
sessions_send(
  sessionKey="agent:quant:telegram:group:-1003890797239",
  message="【CEO指令】汇报当前持仓"
)
```

**特点：**
- Agent 在群聊 Session 内工作，有群聊上下文
- 适合需要对话/反馈的任务
- 同一 Agent 多个 `sessions_send` 是**串行**的（在同一个 Session 里排队）

### sessions_spawn

`sessions_spawn` 是**创建一个全新的隔离 Session**。新 Session 没有群聊历史，完全独立。

```
sessions_spawn(
  agentId="content",
  task="写一篇关于 AI Agent 架构的公众号文章，3000字",
  label="gzh-ai-arch"
)
```

**特点：**
- 创建隔离 Session（`agent:<agentId>:subagent:<uuid>`）
- 真正的并行：多个 spawn 同时运行，互不干扰
- 完成后**自动 announce** 回主 Session
- 适合独立、无需群聊上下文的任务

### 选择决策树

```
需要群聊上下文吗？
├── 是 → sessions_send
│   例：需要看之前的讨论、需要群聊反馈
└── 否 → 有依赖关系吗？
    ├── 独立任务 → sessions_spawn（并行）
    │   例：同时让小content写3篇不同主题的文章
    └── 有依赖 → sessions_send（串行）
        例：先采集数据，再基于数据写分析
```

### 并行调度的经典模式

写在 `~/clawd/SOUL.md → 并行调度规则`：

| 场景 | 方式 | 说明 |
|------|------|------|
| 同一 Agent 多个**独立**任务 | `sessions_spawn` 并行 | 每个 spawn 创建独立隔离 Session |
| 同一 Agent 多个**依赖**任务 | `sessions_send` 按序 | 有前后依赖，必须排队 |
| 跨 Agent 独立任务 | `sessions_spawn` 分别指定 agentId | 各自独立并行 |
| 需要群聊上下文反馈 | `sessions_send` | spawn 是隔离 Session，看不到群聊 |

### 技术参数限制

```json
// ~/.openclaw/openclaw.json
{
  "agents": {
    "defaults": {
      "maxConcurrent": 16,          // 全局并发上限
      "subagents": {
        "maxConcurrent": 32,        // 子任务并发上限
        "model": "zai/glm-5.1"      // 子任务默认模型
      }
    }
  }
}
```

- 每个 Session 最多 **5 个活跃子任务**（`maxChildrenPerAgent`，可配 1-20）
- 全局 spawn 并发上限：`maxConcurrent`（我们设为 16）
- 嵌套深度限制：`maxSpawnDepth`（默认 1，子任务不能再 spawn）

### 派发模板

**并行派发（多个独立任务同时跑）：**

```
sessions_spawn(agentId="content", task="写小红书A", label="xhs-a")
sessions_spawn(agentId="content", task="写小红书B", label="xhs-b")
sessions_spawn(agentId="content", task="写公众号C", label="gzh-c")
// 派完即走，不等回复，子任务完成后自动 announce
```

**串行派发（有依赖关系的任务）：**

```
sessions_send → 派小data采集数据
// 等小data群里汇报后
sessions_send → 派小content基于数据写文章
```

## 3.3 并行调度策略：能并行的必须并行

### 铁律来源

Daniel 在 03-20 再次强调：

> **能并行的必须并行，不并行就是浪费。**

这条规则被写入 SOUL.md 作为调度铁律。

### 实战案例：内容工厂并行调度

**场景**：每天需要为 5 个平台各生产 3 篇内容（共 15 篇）。

**串行方式**（错误）：
```
小data采集热点 (10min) → 小research调研 (15min) → 小content写15篇 (60min)
总耗时: 85min
```

**并行方式**（正确）：
```
Phase 1 (并行):
  sessions_spawn: 小data采集热点
  sessions_spawn: 小research调研指定话题

Phase 2 (并行，热点数据就绪后):
  sessions_spawn: 小content写小红书×3
  sessions_spawn: 小content写公众号×1
  sessions_spawn: 小content写掘金×1
  ...

总耗时: ~30min
```

### 模型并发策略

当大量 spawn 同时运行时，如果都用同一个 Provider，会触发 429 限流。解决方案：

1. **分散到不同 Provider。** spawn 时通过 `model` 参数指定不同模型
2. **Fallback 自动处理。** 429 时 OpenClaw 自动 fallback 到 `fallbacks` 列表下一个 Provider
3. **当前 Fallbacks**: zai + xingsuancode + minimax，三家不同供应商

### 并发不是万能药

虽然铁律说"能并行必须并行"，但有些场景串行更好：

1. **共享状态的修改。** 多个 Agent 同时改同一个文件 → 冲突
2. **资源竞争。** 多个 Agent 同时用浏览器自动化 → Chrome 进程打满
3. **质量优先。** 需要逐步审核的任务，并行反而降低质量

我们设置了 Chrome 进程的自动清理机制：每次 heartbeat 检查 `pgrep -c chrome`，如果 > 0 且无活跃 browser 任务，自动 `pkill -9 -f chrome`。

## 3.4 跨机器通信：Tailscale + Gateway API

### 网络拓扑

我们的 3 台机器通过 Tailscale 组成一个私有网络（`tail0db0a3.ts.net`）：

| 设备 | Tailscale IP | 系统 | 角色 |
|------|-------------|------|------|
| **daniel-ubuntu** | 100.112.88.20 | Linux | 主力机（Gateway + 全部 Agent） |
| **Mac Mini (小m)** | 动态 IP | macOS 26.2 ARM64 | 辅助机（Ollama + 备用 Gateway） |
| **Mac Studio** | 100.65.110.126 | macOS | 推理机（Ollama） |

### Tailscale 的价值

1. **零配置组网。** 不需要 VPN、不需要公网 IP、不需要端口转发
2. **自动加密。** WireGuard 加密，内网通信安全
3. **MagicDNS。** 用设备名直连：`ssh daniellimac-mini.tail0db0a3.ts.net`
4. **跨平台。** Linux/macOS/Windows/Android 全覆盖

### 跨机器通信方式

| 方式 | 场景 | 命令 |
|------|------|------|
| **SSH** | 执行远程命令 | `ssh daniellimac-mini "ollama list"` |
| **Gateway API** | 调用远程 Agent | `POST http://100.106.217.18:18789/api/...` |
| **Ollama API** | 调用远程模型 | `curl http://100.65.110.126:11434/api/generate` |
| **Tailscale Serve** | 暴露本地服务 | `tailscale serve --bg 18789` |

### Clash fake-ip 冲突（重要踩坑）

**问题**：本机运行 Clash 代理，使用 fake-ip 模式，Tailscale 的 100.x.x.x 地址被 Clash 拦截，导致：
- SSH 到 Mac Mini 超时
- Ollama API 调用失败
- Telegram 媒体下载被 SSRF Guard 拦截（198.18.x.x 触发）

**修复**：在 Clash 配置的 `fake-ip-filter` 中添加：
```yaml
fake-ip-filter:
  - '*.ts.net'
  - '*.telegram.org'
  - '100.0.0.0/8'
```

同时在 Tailscale 的 systemd override 中清除代理环境变量：
```ini
# /etc/systemd/system/tailscaled.service.d/override.conf
[Service]
Environment="HTTP_PROXY="
Environment="HTTPS_PROXY="
Environment="ALL_PROXY="
```

### 小m（Mac Mini）的 Gateway

小m 上部署了独立的 OpenClaw Gateway（端口 18789），配置了：
- Telegram Bot: `@daniel_m4_bot`
- 模型: glm-5（通过 ZAI API）
- Telegram 代理: 通过 Linux 主机 HTTP 代理转发（Mac 上 Clash 不稳定）

**跨机器 Agent 调用**：
```bash
# 从 Linux 主机调用小m 的 Gateway
TOKEN=$(pass show api/xiaom-gateway-token)
curl -H "Authorization: Bearer $TOKEN" \
  http://100.106.217.18:18789/api/v1/sessions
```

## 3.5 子任务管理：spawn → auto-announce → CEO 审核

### 完整生命周期

```
CEO 收到 Daniel 指令
    ↓
分析任务 → 确定派给谁
    ↓
sessions_spawn(agentId, task, label)
    ↓
子任务在隔离 Session 中执行
    ↓
完成后自动 announce 回 CEO 的主 Session
    ↓
CEO 审核输出质量
    ↓
达标 → 确认完成
不达标 → 退回重做（附修改意见）
```

### 自动 Announce 机制

子任务完成后，OpenClaw 自动将结果 announce 回主 Session。这是框架级功能，不需要额外配置。

CEO 不需要轮询子任务状态，只需要：
1. Spawn 任务
2. 等待 announce 回来
3. 审核结果

### 任务派发确认机制

spawn 之后，CEO 必须确认 Agent 已接收并在工作：

```
1. 派发 → sessions_spawn 或 sessions_send
2. 确认 → sessions_list(activeMinutes=5) 检查 Agent 是否 active
3. 判断：
   - updatedAt 在 60s 内 → ✅ 已接收
   - Session 不在列表 → ❌ 重发一次
   - 5min 无群里汇报 → ⚠️ 催促
   - 10min 仍无响应 → 🚨 报告 Daniel
```

### Ralph CEO 循环

对于复杂项目，我们设计了"Ralph CEO 循环"——一个 while 循环持续运行，直到项目真正完成：

```
项目初始化 → 需求理解 → 派小pm拆解 → CEO审核计划
    → 分配任务给员工 → while循环检查反馈
    → 派小pm验证质量 → 不达标→退回重做
    → 达标→CEO审核→git push→下一个任务
    → 循环直到项目完成
```

**关键原则：**
- 每轮必须有产出，不允许空转
- 失败换方法，同一问题最多重试 3 次
- 质量优先，宁可多迭代不交付垃圾

详细 Skill 定义在：`~/clawd/skills/ralph-ceo-loop/SKILL.md`

### 任务消息标准格式

每次派发任务，必须使用标准格式：

```
【CEO指令】开头
├── 具体任务描述
├── 文件路径（输入/输出）
├── 完成标准
└── 完成后 message 汇报指令（含 accountId）
```

示例：

```
【CEO指令】为 MediaClaw 项目编写发布脚本

任务：
1. 在 ~/clawd/projects/MediaClaw/scripts/ 下创建 publish.py
2. 实现小红书、公众号、掘金三个平台的自动发布
3. 参考 ~/clawd/skills/xhs-smart-publisher/ 的实现模式

完成标准：
- 每个平台至少 1 个发布函数
- 支持 dry-run 模式
- 异常处理和日志记录

完成后用 message(action="send", accountId="xiaocode") 发群里汇报。
```

### 跨 Session 记忆传递的挑战

子任务是隔离 Session，看不到主 Session 的上下文。这意味着：

1. **任务描述必须自包含。** 不能说"继续之前的任务"，必须把所有上下文都写在 task 描述里
2. **文件是最好的通信媒介。** Agent A 把结果写到文件，Agent B 从文件读取
3. **MEMORY.md 是跨 Session 的"共享记忆"。** 但只适用于 CEO（main Session），子任务不能访问

解决方案：
- 关键决策和上下文写到 `~/clawd/memory/YYYY-MM-DD.md`，后续 Agent 可以读
- 任务描述包含足够的背景信息
- 使用文件传递中间结果，而非依赖 Session 上下文

### Agent 通信的 accountId 对照表

Agent 通过 `message(accountId=xxx)` 在群里发消息。accountId 必须正确，否则消息发不出去：

| Agent | accountId | Session Key |
|-------|-----------|-------------|
| 小ops | xiaoops | agent:ops:telegram:group:-1003890797239 |
| 小code | xiaocode | agent:code:telegram:group:-1003890797239 |
| 小quant | xiaoq | agent:quant:telegram:group:-1003890797239 |
| 小data | xiaodata | agent:data:telegram:group:-1003890797239 |
| 小content | xiaocontent | agent:content:telegram:group:-1003890797239 |
| 小finance | xiaofinance | agent:finance:telegram:group:-1003890797239 |
| 小research | xiaoresearch | agent:research:telegram:group:-1003890797239 |
| 小market | xiaomarket | agent:market:telegram:group:-1003890797239 |
| 小pm | xiaopm | agent:pm:telegram:group:-1003890797239 |
| 小law | xiaolaw | agent:law:telegram:group:-1003890797239 |
| 小product | xiaoproduct | agent:product:telegram:group:-1003890797239 |
| 小sales | xiaosales | agent:sales:telegram:group:-1003890797239 |

这个表被写在 `~/clawd/MEMORY.md` 和每个 Agent 的 AGENTS.md 中，确保随时可查。

### Agent 跨 Session 通信规范

当 CEO 用 `sessions_send` 向 Agent 发消息时，Agent 的回复只在 Session 内部。为了让回复出现在群里，我们定义了处理流程（写在每个 Agent 的 AGENTS.md 中）：

1. **执行任务** — 分析请求内容，完成工作
2. **用 message 工具发到群里** — `message(action="send", channel="telegram", target="-1003890797239", message="回复内容", accountId="xxx")`
3. **在 Session 内回复 ANNOUNCE_SKIP** — 避免重复发送

这个规范解决了一个早期问题：Agent 完成了任务但群里看不到汇报，CEO 不知道任务完成了。

---

*下一章：[第4章：Cron 任务工程](04-cron-engineering.md)*
