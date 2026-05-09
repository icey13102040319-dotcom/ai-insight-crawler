# 飞书知识库输出规范

## 节点 ID（从 config.json 读取）

| 板块 | node_token |
|------|-----------|
| 📰 每日快报 | B41nw4ks1iBSLEkrFrvco0Y7nrd |
| 🏢 公司追踪 | VrkIwEKtciUqKekVyZRc7OKandc |
| 📚 学术前沿 | Yt4swKlKYi06pekEnPtcosBcnQh |
| 🚀 产品发布 | EX4iwSheBiMdeekSqVucIFgdnsd |
| 🎓 会议速递 | WKvHwqbhBiBpunkDw1uc6ZGwndb |

---

## 每日快报文档创建

### 步骤
```bash
# 1. 在每日快报板块下创建今日文档节点
lark-cli wiki +node-create \
  --parent-node-token "B41nw4ks1iBSLEkrFrvco0Y7nrd" \
  --title "YYYY-MM-DD AI快报"

# 2. 获取返回的 obj_token，写入文档内容
lark-cli docs +update --api-version v2 \
  --doc "{obj_token}" \
  --command overwrite \
  --content "{XML内容}"
```

### 每日快报文档 XML 模板

```xml
<callout emoji="🔥" background-color="light-blue" border-color="blue">
  <p><b>今日 AI 速览 YYYY-MM-DD</b>　｜　共 N 条动态　｜　重点 M 条</p>
  <p>覆盖平台：ArXiv · HuggingFace · HN · Anthropic · OpenAI · GitHub</p>
</callout>

<h1>⭐ 今日重点</h1>
<!-- 评分 >= 0.8 的内容摘要，3-5条，每条一个callout -->
<callout emoji="📌" background-color="light-yellow" border-color="yellow">
  <p><b>[公司/来源] 标题</b></p>
  <p>中文摘要（100-150字）</p>
  <p><a href="原文链接">原文链接</a>　｜　来源：X平台　｜　时间：HH:MM</p>
</callout>

<hr/>
<h1>📚 学术论文（ArXiv + HuggingFace）</h1>
<table>
  <colgroup><col width="300"/><col width="100"/><col width="250"/></colgroup>
  <thead><tr>
    <th background-color="light-gray">论文标题</th>
    <th background-color="light-gray">机构/公司</th>
    <th background-color="light-gray">中文摘要</th>
  </tr></thead>
  <tbody>
    <!-- 每篇一行 -->
    <tr>
      <td><a href="arxiv链接">标题（中文翻译）</a></td>
      <td>Anthropic / Meta / ...</td>
      <td>100字摘要</td>
    </tr>
  </tbody>
</table>

<hr/>
<h1>🏢 公司动态</h1>
<!-- 按公司分组，各公司一个h2 -->
<h2>Anthropic</h2>
<ul><li>动态1 — <a href="">来源</a></li></ul>

<hr/>
<h1>💻 开源项目（GitHub Trending）</h1>
<table>
  <colgroup><col width="200"/><col width="100"/><col width="200"/><col width="150"/></colgroup>
  <thead><tr>
    <th background-color="light-gray">项目</th>
    <th background-color="light-gray">今日 ⭐</th>
    <th background-color="light-gray">简介</th>
    <th background-color="light-gray">语言</th>
  </tr></thead>
  <tbody><!-- 数据行 --></tbody>
</table>

<hr/>
<h1>💬 社区讨论（HN + X.com）</h1>
<ul>
  <li><b>[HN/X] 标题或要点</b> — 中文摘要。<a href="">链接</a></li>
</ul>

<hr/>
<p align="right"><span text-color="gray">由 AI Insight Crawler 自动生成 · YYYY-MM-DD HH:MM</span></p>
```

---

## 公司追踪页面（增量追加）

### 检查页面是否存在
```bash
# 列出公司追踪板块的子节点
lark-cli wiki nodes list --params '{"space_id":"7637752306963844320","parent_node_token":"VrkIwEKtciUqKekVyZRc7OKandc"}'
```

### 若页面不存在：创建
```bash
lark-cli wiki +node-create \
  --parent-node-token "VrkIwEKtciUqKekVyZRc7OKandc" \
  --title "{公司名称}"
# 然后写入初始文档内容
```

### 若页面已存在：追加
```bash
lark-cli docs +update --api-version v2 \
  --doc "{obj_token}" \
  --command append \
  --content "<hr/><h2>YYYY-MM-DD 更新</h2><p>新内容...</p>"
```

---

## 学术前沿页面

重要论文（相关性 ≥ 0.8，或来自重点公司）额外写入学术前沿板块：
```bash
lark-cli wiki +node-create \
  --parent-node-token "Yt4swKlKYi06pekEnPtcosBcnQh" \
  --title "[ARXIV/HF] 论文标题（中文）"
```

---

## 产品发布页面

检测到新模型/API 发布（关键词：release, launch, announce, 发布, 上线）时，额外在产品发布板块写入条目。

---

## 增量写入与断点规则

1. **每日快报节点创建后立即写入文档头部**（带完成标记占位）
2. **每个平台抓取完成后立即追加对应章节**
3. **文档中每节末尾写入唯一完成标记**：`<!-- SECTION_DONE: platform_name -->`
4. **断点续跑**：若今日文档已存在，fetch 内容检测完成标记，从未完成的平台继续
5. **错误时跳过**：某平台失败不影响其他平台，在文档中标注 `⚠️ 平台名：抓取失败，已跳过`
