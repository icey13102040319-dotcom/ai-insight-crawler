---
name: ai-insight-crawler
description: "🧠 AI行业信息聚合 Skill — 从多平台抓取LLM/VLM相关内容，中文摘要，生成每日快报写入飞书知识库「AI洞察中心」。追踪Anthropic/OpenAI/字节/小米等厂商动态与学术前沿。"
---

# AI Insight Crawler

## 触发条件

用户说以下任意内容时激活：
- 「抓取AI热点」「生成今日AI快报」「更新AI知识库」「AI日报」「抓取AI信息」「今天有什么AI新闻」

---

## 准备工作（运行前必读）

执行任何抓取前，依次读取：
1. `references/config.json` — 飞书知识库节点 ID 与系统参数
2. `references/user_config.md` — 平台开关、追踪实体权重、X.com 账号列表
3. `references/platforms.md` — 各平台抓取方法详情
4. `references/feishu_output.md` — 飞书写入规范与文档模板

---

## 阶段 0：初始化与断点检测

```
TODAY = 当前日期，格式 YYYY-MM-DD
DOC_TITLE = f"{TODAY} AI快报"
```

**检查今日文档是否已存在**：
```bash
lark-cli wiki nodes list \
  --params '{"space_id":"7637752306963844320","parent_node_token":"B41nw4ks1iBSLEkrFrvco0Y7nrd"}' \
  --jq '.data.items[] | select(.title == "'"$DOC_TITLE"'") | .obj_token'
```

- 若**不存在**：创建新节点，写入文档骨架（含各平台占位标记）
- 若**已存在**：fetch 文档内容，识别哪些平台已完成（含 `<!-- SECTION_DONE: xxx -->`），从未完成的平台继续

**创建新文档骨架**：
```bash
NODE=$(lark-cli wiki +node-create \
  --parent-node-token "B41nw4ks1iBSLEkrFrvco0Y7nrd" \
  --title "$DOC_TITLE" \
  --format json | jq -r '.data.obj_token')

lark-cli docs +update --api-version v2 --doc "$NODE" \
  --command overwrite \
  --content '<callout emoji="⏳" background-color="light-gray" border-color="gray">
  <p><b>'"$DOC_TITLE"'</b>　正在生成，请稍候...</p>
</callout>
<h1>⭐ 今日重点</h1><p><!-- SECTION_PENDING: highlights --></p>
<hr/><h1>📚 学术论文</h1><p><!-- SECTION_PENDING: arxiv --></p>
<hr/><h1>🤗 HuggingFace热榜</h1><p><!-- SECTION_PENDING: huggingface --></p>
<hr/><h1>🏢 公司动态</h1><p><!-- SECTION_PENDING: company_blogs --></p>
<hr/><h1>💻 GitHub Trending</h1><p><!-- SECTION_PENDING: github --></p>
<hr/><h1>💬 社区讨论</h1><p><!-- SECTION_PENDING: community --></p>
<hr/><h1>🐦 X.com 行业动态</h1><p><!-- SECTION_PENDING: twitter --></p>'
```

将 `$NODE` 记录为本次运行的文档 token，后续所有写入均针对此 token。

---

## 阶段 1：ArXiv 论文抓取

**工具**：WebFetch（公开 API，无需登录）

**执行**：
1. 用 WebFetch 获取以下 URL，提示词为「提取所有论文条目的 id、title、summary（前400字）、authors（前3位）、published 字段，返回 JSON 数组」：
   ```
   https://export.arxiv.org/api/query?search_query=cat:cs.AI+OR+cat:cs.LG+OR+cat:cs.CL&start=0&max_results=30&sortBy=submittedDate&sortOrder=descending
   ```

2. 对每篇论文，使用 user_config.md 中的英文关键词列表计算相关性评分（≥ 0.5 保留，≥ 0.8 标记重点）。

