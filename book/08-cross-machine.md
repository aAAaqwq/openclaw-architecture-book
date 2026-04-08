# 第8章：跨机器部署

## 8.1 为什么需要多机器

单机部署当然简单，但 OPC 模式有几个硬需求：

1. **24/7 在线**：Ubuntu 服务器跑核心服务，但 Daniel 的 Mac 可能关机
2. **本地模型**：Mac 的 ARM 芯片跑 Ollama 效率高，Ubuntu 没有 GPU
3. **浏览器自动化**：Playwright 需要图形环境，Mac 天然支持
4. **物理分散**：Mac Mini 在不同地点，可以作为边缘计算节点
5. **未来多租户**：Mac Studio（36GB+ 内存）计划做 10-20 个租户的 OpenClaw 实例

当前架构（3 台物理机器 + Tailscale 组网）：

```
┌─────────────────────────────────────────┐
│  Tailscale 网络 (tail0db0a3.ts.net)     │
│                                          │
│  daniel-ubuntu (100.112.88.20)          │
│  ├── OpenClaw Gateway (主)               │
│  ├── 12 个 Agent                         │
│  ├── 44 个 Cron                          │
│  └── pass 密钥金库                       │
│                                          │
│  daniellimac-mini (100.106.217.18)      │
│  ├── OpenClaw Gateway (从)               │
│  ├── Ollama (qwen3:8b, deepseek-r1:8b)  │
│  └── Embedding 服务                      │
│                                          │
│  danielmac-studio (100.65.110.126)      │
│  ├── Ollama (qwen3.5:9b, qwen3:0.6b)   │
│  └── 未来多租户 OpenClaw                  │
│                                          │
│  [离线] daniel-win11 (100.92.207.37)    │
│  [离线] redmi-turbo-4 (100.83.164.113)  │
└─────────────────────────────────────────┘
```

## 8.2 Tailscale 组网

### 为什么选 Tailscale

| 方案 | 优势 | 劣势 | 结论 |
|------|------|------|------|
| **Tailscale** | 零配置 VPN、WireGuard 加密、MagicDNS | 免费版 100 设备 | ✅ 选它 |
| ZeroTier | 类似功能 | DNS 不如 Tailscale 好用 | 备选 |
| Cloudflare Tunnel | 不需要客户端安装 | 只支持 HTTP | 不适合 |
| SSH 反向隧道 | 无需第三方 | 不稳定、难维护 | 临时方案 |

### 网络拓扑

Tailscale 的 MagicDNS 让所有设备可以通过域名互访：

```bash
# 不用记 IP，用域名
ssh danielli@daniellimac-mini.tail0db0a3.ts.net
ssh laotian@laotianmac-mini
curl http://danielmac-studio:11434/api/tags  # Ollama API
```

### 设备状态

| 设备 | Tailscale IP | 系统 | 状态 |
|------|-------------|------|------|
| daniel-ubuntu | 100.112.88.20 | Linux | ✅ 在线（主节点） |
| danielmac-studio | 100.65.110.126 | macOS | ✅ 在线 |
| daniellimac-mini | 100.106.217.18 | macOS 26.2 | ✅ 在线 |
| laotianmac-mini | 100.91.44.116 | macOS (M4) | ✅ 在线（Peter 团队） |
| daniel-win11 | 100.92.207.37 | Windows | ❌ 离线 7 天 |
| redmi-turbo-4 | 100.83.164.113 | Android | ❌ 离线 16 天 |

## 8.3 Mac Mini 接入

### 小m（daniellimac-mini）— 最活跃的边缘节点

**硬件**：macOS 26.2, Apple ARM64, 8GB RAM, 228GB SSD（9% 已用）

**角色**：
1. OpenClaw 边缘 Agent（通过 Telegram proxy 接入）
2. Ollama 本地模型服务
3. Embedding API 服务

**已部署模型**：

| 模型 | 大小 | 用途 | 状态 |
|------|------|------|------|
| qwen3-embedding:0.6b | 639 MB | Embedding（推荐） | ✅ |
| nomic-embed-text:latest | 274 MB | Embedding（英文） | ✅ |
| qwen3:8b | 5.2 GB | 对话/推理 | ✅ |
| deepseek-r1:8b | 5.2 GB | 推理 | ✅ |

**Embedding API 调用**：
```bash
# 获取当前 Tailscale IP
IP=$(tailscale status | grep daniellimac-mini | awk '{print $1}')

# 调用（必须绕过 Clash 代理！）
curl --noproxy "*" "http://$IP:11434/api/embeddings" \
  -d '{"model": "qwen3-embedding:0.6b", "prompt": "测试文本"}'
```

**⚠️ Clash 代理冲突**：Mac Mini 上运行的 Clash VPN 会拦截 100.x.x.x 的 Tailscale 流量。所有请求必须加 `--noproxy "*"` 或设置 `no_proxy=100.0.0.0/8`。

这个问题困扰了我们很长时间，最终通过在 tailscaled 的 systemd override 中清除代理环境变量解决：

```ini
# /etc/systemd/system/tailscaled.service.d/override.conf
[Service]
Environment="http_proxy="
Environment="https_proxy="
Environment="HTTP_PROXY="
Environment="HTTPS_PROXY="
```

### Daniel Mac Studio — 未来的多租户节点

**硬件**：macOS, Apple ARM64

**已部署模型**：

