# 附录 A：Agent 配置速查

## 正式 Agent 清单

| Agent | accountId | Bot ID | 职责 | Primary 模型 |
|-------|-----------|--------|------|-------------|
| main | 小a (CEO) | - | 战略决策、调度、审核 | zai/glm-5.1 |
| ops | xiaoops | 8265863848 | 运维、监控、告警 | zai/glm-5.1 |
| code | xiaocode | 8204832110 | 代码开发、部署 | zai/glm-5.1 |
| quant | xiaoq | 8512359613 | 量化交易、市场分析 | zai/glm-5.1 |
| research | xiaoresearch | 8066968571 | 研究分析、情报收集 | zai/glm-5.1 |
| data | xiaodata | 8439253095 | 数据采集、数据分析 | zai/glm-5.1 |
| content | xiaocontent | - | 内容创作、文案 | zai/glm-5.1 |
| finance | xiaofinance | 8374531530 | 财务核算、盈亏分析 | zai/glm-5.1 |
| market | xiaomarket | 8248638789 | 市场营销、推广策略 | zai/glm-5.1 |
| pm | xiaopm | 8500606700 | 项目管理、任务分解 | zai/glm-5.1 |
| law | xiaolaw | - | 法务合规、合同审核 | zai/glm-5.1 |
| product | xiaoproduct | - | 产品设计、竞品分析 | zai/glm-5.1 |
| sales | xiaosales | - | 销售拓客、商业分析 | zai/glm-5.1 |

## Fallback 链（统一）

```
zai/glm-5.1 → minimax/MiniMax-M2.7-highspeed → xingsuancode/claude-opus-4-6
```

## 职责矩阵

| 任务类型 | 该派的 Agent | 不该派的 Agent |
|----------|-------------|---------------|
| 数据采集/爬虫 | 小data | 小code、小content |
| 代码开发/部署 | 小code | 小data、小content |
| 内容创作/文案 | 小content | 小code、小data |
| 量化交易/盯盘 | 小quant | 小data、小content |
| 研究分析/调研 | 小research | 小code、小data |
| 系统运维/监控 | 小ops | 小code（部署除外）、小content |
| 项目管理/验收 | 小pm | 小code、小data |
| 法务合规 | 小law | 小code、小data |
| 财务核算 | 小finance | 小code、小data |
| 市场营销 | 小market | 小code、小data |
| 产品设计 | 小product | 小code |
| 销售拓客 | 小sales | 小code |

## 调度命令

```python
# sessions_send 发送消息
sessions_send(
    sessionKey="agent:<agentId>:telegram:group:-1003890797239",
    message="【CEO指令】具体任务"
)

# 示例：派小quant检查仓位
sessions_send(
    sessionKey="agent:quant:telegram:group:-1003890797239",
    message="【CEO指令】检查 SOL 仓位"
)
```

## Session Key 对照表

| Agent | sessionKey |
|-------|-----------|
| 小ops | `agent:ops:telegram:group:-1003890797239` |
| 小code | `agent:code:telegram:group:-1003890797239` |
| 小quant | `agent:quant:telegram:group:-1003890797239` |
| 小data | `agent:data:telegram:group:-1003890797239` |
| 小finance | `agent:finance:telegram:group:-1003890797239` |
| 小research | `agent:research:telegram:group:-1003890797239` |
| 小market | `agent:market:telegram:group:-1003890797239` |
| 小pm | `agent:pm:telegram:group:-1003890797239` |
| 小content | `agent:content:telegram:group:-1003890797239` |
| 小law | `agent:law:telegram:group:-1003890797239` |
| 小product | `agent:product:telegram:group:-1003890797239` |
| 小sales | `agent:sales:telegram:group:-1003890797239` |

## 配置文件路径

| 文件 | 路径 | 说明 |
|------|------|------|
| 主配置 | `~/.openclaw/openclaw.json` | 模型、provider、Telegram 路由 |
| 模型配置 | `~/.openclaw/agents/main/agent/models.json` | 供应商和模型定义 |
| 认证配置 | `~/.openclaw/agents/main/agent/auth-profiles.json` | Auth 轮换 |
| Agent 人格 | `~/.openclaw/agents/<id>/AGENTS.md` | 行为规范 |
| Agent 灵魂 | `~/.openclaw/agents/<id>/SOUL.md` | 核心价值观 |
| Cron 任务 | `~/.openclaw/cron/jobs.json` | 所有定时任务 |
| 环境变量 | `~/.openclaw/.env` (chmod 600) | 运行时密钥 |
