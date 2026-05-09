# AI Insight Crawler — 用户配置

## 平台开关

| 平台 | 启用 | 优先级 | 备注 |
|------|------|--------|------|
| ArXiv（cs.AI + cs.LG + cs.CL） | ✅ | 高 | 免费 API，每日新论文 |
| HuggingFace Papers | ✅ | 高 | 每日热榜 |
| Hacker News | ✅ | 中 | 过滤 AI 相关讨论 |
| Anthropic Blog | ✅ | 高 | 官方博客 RSS |
| OpenAI Blog | ✅ | 高 | 官方博客 RSS |
| Google DeepMind Blog | ✅ | 高 | 官方博客 |
| GitHub Trending（Python + AI 标签） | ✅ | 中 | 每日热门 AI 仓库 |
| X.com | ✅ | 高 | 需 browser_mcp 登录 |
| 即刻（Jike） | ✅ | 中 | 需 browser_mcp 登录 |
| 知乎 | ✅ | 低 | 仅搜索热榜 |
| 36Kr | ✅ | 中 | AI 产业新闻 |

## 重点追踪实体

### 公司权重（0-1，越高越优先）

```json
{
  "Anthropic": 0.95,
  "OpenAI": 0.90,
  "ByteDance_Doubao": 0.85,
  "Xiaomi_MiLM": 0.80,
  "Google_DeepMind": 0.80,
  "Meta_AI": 0.75,
  "Mistral": 0.70,
  "xAI_Grok": 0.70,
  "DeepSeek": 0.75,
  "Alibaba_Qwen": 0.70,
  "Baidu_ERNIE": 0.65,
  "Tencent_Hunyuan": 0.65,
  "Moonshot_Kimi": 0.70,
  "Zhipu_GLM": 0.65
}
```

### 技术方向权重

```json
{
  "LLM_base_model": 0.95,
  "VLM_multimodal": 0.85,
  "Agent_tool_use": 0.80,
  "RAG_retrieval": 0.70,
  "inference_efficiency": 0.75,
  "fine_tuning_RLHF": 0.70,
  "code_generation": 0.65,
  "safety_alignment": 0.75,
  "reasoning": 0.85
}
```

### 关键词列表（用于过滤与搜索）

**英文关键词**
```
Anthropic, Claude, OpenAI, GPT-4o, GPT-5, o1, o3, Gemini, Llama, Mistral,
LLM, large language model, VLM, vision language model, multimodal,
transformer, attention mechanism, RLHF, DPO, LoRA, RAG,
AI agent, tool use, function calling, chain of thought,
reasoning, benchmark, MMLU, HumanEval, MATH,
NeurIPS, ICML, ICLR, CVPR, ACL, EMNLP,
DeepSeek, Qwen, Doubao, MiLM, Kimi
```

**中文关键词**
```
大模型, 语言模型, 多模态, 人工智能, 豆包, 通义千问, 文心, 混元,
小米大模型, MiLM, 智谱, Kimi, DeepSeek, 幻方, 深度求索,
推理模型, 对齐, 微调, 强化学习, 检索增强, 智能体
```

## 追踪的 X.com 账号

```
@AnthropicAI
@OpenAI
@GoogleDeepMind
@MetaAI
@sama (Sam Altman)
@ylecun (Yann LeCun)
@karpathy (Andrej Karpathy)
@GaryMarcus
@emollick (Ethan Mollick)
@fchollet (François Chollet)
@huggingface
@DeepSeekAI
@MoonshotAI_
```

## 输出语言：中文（所有摘要与文章均使用中文）
