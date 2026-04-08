# Agent 配置全量审查 + 优化建议

- 审查时间：2026-04-08 11:xx CST
- 审查范围：`~/.openclaw/agents/*/`、`~/.openclaw/openclaw.json`、`~/.openclaw/cron/jobs.json`
- 审查对象：20 个 agent 目录，44 个 cron 任务
- 结论摘要：当前系统的**真实配置中心并不在各 agent 目录**，而主要集中在 `~/.openclaw/openclaw.json`；agent 目录更多承载人格/行为文档。20 个 agent 中，只有 `tcm-meridian` 拥有独立 `agent.json`。44 个 cron 中当前为 **37 ok / 6 error / 1 skipped / 5 disabled**。

---

## 1. 现状盘点

### 1.1 关键观察

1. **Agent 配置源已发生漂移**
   - 正式 agent 的模型与 Telegram 路由主要定义在 `~/.openclaw/openclaw.json`
   - `~/.openclaw/agents/<id>/` 下大多只有 `AGENTS.md` / `SOUL.md`
   - `agent.json` / `models.json` 并不是当前主流配置方式

2. **已知问题清单里有几项与现状不一致**
   - `law` **并不缺少** `SOUL.md`
   - `telegram-agent`、`xiaotu` **并不缺少** `AGENTS.md`
   - “所有 agent 都是 claude-opus-4-6 primary” **不成立**：当前正式 agent primary 为 `zai/glm-5.1`，fallback 才包含 `shibacc/claude-opus-4-6`

3. **正式业务 agent 基本走统一模板**
   - `AGENTS.md` 高度同质化
   - `SOUL.md` 质量中等，但偏短
   - `IDENTITY.md` 在 agent 目录下确实全缺
   - `models.json` 在 agent 目录下事实上全缺

### 1.2 每个 agent 现状表

| Agent | agent.json | AGENTS.md | SOUL.md | models.json | IDENTITY.md | Telegram绑定 | 配置状态/备注 |
|---|---:|---:|---:|---:|---:|---:|---|
| batch | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | 仅行为文档，无独立运行配置；更像后台执行器占位目录 |
| claude | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 空目录型 agent，高疑似废弃/测试残留 |
| code | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；模型/路由在 openclaw.json |
| content | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；cron 较多，内容流水线核心 |
| data | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；存在夜间进化任务报错 |
| finance | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；A股监控运行正常 |
| law | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；已知清单“缺 SOUL”与事实不符 |
| main | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | CEO 主控 agent；cron 最多，共 11 个 |
| market | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；轻量使用 |
| ops | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；承担同步、巡检、QMD 等系统任务 |
| pm | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；配置正常但任务量偏少 |
| product | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；当前无 cron |
| quant | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；cron 最重业务 agent 之一，共 8 个 |
| research | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；仅 1 个 cron，利用率偏低 |
| sales | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | 正式 agent；当前无 cron |
| tcm-meridian | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | 特例 agent；独立 `agent.json`，使用 `claude-sonnet-4-6`，4 个 skills |
| telegram-agent | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | 系统路由型 agent；无独立业务配置 |
| xiaoq | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 高疑似旧命名残留；与正式 `quant(accountId=xiaoq)` 混淆 |
| xiaoresearch | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | 高疑似旧命名残留；与正式 `research(accountId=xiaoresearch)` 混淆 |
| xiaotu | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | 辅助 agent 占位目录；文档简略，无正式配置 |

### 1.3 正式 agent 的真实模型与 Telegram 配置来源

#### 模型配置（实际来源）
当前正式 agent 并非“每个目录下单独配置模型”，而是在 `~/.openclaw/openclaw.json` 的 `agents.list` 中统一配置：

- `main / batch / finance / ops / pm / data / law / code / quant / research / market / content / product / sales`
- primary 全部为：`zai/glm-5.1`
- fallbacks 基本一致：
  1. `shibacc/claude-opus-4-6`
  2. `minimax/MiniMax-M2.7-highspeed`
  3. `xingsuancode/claude-opus-4-6`

#### Telegram 路由（实际来源）
Telegram 也不是写在各 agent 目录内，而是统一在 `openclaw.json` 的 `bindings` 中：

- `main -> default`
- `content -> xiaocontent`
- `ops -> xiaoops`
- `code -> xiaocode`
- `quant -> xiaoq`
- `research -> xiaoresearch`
- `finance -> xiaofinance`
- `data -> xiaodata`
- `market -> xiaomarket`
- `pm -> xiaopm`
- `law -> xiaolaw`
- `product -> xiaoproduct`
- `sales -> xiaosales`

