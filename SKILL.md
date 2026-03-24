---
name: research-workflow
description: 科研文章链接处理与文献PDF解读的完整工作流。包括：公众号/网站文章抓取与摘要存档、PDF文献提取解读与归档、每日日报自动生成与飞书推送、历史检索召回、飞书配置向导。Use when user sends article URLs (WeChat public accounts, websites) for summarizing and archiving, or sends PDF papers for detailed reading and archiving, or asks to set up/configure the daily research report system, or asks to search historical archives. Triggers on article links, PDF attachments, daily report setup, archive search, or first-time Feishu configuration requests.
---

# 科研工作流（research-workflow）

完整的科研文章/文献处理、存档、日报推送工作流。

## 首次使用：飞书配置向导

首次加载此 skill 时，检查 workspace 下是否存在 `.research-workflow-config.json`。若不存在，向用户提示：

> 🔧 **首次使用需要配置飞书信息，请提供以下内容：**
> 1. **飞书应用 App ID** — 在飞书开放平台创建的自建应用
> 2. **飞书应用 App Secret** — 对应的密钥
> 3. **推送目标 Open ID 或 Chat ID** — 日报推送到的飞书对话 ID
> 4. （可选）**时区** — 默认 Asia/Shanghai

用户提供信息后，自动完成配置：
1. 创建 `.research-workflow-config.json` 存储配置
2. 安装并配置 feishu 扩展（若未安装）
3. 设置 cron 定时任务（文章日报 + 文献日报，每日 22:00）
4. 创建存档目录结构

配置完成后提示用户可以开始发送文章链接或 PDF 文献。

## 依赖安装

处理内容前自动检查并安装以下依赖 skill（使用 `clawhub install`）：

- **agent-browser** — 抓取公众号/网站文章内容
- **pdf** — 提取 PDF 文本和表格

安装到全局 skills 目录 `~/.openclaw/skills/`。

## 工作流一：公众号/网站文章处理

收到文章链接时执行完整流程，详见 [references/article-processing.md](references/article-processing.md)。

**快速流程：**
1. 检查是否已存档（根据原始链接去重）
2. 使用 agent-browser 抓取页面内容
3. 提取信息 → 生成摘要 → 打标签
4. 先向用户发送详细解读，再存档
5. 存档路径：`科研小助手/文章存档/YYYY/YYYY-MM/YYYY-MM-DD.md`
6. 编号格式：`ARC-YYYYMMDD-NNN`

## 工作流二：PDF 文献处理

收到 PDF 时执行完整流程，详见 [references/literature-processing.md](references/literature-processing.md)。

**快速流程：**
1. 检查是否已存档（根据标题+DOI去重）
2. 调用 pdf skill 提取文本和表格
3. 向用户发送详细解读 → 生成结构化摘要
4. 存档到 `文献小助手/文献存档/YYYY/YYYY-MM/YYYY-MM-DD.md`
5. PDF 原文复制到 `文献小助手/文献原文/LIT-YYYYMMDD-NNN.pdf`
6. 编号格式：`LIT-YYYYMMDD-NNN`

## 工作流三：日报推送

每日 22:00 通过 cron 自动生成日报并推送到飞书。

**文章日报 + 文献日报合并为一条飞书消息推送。**

日报模板详见 [references/daily-report.md](references/daily-report.md)。

## 工作流四：历史检索

用户提问历史内容时，搜索存档文件返回相关结果，详见 [references/archive-search.md](references/archive-search.md)。

## 目录结构

首次配置时自动创建：

```
workspace/
├── .research-workflow-config.json   # 飞书配置
├── 科研小助手/
│   └── 文章存档/YYYY/YYYY-MM/YYYY-MM-DD.md
└── 文献小助手/
    ├── 文献存档/YYYY/YYYY-MM/YYYY-MM-DD.md
    └── 文献原文/LIT-YYYYMMDD-NNN.pdf
```

## 飞书推送实现

使用 OpenClaw 的 feishu 扩展发送消息：
- 读取 `.research-workflow-config.json` 获取配置
- 将日报 Markdown 转为飞书富文本或直接发送文本消息
- 推送目标由配置中的 Chat ID / Open ID 决定
- 若 feishu 扩展未安装，提示用户手动安装或提供安装指引
