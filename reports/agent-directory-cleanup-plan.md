# Agent 目录规范化方案

## 1. 运行时路径确认

- OpenClaw 在创建/确保 agent workspace 时，使用 `resolveUserPath(params?.dir?.trim() ? params.dir.trim() : DEFAULT_AGENT_WORKSPACE_DIR)` 解析运行时 workspace 目录；随后在该目录下直接查找 `AGENTS.md` / `SOUL.md` / `IDENTITY.md` 等 bootstrap 文件。

- 当前多 agent 实际运行目录落在 `~/.openclaw/agents/<name>/agent/`，因此运行时读取的是 **agent 子目录层**，不是根目录层。

- 证据：`dist/workspace-R-NeOkBt.js` 的 `ensureAgentWorkspace()` 中，`agentsPath = path.join(dir, DEFAULT_AGENTS_FILENAME)`、`soulPath = path.join(dir, DEFAULT_SOUL_FILENAME)`；而这里的 `dir` 是已解析的 agent workspace 目录。现场扫描也显示实际活跃配置与 session 均落在 `~/.openclaw/agents/<name>/agent/` / sibling state 结构。


## 2. 文件规范化操作清单

### 保留 + 移动（安全操作）

| Agent | 操作 | 命令 |
|-------|------|------|
| batch | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/batch/agent/AGENTS.md` |
| code | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/code/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/code/agent/SOUL.md` |
| content | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/content/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/content/agent/SOUL.md` |
| data | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/data/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/data/agent/SOUL.md` |
| finance | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/finance/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/finance/agent/SOUL.md` |
| law | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；补齐 agent/SOUL.md（当前仅根目录存在） | `# 无需移动；保留 /home/aa/.openclaw/agents/law/agent/AGENTS.md ; cp /home/aa/.openclaw/agents/law/SOUL.md /home/aa/.openclaw/agents/law/agent/SOUL.md` |
| main | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/main/agent/AGENTS.md` |
| market | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/market/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/market/agent/SOUL.md` |
| ops | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/ops/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/ops/agent/SOUL.md` |
| pm | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/pm/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/pm/agent/SOUL.md` |
| product | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/product/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/product/agent/SOUL.md` |
| quant | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/quant/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/quant/agent/SOUL.md` |
| research | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/research/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/research/agent/SOUL.md` |
| sales | 保留 agent/AGENTS.md；根目录 AGENTS.md 视为冗余；保留 agent/SOUL.md；根目录 SOUL.md 视为冗余 | `# 无需移动；保留 /home/aa/.openclaw/agents/sales/agent/AGENTS.md ; # 无需移动；保留 /home/aa/.openclaw/agents/sales/agent/SOUL.md` |

### ⚠️ 需 Daniel 确认的删除（红色高危）

