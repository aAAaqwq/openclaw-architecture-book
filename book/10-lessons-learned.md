# 第10章：踩过的坑与经验教训

## 10.1 架构层面的坑

### 坑 1：配置中心分裂

**现象**：审查 Agent 配置时，去 `~/.openclaw/agents/*/agent.json` 找，发现大部分目录下根本没有这个文件。真实配置在 `~/.openclaw/openclaw.json` 中。

**根因**：OpenClaw 的配置方式发生了演变。早期是 per-agent 配置，后来演变成中心化配置，但文档和认知没有跟上。

**影响**：
- 改配置改错文件（改了 agent 目录下的文件，但 Gateway 读的是 openclaw.json）
- 审查结论与运行结果不一致
- 新人（或未来的自己）看目录结构会误判

**教训**：**承认现状，建立注册表**。与其强行"回归 per-agent 配置"，不如承认 openclaw.json 是唯一事实源，建一份 `REGISTRY.md` 记录每个 agent 的真实配置来源。

相关配置教训（03-20）：
> 改了 `models.json`，没改 `openclaw.json`。Gateway 重启后读取的是 openclaw.json，models.json 的修改被覆盖。
> **铁律：改 provider 配置必须同时改两个文件。**

### 坑 2：13 个 Agent 同一模型策略

**现象**：所有正式 Agent 都是 `zai/glm-5.1` primary + 同一条 fallback 链。

**根因**：初始配置时图省事，一刀切。

**影响**：
- CEO 的调度决策和 data 的热点采集用同样模型，成本不优
- 交易任务（需要高质量推理）和巡检任务（只需简单执行）用同样模型，质量不优
- zai 一挂，全部一起 fallback，雪崩风险

**教训**：按任务类型分层（详见 `reports/agent-config-audit.md`）：

| 层级 | Agent | Primary | 逻辑 |
|------|-------|---------|------|
| A 层（深度推理） | main, law, code, research | claude-sonnet | 质量优先 |
| B 层（常规执行） | ops, pm, product, market | glm-5.1 | 兼顾成本 |
| C 层（高频批处理） | batch, data, content | MiniMax | 成本优先 |

### 坑 3：Agent 目录残留与命名混乱

**现象**：20 个 agent 目录中，只有 14 个是正式的。`claude` 是空壳，`xiaoq` 与 `quant(accountId=xiaoq)` 混淆，`xiaoresearch` 同理。

**根因**：历史迭代没有及时清理。改名时创建了新目录，旧的没删。

**教训**：给每个 agent 加状态标签（`production` / `system` / `experimental` / `deprecated`），定期清理 deprecated 目录。

## 10.2 安全层面的坑

### 坑 4：4 次密钥泄露

详见 [第7章](07-security.md)。核心教训：

1. **代码中永远不硬编码密钥**。"先跑起来"不等于跳过安全。
2. **第三方 Skill 入库前必须扫描**。ClawHub Skill 可能自带作者的 key。
3. **批量操作前必须扫描**。一次 push 100 个文件，手动审查是不够的。
4. **泄露后 30 分钟内处理**。`git-filter-repo` → force push → 轮换 key。

### 坑 5：Clash fake-ip 导致 Telegram 下载失败

**现象**：Telegram 媒体下载全部失败，Agent 无法处理图片和文件。

**根因**：Clash 的 fake-ip 模式（198.18.x.x）拦截了 `telegram.org` 的 DNS 解析，触发了 OpenClaw 的 SSRF 防护。

**定位过程**：
1. 先看 OpenClaw 日志 → 发现 SSRF guard 拦截
2. 检查 DNS → 发现 telegram.org 被解析到 198.18.x.x（Clash fake-ip）
3. 在 Clash 配置中添加 `telegram.org` 到 `fake-ip-filter`

**教训**：**VPN 和内网工具的冲突是最难排查的问题之一**。表现出来的症状（Telegram 下载失败）和根因（Clash fake-ip）之间没有明显的因果关系。

## 10.3 运维层面的坑

### 坑 6：Chrome 残留进程吃内存

**现象**：服务器内存持续增长，最终 OOM。

**根因**：Playwright 脚本执行后没有关闭 Chrome 进程。2026-02-27 发现 13 个 Chrome 残留进程。

**解决**：
1. 每个涉及浏览器的脚本结尾加 `browser.close()` + `pkill -f chrome`
2. heartbeat 检查：`pgrep -c chrome` > 0 且无活跃任务 → 自动清理
3. 定期在 cron 中加清理步骤

**教训**：**浏览器自动化是内存泄漏的重灾区**。每次新增浏览器 Skill，必须验证清理逻辑。

### 坑 7：Session 文件无限增长

**现象**：Session 文件占了几个 GB。

**根因**：Session 文件默认不清理，每次对话都会产生 `.jsonl` 文件。

**解决**：每周六 02:00 自动清理超过 14 天的 session 文件（Cron ID: `5c3ca489`）。

