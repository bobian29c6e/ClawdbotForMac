# Clawdbot（macOS）配置与排错 Runbook

本文件整理了从零配置 Clawdbot、接入 MiniMax、启用 iMessage 通道、处理 macOS 权限问题、pairing/allowlist 安全加固，以及国内替代控制通道的选型建议与常用指令。

---

## 1. 总体架构
- **Clawdbot Gateway**：常驻服务（LaunchAgent），默认监听本机 `ws://127.0.0.1:18789`。
- **Channel（iMessage）**：Clawdbot 通过 `imsg` 读取 `~/Library/Messages/chat.db` 并发送/回复消息。
- **Model Provider（MiniMax）**：Clawdbot 通过 Anthropic 兼容接口调用模型，使用 `Authorization: Bearer <token>`。

关键结论：
- iMessage 是否可用取决于：`imsg` 可用 + 能读 `chat.db`（Full Disk Access）+ Gateway 运行。
- **“自己给自己发消息/回显”**是 self-thread 机制问题，必须把 **控制端** 与 **bot 身份**分离（独立 Apple ID/手机号）。

---

## 2. 目录与关键文件

- 主配置：`~/.clawdbot/clawdbot.json`
- Auth Profiles（密钥存放处）：`~/.clawdbot/agents/main/agent/auth-profiles.json`
- Gateway 日志：`~/.clawdbot/logs/gateway.log`、`~/.clawdbot/logs/gateway.err.log`
- 临时日志：`/tmp/clawdbot/clawdbot-YYYY-MM-DD.log`
- iMessage DB：`~/Library/Messages/chat.db`


---

## 3. MiniMax 配置（最重要的经验点）

### 3.1 baseUrl（国内/国际）

- **国内（中国区）**：`https://api.minimaxi.com/anthropic`
- **国际**：`https://api.minimax.io/anthropic`

baseUrl 用错会导致：
- 401（authentication_error / invalid api key）
- 或请求路由异常

### 3.2 Authorization / token 格式（避免 double Bearer）

Clawdbot 通常会在请求头自动加 `Bearer`。

经验：
- 在 `auth-profiles.json` 中存储的 token **只存纯 key**（例如 `sk-...` / `sk-api-...`）
- **不要**存 `Bearer sk-...`

否则容易出现：
- 401（看似带了 Authorization，但实际格式不对）

### 3.3 余额不足（1008）

报错：
- `HTTP 500: api_error: insufficient balance (1008)`

含义：
- MiniMax 账号余额/额度不足

处理：
- 充值/购买额度
- 或换一个 **有余额** 的 key（同区域 baseUrl 配套）

---

## 4. iMessage 通道：安装与依赖

### 4.1 安装 imsg

```bash
brew install steipete/tap/imsg
which imsg
imsg --help
```

常见路径：
- Apple Silicon Homebrew：`/opt/homebrew/bin/imsg`

### 4.2 imsg 常用自检

- 列出 chats：

```bash
imsg chats
```

- 查历史（不要用尖括号 `<...>`，那会被 zsh 当成重定向）：

```bash
imsg history --chat-id 3083 --limit 10
```

- 发消息：

```bash
imsg send --to "+86xxxxxxxxxxx" --text "test"
```

---

## 5. Clawdbot 配置：插件与通道

编辑 `~/.clawdbot/clawdbot.json`
### 5.1 plugins

确保启用 iMessage 插件：

```json
{
  "plugins": {
    "entries": {
      "imessage": { "enabled": true }
    }
  }
}
```

### 5.2 channels.imessage

```json
{
  "channels": {
    "imessage": {
      "enabled": true,
      "cliPath": "/opt/homebrew/bin/imsg",
      "dbPath": "/Users/<YOU>/Library/Messages/chat.db",
      "dmPolicy": "pairing",
      "groupPolicy": "allowlist",
      "allowFrom": ["+86xxxxxxxxxxx"]
    }
  }
}
```

字段解释：
- `dmPolicy: "pairing"`：陌生私信需要配对
- `groupPolicy: "allowlist"`：群聊严格白名单
- `allowFrom`：强烈建议，只允许特定 sender

---

## 6. macOS 权限

症状：
- `permissionDenied(path: "~/Library/Messages/chat.db", underlying: authorization denied ...)`

原因：
- 运行 `imsg`/读取 `chat.db` 的宿主进程没有 Full Disk Access。

### 6.1 Full Disk Access（必须）

System Settings → Privacy & Security → Full Disk Access

建议加入：
- 你运行 Clawdbot 的宿主应用（例如 IDE：Windsurf.app / Terminal.app）
- `/opt/homebrew/bin/node`
- `/opt/homebrew/bin/imsg`

改完后：
- **重启宿主应用**（例如重启 IDE）
- 重启 Gateway

### 6.2 Automation（可能需要）

