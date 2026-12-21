# Trending AI Repos Tracker

A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising** and **which languages dominate**.

Every morning a GitHub Actions workflow reads the GitHub trending page, looks up each repository's topics, flags the AI-related ones, and appends the day to a CSV. Every Monday the previous week is analyzed and saved as a report with charts. The section below refreshes daily with today's list and the week so far.

## Live view

<!-- TRACKER_START -->
### 🔥 AI repos trending today · 2026-12-21

10 of 13 trending repositories are AI-related.

| # | Repo | Language | ⭐ today | ⭐ total | Topics |
|--:|---|---|--:|--:|---|
| 2 | [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)<br><sub>The open framework AI agents use to share knowledge with one another. Pack knowledge into …</sub> | JavaScript | 327 | 1,018 | `agent-skills` `ai-agents` `deterministic-search` `gemini-cli-extension` |
| 3 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)<br><sub>Cinematic launch films and motion design from code, directed by your coding agent.</sub> | TypeScript | 1,369 | 7,613 | `agent-skills` `claude-code` `claude-skills` `launch-video` |
| 4 | [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)<br><sub>AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications.</sub> | TypeScript | 57 | 23,566 | `ag-ui-protocol` `agent-frontend` `agent-ui` `agentic-workflow` |
| 5 | [1jehuang/jcode](https://github.com/1jehuang/jcode)<br><sub>High performance coding agent harness written in Rust, built for heavy multi-agent dev wor…</sub> | Rust | 180 | 23,233 | `ai` `ai-agent` `ai-coding-agent` `claude` |
| 6 | [antirez/ds4](https://github.com/antirez/ds4)<br><sub>DeepSeek 4 Flash and PRO local inference engine for Metal, CUDA and ROCm</sub> | C | 202 | 25,151 | – |
| 7 | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)<br><sub>3,882+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core ad…</sub> | Python | 613 | 53,067 | `agent-skills` `agentic-skills` `ai-agent-skills` `ai-agents` |
| 9 | [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red)<br><sub>claude-red is a curated library of offensive security skills designed for the Claude skill…</sub> | Python | 188 | 13,166 | `claude-ai` `claude-pt` `claude-skills` `redteam` |
| 10 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog)<br><sub>Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & n…</sub> | Rust | 533 | 12,046 | `ai-notetaker` `byok` `gpui` `local-first` |
| 12 | [openhackai/OpenHack](https://github.com/openhackai/OpenHack)<br><sub>The #1 Open Source Pentest Harness</sub> | TypeScript | 511 | 3,359 | `agents` `ai` `cybersecurity` `hacking` |
| 13 | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)<br><sub>VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice …</sub> | Python | 659 | 132,105 | `ai` `audiobook` `cuda` `dubbing` |

### 📊 This week so far · 2026-W52

#### Summary

- **10** distinct AI repos trended over 1 day(s) (last week: 26)
- AI share of all trending slots: **77%** (+9 pts vs last week)
- No single dominant language: Python, TypeScript tied at 3 repo(s) each
- Rising topics: `claude-skills` (+1), `local-first` (+1), `rust` (+1)

#### Languages

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/2026-W52-languages-dark.png"><img alt="Languages of trending AI repos" src="charts/2026-W52-languages.png"></picture>

| Language | Repos | Share | Last week |
|---|--:|--:|--:|
| TypeScript | 3 | 30% | 3 |
| Python | 3 | 30% | 10 |
| Rust | 2 | 20% | 2 |
| JavaScript | 1 | 10% | 3 |
| C | 1 | 10% | 1 |

#### Topics

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/2026-W52-topics-dark.png"><img alt="Topic movers" src="charts/2026-W52-topics.png"></picture>

| Topic | Repos this week |
|---|--:|
| `mcp` | 4 |
| `agent-skills` | 3 |
| `ai-agents` | 3 |
| `claude-skills` | 2 |
| `claude-code` | 2 |
| `rust` | 2 |
| `local-first` | 2 |
| `verifiable-ai` | 1 |
| `knowledge-bases` | 1 |
| `provenance` | 1 |
| `retrieval-engineering` | 1 |
| `multi-agent-systems` | 1 |