3. 对保留的每篇论文生成：
   - **中文标题**（翻译）
   - **中文摘要**（100-150 字，重点说明：方法创新点 + 实验结果 + 意义）
   - **机构/公司标签**（从作者单位提取：Anthropic/OpenAI/Google/Meta/... 或学校名称）

4. 写入文档（str_replace 替换 `SECTION_PENDING: arxiv`）：
   ```bash
   lark-cli docs +update --api-version v2 --doc "$NODE" \
     --command str_replace \
     --pattern "<!-- SECTION_PENDING: arxiv -->" \
     --content "{论文表格 XML}<!-- SECTION_DONE: arxiv -->"
   ```

**论文表格格式**（参见 feishu_output.md）：每篇一行，包含中文标题链接、机构、中文摘要。

---

## 阶段 2：HuggingFace Papers 热榜

**工具**：WebFetch（优先 JSON API）

**执行**：
1. 尝试 JSON API：
   ```
   https://huggingface.co/api/daily_papers?date={TODAY}
   ```
   提示词：「提取每篇论文的 title、paper.summary、paper.authors、upvotes 字段」

2. 若 API 失败，改用 WebFetch `https://huggingface.co/papers`，提取热榜论文列表。

3. 对每篇生成中文摘要（80-120 字），标注 upvote 数。

4. str_replace 替换 `SECTION_PENDING: huggingface` 后写入 Feishu。

---

## 阶段 3：公司博客与官方发布

**工具**：WebFetch（公开页面）

依次抓取（仅抓取平台开关为 ✅ 的）：

### Anthropic Blog
```
WebFetch "https://www.anthropic.com/blog" 
提示词："提取最新10篇文章的标题、发布日期、摘要或首段，返回JSON"
```

### OpenAI Blog
```
WebFetch "https://openai.com/blog"
提示词："提取最新10篇文章的标题、发布日期、摘要，返回JSON"
```

### Google DeepMind Blog
```
WebFetch "https://deepmind.google/discover/blog/"
提示词："提取最新8篇文章的标题、日期、摘要，返回JSON"
```

### Meta AI Blog
```
WebFetch "https://ai.meta.com/blog/"
提示词："提取最新8篇文章的标题、日期、摘要，返回JSON"
```

### 36Kr AI 频道
```
WebFetch "https://36kr.com/information/AI/"
提示词："提取最新10篇文章的标题、时间、摘要，返回JSON"
```

**过滤规则**：只保留发布时间在过去 48h 内、与 AI 关键词匹配的文章。

**写入格式**：按公司分组，每公司一个 `<h2>` 下的 `<ul>` 列表，每条附原文链接。

**同时检查是否有「产品发布」类型内容**（关键词：发布/上线/release/launch）：
- 若有，额外在「🚀 产品发布」板块创建一个单独节点

---

## 阶段 4：Hacker News AI 讨论

**工具**：WebFetch（免费 API）

**执行**：
```
Step 1: WebFetch "https://hacker-news.firebaseio.com/v0/topstories.json"
        提取前 100 个 story ID

Step 2: 对每个 ID，WebFetch "https://hacker-news.firebaseio.com/v0/item/{id}.json"
        提取 title、score、url、descendants（评论数）
        
Step 3: 过滤：title 包含 AI/LLM/Claude/GPT/Gemini/model/neural 等，
        且 score > 50，保留最多 8 条
```

生成每条简短中文描述（50-80 字），格式：`[HN] 标题 — 中文描述（score: N，评论: M）`

---

## 阶段 5：GitHub Trending（AI 热门仓库）

**工具**：WebFetch

```
WebFetch "https://github.com/trending/python?since=daily"
提示词："提取所有仓库的 name、owner、description、stars_today、language，返回JSON"
```

**过滤**：description 或 name 包含 AI 关键词，stars_today > 30。

**生成表格**：仓库名（链接）+ 今日 ⭐ + 中文简介（翻译 description）+ 语言。

---

## 阶段 6：X.com 行业动态（如 browser_mcp 可用）

**工具**：browser_mcp（需要登录态）
**若不可用**：在文档对应节点写入 `⚠️ X.com：browser_mcp 不可用，已跳过` 后继续。

