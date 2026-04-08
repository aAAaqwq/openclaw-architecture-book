# 第4章：Cron 任务工程

## 4.1 为什么 Cron 是 OPC 的命脉

在一人公司模式下，**人类不在线的时间远多于在线时间**。Daniel 每天睡 8 小时，加上上课、吃饭、社交，真正盯着系统的时间大概 4-6 小时。但系统 24 小时都在运转。

谁来盯着？Cron。

我们的 44 个 Cron 任务覆盖了从交易监控到内容生产、从系统巡检到知识学习的全部场景。它们是 OPC 模式下"AI 执行力"的核心载体。

当前分布（`~/.openclaw/cron/jobs.json`）：

| 维度 | 数据 |
|------|------|
| 总任务数 | 44 |
| 启用 | 39 |
| 禁用 | 5（含已完成的学习任务、MediaClaw 进化任务） |
| 状态 ok | 37 |
| 状态 error | 6 |
| 执行时长中位数 | ~138 秒 |
| 执行时长 P90 | ~366 秒 |

## 4.2 实战分类：7 大类 44 个任务

### 第一类：交易与金融监控（10 个）

这是最关键的任务群——涉及真金白银，延迟容忍度最低。

| 任务 | Agent | 频率 | timeout | delivery |
|------|-------|------|---------|----------|
| Polymarket 每日持仓盘点 | quant | 每天 09:30 | 600s | announce |
| Polymarket 周度绩效回顾 | quant | 周一 10:00 | 2400s | announce |
| 仓位监控+止盈止损 | quant | 每 1h | 1200s | announce |
| 全品类日盘猎杀 | quant | 每 1h | 1800s | announce |
| 猎杀汇总报告 | quant | 每 4h | 900s | announce |
| 新闻预测监控 | quant | 自定义 | 600s | announce |
| Elon 推文盘 | quant | 21-03 每h | 900s | announce |
| A股基金监控 | finance | 工作日 10:30/12:30/14:30 | 120s | none |
| A股基金监控(结算值) | finance | 工作日 20:30 | 2400s | none |

**设计原则**：

1. **盘中任务用 announce delivery**。交易信号需要直接推送到 Daniel 的 Telegram，不能被动查询。
2. **止盈止损必须 fail-fast**。`timeout` 设 1200s 是上限，实际执行应在 60s 内完成。如果 fallback 链超过 3 跳，机会窗口早就过了。
3. **核心交易任务（仓位监控）用 opus 模型**。模型配置中显式指定 `"model": "shibacc/claude-opus-4-6"`，不走默认的 glm-5.1。这不是为了炫技，是因为量化判断需要更高的推理质量。

```json
// 仓位监控 cron payload 中的模型覆盖
{
  "kind": "agentTurn",
  "model": "shibacc/claude-opus-4-6",
  "fallbacks": [
    "zai/glm-5.1",
    "minimax/MiniMax-M2.7-highspeed",
    "xingsuancode/claude-opus-4-6"
  ]
}
```

### 第二类：内容生产流水线（5 个）

| 任务 | Agent | 频率 | 状态 |
|------|-------|------|------|
| 每日热点信息报 | data | 08/12/20 | ✅ ok |
| 每日选题推荐 | content | 09:30 | ✅ ok |
| daily-xhs-content | content | 21:00 | ✅ ok |
| daily-gzh-content | content | 21:30 | ❌ error (900s timeout) |
| daily-douyin-content | content | 22:00 | ✅ ok |

**设计原则**：

1. **流水线化**。热点采集 → 选题推荐 → 内容生成 → 平台发布，严格按时间顺序。热点信息报 08:00 出来后，content agent 在 09:30 基于热点数据做选题，晚上 21-22 点集中生产。
2. **超时是最大敌人**。`daily-gzh-content` 经常打满 900s timeout。根因是公众号内容生成涉及大量 prompt + 长文 + 排版，单次 cron 扛不住。解决方案是拆成两阶段：先采集素材，再生成内容。
3. **delivery 模式按需选择**。热点信息报用 `none`（通过 `newsbot_send.py` 主动推送），内容任务用 `announce`（自动推送给 Daniel 审核）。