### 1.4 AGENTS.md / SOUL.md 质量简评

| 类型 | 覆盖情况 | 评价 |
|---|---|---|
| 正式业务 agent 的 AGENTS.md | 大多存在 | 结构完整，但模板痕迹很重，差异化不足 |
| 正式业务 agent 的 SOUL.md | 除 batch/main/tcm-meridian 外大多存在 | 可用，但多数只有 5-8 行，缺少决策边界、口头风格、升级/降级策略 |
| 系统/残留 agent 文档 | 质量参差 | `telegram-agent` 偏系统说明，`xiaotu` 偏占位，`claude/xiaoq/xiaoresearch` 为空 |

补充判断：
- `ops/AGENTS.md` 质量相对最好，包含内部通信信任规则与 pass 使用边界
- `main/AGENTS.md` 适合 CEO 角色，但缺少更细的 delegation / escalation 规则
- `xiaotu/AGENTS.md`、`telegram-agent/AGENTS.md` 可读，但不足以支撑正式长期运行

---

## 2. 问题清单（按严重程度排序）

### P0 / 严重

1. **配置中心分裂，目录结构与真实运行配置不一致**
   - 现象：审查要求默认去看 `~/.openclaw/agents/*/agent.json`，但真实正式配置集中在 `openclaw.json`
   - 风险：维护者会误判 agent 状态；文档审查与运行结果脱节；容易改错文件
   - 影响：全局

2. **agent 目录元数据缺失严重，导致“看目录无法判断可用性”**
   - 20 个目录中仅 `tcm-meridian` 有 `agent.json`
   - 20 个目录中 **0 个**有 `models.json`
   - 20 个目录中 **0 个**有 agent 级 `IDENTITY.md`
   - 风险：无法快速识别人格、模型、路由、技能边界

3. **存在明显残留/废弃 agent 目录，且命名与正式 accountId 重叠**
   - `claude`：空壳目录
   - `xiaoq`：与正式 `quant(accountId=xiaoq)` 混淆
   - `xiaoresearch`：与正式 `research(accountId=xiaoresearch)` 混淆
   - `xiaotu`：疑似辅助/测试占位
   - `telegram-agent`：系统目录，但未纳入统一配置框架
   - 风险：误用目录、错误派发、错误审查、后续自动化扫描歧义

4. **Cron 仍有 6 个 error，失败类型并非单一，说明调度韧性不足**
   - `data`: 夜间深度进化失败，错误链含 `zai/glm-5.1 401` + fallback timeout
   - `content`: `daily-gzh-content` 超时；`MediaClaw daily xhs cover prep` 遇到 `GatewayDrainingError`
   - `main`: `系统熵扫描` Telegram `sendMessage` 网络失败
   - 另有 2 个 disabled 历史任务保留 error 状态
   - 风险：夜间任务堆积、错误噪音、误导运营判断

### P1 / 中等

5. **模型策略过度统一，未按任务类型分层**
   - 13 个正式 agent 全部同一 primary/fallback 链
   - 不区分：CEO 调度 / 法务审查 / 编码 / 内容生产 / 高频监控
   - 风险：成本不优、时延不优、错误形态一致化

6. **skills 配置几乎未显式声明，agent 边界主要靠文档而非配置**
   - `openclaw.json` 中各正式 agent 的 `skills` 数组均为 0
   - `tcm-meridian` 是唯一显式声明 4 个 skills 的特例
   - 风险：运行时能力边界不清；迁移/复制/审计困难；文档与实际可用 skill 漂移

7. **AGENTS.md 过度模板化，差异化不足**
   - `code/content/data/finance/law/market/pm/product/quant/research/sales` 的 AGENTS 模版几乎一致
   - 风险：看似完整，实则缺少真实决策原则、禁区、交付标准差异

8. **部分 agent 人设缺失或不完整**
   - 缺 `SOUL.md`：`batch`、`main`、`tcm-meridian`、`telegram-agent`、`xiaoq`、`xiaoresearch`、`xiaotu`、`claude`
   - 其中真正影响运行体验的重点是：`main`、`batch`、`tcm-meridian`

### P2 / 次要