如果系统弹窗询问允许 `imsg` 控制 Messages/Automation：
- 选择允许

---

## 7. Gateway 服务（LaunchAgent 常驻）

### 7.1 安装与启动

```bash
clawdbot gateway install
clawdbot gateway start
```

### 7.2 停止/重启

```bash
clawdbot gateway stop
clawdbot gateway restart
```

### 7.3 查看状态

```bash
clawdbot gateway status --timeout 2000
```

正常标志：
- `Service: LaunchAgent (loaded)`
- `Runtime: running (pid ...)`
- `RPC probe: ok`
- `Listening: 127.0.0.1:18789`

---

## 8. Pairing 与白名单（安全）

### 8.1 Pairing 流程

1) 你从 iMessage 给 bot 发消息
2) bot 回复 pairing code
3) 你在 Mac 上批准：

```bash
clawdbot pairing approve imessage <CODE>
```

### 8.2 allowFrom（强烈建议）

只允许你的 sender：

```bash
clawdbot config set channels.imessage.allowFrom --json '["+86XXXXXX"]'
clawdbot gateway restart
```

---

## 9. 解决“自己给自己发/回显”的正确方法

现象：
- 在 Messages 里看到左右两边都像自己在说话

根因：
- 你在 self-thread（用同一个 iMessage 身份既当控制端又当 bot）

解决：
- 必把 **bot 身份**改成独立账号（例如独立 Apple ID 邮箱 `xxx@qq.com`）

操作：
- 在 Mac 的 Messages.app 中退出当前账号
- 登录 bot 专用 Apple ID
- 在手机端给 bot 的邮箱/号码发消息

结论：
- bot 身份所在设备（这台 Mac）需要在线 + Gateway 常驻，才能实时回复

---

## 10. 更换 MiniMax 密钥（新版 CLI 正确用法）

你当前版本的 `clawdbot models auth add` 不接 provider 参数，以下为正确方式：

### 10.1 交互式（推荐）

```bash
clawdbot models auth add
```

在交互中选择 minimax，然后粘贴 token（只粘贴纯 key，不要带 `Bearer `）。

### 10.2 明确指定 provider 的粘贴方式

```bash
clawdbot models auth paste-token --provider minimax --profile-id minimax:default
```

完成后重启 Gateway：

```bash
clawdbot gateway restart
```

---

## 11. 日志与实时排错

### 11.1 深度状态

```bash
clawdbot status --deep
```

### 11.2 实时日志

```bash
clawdbot logs --follow
```

或直接看 gateway 文件：

```bash
tail -f ~/.clawdbot/logs/gateway.log
```

---

## 12. 常见错误 → 对应处理

### 12.1 `permissionDenied chat.db`
- Full Disk Access 给到正确宿主（IDE/Terminal/node/imsg）
- 重启宿主 + 重启 Gateway

### 12.2 `no listener on 18789` / `gateway disconnected`
- `clawdbot gateway install`
- `clawdbot gateway restart`
- `clawdbot gateway status --timeout 2000`

### 12.3 `invalid chat.history params: limit must be >= 1`
- 不要设置 `--history-limit 0`，至少为 1

### 12.4 `insufficient balance (1008)`
- 充值/加额度
- 或换有余额的 key

---

## 13. 国内替代控制通道（总体选型建议）

当你不想依赖 iMessage 时，国内更稳的控制入口通常是：

- **飞书（Feishu）**：最推荐（稳定、签名校验、权限/审计能力好）
- **钉钉**：企业最稳之一
- **企业微信**：可用但接入相对企业化
- **Web 控制台/H5**：强烈建议作为“高权限操作”的底座（强鉴权+审批+审计）

不建议作为“高权限控制电脑”主通道：
- 微信个人号/QQ 个人号机器人（稳定性/合规风险/易掉线）

Telegram：
- 能力强，但国内网络不稳定时容易影响整体稳定性

---

## 14. 安全加固（建议立刻做）

### 14.1 收紧状态目录权限

`status --deep` 提示 `~/.clawdbot` 可被其他用户读取，建议：

```bash
chmod 700 ~/.clawdbot
```

### 14.2 密钥轮换

如果你曾在聊天/终端截图暴露过 key/token：
- 立刻在控制台 revoke
- 用 `models auth paste-token` 重新写入

---

## 15. 指令速查（复制即用）

- Gateway：

```bash
clawdbot gateway install
clawdbot gateway start
clawdbot gateway stop
clawdbot gateway restart
clawdbot gateway status --timeout 2000
```

- 状态与排错：

```bash
clawdbot status --deep
clawdbot logs --follow
clawdbot security audit
```

- iMessage（imsg）：

```bash
imsg chats
imsg history --chat-id <ID> --limit 10
imsg send --to "+861..." --text "test"
```

- Pairing：

```bash
clawdbot pairing approve imessage <CODE>
```

- 只允许指定 sender：