### 第三类：系统运维（7 个）

| 任务 | Agent | 频率 | 状态 |
|------|-------|------|------|
| 自动同步 GitHub 仓库 | ops | 12:00/22:00 | ✅ ok |
| API 用量与余额统计 | ops | 09:00/21:00 | ✅ ok |
| Gateway 定时重启 | ops | 03:00 | ⏭️ skipped |
| QMD 知识库增量同步 | ops | 01:15 | ✅ ok |
| Session 文件清理 | main | 周六 02:00 | ✅ ok |
| 模型健康检查 | main | 09:10 | ✅ ok |
| LinuxDo 福利羊毛监控 | ops | 自定义 | ✅ ok |

**设计原则**：

1. **Gateway 重启是双刃剑**。每天 03:00 重启可以释放内存泄漏，但重启期间所有任务暂停。我们把所有定时任务避开 02:50-03:10 这个窗口。
2. **Session 清理是必须的**。不加清理，session 文件会无限增长。2026-02-27 手动清理时从 1066 个减到 867 个，删除了 199 个超过 14 天的文件。之后设了每周六自动清理。

```json
// Session 清理 cron - 系统级事件
{
  "kind": "systemEvent",
  "text": "执行 Session 文件清理任务：删除超过 14 天的 session 文件"
}
```

3. **API 余额监控要分层**。先用 shell 脚本快速查（12s/站），失败再用浏览器兜底（15s 预检 + 20s/站读取），避免每次都开浏览器把 300s 打满。

### 第四类：团队管理（3 个）

| 任务 | Agent | 频率 | 状态 |
|------|-------|------|------|
| 小a团队状态汇报 | main | 09:00/15:00/21:00 | ✅ ok |
| CEO 早会统筹 | main | 08:30 | ✅ ok |
| 团队监工巡检 | main | 每 15min (08-23) | ✅ ok |

**设计原则**：

1. **早会是 CEO 一天工作的锚点**。08:30 的早会统筹 cron 会扫描：cron 任务状态、活跃 agent 数、认证状态、GitHub CLI 状态。产出一份简报推送给 Daniel，让他一睁眼就知道系统状态。
2. **监工巡检频率要合理**。每 15 分钟一次，但只在 08:00-23:00 执行。夜间不需要——一是夜间任务本身有独立 cron，二是减少 token 消耗。

### 第五类：夜间深度进化（12 个）

这是最有 OpenClaw 特色的一组任务。每个 agent 在夜间（00:00 和 07:00）各执行一轮自我学习/优化。

| Agent | 时间 | timeout |
|-------|------|---------|
| ops | 00:00 / 07:00 | 900s |
| code | 00:05 / 07:05 | 600s |
| quant | 00:10 / 07:10 | 900s |
| research | 00:15 / 07:15 | 600s |
| finance | 00:20 / 07:20 | 600s |
| data | 00:25 / 07:25 | 1200s |
| market | 00:30 / 07:30 | 600s |
| pm | 00:35 / 07:35 | 900s |
| content | 00:40 / 07:40 | 900s |
| law | 周日 00:45 | 1200s |
| main (CEO) | 00:50 / 07:50 | 600s |

**错峰调度**：每个 agent 间隔 5 分钟启动，避免同时抢占 Gateway 资源。这个设计不是拍脑袋的——我们试过同时启动，结果 Gateway CPU 100%，任务全部超时。

**当前问题**：`小data` 的夜间进化持续 error，根因是 `zai/glm-5.1` 返回 401 认证失败，然后 fallback 链也超时。这是一个典型的"认证问题 + 长链路 fallback = 必败"的组合。

### 第六类：学习与专项研究（5 个，大多已禁用）

| 任务 | Agent | 状态 |
|------|-------|------|
| 🧠 蜂群学习 R9/10 | main | ❌ disabled |
| 🧠 蜂群学习 R10/10 | main | ❌ disabled |
| 🏗️ MediaClaw 生产级进化 | code | ❌ disabled (完成) |
| 🎨 封面设计学习 | main | ❌ disabled |
| 🌍 出海变现学习 | main | ❌ disabled |

