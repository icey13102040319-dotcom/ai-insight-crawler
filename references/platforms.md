# 平台抓取详细说明

## 工具优先级（三层回退）

```
第一层：browser_mcp（已登录 Chrome 会话）→ 需认证的平台
第二层：WebFetch（HTTP 抓取）→ 公开 API 或静态页面
第三层：Bash + curl → 纯静态 JSON API 的最终兜底
```

---

## 1. ArXiv（每日新论文）

**工具**：WebFetch（免费开放 API）

**API 端点**：
```
# 多类别并集：AI + 机器学习 + 计算语言学
https://export.arxiv.org/api/query?search_query=cat:cs.AI+OR+cat:cs.LG+OR+cat:cs.CL&start=0&max_results=20&sortBy=submittedDate&sortOrder=descending
```

**关键词过滤**：提取后对 title + abstract 检测 user_config.md 中的英文关键词，评分 ≥ 0.5 则保留。

**提取字段**：
- `entry/title`：论文标题
- `entry/summary`：摘要（前 500 字）
- `entry/author/name`：前 3 位作者
- `entry/published`：发布日期
- `entry/link[@href]`：arxiv 链接

**处理方式**：每篇生成 100-150 字中文摘要，注明机构/公司。

---

## 2. HuggingFace Papers（每日热榜）

**工具**：WebFetch（公开页面）

**URL**：`https://huggingface.co/papers`

**抓取目标**：提取当日热榜论文列表（标题、摘要、upvote 数、arxiv 链接）。

**注意**：若 WebFetch 无法渲染，改用 `https://huggingface.co/api/daily_papers?date=YYYY-MM-DD`（返回 JSON）。

---

## 3. Hacker News（AI 相关讨论）

**工具**：WebFetch（免费 API）

**两步抓取**：
```
# Step 1: 获取热门故事 ID
https://hacker-news.firebaseio.com/v0/topstories.json

# Step 2: 逐条获取详情（前 50 条中过滤 AI 相关）
https://hacker-news.firebaseio.com/v0/item/{id}.json
```

**过滤规则**：title 包含 AI/LLM/Claude/GPT/Gemini/Llama/neural/model 等关键词时保留，分数 > 50 优先。

---

## 4. 公司官方博客（RSS + 直接抓取）

### Anthropic Blog
- **URL**：`https://www.anthropic.com/blog`
- **工具**：WebFetch
- **重点**：新模型公告、研究发布、安全研究

### OpenAI Blog
- **URL**：`https://openai.com/blog`（或 `https://openai.com/news`）
- **工具**：WebFetch

### Google DeepMind Blog
- **URL**：`https://deepmind.google/discover/blog/`
- **工具**：WebFetch

### Meta AI Blog
- **URL**：`https://ai.meta.com/blog/`
- **工具**：WebFetch

### 字节跳动（豆包）
- **URL**：`https://team.doubao.com/` 或微信公众号
- **工具**：browser_mcp（如需）

### 小米 AI
- **搜索词**：`小米 MiLM 大模型` + X.com 搜索
- **工具**：browser_mcp 搜索

---

## 5. GitHub Trending（AI 热门仓库）

**工具**：WebFetch

**URL**：
```
https://github.com/trending/python?since=daily
https://github.com/trending?since=daily&spoken_language_code=
```

**过滤**：description 或 repo 名包含 LLM/AI/GPT/Claude/transformer 关键词，star 增量 > 50/天优先。

---

## 6. X.com / Twitter（行业讨论）

**工具**：browser_mcp（需要登录态）
**回退**：若 browser_mcp 不可用，跳过本平台并在输出中注明。

**操作步骤**：
1. 打开 `https://x.com`，验证已登录
2. 逐个访问追踪账号的时间线（见 user_config.md 账号列表）
3. 过滤过去 24 小时内的推文，提取 AI 相关内容
4. 也可搜索关键词：`filter:verified (Claude OR GPT-5 OR Gemini OR Llama) since:yesterday`

**提取字段**：账号、正文、发布时间、转发/点赞数

---

## 7. 即刻（Jike）

**工具**：browser_mcp（需要登录态）

**URL**：`https://web.okjike.com/`

**搜索词**：大模型 / 豆包 / Claude / GPT / Gemini / 通义

---

## 8. 36Kr

**工具**：WebFetch

**URL**：`https://36kr.com/information/AI/`

**提取**：标题、时间、摘要（中文，直接可用，无需翻译）

---

## 关键词相关性评分算法

对每条抓取内容（title + description）：
1. 计数英文关键词命中数 → 每命中 +0.15
2. 计数公司名命中数 → 每命中 +0.2（高优先级公司 +0.3）
3. 有 arxiv 链接或是论文 → +0.1
4. 发布时间在 24h 内 → +0.1，48h 内 → +0.05
5. 总分归一化到 [0, 1]，≥ 0.5 保留，≥ 0.8 标记为「重点」
