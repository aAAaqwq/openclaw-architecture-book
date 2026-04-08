# 第7章：安全工程

## 7.1 为什么安全是 P0

我们的系统有：
- 12 个 Agent 的 Telegram Bot Token
- 17+ 个 API 供应商的密钥
- GitHub 仓库的 Push 权限
- Polymarket 钱包的私钥
- 飞书、Google、OpenRouter 等第三方服务的 OAuth Token

任何一个泄露都可能导致：
- API 额度被刷光（钱）
- 仓库被篡改（代码安全）
- 钱包被盗（加密货币）
- 数据泄露（隐私）

**我们用了 4 次真实事故才建立起现在的安全体系。**

## 7.2 四次安全事故复盘

### 事故 1：公开仓库硬编码 API Key（02-05）

**现象**：GitHub Secret Scanning 告警，发现公开仓库中硬编码了 API Key。

**根因**：开发时偷懒，直接把 key 写在代码里。想着"先跑起来再改"，然后就忘了。

**处理**：
1. 立即轮换所有暴露的 key
2. 用 `git-filter-repo` 清除历史
3. Force push 覆盖远程仓库

**教训**：**"先跑起来"不包括跳过安全检查。**

### 事故 2：飞书 Secret + OpenRouter Key 泄露（02-21）

**现象**：`feishu_api.py` 中硬编码了飞书 App Secret 和 OpenRouter API Key。

**根因**：开发脚本时为了调试方便，直接写死了密钥。脚本在提交时没被安全扫描拦截。

**处理**：
```bash
# 1. 从历史中彻底清除
git filter-repo --invert-paths --path feishu_api.py --force

# 2. 轮换密钥
pass insert api/openrouter-vip  # 输入新 key

# 3. 重建环境变量
bash ~/clawd/scripts/rebuild-env.sh

# 4. 重启服务
systemctl --user restart openclaw-gateway

# 5. 验证
bash ~/clawd/scripts/verify-keys.sh
```

**教训**：所有密钥必须通过 `pass` 管理，代码中只引用环境变量。

### 事故 3：批量推送导致 12 个真实密钥泄露（03-04）

**现象**：`AGI-Super-Skills` 仓库推送时，12 个真实密钥被上传到 GitHub。

**根因**：批量 `git push` 前没有做安全扫描。本地 Skill 仓库中混入了包含密钥的配置文件。

**处理**：
```bash
# 扫描所有 .py/.js/.json 文件中的密钥模式
grep -rE 'AIza|sk-|ghp_|xoxb-|Bearer [A-Za-z0-9]{20,}' \
  --include='*.py' --include='*.js' --include='*.json' \
  ~/clawd/skills/

# git-filter-repo 批量清除
git filter-repo --invert-paths --path <compromised-file> --force

# Force push
git push origin --force --all
```

**教训**：**批量操作前必须扫描**。人一次看 12 个文件会漏，自动化扫描不会。

### 事故 4：第三方 ClawHub Skill 自带作者 Key（03-14）

**现象**：GitHub Secret Scanning 告警，发现 Google API Key。

**根因**：从 ClawHub 安装的第三方 Skill 中嵌入了作者自己的 API Key。我们安装后直接 `git add` 入库，没有审查。

**处理**：同上流程：filter-repo → force push → 轮换（如果是我们的 key）或删除（如果是别人的 key）。

**教训**：**第三方 Skill 入库前必须安全扫描**。不信任任何外部代码。

## 7.3 密钥管理架构

### pass：唯一真相源

