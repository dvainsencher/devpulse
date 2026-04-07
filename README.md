# devpulse

Engineering delivery intelligence for GitHub repositories.

devpulse pulls PR and commit data from GitHub, computes delivery metrics, and uses Claude to generate plain-language team health summaries. Metrics and insights are accessible via CLI, REST API, and an MCP server for AI client integration.

---

## What it does

Given a GitHub repository and a time window, devpulse computes:

- **Cycle time** — average, median, and P90 time from PR open to merge
- **Throughput** — PRs merged per week
- **PR age** — how long open PRs have been waiting
- **Review lag** — time between PR open and first review

It then sends these metrics to Claude, which returns a structured delivery health assessment: a health score, a plain-language summary, identified warning signs, and observed strengths.

---

## Stack

- **Python 3.12** with type hints throughout
- **httpx** — async GitHub API client
- **pydantic** — data models and validation
- **typer** — CLI interface
- **FastAPI** — REST API layer
- **SQLite** — local persistence (avoids redundant API calls)
- **Anthropic Python SDK** — Claude integration
- **MCP Python SDK** — Model Context Protocol server
- **pytest** — test coverage

---

## Installation

Requires [uv](https://github.com/astral-sh/uv).

```bash
git clone https://github.com/dvainsencher/devpulse.git
cd devpulse
uv sync
```

Create a `.env` file:

```
GITHUB_TOKEN=your_github_token
ANTHROPIC_API_KEY=your_anthropic_key
```

---

## Usage

### CLI

Analyze a repository for the last 30 days:

```bash
uv run devpulse analyze --repo owner/repo --days 30
```

Output as JSON:

```bash
uv run devpulse analyze --repo owner/repo --days 30 --format json
```

Get a Claude-generated health summary:

```bash
uv run devpulse insights --repo owner/repo --days 30
```

### REST API

Start the API server:

```bash
uv run uvicorn devpulse.api:app --reload
```

Endpoints:

```
GET /metrics/{owner}/{repo}?days=30
GET /insights/{owner}/{repo}?days=30
GET /search?q=keyword
```

### MCP server

devpulse exposes an MCP server so any MCP-compatible AI client (Claude Desktop, etc.) can query delivery metrics directly.

Add to your Claude Desktop config:

```json
{
  "mcpServers": {
    "devpulse": {
      "command": "uv",
      "args": ["run", "devpulse-mcp"],
      "cwd": "/path/to/devpulse"
    }
  }
}
```

Available MCP tools:

| Tool | Description |
|---|---|
| `get_metrics(repo, days)` | Returns computed delivery metrics |
| `get_insights(repo, days)` | Returns Claude health assessment |

---

## Example output

```
Repository: dvainsencher/devpulse
Period: last 30 days

Metrics
  Cycle time (avg):     2.3 days
  Cycle time (P90):     5.1 days
  Throughput:           4.2 PRs/week
  Open PRs (avg age):   1.8 days

Health assessment
  Score: 8/10
  
  Strengths: Cycle time is well within healthy range. Throughput is 
  consistent week-over-week with no significant drops.
  
  Warnings: Two PRs have been open for over 7 days without review. 
  P90 cycle time suggests occasional outliers worth investigating.
```

---

## Running tests

```bash
uv run pytest
```

---

## License

GPL-3.0
