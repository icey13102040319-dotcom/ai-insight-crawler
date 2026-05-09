# AI Insight Crawler

> 🧠 一个 Claude Code Skill，自动从多平台抓取 LLM/VLM 行业动态，生成中文摘要，写入飞书知识库「AI 洞察中心」。

## 功能概览

- **多平台覆盖**：ArXiv、HuggingFace Papers、Hacker News、Anthropic Blog、OpenAI Blog、Google DeepMind、GitHub Trending、X.com
- **智能过滤**：基于关键词相关性评分（0~1），自动丢弃低相关内容，高分内容进入「今日重点」
- **全中文输出**：所有摘要由 LLM 自动翻译 & 提炼，注重「是什么 / 有何新意 / 为什么重要」
- **增量写入**：每个平台抓取完成后立即写入飞书，任一平台失败不影响整体；支持断点续跑
- **公司追踪**：自动创建/更新 Anthropic、OpenAI、字节、小米等公司的专属追踪页
- **产品发布检测**：检测到 release/launch 类内容时，在飞书「产品发布」板块额外建节点

## 触发词

在 Claude Code 中说以下任意内容即可触发：

```
抓取AI热点 / 生成今日AI快报 / 更新AI知识库 / AI日报 / 抓取AI信息 / 今天有什么AI新闻
```

## 安装

### 1. 前置要求

- [Claude Code](https://github.com/anthropics/claude-code) CLI 已安装
- [lark-cli](https://github.com/larksuite/lark-cli) 已安装并完成飞书 OAuth 认证
- （可选）[browser_mcp](https://github.com/browsermcp/mcp) Chrome 插件 — 用于 X.com / 即刻等需登录平台

### 2. 克隆此仓库到 skills 目录

```bash
# macOS / Linux
git clone https://github.com/icey13102040319-dotcom/ai-insight-crawler \
  ~/.claude/skills/ai-insight-crawler

# Windows (PowerShell)
git clone https://github.com/icey13102040319-dotcom/ai-insight-crawler `
  "$env:USERPROFILE\.claude\skills\ai-insight-crawler"
```

### 3. 配置飞书知识库

编辑 `references/config.json`，填入你自己的飞书 space_id 和各板块节点 token：

```json
{
  "feishu": {
    "space_id": "YOUR_SPACE_ID",
    "nodes": {
      "daily_report":    "YOUR_DAILY_REPORT_NODE_TOKEN",
      "company_tracker": "YOUR_COMPANY_TRACKER_NODE_TOKEN",
      ...
    }
  }
}
```

> **获取方式**：在飞书知识库中创建对应板块，通过 `lark-cli wiki nodes list` 或飞书 URL 提取 token。

### 4. 自定义追踪配置（可选）

编辑 `references/user_config.md` 修改：
- 平台开关（启用 / 禁用各平台）
- 公司权重（越高越优先展示）
- 关键词列表（中英文各一份）
- X.com 追踪账号列表

### 5. 在飞书完成 lark-cli 认证

```bash
lark-cli auth login
```

## 文件结构

```
ai-insight-crawler/
├── SKILL.md                    # 主 Skill 指令文件（Claude Code 读取此文件执行）
└── references/
    ├── config.json             # 飞书节点 ID 与系统参数（需填入自己的 token）
    ├── user_config.md          # 平台开关、公司权重、关键词、X.com 账号
    ├── platforms.md            # 各平台抓取方法详情 & 相关性评分算法
    └── feishu_output.md        # 飞书写入规范与 XML 模板
```

## 执行阶段

| 阶段 | 内容 |
|------|------|
| 0 | 初始化 & 断点检测（今日文档是否已存在） |
| 1 | ArXiv 论文抓取（cs.AI + cs.LG + cs.CL） |
| 2 | HuggingFace Papers 热榜 |
| 3 | 公司博客（Anthropic / OpenAI / DeepMind / Meta / 36Kr） |
| 4 | Hacker News AI 讨论 |
| 5 | GitHub Trending（Python + AI 过滤） |
| 6 | X.com 行业动态（需 browser_mcp） |
| 7 | 今日重点聚合（跨平台交叉验证） |
| 8 | 更新文档头部状态 callout |
| 9 | 公司追踪页面 & 产品发布节点更新 |

## 工具回退策略

```
第一层（browser_mcp）→ 需登录平台（X.com、即刻）
第二层（WebFetch）   → 公开 URL（ArXiv、HN、GitHub、公司博客）
第三层（Bash curl）  → 纯静态 JSON API 兜底
```

## 相关性评分算法

每条内容的相关性分数（0~1）由以下规则计算：

| 规则 | 加分 |
|------|------|
| 命中英文关键词（每个） | +0.15 |
| 命中高优先级公司名 | +0.3 |
| 命中普通公司名 | +0.2 |
| 含 ArXiv 链接或论文标识 | +0.1 |
| 发布时间在 24h 内 | +0.1 |
| 发布时间在 48h 内 | +0.05 |

- **≥ 0.5**：保留，写入对应平台板块
- **≥ 0.8**：标记为「⭐ 重点」，进入今日重点聚合

## License

MIT