**执行**（browser_mcp 可用时）：
1. 验证已登录 `https://x.com`
2. 对 user_config.md 中的追踪账号列表，逐个访问其时间线
3. 提取过去 24h 内的推文，过滤 AI 相关（用关键词匹配）
4. 补充搜索：`filter:verified (Claude OR GPT-5 OR Gemini OR "new model") since:yesterday`
5. 每条推文：账号 + 正文中文摘要（50字）+ 转发/点赞 + 时间

---

## 阶段 7：内容聚合与今日重点生成

基于已收集的所有内容，综合判断今日 **3-5 条重点**：
- 评分 ≥ 0.8 的内容
- 重点公司（Anthropic/OpenAI/字节/小米 权重 > 0.85）的新公告
- 多平台同时出现的事件（交叉验证）

用 `<callout emoji="📌" background-color="light-yellow" border-color="yellow">` 格式写入「⭐ 今日重点」节：
```bash
lark-cli docs +update --api-version v2 --doc "$NODE" \
  --command str_replace \
  --pattern "<!-- SECTION_PENDING: highlights -->" \
  --content "{今日重点 callout XML}<!-- SECTION_DONE: highlights -->"
```

---

## 阶段 8：更新文档头部 callout

所有平台完成后，更新文档开头的状态 callout：

```bash
lark-cli docs +update --api-version v2 --doc "$NODE" \
  --command str_replace \
  --pattern "正在生成，请稍候..." \
  --content "共 N 条动态　｜　重点 M 条　｜　覆盖平台：ArXiv · HuggingFace · HN · 公司博客 · GitHub"
```

同时将 emoji 从 ⏳ 更新为 🔥（通过 str_replace 替换 callout 内容）。

---

## 阶段 9：公司追踪页面更新

对重点内容中涉及的公司，更新/创建对应公司追踪页面（参见 feishu_output.md）。

仅追加「产品发布类」或「高评分（≥0.85）」内容，避免公司页面内容过多。

---

## 完成报告

执行完毕后，向用户汇报：
```
✅ 今日 AI 快报已生成
📅 日期：YYYY-MM-DD
📊 共抓取：N 条内容（重点 M 条）
📚 论文：X 篇（ArXiv N 篇 + HuggingFace M 篇）
🏢 公司动态：N 条（Anthropic X / OpenAI X / ...）
💻 GitHub 热仓：N 个
💬 社区讨论：N 条
🔗 飞书文档：{wiki URL}
⚠️ 跳过：{若有失败的平台}
```

---

## 通用规则

### 三层工具回退
- **第一层（browser_mcp）**：有 browser_mcp 工具时优先，用于需要登录的平台
- **第二层（WebFetch）**：公开 URL，调用 WebFetch 工具
- **第三层（Bash curl）**：`bash -c "curl -s '{URL}'"` 作为最后兜底

### 增量写入原则
- 每个阶段完成后**立即**写入飞书，不等全部完成
- 用 `<!-- SECTION_DONE: xxx -->` 标记完成，`<!-- SECTION_PENDING: xxx -->` 标记待处理
- 任何单平台失败不中断整体流程

### 内容质量规则
- 所有摘要必须是**中文**
- 摘要要说明「是什么」「有何新意」「为什么重要」
- 不要只翻译标题，要提炼实质内容
- 对同一事件的不同来源，合并为一条，注明多平台来源

### 关键词相关性过滤
- 相关性评分 < 0.5 的内容直接丢弃，不进入任何输出
- 相关性评分 ≥ 0.8 进入「今日重点」候选
- 打分规则详见 references/platforms.md「关键词相关性评分算法」

### 错误处理
- WebFetch 返回 4xx/5xx：等待 2s 重试一次，仍失败则跳过并标注
- browser_mcp 不可用：跳过需要登录的平台，在报告中注明
- lark-cli 写入失败：检查 token 是否过期（`lark-cli auth login`），重试一次
