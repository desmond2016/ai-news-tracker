---
name: ai-news-tracker
description: 追踪 AI 模型（DeepSeek、GPT、Claude、Llama 等）的最新更新动态和相关论文，用高中生能懂的通俗语言总结，生成 Markdown 格式的新闻报告。使用场景：(1) 用户想了解某个 AI 模型的最新进展 (2) 需要生成 AI 技术简报 (3) 想要通俗易懂的 AI 新闻摘要 (4) 追踪相关学术论文
---

# AI News Tracker

追踪 AI 模型更新和相关论文，生成通俗易懂的 Markdown 新闻报告。

## 工作流程

```
用户指定模型 → 搜索信息 → 验证来源 → 筛选整理 → 通俗化翻译 → 生成 Markdown
```

## 核心原则：信息准确性

**禁止编造**：所有内容必须来自原始来源，只做整理和翻译，不添加原文没有的内容。

| 要求 | 说明 |
|------|------|
| 必须验证 | 每条信息都要用 WebFetch 访问原始页面确认 |
| 真实链接 | 提供完整可点击的 URL，不能只给网站首页 |
| 具体时间 | 标注原始报道/论文的发布日期 |
| 标注来源 | 区分官方来源和媒体转载 |
| 无法验证则不收录 | 宁缺毋滥，不确定的信息不写入报告 |

### Step 1: 确认追踪目标

询问用户想追踪哪个 AI 模型：
- DeepSeek（深度求索）
- GPT / ChatGPT（OpenAI）
- Claude（Anthropic）
- Llama（Meta）
- Gemini（Google）
- Qwen（通义千问）
- 其他用户指定的模型

### Step 2: 搜索最新信息

**新闻搜索**（WebSearch）：
- `[模型名] official blog announcement 2026`
- `[模型名] 官方 发布 2026`
- `site:[官方域名] [模型名]`（如 `site:openai.com GPT`）

**GitHub 搜索**（WebSearch）- 多层次覆盖：
1. **Release 页面**：`site:github.com [模型名] release`
2. **组织新仓库**：`site:github.com/[组织名] created:>2025-12-01`
   - 示例：`site:github.com/deepseek-ai created:>2025-12-01`
   - 示例：`site:github.com/openai created:>2026-01-01`
3. **技术组件**：`site:github.com [组织名] [技术关键词]`
   - 示例：`site:github.com deepseek-ai memory`
   - 示例：`site:github.com openai reasoning`
4. **README 更新**：`[模型名] github updated`

**论文搜索**（WebSearch）- 多平台覆盖：
1. **arXiv 按作者**：
   - `site:arxiv.org author:"[组织名]"`
   - `site:arxiv.org "[模型名]" OR author:[组织名]`
   - 示例：`site:arxiv.org author:"DeepSeek-AI" 2026`
2. **arXiv 按时间**：
   - `site:arxiv.org [模型名] after:2025-12-01`
3. **HuggingFace Papers**：
   - `site:huggingface.co/papers [模型名]`
4. **OpenReview**：
   - `site:openreview.net [模型名]`

**技术组件搜索**（针对新架构/模块）：
- `[模型名] [技术词] 2026`
  - 示例：`deepseek memory module 2026`
  - 示例：`deepseek hyper-connections 2026`
- `[组织名] research 2026`

**社交媒体/科技媒体**（补充来源）：
- `[模型名] announcement site:twitter.com OR site:x.com`
- `[模型名] site:marktechpost.com OR site:venturebeat.com`

**来源优先级**（从高到低）：

| 优先级 | 来源类型 | 示例 |
|--------|----------|------|
| 1 | 官方博客/公告 | openai.com/blog, deepseek.com |
| 2 | GitHub 仓库/Release | github.com/xxx/releases, github.com/org/repo |
| 3 | 论文平台 | arxiv.org, openreview.net, huggingface.co/papers |
| 4 | 权威科技媒体 | The Verge, TechCrunch, MarkTechPost, 机器之心 |
| 5 | 其他媒体 | 需交叉验证 |