| 模型 | 大小 | 用途 |
|------|------|------|
| qwen3.5:9b | 6.6 GB | 对话/推理 |
| qwen3:0.6b | 523 MB | 快速对话 |
| qwen3-embedding:8b | 4.7 GB | Embedding |
| qwen3-embedding:0.6b | 639 MB | Embedding |
| nomic-embed-text:latest | 274 MB | Embedding |

**计划**（来自 `MEMORY.md` TODO）：
- Daniel 计划购入 Mac Studio M4 Max 36GB+（建议 64GB）
- macOS 多用户分割，每用户独立 OpenClaw 实例
- 预计 10-20 个租户
- 待 Daniel 接入机器后操作

### Peter 的 Mac Mini — 外部团队节点

| 项目 | 值 |
|------|------|
| 主机 | PeterQiudeMac-mini (100.118.109.75) |
| Gateway | 18789 (loopback) |
| 用户名 | peterqiu |
| 系统 | macOS ARM64, OpenClaw 2026.3.2 |
| Agents | main, xiaotu, xiaoka, xiaoc, xiaoz, xiaom, xiaow |
| 认证 | SSH 公钥 + Gateway Token |
| 通信 | SSH / sessions_send / 飞书 API |

## 8.4 Clash 冲突的终极解决方案

### 问题描述

Mac Mini 上同时运行了 Clash（科学上网工具）和 Tailscale。Clash 使用 fake-ip 模式（198.18.x.x），会拦截部分流量：

1. **Telegram API 被拦截**：OpenClaw 的 Telegram Bot 无法收发消息
2. **Tailscale 流量被代理**：100.x.x.x 的内网流量被 Clash 代理，导致超时
3. **Ollama API 不可达**：内网调用被拦截

### 解决方案

#### 方案 1：Clash fake-ip-filter 排除

在 Clash 配置中添加排除规则：

```yaml
dns:
  enable: true
  fake-ip-filter:
    - "*.ts.net"          # Tailscale 域名
    - "telegram.org"       # Telegram
    - "t.me"               # Telegram
    - "*.tailscale.com"    # Tailscale
```

这是解决 Telegram 下载问题的关键修复（04-02 P0 事故）。

#### 方案 2：环境变量排除

```bash
# 全局排除 Tailscale IP 段
export no_proxy="100.0.0.0/8,localhost,127.0.0.1"

# 或者每次调用时指定
curl --noproxy "*" "http://100.106.217.18:11434/api/tags"
```

#### 方案 3：Tailscale 侧清除代理环境变量

```bash
# systemd override
sudo systemctl edit tailscaled
# 添加:
[Service]
Environment="http_proxy="
Environment="https_proxy="
```

#### 方案 4：Telegram 代理转发

小m 的 Telegram Bot 依赖 Linux 主机的 HTTP 代理转发：

```yaml
# openclaw.json 中小m 的 Telegram 配置
channels:
  telegram:
    proxy: http://100.112.88.20:18081  # Linux 主机的 HTTP 代理
```

这样 Mac Mini 的 Bot 通过 Linux 服务器的代理连接 Telegram，避开了 Mac Clash 的不稳定。

### 当前状态

- ✅ Telegram 下载：已通过 fake-ip-filter 修复
- ✅ Ollama API：通过 `--noproxy "*"` 绕过
- ⚠️ SSH 反向隧道：临时方案，需要 autossh + LaunchAgent 持久化
- ⚠️ Mac Clash 海外节点：不稳定，影响 Telegram 连接

## 8.5 跨机器通信模式

### sessions_send（Agent 间通信）

```python
# 从主节点向小m的 Agent 发消息
sessions_send(
    sessionKey="agent:quant:telegram:group:-1003890797239",
    message="【CEO指令】检查仓位"
)
```

### SSH 命令执行

```bash
# 通过 SSH 执行远程命令
ssh danielli@daniellimac-mini.tail0db0a3.ts.net "ollama list"

# 使用 ssh-manager Skill
~/clawd/skills/ssh-manager/exec.sh daniellimac-mini "uptime"
```

### Ollama API 直连

```bash
# 小m Ollama
IP=$(tailscale status | grep daniellimac-mini | awk '{print $1}')
curl --noproxy "*" "http://$IP:11434/api/generate" \
  -d '{"model": "qwen3:8b", "prompt": "hello"}'

# Mac Studio Ollama
curl --noproxy "*" "http://100.65.110.126:11434/api/tags"
```

### Gateway API

```bash
# 查询远程 Gateway 状态
TOKEN=$(pass show api/xiaom-gateway-token)
curl -H "Authorization: Bearer $TOKEN" \
  http://100.106.217.18:18789/api/status
```

## 8.6 跨机器部署的最佳实践

1. **Tailscale 是标配**。没有 Tailscale，跨机器通信的复杂度会翻倍。
2. **Clash 和 Tailscale 必须共存**。用 fake-ip-filter 排除冲突域名，不要试图二选一。
3. **本地模型走 Ollama HTTP API**。不要在远程机器上跑 `ollama run`（需要 TTY），走 API 更灵活。
4. **代理转发解决 Telegram 问题**。Mac Clash 不稳定时，通过 Linux 主机转发 Telegram 连接。
5. **SSH 密钥认证 > 密码认证**。所有节点用公钥认证，密码只在紧急时使用。
6. **Gateway Token 用 pass 管理**。远程 Gateway 的 token 存在 pass 中，不硬编码。

---

*下一章：[第9章：内容工厂流水线](09-content-factory.md)*
