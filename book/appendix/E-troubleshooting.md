# 附录 E：故障排查手册

## 快速诊断流程

```
问题发生
  ↓
是哪个 Agent？ → 对应 agent 目录
  ↓
是 Cron 还是手动任务？ → cron jobs.json vs session log
  ↓
模型/网络/配置？ → healthcheck / 日志 / 配置文件
  ↓
修复 → 验证 → 记录
```

## 常见故障与解决方案

### 1. Agent 不回复

**症状**：Telegram 群里 @ Agent 没反应。

**排查步骤**：

```bash
# 1. 检查 Gateway 状态
openclaw gateway status

# 2. 检查 Telegram 连接
# 看 Gateway 日志中是否有 Telegram 连接错误
journalctl --user -u openclaw-gateway --since "10 min ago" | grep -i telegram

# 3. 检查 Agent 是否有活跃 session
ls -lt ~/.openclaw/agents/*/sessions/*.jsonl | head -5

# 4. 检查 groupAllowFrom 配置
cat ~/.openclaw/openclaw.json | grep -A 5 groupAllowFrom
# 注意：应该填用户 ID，不是群 ID
```

**常见原因**：
- Gateway 挂了 → `openclaw gateway restart`
- Telegram token 过期 → `pass show api/telegram-xiao<name>-bot` 检查
- `groupAllowFrom` 配置错误 → 改为用户 ID
- Clash fake-ip 拦截 → 添加 `telegram.org` 到 `fake-ip-filter`

### 2. Cron 任务失败

**症状**：Cron 状态显示 error。

**排查步骤**：

```bash
# 1. 查看所有 cron 状态
openclaw cron list

# 2. 查看具体任务
cat ~/.openclaw/cron/jobs.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
for j in data['jobs']:
    if j.get('state', {}).get('lastStatus') == 'error':
        print(f\"{j['name']}: {j.get('state', {}).get('lastError', 'unknown')}\")
"

# 3. 检查模型认证
# 401 错误 = API key 过期或无效
bash ~/clawd/scripts/verify-keys.sh

# 4. 检查 timeout
# timeout 打满 = 任务太重，需要拆分
```

**常见原因**：
- `401 Unauthorized` → API key 过期，运行 `pass insert api/xxx` + `rebuild-env.sh`
- `GatewayDrainingError` → Gateway 正在重启，避开 03:00 窗口
- `Timeout` → 任务太重，拆分或精简 prompt
- `Network Error` → Clash 代理问题，检查 `fake-ip-filter`

### 3. 模型调用失败

**症状**：Agent 回复"I'm unable to..."或直接报错。

**排查步骤**：

```bash
# 1. 模型健康检查
timeout 120 bash ~/clawd/scripts/model-health-check.sh

# 2. 检查具体 provider
# 测试 ZAI
curl -s https://api.zai.com/v1/models -H "Authorization: Bearer $(pass show api/zai)" | head -20

# 3. 检查 fallback 链
cat ~/.openclaw/openclaw.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
for p, conf in data.get('providers', {}).items():
    print(f\"{p}: {conf.get('baseUrl', 'default')}\")
"
```

**常见原因**：
- Provider API key 过期 → 轮换 key
- Provider 本身挂了 → fallback 到其他 provider
- 配置文件错误（openclaw.json 和 models.json 不一致） → 双文件同步修复

### 4. 密钥泄露

**症状**：GitHub Secret Scanning 告警。

**处理流程**（30 分钟内完成）：

```bash
# 1. 定位泄露文件和范围
grep -rE 'AIza|sk-|ghp_|xoxb-' <target-dir>/ --include='*.py' --include='*.js' --include='*.json' -l

# 2. 清除 Git 历史
cd <repo>
git filter-repo --invert-paths --path <compromised-file> --force

# 3. Force push
git push origin --force --all

# 4. 轮换密钥（如果是我们的 key）
pass insert api/xxx

# 5. 重建环境
bash ~/clawd/scripts/rebuild-env.sh
systemctl --user restart openclaw-gateway

# 6. 验证
bash ~/clawd/scripts/verify-keys.sh

# 7. 记录事故
echo "## $(date +%Y-%m-%d) 密钥泄露事故" >> ~/clawd/MEMORY.md
```