**搜索技巧**：
- 使用时间范围（如 `2026`, `after:2025-12-01`）确保获取最新信息
- 搜索组织名而非单一模型名，避免遗漏技术组件
- 交叉验证：同一信息至少从 2 个不同来源确认

### Step 3: 验证信息来源（关键步骤）

**必须使用 WebFetch 访问每个来源页面**，确认：

1. 页面确实存在且可访问
2. 内容与搜索摘要一致
3. 记录准确的发布日期
4. 保存完整的页面 URL

**验证示例**：
```
搜索结果提到 "DeepSeek-V3 于 1 月 6 日发布"
→ WebFetch 访问 https://具体链接
→ 确认页面内容包含此信息
→ 记录：来源 URL、发布日期、原文关键段落
```

**无法验证的信息处理**：
- 链接失效 → 不收录
- 内容不符 → 不收录
- 日期不明 → 标注"日期未知"或不收录

### Step 4: 筛选整理信息

**新闻要点**（只记录已验证的信息）：
- 版本更新（新版本号、发布日期）
- 功能改进（新增能力、性能提升）
- 技术突破（架构变化、训练方法）
- 应用场景（新支持的用途）

**论文要点**（必须包含完整信息）：
- 论文标题（原文）
- 作者（完整作者列表或前 3 位 + et al.）
- 发布平台（arXiv / OpenReview / 期刊名）
- 发布日期（具体到年月日）
- 论文 ID（如 arXiv:2401.12345）
- 完整链接（可直接访问的 URL）
- 核心贡献（从摘要中提取，不编造）

### Step 5: 通俗化翻译

**写作原则**：只翻译和解释原文内容，不添加原文没有的信息。

| 要求 | 说明 | 示例 |
|------|------|------|
| 避免术语 | 用日常词汇替代 | "参数量" → "大脑容量" |
| 用比喻 | 生活化解释 | "MoE" → "分工合作的专家团队" |
| 短句为主 | 每句 ≤20 字 | - |
| 说明意义 | 加一句"这意味着..." | "这意味着处理速度更快了" |

**示例**：
```
原文：DeepSeek-V3 采用 MoE 架构，激活参数 37B，总参数 671B

转换：DeepSeek-V3 用了一种聪明的"分工合作"设计。
虽然它的"大脑"总共有 6710 亿个神经元，
但每次只需要唤醒 370 亿个来干活。
这意味着它既聪明又省电。
```

### Step 6: 生成 Markdown 报告

直接使用 Write 工具将内容保存为 `.md` 文件，格式如下：

```markdown
# [模型名] 最新动态报告

> 报告生成日期：YYYY-MM-DD

## 要点速览

1. 要点一（附来源日期）
2. 要点二（附来源日期）

## 详细内容

### 标题

正文段落...

> 来源：[文章标题](完整URL) | 发布日期：YYYY-MM-DD

## 相关论文

### 1. 论文完整标题

- **作者**：作者1, 作者2, 作者3 et al.
- **平台**：arXiv / OpenReview / 期刊名
- **发布日期**：YYYY-MM-DD
- **论文ID**：arXiv:XXXX.XXXXX
- **链接**：[完整URL](https://arxiv.org/abs/XXXX.XXXXX)
- **摘要**：从原文摘要提取的核心贡献

## 信息来源

| 来源 | 类型 | 发布日期 | 链接 |
|------|------|----------|------|
| 来源名称 | 官方/媒体 | YYYY-MM-DD | [链接](URL) |
```

**输出路径**：`[模型名]_news_[日期].md`

## Markdown 优势

- **通用性**：所有平台都支持，GitHub、Notion、Obsidian 等可直接渲染
- **可编辑**：纯文本格式，方便后续修改和扩展
- **AI 友好**：便于其他 AI 工具读取和处理
- **版本控制**：可用 Git 追踪变更历史
