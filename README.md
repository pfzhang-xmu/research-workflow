# research-workflow

An OpenClaw AgentSkill that automates your research paper and article workflow — from ingestion and summarization to archiving and daily reporting via Feishu (Lark).

## Features

- **Article Processing** — Send any URL (WeChat public accounts, blogs, news sites) and get an AI-generated summary, key tags, and auto-archive with deduplication.
- **PDF Literature Review** — Drop a PDF paper and receive structured extraction (abstract, methodology, key findings, novelty) plus full-text archival.
- **Daily Research Report** — Automatic daily digest pushed to Feishu at a scheduled time, combining all processed articles and papers.
- **Archive Search** — Full-text search across your entire archive to quickly recall previously processed content.
- **Feishu Integration** — First-run setup wizard configures Feishu bot credentials and cron schedules automatically.

## How It Works

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  URL / PDF  │────▶│  AI Extraction   │────▶│  Structured     │
│  Input      │     │  & Summarization │     │  Archive (MD)   │
└─────────────┘     └──────────────────┘     └────────┬────────┘
                                                      │
                                              ┌───────▼────────┐
                                              │  Daily Report  │
                                              │  → Feishu Push │
                                              └────────────────┘
```

### Workflow 1: Article Processing

1. **Dedup check** — skips already-archived URLs
2. **Content extraction** — uses headless browser (`agent-browser`) with `web_fetch` fallback
3. **AI summarization** — extracts title, source, topic, key takeaways, read-worthiness
4. **Archive** — saves to `科研小助手/文章存档/YYYY/YYYY-MM/YYYY-MM-DD.md` with ID `ARC-YYYYMMDD-NNN`

### Workflow 2: PDF Literature Processing

1. **Dedup check** — matches by title + DOI
2. **PDF extraction** — leverages `pdf` skill for text/table parsing
3. **Deep reading output** — structured analysis sent to user, then archived
4. **Archive** — summary to `文献小助手/文献存档/` and raw PDF to `文献小助手/文献原文/` with ID `LIT-YYYYMMDD-NNN`

### Workflow 3: Daily Report

A cron job generates a combined digest of all articles and papers processed that day, then pushes it to your configured Feishu chat.

### Workflow 4: Archive Search

Semantic search across all archived files to find relevant past research.

## Directory Structure (auto-created on first run)

```
workspace/
├── .research-workflow-config.json    # Feishu configuration
├── 科研小助手/
│   └── 文章存档/YYYY/YYYY-MM/YYYY-MM-DD.md
└── 文献小助手/
    ├── 文献存档/YYYY/YYYY-MM/YYYY-MM-DD.md
    └── 文献原文/LIT-YYYYMMDD-NNN.pdf
```

## Installation

### Via ClawHub

```bash
clawhub install research-workflow
```

### Manual

Clone this repository into your OpenClaw skills directory:

```bash
# Global (available to all agents)
git clone https://github.com/pfzhang-xmu/research-workflow.git ~/.openclaw/skills/research-workflow

# Or workspace-specific
git clone https://github.com/pfzhang-xmu/research-workflow.git ~/.openclaw/workspace/skills/research-workflow
```

## First-Time Setup

On first use, the skill will detect missing configuration and guide you through:

1. **Feishu App Credentials** — App ID and App Secret from [Feishu Open Platform](https://open.feishu.cn/)
2. **Push Target** — Chat ID or Open ID for daily report delivery
3. **Timezone** — defaults to `Asia/Shanghai`
4. **Cron Schedule** — daily report at 22:00 (configurable)

## Dependencies

Automatically installed on first use via `clawhub`:

| Skill | Purpose |
|-------|---------|
| [agent-browser](https://clawhub.com) | Headless browser for article content extraction |
| [pdf](https://clawhub.com) | PDF text and table extraction |

## Configuration

Configuration is stored in `.research-workflow-config.json` in your workspace root:

```json
{
  "feishu": {
    "appId": "your-app-id",
    "appSecret": "your-app-secret",
    "chatId": "target-chat-id"
  },
  "timezone": "Asia/Shanghai",
  "dailyReportHour": 22
}
```

## License

MIT

## Author

[pfzhang-xmu](https://github.com/pfzhang-xmu)