### 5. 内存/CPU 过高

**排查步骤**：

```bash
# 1. 检查 Chrome 残留
pgrep -c chrome
# > 0 且无活跃 browser 任务 → 清理
pkill -9 -f chrome

# 2. 检查 session 文件数
ls ~/.openclaw/agents/*/sessions/*.jsonl | wc -l
# > 1000 → 清理
find ~/.openclaw/agents/*/sessions/*.jsonl -mtime +14 -delete

# 3. 检查 Gateway 内存
ps aux | grep openclaw-gateway | head -1

# 4. 重启 Gateway
openclaw gateway restart
```

### 6. Tailscale 连接失败

**排查步骤**：

```bash
# 1. 检查 Tailscale 状态
tailscale status

# 2. Ping 目标机器
tailscale ping daniellimac-mini

# 3. SSH 测试
ssh danielli@daniellimac-mini.tail0db0a3.ts.net "echo ok"

# 4. 检查 Clash 冲突
# 确保 --noproxy "*" 绕过代理
curl --noproxy "*" "http://<IP>:11434/api/tags"
```

**常见原因**：
- 目标机器离线 → `tailscale status` 检查
- Clash 拦截 → 加 `--noproxy "*"`
- Tailscale 服务未启动 → `sudo systemctl start tailscaled`

### 7. 浏览器自动化失败

**排查步骤**：

```bash
# 1. 检查浏览器状态
pgrep -c chrome

# 2. 检查 Playwright 安装
python3 -c "from playwright.async_api import async_playwright; print('ok')"

# 3. 检查 Cookie/Auth 状态
# 查看 storageState 文件是否存在且未过期
ls -la ~/clawd/skills/xhs-smart-publisher/auth/
```

**常见原因**：
- Cookie 过期 → 需要重新登录
- Chrome 残留 → `pkill -f chrome`
- 内存不足 → 重启 Gateway
- 平台前端改版 → 更新脚本

### 8. 内容发布失败

**排查步骤**：

```bash
# 1. 检查内容是否生成
ls -la ~/clawd/workspace/content-pipeline/output/

# 2. 检查封面是否生成
ls -la ~/clawd/workspace/content-pipeline/covers/

# 3. 检查 Cron 执行状态
openclaw cron list | grep -E "xhs|gzh|douyin"

# 4. 检查平台 Auth
# 小红书：Cookie 是否过期
# 公众号：API token 是否有效
# 抖音：Cookie 是否过期
```

## 日常巡检命令集

```bash
# 系统总览
openclaw gateway status
openclaw cron list 2>&1 | grep -c "error"

# 资源检查
free -h
df -h /
pgrep -c chrome

# 网络检查
tailscale status | grep -v offline
curl -s -o /dev/null -w "%{http_code}" https://api.telegram.org

# 密钥检查
bash ~/clawd/scripts/verify-keys.sh

# 模型健康
timeout 120 bash ~/clawd/scripts/model-health-check.sh

# Session 清理
ls ~/.openclaw/agents/*/sessions/*.jsonl | wc -l
```

## 紧急联系方式

| 资源 | 路径/命令 |
|------|----------|
| 密钥管理 | `pass show api/xxx` |
| 环境变量重建 | `bash ~/clawd/scripts/rebuild-env.sh` |
| 密钥验证 | `bash ~/clawd/scripts/verify-keys.sh` |
| 安全扫描 | `bash ~/clawd/skills/pre-push-security-scan/scripts/scan.sh` |
| Gateway 重启 | `openclaw gateway restart` |
| 日志查看 | `journalctl --user -u openclaw-gateway -f` |