| 文件 | 原因 | 大小 |
|------|------|------|
| <span style="color:red">`/home/aa/.openclaw/agents/batch/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 1268 |
| <span style="color:red">`/home/aa/.openclaw/agents/code/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2551 |
| <span style="color:red">`/home/aa/.openclaw/agents/code/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 381 |
| <span style="color:red">`/home/aa/.openclaw/agents/content/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2563 |
| <span style="color:red">`/home/aa/.openclaw/agents/content/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 368 |
| <span style="color:red">`/home/aa/.openclaw/agents/data/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2553 |
| <span style="color:red">`/home/aa/.openclaw/agents/data/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 363 |
| <span style="color:red">`/home/aa/.openclaw/agents/finance/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2551 |
| <span style="color:red">`/home/aa/.openclaw/agents/finance/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 339 |
| <span style="color:red">`/home/aa/.openclaw/agents/law/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2545 |
| <span style="color:red">`/home/aa/.openclaw/agents/main/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 1387 |
| <span style="color:red">`/home/aa/.openclaw/agents/market/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2561 |
| <span style="color:red">`/home/aa/.openclaw/agents/market/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 362 |
| <span style="color:red">`/home/aa/.openclaw/agents/ops/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 3584 |
| <span style="color:red">`/home/aa/.openclaw/agents/ops/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 374 |
| <span style="color:red">`/home/aa/.openclaw/agents/pm/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2530 |
| <span style="color:red">`/home/aa/.openclaw/agents/pm/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 367 |
| <span style="color:red">`/home/aa/.openclaw/agents/product/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2560 |
| <span style="color:red">`/home/aa/.openclaw/agents/product/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 424 |
| <span style="color:red">`/home/aa/.openclaw/agents/quant/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2534 |
| <span style="color:red">`/home/aa/.openclaw/agents/quant/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 2309 |
| <span style="color:red">`/home/aa/.openclaw/agents/research/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2566 |
| <span style="color:red">`/home/aa/.openclaw/agents/research/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 362 |
| <span style="color:red">`/home/aa/.openclaw/agents/sales/AGENTS.md`</span> | 根目录旧版，与 agent/AGENTS.md 重复 | 2554 |
| <span style="color:red">`/home/aa/.openclaw/agents/sales/SOUL.md`</span> | 根目录旧版，与 agent/SOUL.md 重复 | 408 |
| <span style="color:red">`/home/aa/.openclaw/agents/claude`</span> | 疑似废弃 agent，缺少 agent.json | 3983365 |
| <span style="color:red">`/home/aa/.openclaw/agents/xiaoq`</span> | 疑似废弃 agent，缺少 agent.json | 121971 |
| <span style="color:red">`/home/aa/.openclaw/agents/xiaoresearch`</span> | 疑似废弃 agent，缺少 agent.json | 98662 |
| <span style="color:red">`/home/aa/.openclaw/agents/xiaotu`</span> | 疑似废弃 agent，缺少 agent.json | 36016 |
| <span style="color:red">`/home/aa/.openclaw/agents/telegram-agent`</span> | 疑似废弃 agent，缺少 agent.json | 826 |

## 3. 需补充的文件

| Agent | 缺失文件 | 建议内容 |
|-------|---------|---------|
| batch | SOUL.md、IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| claude | SOUL.md、IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| code | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| content | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| data | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| finance | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| law | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| main | SOUL.md、IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| market | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| ops | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| pm | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| product | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| quant | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| research | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| sales | IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| tcm-meridian | SOUL.md、IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| telegram-agent | SOUL.md、IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| xiaoq | SOUL.md、IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| xiaoresearch | SOUL.md、IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |
| xiaotu | SOUL.md、IDENTITY.md | 为运行时目录补齐 agent/ 版本；SOUL 写角色边界/工作风格，IDENTITY 写名称/形象/emoji。 |

## 4. 熵减操作

| 类型 | 文件 | 节省空间 |
|------|------|---------|
| 备份文件 | ~/.openclaw 下 *.bak* 共 61 个 | 94935499 B |
| 临时文件 | /home/aa/clawd/tmp 下超过7天文件 5600 个 | 147655446 B |
| 空目录 | ~/.openclaw 下空目录/仅.gitkeep 目录 | 391 |

## 5. 关键发现

- 14 个核心 agent 中，`AGENTS.md` 双层共存是普遍问题；除 `law` 外，`SOUL.md` 也普遍双层共存。子目录 `agent/` 版明显更完整（多数为根目录版的 2x~7x 大小）。

- `law` 的 `SOUL.md` 只存在根目录，建议**复制到** `~/.openclaw/agents/law/agent/SOUL.md` 后，再将根目录版列入待删清单。

- `batch` 与 `main` 当前无 SOUL；所有 agent 普遍缺失 `IDENTITY.md`，若要统一规范，应优先补到 `agent/` 运行时目录。

- 疑似废弃目录：`claude`、`xiaoq`、`xiaoresearch`、`xiaotu`、`telegram-agent` 均缺少 `agent.json`；其中系统进程里存在多个 `claude-agent-acp`/`claude` 进程，但这是模型/ACP 运行进程名，**不等于** `~/.openclaw/agents/claude/` 目录在被调度。当前 crontab 未发现这几个目录名的活跃 cron 引用。

- 备份文件较多：`~/.openclaw` 下 `*.bak*` 共 61 个，约 94.9 MB，其中大头是 `main/ops/content/data` 的 session 备份。

- `~/clawd/tmp` 下超过 7 天的临时文件 5600 个，约 147.7 MB，属于明显熵增点。

- `~/.openclaw` 下空目录/仅 `.gitkeep` 目录约 391 个，但大量属于 Chrome/浏览器 profile 正常缓存结构，不建议一刀切删除，应只清理业务目录与长期空置 workspace 目录。
