# 附录 B：Cron 任务全清单

> 数据来源：`~/.openclaw/cron/jobs.json`，截至 2026-04-08

## 统计

| 维度 | 数值 |
|------|------|
| 总任务数 | 44 |
| 启用 | 39 |
| 禁用 | 5 |
| 状态 ok | 37 |
| 状态 error | 6 |
| 任务量最多的 Agent | main (11)、quant (8)、ops (7)、content (7) |

## 交易与金融监控（10 个）

| Agent | 任务名称 | 频率 | timeout | delivery | 状态 |
|-------|---------|------|---------|----------|------|
| quant | Polymarket 每日持仓盘点 | 09:30 | 600s | announce | ✅ |
| quant | Polymarket 周度绩效回顾 | 周一 10:00 | 2400s | announce | ✅ |
| quant | 仓位监控+止盈止损 | 每 1h | 1200s | announce | ✅ |
| quant | 全品类日盘猎杀 | 每 1h | 1800s | announce | ✅ |
| quant | 猎杀汇总报告 | 每 4h | 900s | announce | ✅ |
| quant | 新闻预测监控 | 自定义 | 600s | announce | ✅ |
| quant | 🐦 Elon 推文盘 | 21-03 每h | 900s | announce | ✅ |
| finance | A股基金监控 | 工作日 10:30/12:30/14:30 | 120s | none | ✅ |
| finance | A股基金监控(结算值) | 工作日 20:30 | 2400s | none | ✅ |
| finance | 🧬 小finance 夜间深度进化 | 00:20/07:20 | 600s | none | ✅ |

## 内容生产（5 个）

| Agent | 任务名称 | 频率 | timeout | delivery | 状态 |
|-------|---------|------|---------|----------|------|
| data | 📰 每日热点信息报 | 08/12/20 | 1200s | none | ✅ |
| content | 📝 每日选题推荐 | 09:30 | 900s | none | ✅ |
| content | daily-xhs-content | 21:00 | 1200s | announce | ✅ |
| content | daily-gzh-content | 21:30 | 900s | announce | ❌ |
| content | daily-douyin-content | 22:00 | 600s | announce | ✅ |

## 系统运维（7 个）

| Agent | 任务名称 | 频率 | timeout | delivery | 状态 |
|-------|---------|------|---------|----------|------|
| ops | 自动同步 GitHub 仓库 | 12/22 | 240s | none | ✅ |
| ops | API 用量与余额统计 | 09/21 | 1800s | none | ✅ |
| ops | Gateway 定时重启 | 03:00 | - | none | ⏭️ |
| ops | 📚 QMD 知识库增量同步 | 01:15 | 3600s | none | ✅ |
| ops | LinuxDo 福利羊毛监控 | 自定义 | 600s | none | ✅ |
| main | Session 文件清理 | 周六 02:00 | - | none | ✅ |
| main | 模型健康检查 | 09:10 | 360s | none | ✅ |

## 团队管理（3 个）

| Agent | 任务名称 | 频率 | timeout | delivery | 状态 |
|-------|---------|------|---------|----------|------|
| main | 小a团队状态汇报 | 09/15/21 | 600s | none | ✅ |
| main | 🌅 CEO 早会统筹 | 08:30 | 1200s | announce | ✅ |
| main | 🔍 团队监工巡检 | 每 15min (08-23) | 900s | announce | ✅ |

## 夜间深度进化（12 个）

| Agent | 时间 | timeout | 状态 |
|-------|------|---------|------|
| 🧬 小ops | 00:00 / 07:00 | 900s | ✅ |
| 🧬 小code | 00:05 / 07:05 | 600s | ✅ |
| 🧬 小quant | 00:10 / 07:10 | 900s | ✅ |
| 🧬 小research | 00:15 / 07:15 | 600s | ✅ |
| 🧬 小finance | 00:20 / 07:20 | 600s | ✅ |
| 🧬 小data | 00:25 / 07:25 | 1200s | ❌ |
| 🧬 小market | 00:30 / 07:30 | 600s | ✅ |
| 🧬 小pm | 00:35 / 07:35 | 900s | ✅ |
| 🧬 小content | 00:40 / 07:40 | 900s | ✅ |
| 🧬 小law | 周日 00:45 | 1200s | ✅ |
| 🧬 小a CEO | 00:50 / 07:50 | 600s | ✅ |
| 📹 小content 短视频学习 | 10:00 | 600s | ✅ |

## 成本报告（2 个）

| Agent | 任务名称 | 频率 | timeout | delivery | 状态 |
|-------|---------|------|---------|----------|------|
| ops | 📊 每日 Token 报告 + 飞书上报 | 23:00 | 1800s | none | ✅ |
| ops | API 用量与余额统计 | 09/21 | 1800s | none | ✅ |

## 已禁用（5 个）

| Agent | 任务名称 | 原因 |
|-------|---------|------|
| main | 🧠 蜂群学习 R9/10 | 已完成 |
| main | 🧠 蜂群学习 R10/10 | 已完成 |
| code | 🏗️ MediaClaw 生产级进化 | 已完成 |
| main | 🎨 封面设计学习 R1-R10 | 已完成 |
| main | 🌍 出海变现学习 R1-R10 | 已完成 |

## 错误任务详情

| 任务 | 错误类型 | 建议 |
|------|---------|------|
| 🧬 小data 夜间深度进化 | zai/glm-5.1 401 + fallback timeout | 修 auth；缩短 fallback 链 |
| daily-gzh-content | 900s timeout | 拆任务 / 精简 prompt |
| MediaClaw daily xhs cover prep | GatewayDrainingError | 避开重启窗口 |
| 🧹 系统熵扫描 | Telegram sendMessage 网络失败 | 增加发送重试 |
| 🧠 蜂群学习 R9/10 | 已禁用，历史 error | 归档或删除 |
| 🧠 蜂群学习 R10/10 | 已禁用，历史 error | 归档或删除 |
