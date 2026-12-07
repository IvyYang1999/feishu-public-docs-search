---
name: feishu-public-docs-search
description: Search Feishu (Lark) documents and knowledge bases that other people have published publicly on the internet (tutorials, course notes, prompt collections, community wikis), and answer questions from them with links to the originals. 搜索互联网上别人公开分享的飞书文档和飞书知识库，也可以基于这些文档回答问题并给出原文链接。Use when the user wants public Feishu docs or knowledge bases on a topic, e.g. 找公开的飞书知识库, 有没有讲某个主题的飞书文档, 飞书上的教程, 飞搜, feisou. Not for the user's own Feishu workspace: it cannot see private or company documents and cannot read, edit or send anything in the user's account; use the Feishu CLI (lark-cli) or a Feishu MCP server for that.
version: 1.3.1
author: FeiSou
Install: https://feisou.app/skill/feishu-public-docs-search.md
Source: https://github.com/IvyYang1999/feishu-public-docs-search
---

# 飞搜：搜索公开的飞书文档

飞搜收录互联网上公开分享的飞书文档和飞书知识库，就是不用登录就能打开的那些：社区知识库、课程讲义、教程、提示词合集。用它查别人写好、公开出来的资料。需要文档清单时用 `search`，需要根据这些文档回答问题并给出原文链接时用 `rag`。

## 什么时候不用

- 用户要找、读或改**自己飞书账号里**的文档、消息、日程、多维表格：飞搜看不到，用飞书 CLI（lark-cli）或飞书 MCP。
- 公司内部、只对团队开放的文档：飞搜只收公开分享的，搜不到。
- 用户已经给了一篇飞书文档的链接、只想读它：直接打开那个链接。

## 准备 API Key

在[飞搜控制台](https://feisou.app/dashboard)通过邮箱或 Google 登录并创建 API Key。通过本地凭据管理器将密钥注入 `FEISOU_API_KEY`。接口通过查询参数接收 Key，请关闭完整请求 URL 日志，避免在聊天、截图或版本库中留下密钥。

## 搜索文档

```bash
curl -G "https://feisou.app/api/skill/search" \
  --data-urlencode "key=${FEISOU_API_KEY}" \
  --data-urlencode "q=文档整理" \
  --data-urlencode "limit=8"
```

`key` 和非空的 `q` 必填。`limit` 默认 20，传入整数后按 1–50 截取。实际条数见 `total`。以下示例仅展示与搜索及剩余额度有关的字段。

```json
{
  "query": "文档整理",
  "total": 1,
  "results": [{
    "title": "文档归档流程",
    "url": "https://example.feishu.cn/wiki/example",
    "snippet": "按主题归档资料，通过索引页维护常用文档。",
    "kb_name": "示例知识库",
    "relevance_score": 8.42,
    "ai_summary": ""
  }],
  "keywords": ["文档整理", "归档"],
  "elapsed": 3.2,
  "charged": true,
  "usage": {"free_remaining": 5, "paid_remaining": 0, "total_remaining": 5}
}
```

- 按返回顺序展示结果。`relevance_score` 是检索原始分数，可大于 1，且不同来源的分数尺度可能不同。
- `ai_summary` 只在文档已有单篇 AI 摘要时返回文字，通常为空字符串。优先看 `snippet`，摘录不足时打开 `url` 阅读原文。
- `elapsed` 单位为秒。搜索响应的 `usage` 是账户额度对象，只有这三个数字。`charged` 表示这次调用有没有扣额度。
- 零命中时 `results` 为空、可以省略 `keywords`，这次调用不扣额度：`charged` 为 `false`，并带一句 `notice`。见下面的「没有搜到内容时」。

## 根据知识库回答问题

```bash
curl -G "https://feisou.app/api/skill/rag" \
  --data-urlencode "key=${FEISOU_API_KEY}" \
  --data-urlencode "q=怎样归档团队文档？" \
  --data-urlencode "limit=8"
```

`key` 和非空的 `q` 必填。`limit` 默认 8，传入整数后按 1–12 截取。返回的 `hits` 是本次命中文档，`answer` 中的引用对应这些命中的原文链接。`from_index` 表示是否从索引获得结果。零命中时 `hits` 为空数组、`answer` 为空字符串，这次调用不扣额度（`charged` 为 `false`，带 `notice`）。成功响应带有与搜索相同的 `charged` 和 `usage`。

## 没有搜到内容时

`search` 的 `results` 为空，或 `rag` 的 `hits` 为空，就是这一轮没有搜到任何有效信息。这种调用不扣额度，响应里是：

```json
{
  "charged": false,
  "notice": "这一轮没有搜索到任何有效信息，本次调用不扣除额度。",
  "usage": {"free_remaining": 5, "paid_remaining": 0, "total_remaining": 5}
}
```

遇到这种响应，回答用户时要说明两件事：这一轮没有搜索到任何有效信息；这次没有扣除额度。不要用自己的知识编一个答案当作搜索结果。可以换一个更具体或更宽的说法再搜一次。

## 查询额度

```bash
curl -G "https://feisou.app/api/skill/usage" \
  --data-urlencode "key=${FEISOU_API_KEY}"
```

用量接口只查额度。以下为主要字段示例。

```json
{
  "usage": 1,
  "limit": 6,
  "active": true,
  "quota": {
    "free_remaining": 5,
    "paid_remaining": 0,
    "total_remaining": 5
  }
}
```

该接口顶层的 `usage` 是当前 Key 当日用量，`limit` 是每日免费额度。查看账户还能用几次，读取 `quota.total_remaining`。同一账户的 Key 共享每天 6 次免费额度，按 UTC 日期重置（北京时间每天 08:00）。免费用完后使用付费余额。`search` 与 `rag` 共享额度，搜到内容的调用每次消耗 1 次，没有搜到内容的调用不扣。计费服务临时异常时，普通搜索可能返回结果而未计次。知识库问答须先成功扣费才执行，内部检索或生成失败时退回已扣额度。

## HTTP 状态码

| 状态码 | 处理方式 |
| --- | --- |
| 422 | 检查缺少的必填参数、空查询或参数类型。参数校验发生在扣费前。响应体的 `error` 是一句可直接展示的说明（如 `Missing required parameter: key`、`Parameter q must not be empty`），`detail` 是逐项校验详情。 |
| 401 | Key 无效或已停用。各端点的错误文案可能不同，按状态码判断。 |
| 429 | 账户额度不足，读取响应的 `quota`。 |
| 503 | 服务暂不可用，稍后重试。 |
| 500 | 请求处理失败。 |
