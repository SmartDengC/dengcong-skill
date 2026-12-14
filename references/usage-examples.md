# DengCong Skill 接入示例（Usage Examples）

> **两个独立步骤，缺一不可**：
>
> 1. **Skill 安装**：把本仓库的 SKILL.md（及 references/）放进宿主 Agent 的 skill 目录。
>    Skill 只负责引导 Agent 何时查询、如何使用结果。
> 2. **MCP 服务连接**：在宿主 Agent 中配置 DengCong OS MCP 端点
>    `https://ai.vdcc.cn:8443/mcp`。没有这一步，Skill 触发后无工具可调，只能降级。
>
> 凭据一律使用环境变量或凭据管理器。**不要把真实 Token、数据库地址或私有认知内容
> 提交到任何仓库。**

---

## 0. 前置：环境变量

```bash
# 凭据管理（示例：shell profile 或 1Password CLI 等Secrets 工具注入）
export DENGCONG_MCP_URL="https://ai.vdcc.cn:8443/mcp"
export DENGCONG_MCP_TOKEN=""   # 仅在服务启用客户端凭据时设置；留空表示匿名只读
```

---

## 1. Skill 安装（每个宿主一次）

```bash
git clone https://github.com/SmartDengC/dengcong-skill.git
```

把 `SKILL.md` 与 `references/` 复制或软链到宿主 skill 目录：

| 宿主 | 目录 |
|------|------|
| Claude Code（个人级） | `~/.claude/skills/dengcong-skill/` |
| Claude Code（项目级） | `<project>/.claude/skills/dengcong-skill/` |
| Codex | `~/.codex/skills/dengcong-skill/` |
| OpenCode | `~/.config/opencode/skills/dengcong-skill/` |
| 自建 Agent | 宿主扫描 skill 的任意目录 |

```bash
# 示例：Claude Code（软链，方便 git pull 即更新）
mkdir -p ~/.claude/skills/dengcong-skill
ln -s ~/github/dengcong-skill/SKILL.md        ~/.claude/skills/dengcong-skill/SKILL.md
ln -s ~/github/dengcong-skill/references      ~/.claude/skills/dengcong-skill/references
```

> Skill 更新 ≠ 认知更新。认知版本演进**不需要**重新安装 Skill；
> 只有协议本身变更（本仓库有新 commit）时才 `git pull` 同步。

---

## 2. MCP 服务连接（每个宿主一次）

### Claude Code

```bash
claude mcp add --transport http dengcong-os "$DENGCONG_MCP_URL" \
  --header "Authorization: Bearer $DENGCONG_MCP_TOKEN"
```

或项目级 `.mcp.json`（支持 `${ENV}` 展开，勿提交真实值）：

```json
{
  "mcpServers": {
    "dengcong-os": {
      "type": "http",
      "url": "${DENGCONG_MCP_URL}",
      "headers": {
        "Authorization": "Bearer ${DENGCONG_MCP_TOKEN}"
      }
    }
  }
}
```

### Codex（`~/.codex/config.toml`）

```toml
[mcp_servers.dengcong-os]
url = "https://ai.vdcc.cn:8443/mcp"
# 启用客户端凭据时（真实 token 放环境变量，勿写入此文件）：
# http_headers = { "Authorization" = "Bearer <from-env>" }
```

### OpenCode（`~/.config/opencode/opencode.json`）

```json
{
  "mcp": {
    "servers": {
      "dengcong-os": {
        "type": "remote",
        "url": "https://ai.vdcc.cn:8443/mcp",
        "oauth": false,
        "headers": {
          "Authorization": "Bearer {env:DENGCONG_MCP_TOKEN}"
        }
      }
    }
  }
}
```

> OpenCode 用 `{env:NAME}` 插值（不支持 shell 的 `$NAME`）；
> 网关为 Bearer 头凭据时必须 `"oauth": false`，否则会一直等待 OAuth 登录。
> Token 需在启动 OpenCode 前导出（如写入 shell profile）。
> 本地开发亦可走 stdio：`command: ["uv", "--directory", "<dengcong-os>", "run",
> "--env-file", ".env", "python", "-m", "app.mcp_server"]`。

### 自建 Agent

任何 MCP 客户端（TypeScript `@modelcontextprotocol/sdk`、Python `mcp` 等）：

```python
# Python 示例（占位配置，凭据来自环境变量）
import os
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

url = os.environ["DENGCONG_MCP_URL"]
headers = {}
if os.environ.get("DENGCONG_MCP_TOKEN"):
    headers["Authorization"] = f"Bearer {os.environ['DENGCONG_MCP_TOKEN']}"

async with streamablehttp_client(url, headers=headers) as (read, write, _):
    async with ClientSession(read, write) as session:
        await session.initialize()
        result = await session.call_tool("get_personal_context", {
            "task": "为 Java 后端项目做 ORM 选型",
            "keywords": ["Java", "ORM", "工具选型"],
        })
```

---

## 3. 验证安装

1. **Skill 生效**：问宿主 Agent「按邓聪的偏好，我该选哪个终端？」——
   它应说明即将查询 DengCong OS 认知，而不是直接背诵一套固定偏好。
2. **MCP 生效**：Agent 调用 `get_personal_context` 并返回带 `version` 与 `sources` 的结构。
3. **认知可用**：`sources.cognition.status == "ok"` 且 `version` 非 null。
   返回 `recovery_required` / `unavailable` → 认知服务侧问题，见 README 故障排查。

---

## 4. 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| Agent 未触发查询 | Skill 未安装或 frontmatter description 不匹配 | 检查 skill 目录与 SKILL.md frontmatter |
| 调用报「工具不存在」 | MCP 未连接或端点配错 | 核对 `DENGCONG_MCP_URL`；宿主内重连 MCP |
| `unauthorized` | 凭据缺失/失效 | 检查 `DENGCONG_MCP_TOKEN`；**不要**重试越权 |
| `recovery_required` | DengCong OS 的 Git ref 与数据库不一致 | 在 dengcong-os 侧执行恢复流程，与 Skill 无关 |
| 返回 `skipped` | 来源未请求（默认三关闭） | 正常现象；需要时按 SKILL.md 第 3 节显式开启 |