这些都是有限轮次的专项学习任务。完成后禁用但保留在 `jobs.json` 中，作为历史记录。

### 第七类：Token 与成本报告（2 个）

| 任务 | Agent | 频率 |
|------|-------|------|
| 每日 Token 报告 + 飞书上报 | ops | 23:00 |
| API 用量与余额统计 | ops | 09:00/21:00 |

## 4.3 Cron 设计的关键决策

### delivery 模式选择

OpenClaw cron 支持 3 种 delivery 模式：

| 模式 | 行为 | 适用场景 |
|------|------|----------|
| `none` | 任务执行完静默，不主动推送 | 日常巡检、数据同步 |
| `announce` | 结果推送到指定 channel/user | 交易信号、内容审核 |
| （自定义推送） | 通过 `newsbot_send.py` 推送到指定群 | 热点信息报、基金监控 |

**我们的实践**：

- **交易相关**：必须 `announce`。Daniel 需要实时知道仓位变动和交易信号。
- **内容生产**：`announce` 到 Daniel 私聊。他审核后再决定发布。
- **系统巡检**：`none` + `newsbot_send.py`。只有异常时才推送。
- **日常同步**：`none`。推送了也是噪音。

```json
// 交易信号的 delivery 配置
"delivery": {
  "mode": "announce",
  "channel": "telegram",
  "to": "8518085684"  // Daniel 的 Telegram ID
}

// 日常巡检的 delivery 配置（静默 + 异常时主动推送）
"delivery": {
  "mode": "none"
}
```

### timeout 设置原则

我们的血泪教训：

| 时长范围 | 适用场景 | 示例 |
|----------|----------|------|
| 120-240s | 快速巡检、单步操作 | A股监控(120s)、GitHub 同步(240s) |
| 300-600s | 汇总报告、状态检查 | 团队状态汇报(600s)、模型健康检查(360s) |
| 600-900s | 内容生成、多步任务 | 选题推荐(900s)、热点信息报(1200s) |
| 1800-2400s | 超长研究任务（尽量少用） | 周度绩效回顾(2400s)、QMD 同步(3600s) |

**铁律**：如果任务经常打满 timeout，不要加大 timeout——**拆任务**。

`daily-gzh-content` 就是反面教材：900s 打满，根因是"采集热点 + 写文章 + 排版 + 推送"全塞在一个 cron 里。正确做法是拆成两个 cron：一个做素材准备（15 分钟），一个做内容生成（15 分钟）。

### fallback 链设计

当前所有 cron 的 fallback 链是：

```
zai/glm-5.1 → minimax/MiniMax-M2.7-highspeed → xingsuancode/claude-opus-4-6
```

**问题**：13 个 agent 用同一条链。如果 zai 挂了，全部一起 fallback，容易引发雪崩。

**优化建议**（来自 `reports/agent-config-audit.md`）：

1. **交易任务**：减少 fallback 层数，宁可 fail-fast。机会窗口不等人。
2. **内容任务**：可以用长链路，质量优先。
3. **巡检任务**：用最便宜的模型作为 primary，降低成本。

```json
// 建议的交易任务 fallback（短链路）
{
  "model": "shibacc/claude-opus-4-6",
  "fallbacks": ["zai/glm-5.1"]  // 最多一次 fallback
}

// 建议的内容任务 fallback（质量优先）
{
  "fallbacks": [
    "zai/glm-5.1",
    "minimax/MiniMax-M2.7-highspeed",
    "xingsuancode/claude-opus-4-6"
  ]
}
```

## 4.4 常见坑与解决方案

### 坑 1：任务堆积导致 Gateway 过载

**现象**：多个 cron 同时触发，Gateway CPU 100%，所有任务超时。

**根因**：没有错峰调度，所有夜间进化任务同时在 00:00 启动。

**解决**：5 分钟间隔错峰。从 `reports/agent-config-audit.md` 的分析来看，这一组错峰设计是合理的。

### 坑 2：Gateway 重启与任务冲突

**现象**：`GatewayDrainingError`，任务被中断。

**根因**：Gateway 在 03:00 重启，恰好有任务在执行。