9. **已知问题清单本身已过时**
   - `law` 实际有 `SOUL.md`
   - `telegram-agent`、`xiaotu` 实际有 `AGENTS.md`
   - “所有 agent 都是 opus primary” 与现状不符
   - 风险：后续治理动作基于错误假设展开

10. **少数 agent 利用率偏低**
   - `research` 仅 1 个 cron
   - `pm / market / law` 各 1 个 cron
   - `product / sales` 0 个 cron
   - 风险：角色设定完整但业务承载不足，形成“配置型 agent”而非“生产型 agent”

---

## 3. 优化建议（按实施难度排序）

### P0（低难度，立刻做）

#### 1) 建一份“agent 注册表”，统一描述真实配置来源
**建议**：新增 `~/.openclaw/agents/REGISTRY.md` 或 `agents-index.json`，至少包含：
- agentId
- 目录路径
- 是否正式启用
- 模型来源（openclaw.json / local agent.json）
- Telegram/accountId
- 是否有 AGENTS/SOUL/IDENTITY
- 是否有 cron
- owner / 用途 / 状态（正式、实验、废弃）

**价值**：解决“目录结构 != 运行配置”的首要混乱。

#### 2) 立即补齐所有正式 agent 的 `IDENTITY.md`
**优先补齐对象**：
- `main`
- `ops`
- `code`
- `content`
- `data`
- `quant`
- `research`
- `finance`
- `market`
- `pm`
- `law`
- `product`
- `sales`
- `batch`

**最低模板字段**：
- Name
- Role
- Emoji
- Voice / Tone
- Boundaries
- Escalation rules

**原因**：现在人格定义主要散落在 `SOUL.md`/`AGENTS.md`，缺少统一身份层。

#### 3) 修正过时审查基线
把以下认知更新到团队文档：
- 正式模型配置主源是 `~/.openclaw/openclaw.json`
- 正式 Telegram 绑定主源是 `openclaw.json.bindings`
- agent 目录不是当前唯一事实来源

#### 4) 处理 6 个当前报错 cron
优先级顺序：
1. `🧬 小data 夜间深度进化`：先修 `zai/glm-5.1` 认证失败，再降低 fallback 超时链路
2. `daily-gzh-content`：900s 已打满，需拆 prompt 或改成两段任务
3. `MediaClaw daily xhs cover prep`：避免在 Gateway restart/draining 窗口运行
4. `🧹 系统熵扫描`：补 Telegram 发送重试/降级通知
5. 清理 2 个 disabled 且保留 error 状态的历史任务，避免污染统计

### P1（中等难度，建议本周做）

#### 5) 按任务类型重做模型分层，不要 13 个正式 agent 全部同配
**建议分层**：

- **A 层：高价值深度推理**
  - `main`, `law`, `code`, `research`
  - primary：`shibacc/claude-sonnet-4-6` 或更强模型
  - fallback：`glm-5.1` + `MiniMax-M2.7-highspeed`
  - 说明：这类任务更看重推理稳定性与质量，而不是最低成本

- **B 层：常规生产 / 运营执行**
  - `ops`, `pm`, `product`, `market`, `sales`, `finance`
  - primary：`zai/glm-5.1`
  - fallback：`MiniMax-M2.7-highspeed`，最后再走 Claude
  - 说明：兼顾成本与速度

- **C 层：高频巡检 / 批处理 / 数据汇总**
  - `batch`, `data`, `content` 中的流水线型任务
  - primary：便宜快模型（如 `MiniMax-M2.7-highspeed` 或更便宜稳定模型）
  - fallback：`glm-5.1`
  - 说明：这些任务量大、频率高，统一上重模型浪费明显

- **特例层：专案 agent**
  - `tcm-meridian`
  - 保持项目内独立配置，但补全人格/身份文档

#### 6) fallback 链做差异化，而不是所有 agent 一条链
**当前问题**：所有正式 agent 同一 fallback 顺序，导致同一种供应商故障会全体一起受伤。

**建议**：
- 深度推理 agent：`sonnet/opus -> glm -> MiniMax`
- 高频任务 agent：`MiniMax -> glm -> Claude`
- 发消息型 agent：优先低延迟模型，避免超时后层层 fallback
- 关键业务 agent（如 quant 盘中任务）：减少 fallback 层数，宁可 fail-fast 也不要拖到机会窗口结束

#### 7) 把 skills 从“隐性依赖”改为“显性声明”
当前 13 个正式 agent 的 `skills=0`，明显不利于治理。