#### Most persistent AI repos

| Repo | Language | Days trending | Stars gained | Total stars |
|---|---|--:|--:|--:|
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | TypeScript | 1 | 1,369 | 7,613 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | Python | 1 | 659 | 132,105 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | 1 | 613 | 53,067 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | 1 | 533 | 12,046 |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | TypeScript | 1 | 511 | 3,359 |
| [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | JavaScript | 1 | 327 | 1,018 |
| [antirez/ds4](https://github.com/antirez/ds4) | C | 1 | 202 | 25,151 |
| [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red) | Python | 1 | 188 | 13,166 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust | 1 | 180 | 23,233 |
| [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) | TypeScript | 1 | 57 | 23,566 |

➡️ Last full weekly analysis: [2026-W51](reports/weekly/2026-W51.md) · [all reports](reports/weekly)

_Tracking since 2026-10-01 · 80 day(s) of data · [raw data](data/trending.csv)_
<!-- TRACKER_END -->

## How it works

```
github.com/trending ──► GitHub API (topics, license, created) ──► AI classifier ──► data/trending.csv
                                                                                        │
                                              reports/weekly/YYYY-Www.md + charts ◄─────┘
```

1. **Collect.** Reads the daily [GitHub trending](https://github.com/trending) list (all languages) and records rank, stars, stars gained today, and language for every repository.
2. **Enrich.** Fetches each repository's topics, creation date and license from the GitHub REST API.
3. **Classify.** A repo counts as AI if it carries an AI topic (`llm`, `ai-agents`, `rag`, `mcp`, `computer-vision`, ...) or its name and description match AI keywords. All trending repos are stored, so the AI share of trending can be measured too.
4. **Analyze weekly.** For each finished ISO week (Monday–Sunday):
   - **Languages**: distinct AI repos per primary language, with last week for comparison
   - **Topics**: repos per topic, plus *movers* (biggest gains and drops vs last week) and topics that are new this week. Generic tags like `ai` or `python` are left out, so the movement shows what people are actually building.
   - **Most persistent repos**: AI repos that stayed on the trending list the most days, with stars gained
5. **Fallback.** If GitHub changes the trending page and it can no longer be parsed, the run falls back to the official Search API (new repos with AI topics gaining stars fast) and marks those rows as `search-fallback`, so a day is never empty.

## Data

`data/trending.csv`, one row per repository per day:

| Column | Meaning |
|--------|---------|
| `date`, `rank` | Day (IST) and position on the trending list |
| `repo` | `owner/name` |
| `description`, `language`, `topics`, `license`, `created_at` | Repository metadata |
| `stars`, `forks`, `stars_today` | Totals and stars gained that day |
| `is_ai` | `1` if classified as AI-related |
| `source` | `trending` or `search-fallback` |

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/arielshakaramiro/trending-ai-repos/main/data/trending.csv")
ai = df[df.is_ai == 1]
ai.groupby("language").repo.nunique().sort_values(ascending=False).head(10)
```

## Setup

1. Push this repository to GitHub. No secrets are needed: the workflow uses the built-in `GITHUB_TOKEN` for API calls.
2. **Actions → Daily Trending Snapshot → Run workflow** for the first run.

The first full weekly report appears on the Monday after the first complete week of data. Until then, the live view above shows the week-to-date analysis.

## Run locally

```bash
pip install -r requirements.txt
export GITHUB_TOKEN=ghp_...   # optional, raises the API rate limit
python tracker.py
```

## Customize

`config.json`:

- `ai_topics` / `ai_keywords`: what counts as AI
- `generic_topics`: tags ignored in topic analysis
- `trending_pages`: `[""]` is the all-languages list. Adding e.g. `"python"` also reads that language's list, which finds more repos but skews the language analysis toward the languages you add.
- `since`: `daily`, `weekly` or `monthly`

## License

MIT. Repository data comes from GitHub; each listed project keeps its own license.
