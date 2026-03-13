---
name: remote-console
description: |
  通过手机/浏览器远程访问主机上的 Claude Code 或其他 CLI 工具。使用此技能来启动、停止和管理远程开发环境。

  **触发场景**：
  - 用户提到"远程控制台"、"远程终端"、"远程开发"、"ttyd"、"SSH 隧道"
  - 用户提到"本地控制台"、"本地终端"、"本地模式"
  - 用户想用手机/平板访问电脑上的开发环境
  - 用户提到"移动端编程"、"手机写代码"、"远程编码"
  - 用户要管理远程控制台的项目路径或命令配置
  - 用户要关闭或停止远程控制台

  **不要触发**：普通 SSH 连接、服务器部署、日志查看等非远程控制台任务。
---

# 远程控制台 Skill

通过 ttyd（本地模式）或 ttyd + SSH 隧道（远程模式），在浏览器中访问主机上的 Claude Code。

## 运行模式

| 模式 | 说明 | 访问地址 |
|------|------|----------|
| `local` | 本地模式，直接在本机运行 ttyd | `http://localhost:7681` |
| `remote` | 远程模式，通过 SSH 隧道转发 | `http://your-server.com:7681` |

## 前置依赖

```bash
pip install psutil
```

ttyd 安装：
- Windows: `scoop install ttyd`
- macOS: `brew install ttyd`
- Linux: `sudo apt install ttyd`

---

## 命令参考

所有脚本位于 `./scripts/` 目录（与 SKILL.md 同目录）。请使用 Python 脚本执行操作。

### 启动控制台

```bash
python ./scripts/start_console.py <项目名>              # 启动指定项目
python ./scripts/start_console.py <项目名> -c <命令名>  # 使用指定命令
python ./scripts/start_console.py --path /path/to/project  # 直接指定路径
python ./scripts/start_console.py                       # 查看所有项目
```

### 停止控制台

```bash
python ./scripts/stop_console.py
```

### 检查状态

```bash
python ./scripts/check_tunnel.py        # 文本输出
python ./scripts/check_tunnel.py --json # JSON 输出
```

### 验证配置

```bash
python ./scripts/validate_config.py
```

所有脚本都支持 `--config /path/to/custom.json` 指定自定义配置文件。

---

## 配置文件

### 配置模板

模板位于 `./templates/` 目录：

| 模板文件 | 说明 |
|----------|------|
| `config.local.json` | 本地模式 |
| `config.remote.json` | 远程模式 |

使用方式：
```bash
cp ./templates/config.local.json ./config.json
```

### 配置说明

**本地模式** - 详见 [templates/config.local.json](templates/config.local.json)
- `mode`: `"local"`
- `ttyd`: 端口、路径、选项、认证密码
- `commands`: 预定义命令映射
- `projects`: 项目配置

**密码认证**：在 `ttyd.credential` 中设置密码，浏览器访问时会弹出认证框。
- 只填密码：`"credential": "mypassword"` （用户名为空）
- 用户名+密码：`"credential": "user:mypassword"`

**远程模式** - 详见 [templates/config.remote.json](templates/config.remote.json)
- 额外需要 `servers` 配置 SSH 服务器信息
- 需要 SSH 免密登录和服务器 `GatewayPorts yes` 配置

---

## 预定义命令

| 名称 | 实际命令 | 说明 |
|------|---------|------|
| claude | `claude` | 标准 Claude Code |
| claude-bypass | `claude --dangerously-skip-permissions` | ⚠️ 跳过权限检查 |
| codex | `codex` | OpenAI Codex |
| cursor | `cursor-agent` | Cursor Agent |

---

## 安全警告

`claude-bypass` 会**跳过所有权限检查**，仅在完全信任的私有网络环境中使用。绝不用于生产环境或公共网络。

---

## 故障排查

| 问题 | 解决方案 |
|------|---------|
| 链接无法访问 | `python ./scripts/check_tunnel.py` |
| 配置错误 | `python ./scripts/validate_config.py` |
| 端口被占用 | `python ./scripts/stop_console.py` 后重启 |

---

## 架构

```
本地模式：浏览器 → localhost:{port} → ttyd → Shell + Claude Code
远程模式：手机浏览器 → 服务器:{port} → SSH 隧道 → ttyd → Shell + Claude Code
```

---

## 首次使用

1. 安装依赖：`pip install psutil` 和 ttyd
2. 复制配置模板：`cp ./templates/config.local.json ./config.json`
3. 编辑 `config.json`，添加项目路径
4. 验证配置：`python ./scripts/validate_config.py`
5. 启动：`python ./scripts/start_console.py <项目名>`