**建议最低技能包**：
- `ops`: `healthcheck`, `node-connect`, `openclaw-memory-enhancer`, `verification-before-completion`
- `code`: `coding-agent`, `systematic-debugging`, `test-driven-development`, `verification-before-completion`
- `research`: `summarize`, `competitive-analysis`, `writing-plans`
- `content`: `summarize`, `humanizer`, `poster-design-generation`（按需）
- `finance`: `sql-optimization`（若有数据）、`summarize`
- `main`: `subagent-driven-development`, `dispatching-parallel-agents`, `verification-before-completion`

#### 8) 重写 AGENTS.md，减少模板复制
建议保留统一框架，但让每个 agent 至少补齐 4 个差异化区块：
- 典型任务样例
- 明确拒绝的任务
- 输出格式标准
- 升级/求助条件

### P2（较高难度，可分阶段做）

#### 9) 将正式 agent 目录与运行时配置彻底对齐
两种路线二选一：

- **路线 A：完全中心化**
  - 承认 `openclaw.json` 是唯一事实源
  - agent 目录只存人格/文档
  - 增加自动生成索引，禁止再要求审 `agent.json`

- **路线 B：回归 per-agent 配置**
  - 给每个正式 agent 补 `agent.json` / `models.json`
  - `openclaw.json` 只保留全局默认
  - 成本更高，但架构更清晰

**建议优先路线 A**：当前系统已经明显偏中心化，强行回归会有大量迁移工作。

#### 10) 为正式 agent 建“状态标签”
建议每个 agent 标注：
- `production`
- `system`
- `experimental`
- `deprecated`

这样未来脚本可以自动过滤：
- 审计只看 production/system
- 清理优先 deprecated
- 不再把空壳目录混进正式盘点

---

## 4. Cron 优化建议

### 4.1 当前总体情况

- 总数：44
- 启用：39
- 禁用：5
- 最新状态：
  - `ok`: 37
  - `error`: 6
  - `skipped`: 1
- 任务量最多 agent：
  - `main`: 11
  - `quant`: 8
  - `ops`: 7
  - `content`: 7

### 4.2 失败任务清单

| Agent | Cron | 状态 | 现象 | 建议 |
|---|---|---|---|---|
| data | 🧬 小data 夜间深度进化 | error | `glm-5.1` 401 + 后续 timeout | 修 auth；缩短 fallback 链 |
| content | daily-gzh-content | error | 900s timeout | 拆任务 / 精简 prompt / 先采集后成稿 |
| content | MediaClaw daily xhs cover prep | error | GatewayDrainingError | 避开重启窗口，加入 retry with jitter |
| main | 🧹 系统熵扫描 (每周) | error | Telegram sendMessage 网络失败 | 增加发送重试与本地落盘兜底 |
| main | 🧠 蜂群学习 R9/10 | disabled + error历史 | 历史一次性任务残留 | 归档或删除 |
| main | 🧠 蜂群学习 R10/10 | disabled + error历史 | 历史一次性任务残留 | 归档或删除 |

### 4.3 时间分布与资源竞争

#### 集中时段
当前固定时点较拥挤的槽位：
- `10:00`：3 个任务
- `21:00`：3 个任务
- `09:00`：2 个任务
- `09:30`：2 个任务
- `12:00`：2 个任务
- `22:00`：2 个任务

#### 夜间“深度进化”排布
现有排布反而相对整齐：
- 00:00 ops
- 00:05 code
- 00:10 quant
- 00:15 research
- 00:20 finance
- 00:25 data
- 00:30 market
- 00:35 pm
- 00:40 content
- 00:45 law
- 00:50 main
- 07:00~07:50 同样错峰第二轮

**评价**：这一组 cron 设计是合理的，没有明显同秒拥堵。

### 4.4 具体优化建议

#### P0
1. **避免与 Gateway 定时重启冲突**
   - 当前 `Gateway 定时重启` 在 `03:00`
   - 所有依赖浏览器 / 发送 / 长会话任务应避开重启前后 5-10 分钟
   - 对 `GatewayDrainingError` 加自动重试一次

2. **给消息发送型任务增加 delivery fallback**
   - Telegram 网络失败不应直接记总任务失败
   - 可先写本地报告，再二次补发

3. **对高耗时内容任务拆阶段**
   - 采集
   - 筛选
   - 生成
   - 推送
   这样能减少 900s/1200s 长超时打满的情况