```bash
clawdbot config set channels.imessage.allowFrom --json '["+861..."]'
clawdbot gateway restart
```

- 更新 MiniMax token：

```bash
clawdbot models auth add
# or
clawdbot models auth paste-token --provider minimax --profile-id minimax:default
clawdbot gateway restart
```

---

## 16. 通过消息执行 Shell 命令（高风险）——安全协议与落地建议

本章节是针对“让 bot 在你的 macOS 上执行 shell 命令”的安全规范。该能力属于高风险能力，建议默认禁用，只有在你明确需要时才启用，并且必须配套 **白名单 + 二次确认 + 审计日志**。

### 16.1 核心原则（必须遵守）

- **最小权限**：只允许少数、安全、可解释的命令；默认只读。
- **默认拒绝**：不在白名单的命令一律拒绝。
- **二次确认**：任何实际执行都需要你明确确认（例如回复 `CONFIRM <id>`）。
- **无特权**：禁止 `sudo`，禁止提升权限。
- **无破坏**：禁止删除/覆盖/移动大范围文件、禁止写系统目录。
- **无外连（默认）**：禁止 `curl`/`wget`/`ssh`/`nc` 等网络外连命令（防止数据外泄与横向移动）。
- **可审计**：每次执行都要记录时间、来源 sender、命令、退出码、输出摘要。

### 16.2 强制禁用的命令类型（建议硬拦截）

以下属于“默认禁止”的高危类别（即使在白名单里也建议慎用）：

- **破坏性文件操作**：`rm`、`rmdir`、`mv`（跨目录/批量）、`dd`、`mkfs`、`diskutil`
- **权限/用户管理**：`sudo`、`su`、`chmod`、`chown`、`dscl`、`passwd`
- **进程/系统控制**：`kill`/`killall`（除非只允许杀某个固定进程）、`launchctl`（谨慎）
- **网络外连/下载执行**：`curl`、`wget`、`scp`、`ssh`、`nc`、`python -c`（下载/执行链）
- **脚本解释器任意执行**：`bash -c`、`zsh -c`、`osascript`（若不做严格模板限制）

### 16.3 推荐的“安全白名单”（可先从这些开始）

先从可控、只读、低风险开始：

- `pwd`
- `ls`（限制参数：如仅允许 `ls -la` 或 `ls`）
- `whoami`
- `date`
- `uname -a`
- `uptime`
- `sw_vers`
- `df -h`
- `pmset -g batt`
- `ps aux | head -n 20`（建议固定模板，而不是放开任意 pipe）

如果你必须允许“打开应用”，建议用固定模板而不是任意命令：

- `open -a "Safari"`
- `open -a "Terminal"`

### 16.4 执行前的二次确认流程

建议采用两阶段：

1) **提议（Proposal）**：bot 解析你的意图，生成一条“将要执行的命令”，但不执行。
2) **确认（Confirm）**：你必须回复确认指令，bot 才执行。

建议消息协议：

- 你发：
  - `run: ls -la`
- bot 回：
  - `PROPOSED <id>: ls -la`
  - `Reply: CONFIRM <id> or CANCEL <id>`
- 你回：
  - `CONFIRM <id>`
- bot 执行并回传：
  - `EXIT <code>` + 输出（截断）

注意：
- `<id>` 建议是短随机串或递增计数。
- `<id>` 需要绑定 sender，防止群聊/其他人抢确认。

### 16.5 输出截断、超时与资源限制（必做）

- **超时**：单条命令建议 3-10 秒；超过直接 kill 并返回 `TIMEOUT`。
- **输出截断**：建议最多返回 4KB-16KB 输出，避免刷屏与泄露。
- **禁用交互**：禁止需要 TTY 的交互式命令（例如 `vim`、`top`）。
- **固定工作目录**：建议在一个专用目录执行（例如 `~/clawdbot-sandbox`），避免误操作到重要目录。

### 16.6 审计日志（建议落地方式）

建议每次执行记录：

- 时间戳
- sender（例如 `+861...`）
- 原始请求文本
- 实际执行命令（白名单校验后）
- 退出码
- 输出摘要（截断后的前 N 字符）

日志建议写入：
- `~/.clawdbot/logs/exec.log`（或你自定义位置）

### 16.7 建议的启用前检查清单

- iMessage 通道已经启用 `pairing` 且 `allowFrom` 锁死到你的 sender
- `~/.clawdbot` 权限已收紧：`chmod 700 ~/.clawdbot`
- 明确你允许的命令白名单（写入文档/配置）
- 已经启用实时日志跟随，便于排错：`clawdbot logs --follow`

### 16.8 与国内控制通道搭配建议

如果未来你切到飞书/钉钉/企业微信：
- IM 里只发“请求/确认”，不直接回显大量输出
- 真正的执行结果可以同时写日志并在 Web 控制台查看（审计更清晰）