我们用 [pass](https://www.passwordstore.org/)（GPG 加密的命令行密码管理器）作为所有密钥的唯一真相源。

```
pass (金库)
  ├── api/
  │   ├── zai              # ZAI API Key
  │   ├── xingsuancode     # Xingsuancode Key
  │   ├── xingjiabiapi     # Xingjiabiapi Key
  │   ├── aixn             # AIXN Key
  │   ├── kimi             # Moonshot/Kimi Key
  │   ├── minimax          # Minimax Key
  │   ├── xai              # xAI/Grok Key
  │   ├── wow              # WoW Key
  │   ├── xinyuan          # XinYuan Key
  │   ├── openrouter-vip   # OpenRouter Key
  │   ├── github-copilot   # GitHub Copilot Key
  │   ├── google-ai-studio # Google AI Studio Key
  │   ├── boluobao         # Boluobao Key
  │   ├── deepseek         # DeepSeek Key
  │   ├── exa              # Exa Key
  │   ├── perplexity       # Perplexity Key
  │   ├── tavily           # Tavily Key
  │   └── firecrawl        # Firecrawl Key
  ├── team/
  │   ├── peter-ssh        # Peter Mac Mini SSH
  │   ├── peter-gateway-token
  │   └── ...
  └── api/
      ├── feishu-hanxing   # 飞书汉兴
      ├── feishu-personal  # 飞书个人
      └── polymarket-wallet # Polymarket 钱包
```

### 密钥流转链路

```
pass (加密存储)
  ↓ rebuild-env.sh (自动导出)
~/.openclaw/.env (chmod 600，运行时环境变量)
  ↓ systemd EnvironmentFile=
Gateway 进程环境变量
  ↓ ${VAR_NAME} 引用
openclaw.json + agents/*/models.json (零硬编码)
```

**换 key 标准流程**：

```bash
# 1. 更新 pass
pass insert api/xxx
# 输入新 key

# 2. 重建 .env
bash ~/clawd/scripts/rebuild-env.sh

# 3. 重启 Gateway
systemctl --user restart openclaw-gateway

# 4. 验证
bash ~/clawd/scripts/verify-keys.sh
```

整个流程约 30 秒。`rebuild-env.sh` 会从 pass 读取所有密钥，写入 `~/.openclaw/.env`，确保格式正确。

### 配置文件中的密钥引用

**`openclaw.json` 中的特殊处理**：

```json
// ⚠️ OpenClaw 要求 openclaw.json 中的 apiKey 必须是明文
// 这是 OpenClaw 框架的限制，不支持 ${VAR} 格式
{
  "providers": {
    "zai": {
      "apiKey": "实际的 key 值"  // 必须明文
    }
  }
}
```

**缓解措施**：
1. `~/.openclaw/openclaw.json` 在 `.gitignore` 中，永远不会被 commit
2. `rebuild-env.sh` 也会更新 `openclaw.json` 中的 key
3. 文件权限 `chmod 600`

## 7.4 四条安全铁律

### 铁律 1：永不明文记录密钥

- ❌ 禁止在 `memory/*.md`、`MEMORY.md`、任何 `.md`/`.txt` 中写入真实密钥值
- ✅ 只记录 `pass show api/xxx` 引用路径
- ❌ 禁止在对话/思考中复述完整密钥
- ✅ 用 `***` 或 `[REDACTED]` 替代

### 铁律 2：Push 前三层安全扫描

**Layer 1：正则扫描**
```bash
grep -rE 'AIza|sk-|ghp_|xoxb-|Bearer [A-Za-z0-9]{20,}' \
  --include='*.py' --include='*.js' --include='*.json' --include='*.md' \
  <target-dir>/
```

**Layer 2：Skill 扫描**
```bash
# 使用 pre-push-security-scan Skill
cat ~/clawd/skills/pre-push-security-scan/SKILL.md
```

**Layer 3：人工确认**

高风险文件（含 API 调用、配置文件）逐一检查。

### 铁律 3：泄露后 30 分钟内完成处理

1. `git-filter-repo` 清除历史 → force push
2. 判断是否是我们的 key → 是则立即轮换（`pass insert` 新值）
3. 检查 GitHub Secret Scanning alerts 是否关闭
4. 写入 memory 事故记录

### 铁律 4：禁止在群 session 执行长耗时操作

这不是传统意义上的"安全"问题，但对系统稳定性同样关键：

- ❌ 禁止在群 session 里执行 >30s 的工具调用
- ❌ CEO 不亲自跑脚本/benchmark/数据处理
- ✅ 耗时任务派给对应 agent 或 spawn sub-agent 隔离执行
- **根因**：群 session 阻塞 = 所有群消息无法处理，Daniel 体验极差

## 7.5 安全扫描自动化

### pre-push-security-scan Skill

位置：`~/clawd/skills/pre-push-security-scan/`

功能：在 `git push` 前自动扫描所有待推送文件，检测密钥模式。

### skill-config-checker Skill

位置：`~/clawd/skills/skill-config-checker/`

功能：扫描本地所有 Skills，检测需要配置的 API keys、tokens、secrets 等。

```bash
python3 ~/clawd/skills/skill-config-checker/scripts/check_configs.py
```

### key-rotation Skill

位置：`~/.openclaw/skills/key-rotation/`

功能：密钥轮换流程的自动化。触发词："换key"、"rotate key"、"更换密钥"。

## 7.6 Polymarket 钱包安全特别说明

Polymarket 钱包私钥在 02-20 的 Telegram 对话中泄露。

| 项目 | 值 |
|------|------|
| 钱包地址 | `0xd91eF877D04ACB06a9dE22e536765D2Ace246A9b` (Polygon) |
| 余额 | MATIC 7.34, USDC $2.01 |
| 状态 | ⚠️ 私钥已暴露，需轮换 |

**处理**：需要 Daniel 登录 Polymarket 网站执行密钥轮换。这是少数需要人工干预的安全操作——Agent 无法代劳。

**待处理**：Polymarket $153.25 已结算盈利未赎回（02-26），需 Daniel 登录网站执行 redeem。

## 7.7 安全工程的终极原则

1. **密钥只存在于两个地方**：`pass` 加密存储和 `~/.openclaw/.env`（chmod 600）。其他任何地方出现都是 bug。
2. **第三方代码永远不信任**。ClawHub Skill、GitHub 开源项目，入库前必须扫描。
3. **批量操作 = 批量风险**。一次 push 100 个文件，安全扫描不能跳。
4. **事故复盘必须写入 MEMORY.md**。不记录的教训等于没发生。
5. **配置修改必须双文件同步**。`openclaw.json` + `models.json` 同时改，否则重启后配置被覆盖。

---

*下一章：[第8章：跨机器部署](08-cross-machine.md)*
