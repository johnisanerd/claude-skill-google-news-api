# claude-skill-google-news-api

A [Claude and agent skill](https://agentskills.io/specification) that searches Google News and returns structured articles as JSON, powered by the [Google News API](https://apify.com/johnvc/GoogleNewsAPI?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it a search query plus optional country, language, and duplicate filters, and it returns news articles with position, title, link, source, snippet, and publication date, along with search metadata for pagination and result counts. Export to JSON or CSV, or feed the rows straight into a pipeline.

## Install

```bash
npx skills add johnisanerd/claude-skill-google-news-api
```

The skill lives in the `apify-google-news-api/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google News API](https://apify.com/johnvc/GoogleNewsAPI?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-news-monitoring](https://github.com/johnisanerd/claude-skill-news-monitoring)