#### P1
4. **优化 21:00-22:00 内容任务拥堵**
   当前：
   - 20:20 `xhs cover prep`
   - 21:00 `daily-xhs-content`
   - 21:30 `daily-gzh-content`
   - 22:00 `daily-douyin-content`

   **建议**：
   - `xhs cover prep` 提前到 19:50 或改为 20:00
   - `daily-gzh-content` 延后到 21:40 或拆成预处理+发布
   - 保持 `daily-douyin-content` 22:00 不变

5. **减少盘中重任务和汇总任务重叠**
   quant 当前有：
   - `全品类日盘猎杀` 每小时整点
   - `仓位监控+止盈止损` 每小时 30 分
   - `猎杀汇总报告` 每 4 小时整点

   **建议**：
   - 汇总报告避开整点猎杀，可改到 `:10`
   - 盘中关键任务尽量 fail-fast，不要大范围 fallback 拉长执行

#### P2
6. **建立 cron 分层标签**
   - `critical`：盘中交易、资金监控、同步类
   - `batch`：学习、夜间进化、知识库同步
   - `content`：文章、封面、素材
   - `reporting`：日报、状态汇报

   后续可以基于标签做：
   - 不同 timeout 默认值
   - 不同 fallback 策略
   - 不同失败告警阈值

### 4.5 timeout 合理性判断

- 当前任务 duration 中位数约 `137989ms`（约 138s）
- P90 约 `366374ms`（约 366s）

**判断**：
- `600s` 适合作为大部分复杂任务上限
- `900s+` 应只留给明确长链路任务
- `1800s~2400s` 过长，容易拖住队列，应仅用于少数人工不可拆分任务

**建议默认值**：
- 快速巡检：120-240s
- 汇总/报告：300-600s
- 长内容生成：600-900s
- 超长研究任务：优先拆分，少用 1800s+

---

## 5. 废弃/冗余清理建议

### 建议立即标记为 deprecated

| Agent | 原因 | 建议动作 |
|---|---|---|
| claude | 无任何文档/配置 | 先标 deprecated，观察 7 天后删除 |
| xiaoq | 与 `quant(accountId=xiaoq)` 混淆 | 标 deprecated，迁移说明写清 |
| xiaoresearch | 与 `research(accountId=xiaoresearch)` 混淆 | 标 deprecated，迁移说明写清 |

### 建议评估后处理

| Agent | 原因 | 建议动作 |
|---|---|---|
| xiaotu | 仅辅助占位，文档简单，无配置 | 若无真实调用链，归档 |
| telegram-agent | 系统路由型目录，但未纳入统一索引 | 保留，但标记 `system` 并补注册表 |
| batch | 角色合理，但缺 SOUL/IDENTITY，且无独立配置 | 保留，补文档后纳入正式框架 |

### disabled 历史 cron 清理
建议归档或删除以下一次性/学习型历史任务，避免污染统计：
- `🧠 蜂群学习 R9/10 - 私有去中心化军团`
- `🧠 蜂群学习 R10/10 - 最终落地方案`
- `🏗️ MediaClaw 生产级进化 (20轮 01:00-07:00)`
- `🎨 封面设计学习 (R1-R10)`
- `🌍 出海变现学习 (R1-R10)`

建议做法：
- 若需留痕，迁移到 `cron-archive.json`
- 主 `jobs.json` 只保留运行态任务

---

## 6. 最终结论

### 一句话结论
当前系统的最大问题不是“少几个 md 文件”，而是**agent 目录结构、运行时配置、审查认知三者已经脱钩**。

### 最值得优先做的 5 件事
1. 建立 agent 注册表，明确真实配置源
2. 补齐正式 agent 的 `IDENTITY.md`
3. 清理/标记废弃目录：`claude / xiaoq / xiaoresearch`
4. 修复当前 6 个报错 cron，并归档 disabled 历史任务
5. 按任务类型重做模型与 fallback 分层，停止 13 个正式 agent 一刀切

### 管理判断
- **架构层面**：系统已事实中心化，应承认并治理，而不是继续按“每 agent 一个 agent.json”思路审查
- **运营层面**：cron 整体健康度已不差（37/44 ok），但失败类型暴露出认证、超时、Gateway 生命周期、消息投递四类系统性问题
- **组织层面**：正式 agent 已成型，但文档体系仍停留在“模板可读”，离“生产治理可审计”还有一段距离
