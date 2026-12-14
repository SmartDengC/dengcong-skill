<div align="center">

# 邓聪.skill

<p align="center">
  <img src="assets/hero.gif" alt="dengcong-skill Hero Animation" />
  <br/>
  <sub>动画由 <a href="https://github.com/alchaincyf/huashu-design">design</a> skill 制作</sub>
</p>

> *"The only rules you have to follow are the laws of physics — everything else is a recommendation."*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![Nuwa](https://img.shields.io/badge/Made%20with-女娲.skill-orange)](https://github.com/alchaincyf/nuwa-skill)

</div>

## 这是什么

v2 起，本仓库是**动态认知访问协议**：SKILL.md 不再携带个人认知正文，只引导宿主 Agent
（Claude Code / Codex / OpenCode / 自建 Agent）在个性化任务中按需调用
DengCong OS MCP 服务检索最新正式认知。

- 原静态框架保留为历史快照：[legacy/SKILL.md](legacy/SKILL.md)（不作为当前认知使用）
- 工具契约：[references/context-protocol.md](references/context-protocol.md)
- 接入示例：[references/usage-examples.md](references/usage-examples.md)

> 认知版本演进不需要更新本仓库；两仓库不构成两套竞争的认知来源。

## 安装

两步独立，缺一不可：

1. **安装 Skill**：clone 本仓库，把 `SKILL.md` 与 `references/` 复制/软链到宿主 skill 目录
   （各宿主路径见 [references/usage-examples.md](references/usage-examples.md#1-skill-安装每个宿主一次)）。
2. **连接 MCP**：在宿主中配置 DengCong OS 端点 `https://ai.vdcc.cn:8443/mcp`
   （各宿主配置片段见 [references/usage-examples.md](references/usage-examples.md#2-mcp-服务连接每个宿主一次)）。

## 配置

凭据只用环境变量或凭据管理器，不提交真实 Token、数据库地址及私有认知内容：

```bash
export DENGCONG_MCP_URL="https://ai.vdcc.cn:8443/mcp"
export DENGCONG_MCP_TOKEN=""   # 仅在启用客户端凭据时设置
```

## 验证

1. 问宿主 Agent「按邓聪的偏好选个终端」——它应主动查询认知而非背诵固定偏好。
2. `get_personal_context` 返回 `sources.cognition.status == "ok"` 且 `version` 非 null。
3. **认知版本变化验证**：在 DengCong OS 发布新版本后，直接重新提问（不更新 Skill），
   Agent 引用的 `version_number` 应随之变化。

测试场景清单：

| # | 场 | 预期 |
|---|------|------|
| 1 | 技术选型任务 | 主动调用 `get_personal_context`，回答附版本标识 |
| 2 | 职业规划任务 | 同上 |
| 3 | 普通非个性化任务 | 不发起无关查询 |
| 4 | 新认知版本发布 | 无需更新/重装 Skill，新查询返回新版本号 |
| 5 | 服务不可用 | 明确降级说明（六态之一），不冒充成功 |
| 6 | 未审核反馈 | 仅作「历史记忆（未经审核）」引用，不冒充正式认知 |
| 7 | 认知写入 | 未经本人显式授权一律拒绝 |
| 8 | 双宿主验证 | 两个独立宿主 Agent 读取到相同 `version_number` / `git_commit` / `content_sha256` |

## 更新

```bash
git pull   # 仅当协议本身有新 commit 时需要；认知版本演进不需要
```

软链安装的宿主（`ln -s` 方式）pull 后即生效；复制安装的宿主需重新复制。

## 故障排查

| 现象 | 处理 |
|------|------|
| Agent 不触发查询 | 检查 skill 目录与 SKILL.md frontmatter description |
| 工具不存在 | MCP 未连接；核对端点与宿主 MCP 配置 |
| `unauthorized` | 检查凭据；不要重试越权 |
| `recovery_required` | DengCong OS 的 managed Git ref 与数据库不一致，在 dengcong-os 侧执行恢复，与本仓库无关 |
| `skipped` | 来源未请求（默认三关闭），正常现象 |

### ⚠️ legacy 模式部署待办

DengCong OS 若以 `DENGCONG_COGNITION_MODE=legacy` 运行，会通过
`DENGCONG_SKILL_PATH` 直接读取旧版认知正文。**此类主机在拉取本仓库 v2 后必须**：

```bash
DENGCONG_SKILL_PATH=/path/to/dengcong-skill/legacy/SKILL.md
```

`legacy/SKILL.md` 与原根 SKILL.md 字节一致（`git mv` 保留），bootstrap
「已提交且未修改」校验仍可通过。已切到 `managed` 模式的主机不受影响
（legacy 路径仅作 bootstrap 源，且已导入私有认知仓库）。