**解决**：
1. 避免在 02:50-03:10 调度重要任务
2. 对关键任务加入 retry with jitter：
```python
import random, time
time.sleep(random.uniform(0, 30))  # jitter 避免全部同时重试
```

### 坑 3：Chrome 残留进程吃内存

**现象**：服务器内存不足，新任务启动失败。

**根因**：Playwright/Selenium 任务结束后没有关闭 Chrome 进程。2026-02-27 发现 13 个 Chrome 残留进程。

**解决**：每个涉及浏览器的 cron 在结尾加清理：
```bash
pkill -f "fast-browser-use" 2>/dev/null
pkill -f "chrome.*user-data-dir.*openclaw" 2>/dev/null
```

现在 heartbeat 也会检查：`pgrep -c chrome` > 0 且无活跃任务 → 自动清理。

### 坑 4：Cron prompt 太长导致超时

**现象**：`daily-gzh-content` 反复打满 900s timeout。

**根因**：prompt 包含"采集热点 + 写完整文章 + 排版 + 推送"，单次执行太重。

**解决**：
1. 拆成多个 cron（采集 + 生成 + 推送）
2. 精简 prompt，只给核心指令
3. 或者先做预处理存文件，生成 cron 只读文件

### 坑 5：网络代理导致任务静默失败

**现象**：任务在 agent 日志里显示成功，但 Telegram 推送没到。

**根因**：Clash fake-ip（198.18.x.x）拦截了 Telegram API 请求，触发 OpenClaw SSRF guard。

**解决**：在 Clash 配置的 `fake-ip-filter` 中添加 `telegram.org` 和 `ts.net`（Tailscale 域名）。

## 4.5 Cron 管理工具链

### 查看 cron 状态

```bash
# 列出所有 cron 任务
openclaw cron list

# 查看原始 JSON（包含完整配置和状态）
cat ~/.openclaw/cron/jobs.json | python3 -m json.tool

# 快速统计
openclaw cron list 2>&1 | grep -c "ok"     # 正常任务数
openclaw cron list 2>&1 | grep -c "error"  # 失败任务数
```

### 创建新 cron 的模板

```json
{
  "agentId": "target-agent",
  "name": "任务名称",
  "enabled": true,
  "schedule": {
    "kind": "cron",
    "expr": "0 9 * * *",
    "tz": "Asia/Shanghai"
  },
  "sessionTarget": "isolated",
  "wakeMode": "now",
  "payload": {
    "kind": "agentTurn",
    "message": "具体任务指令...",
    "timeoutSeconds": 600,
    "fallbacks": [
      "zai/glm-5.1",
      "minimax/MiniMax-M2.7-highspeed"
    ]
  },
  "delivery": {
    "mode": "announce",
    "channel": "telegram",
    "to": "8518085684"
  }
}
```

### 批量管理脚本

```bash
# 禁用所有夜间进化任务（调试时用）
openclaw cron list | grep "深度进化" | awk '{print $1}' | while read id; do
  openclaw cron disable "$id"
done

# 统计各 agent 的 cron 数量
cat ~/.openclaw/cron/jobs.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
from collections import Counter
c = Counter(j['agentId'] for j in data['jobs'] if j.get('enabled'))
for agent, count in c.most_common():
    print(f'{agent:12} {count} tasks')
"
```

## 4.6 Cron 工程的终极原则

1. **人类不在线的时间，Cron 必须在场**。OPC 的核心就是用自动化填补人类不在的空隙。
2. **宁可多拆，不要一锅炖**。单任务 timeout 打满 → 拆任务，不要加 timeout。
3. **交易任务 fail-fast，内容任务 quality-first**。不同任务类型用不同策略。
4. **错峰、错峰、错峰**。同时启动的任务数 < `maxConcurrent`（当前设为 12）。
5. **delivery 模式要匹配任务重要性**。交易信号必须实时推送，日常巡检静默即可。
6. **保留禁用任务作为历史记录**。完成的专项学习任务不删除，标记 `enabled: false` 即可。

---

*下一章：[第5章：Skills 系统深度实践](05-skills-system.md)*