```bash
find ~/.openclaw/agents/*/sessions/*.jsonl -mtime +14 -delete
```

**教训**：**所有会产生文件的操作都必须有对应的清理机制**。

### 坑 8：Gateway CPU 100%

**现象**：Gateway CPU 持续 100%，所有任务变慢。

**根因**：`maxConcurrent` 设置过高 + 多个 cron 同时触发。

**解决**：
1. `maxConcurrent` 从 8 调到 16（后来发现不一定是调大就好，关键是避免同时触发）
2. 夜间进化任务 5 分钟间隔错峰
3. 每天 03:00 Gateway 定时重启释放内存

**教训**：**并发不是越大越好**。关键是任务调度的时间错峰，而不是一味提高并发上限。

## 10.4 Agent 行为层面的坑

### 坑 9：群聊中 Agent 不说话

**现象**：9 个 Agent 都在群里，但没人回复。

**根因**：三层问题叠加：
1. **路由问题**：`deliveryContext` 配置不正确
2. **行为问题**：Agent 不知道什么时候该说、什么时候该闭嘴
3. **身份问题**：Agent 不知道自己的 `accountId`

**解决**：
1. 修正所有 Agent 的 Telegram 路由配置
2. 在每个 Agent 的 `AGENTS.md` 中添加「群聊行为规范」
3. 明确每个 Agent 的 `accountId` 和 `sessionKey`

```markdown
# AGENTS.md 群聊行为规范
- 被 @ 或名字被提及时回复
- 与自己职责直接相关的问题回复
- 已经有人回答了的问题不重复回答
- 闲聊、水群内容不回复
```

**教训**：**Agent 行为 100% 由配置文件决定**。必须显式写明每种场景的行为规则，不能靠"Agent 自己判断"。

### 坑 10：GLM-5 人设覆盖问题

**现象**：GLM-5 模型会忽略 `SOUL.md` 中的人设设定，用默认的"助手"语气回复。

**根因**：GLM-5 的 system prompt 处理机制与 Claude 不同，可能对人设指令不够敏感。

**解决**：在 `AGENTS.md` 中加 `CRITICAL IDENTITY` 标记，用更强烈的语气强调身份。

**教训**：**不同模型对人设指令的响应差异很大**。同一个 `SOUL.md`，Claude 可能完美执行，GLM-5 可能完全忽略。需要为不同模型调整人设表达方式。

### 坑 11：群 Session 阻塞

**现象**：CEO 在群里执行了一个 5 分钟的 benchmark，期间所有群消息无法处理。

**根因**：群 session 是共享的。一个长操作阻塞了整个 session。

**解决**：铁律 4——禁止在群 session 执行 >30s 的操作。耗时任务派给对应 agent 或 spawn sub-agent。

**教训**：**共享资源必须小心使用**。群 session 是最宝贵的共享资源，不能被单个操作霸占。

## 10.5 量化交易层面的坑

### 坑 12：Quant Cron 频繁失败导致止损未执行

**现象**：SOL 跌穿 SL2（-14.8%）但卖出未执行。

**根因**：仓位监控、新闻预测、全品类日盘三个 cron 均失败。

**影响**：错过止损窗口，造成额外亏损。

**教训**：
1. **关键交易任务必须 fail-fast**。不能用长 fallback 链。
2. **交易 Cron 需要独立的健康监控**。不能等到亏了才发现。
3. **关键路径的 Cron 应该有"兜底"**。比如仓位监控失败后，应该触发告警而不是静默。

## 10.6 经验教训总结

### 工程原则

1. **配置中心只能有一个真相源**。分裂 = 混乱。
2. **文件 > 记忆**。"Mental notes" 不跨 session 存活。
3. **浏览器 Skill 必须清理**。不留 Chrome 残留。
4. **Session 文件必须定期清理**。否则磁盘会被吃光。
5. **批量操作前必须安全扫描**。手动审查不够用。

### Agent 设计原则

6. **行为规则显式写**。不要靠 Agent "自己判断"。
7. **人设指令要对模型做适配**。不同模型响应不同。
8. **群聊资源是共享的**。不阻塞、不霸占。
9. **职责矩阵严格执行**。不混派、不越权。
10. **Agent 产出必须审核**。不审核就不算完成。

### 安全原则

11. **密钥只存在于 pass 和 .env**。其他任何地方出现都是 bug。
12. **第三方代码永远不信任**。入库前扫描。
13. **泄露后 30 分钟内处理**。不拖延。
14. **铁律不是建议**。违反 = P0 事故。

### 运营原则

15. **自动化率不是越高越好**。关键决策点必须留人。
16. **Cron 数量不是越多越好**。每个 Cron 都是维护成本。
17. **错峰 > 加并发**。时间错开比提高并发上限更有效。
18. **数据驱动 > 拍脑袋**。选题、定价、策略，都看数据。

---

*附录：[A. Agent 配置速查表](appendix/A-agent-cheatsheet.md)*
