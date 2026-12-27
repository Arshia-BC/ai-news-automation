# AI News Automation

An AI-powered news automation workflow built with **n8n**. It collects AI news from RSS feeds, generates English and Persian summaries using an AI API, extracts hashtags, and stores the results in Google Sheets.

This project was built using n8n's visual workflow editor. The JSON file is an exported n8n workflow, with JavaScript used in Code nodes for data processing.

## Features

- Fetches news from RSS feeds.
- Removes duplicate links within each execution.
- Processes up to 3 articles per run.
- Generates English and Persian AI summaries.
- Extracts relevant hashtags.
- Saves results to Google Sheets.

## Tech Stack

- n8n — workflow automation
- JavaScript — data processing in Code nodes
- RSS — news collection
- OpenAI-compatible API — AI summarization
- Google Sheets API — data storage

## Setup

1. Import `ai-news-workflow.json` into n8n.
2. Configure your AI API endpoint, API key, and model.
3. Set up Google Sheets OAuth credentials.
4. Select your Google Spreadsheet.
5. Execute the workflow manually.

## Google Sheets Columns

The first row of your sheet must contain:

`title`, `link`, `pubDate`, `summary_en`, `summary_fa`, `hashtags`

## Limitations

- Duplicate detection works only within each execution.
- No scheduled execution.
- No automatic publishing to messaging platforms.
- Requires a running n8n instance.

## Security

The workflow uses placeholder values. Never upload API keys, OAuth tokens, or private credentials to GitHub.

## Workflow Preview

![AI News Automation Workflow](workflow.png)

## Project Status

**Functional MVP — Portfolio Project**

## Author

**Arshia Alamolhoda**
