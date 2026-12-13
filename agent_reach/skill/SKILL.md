---
name: agent-reach
description: 用户指定 Agent Reach，或原生搜索及专用连接器无法完成目标平台的只读检索、文章读取、字幕获取时使用。普通链接、已有材料加工和发布操作不自动触发。
metadata:
  homepage: https://github.com/LeonidsChan/Agent-Reach
---

# Agent Reach

在平台允许的范围内，用户当前明确要求优先于本技能。按目标选择下方对应资料，已有可靠结果即可交付。只有跨平台对照确实影响结论时才扩大搜索。

需要登录、多后端选择或排障时运行 `agent-reach doctor --json`。按 active_backend 选择可用渠道。空值可能仅表示未探测，用对应文档中的只读命令验证。以实际取得目标内容作为完成标准，失败时按相关文档回退并说明影响。

仅在已授权的会话中访问受限内容。凭据仅通过受保护的配置或子进程环境传递，避免命令行、日志及回复泄露。保留访问控制，配置与更新仅在用户要求时执行。

## 路由表

| 用户意图 | 分类 | 详细文档 |
|---------|------|---------|
| 网页搜索/代码搜索（Exa 或 Tavily） | search | [references/search.md](references/search.md) |
| 小红书/推特/B站/微信公众号/抖音/知乎/V2EX/Reddit/Facebook/Instagram | social | [references/social.md](references/social.md) |
| 招聘/职位/LinkedIn | career | [references/career.md](references/career.md) |
| GitHub/代码 | dev | [references/dev.md](references/dev.md) |
| 网页/文章/RSS | web | [references/web.md](references/web.md) |
| YouTube/B站/播客字幕 | video | [references/video.md](references/video.md) |
| 雪球/股票行情 | finance | [references/finance.md](references/finance.md) |

## OpenCLI 适配器发现

路由表没有覆盖用户需要的平台或命令时，先用 `opencli list` 查已有适配器，再用
`opencli <平台> --help` 查看公开命令。发现适配器只证明命令存在，不证明登录态或
目标内容可用；仅在用户任务明确需要该平台时执行只读命令，并以实际非空内容验收。

## 工作区规则

**不要在 agent workspace 创建文件。** 使用 `/tmp/` 存放临时输出，`~/.agent-reach/` 存放持久数据。

需要安装或配置时参阅 [安装指南](https://github.com/LeonidsChan/Agent-Reach/blob/main/docs/install.md)。
