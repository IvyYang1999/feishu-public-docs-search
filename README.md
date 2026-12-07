# 飞搜 Skill：搜索公开的飞书文档

给 Claude Code、Codex、Cursor 等 AI 助手用的飞书 Skill。它搜的是**互联网上别人公开分享的飞书文档和飞书知识库**：社区知识库、课程讲义、教程、提示词合集。它能：

- 搜索公开的飞书文档，结果带发布日期和最后编辑日期，可以只看最近 N 天发布的；
- 读取公开文档的正文（不登录直接打开飞书页面通常会被转到登录页）；
- 基于这些文档回答问题，并给出飞书原文链接。

它**不碰你自己的飞书**：看不到你账号里的文档、消息和日程，也不能替你读写。那类事用飞书官方的 [飞书 CLI](https://github.com/larksuite/cli) 或飞书 MCP。两者可以一起装，各管各的。

| | 飞搜 Skill | 飞书 CLI / 飞书 MCP |
|---|---|---|
| 搜什么 | 全网公开分享的飞书文档和知识库 | 你自己账号能看到的文档 |
| 要不要飞书账号 | 不要，要一个飞搜 API Key | 要（建应用、登录授权） |
| 能不能改文档、发消息 | 不能 | 能 |

> English: an agent skill that searches Feishu (Lark) documents and knowledge bases other people have published publicly on the internet, and answers questions from them with links to the originals. It does not touch your own Feishu workspace; use the official Feishu CLI or a Feishu MCP server for that.

## 安装

Claude Code（插件市场）：

```text
/plugin marketplace add IvyYang1999/feishu-public-docs-search
/plugin install feishu-public-docs-search@feishu-public-docs-search
```

用 `skills` 命令行装到 Claude Code、Codex、Cursor 等：

```bash
npx skills add IvyYang1999/feishu-public-docs-search
```

也可以把这句话发给你的 AI 助手：

```text
请帮我安装飞搜 Skill（搜索公开的飞书文档）：https://feisou.app/skill/feishu-public-docs-search.md
```

也可以只接飞搜的 MCP 服务（不装 Skill）：地址 `https://feisou.app/mcp`，请求头 `Authorization: Bearer <你的 API Key>`。例如 Claude Code：

```bash
claude mcp add --transport http feisou https://feisou.app/mcp --header "Authorization: Bearer <你的 API Key>"
```

MCP 提供四个只读工具：`search_feishu_docs`（搜索）、`read_feishu_doc`（读正文）、`answer_from_feishu_docs`（基于原文回答）、`get_usage`（查额度）。

## 准备 API Key

1. 在[飞搜控制台](https://feisou.app/dashboard)用邮箱或 Google 登录，创建 API Key。每个账户每天 6 次免费调用，没搜到内容的调用不扣额度。
2. 用 Claude Code 插件安装时，会提示填写 Key（存进系统的凭据存储，插件里的 MCP 服务用它）。单独用 Skill 时，用本地的凭据管理器把 Key 放进环境变量 `FEISOU_API_KEY`。不要把 Key 写进聊天、截图或提交进 Git。

## 用法举例

装好后直接对助手说：

- 「找几个公开的飞书知识库，讲 Claude Code 入门的」
- 「飞书上有没有讲 RAG 的教程？给我原文链接」
- 「根据公开的飞书文档，AI 产品经理面试一般问什么？」
- 「最近一周飞书上有哪些讲 AI Agent 的新文档？」
- 「读一下这篇公开的飞书文档，帮我总结要点：<链接>」

接口说明、返回字段和额度规则都在 [SKILL.md](skills/feishu-public-docs-search/SKILL.md) 和[飞搜使用指南](https://feisou.app/guide)里。

## 其他

- 网站：[feisou.app](https://feisou.app)，也可以在网页上直接搜；[精选的公开飞书知识库](https://feisou.app/kb)。
- 飞搜只收录已经公开分享的飞书文档，文档归原作者所有，结果都链接回飞书原文。
- 问题和建议：在这个仓库提 issue。
- 隐私政策：[feisou.app/privacy](https://feisou.app/privacy)（搜索词会发到飞搜服务器处理，搜索和调用记录保存 12 个月）。

## 许可

[MIT-0](LICENSE)
