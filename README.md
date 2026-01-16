# AI News Tracker - Claude Code Skill

追踪 AI 模型（DeepSeek、GPT、Claude、Llama 等）的最新更新动态和相关论文，用高中生能懂的通俗语言总结，生成 Markdown 格式的新闻报告。

## 功能特点

- ✅ 追踪主流 AI 模型的最新动态
- ✅ 搜索相关学术论文（arXiv、HuggingFace、OpenReview）
- ✅ 验证信息来源，确保准确性
- ✅ 通俗化翻译，高中生都能看懂
- ✅ 生成 Markdown 格式报告

## 安装方法（Claude Code CLI）

### 方法 1：界面安装（推荐）

1. 在 Claude Code 输入 `/plugin` 打开插件管理。
2. 切换到 `Marketplaces`，选择 `Add Marketplace`。
3. 选择本目录（WSL 路径）：`/mnt/c/Users/18281/Desktop/ai-news-tracker`。
4. 切换到 `Discover`，安装 `ai-news-tracker`。
5. 切换到 `Installed`，确认已安装后运行 `/skills` 查看。

### 方法 2：命令安装

```
/plugin marketplace add /mnt/c/Users/18281/Desktop/ai-news-tracker
/plugin install ai-news-tracker@ai-news-tracker
```

### 方法 3：GitHub 安装

```
/plugin marketplace add https://github.com/desmond2016/ai-news-tracker
/plugin install ai-news-tracker@ai-news-tracker
```

### 说明

- Claude Code CLI 使用插件结构：`.claude-plugin/marketplace.json` + `skills/ai-news-tracker/SKILL.md`。

## 使用方法

直接在对话中提出需求，例如：

```
用 ai-news-tracker 帮我追踪 DeepSeek 的最新动态
```

## 支持的 AI 模型

- DeepSeek（深度求索）
- GPT / ChatGPT（OpenAI）
- Claude（Anthropic）
- Llama（Meta）
- Gemini（Google）
- Qwen（通义千问）
- 其他自定义模型

## 示例输出

生成的报告包含：
- 📰 新闻要点速览
- 📝 详细内容（附来源和日期）
- 📄 相关论文列表
- 🔗 完整的信息来源表

示例文件见 `examples/DeepSeek_完整报告_2026-01-16.md`。

## 核心原则

**信息准确性第一**
- ❌ 禁止编造信息
- ✅ 必须验证每个来源
- ✅ 提供真实可点击的链接
- ✅ 标注具体时间和来源

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License
