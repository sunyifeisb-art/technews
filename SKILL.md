---
name: technews
description: Fetches top stories from TechMeme, summarizes linked articles, and highlights social media reactions.
---

# TechNews

Fetches top stories from TechMeme, summarizes linked articles, and highlights social media buzz.

## Usage

Fetches the top 10 stories from TechMeme, provides summaries from the linked articles, and highlights notable social media reactions.

```
python scripts/technews.py
```

## Setup

Requires:
- Python 3.9+
- `requests` and `beautifulsoup4` packages

Install dependencies:
```bash
pip install requests beautifulsoup4
```

## Architecture

The skill works in three stages:

1. **Scrape TechMeme** — `scripts/techmeme_scraper.py` fetches and parses top stories
2. **Fetch Articles** — `scripts/article_fetcher.py` retrieves article content in parallel
3. **Summarize** — generates summaries and finds social reactions

## How It Works

1. Scrapes TechMeme's RSS feed for top stories (by default, top 10)
2. For each story, fetches the linked article
3. Generates a concise summary
4. Checks for notable social media reactions (Hacker News)
5. Presents results in a clean, readable format

## State

- `~/.cache/technews/stories.json` — cache of recently fetched stories to avoid repeats

## Extending

This skill is designed to be extended to other sources:
- Hacker News
- Reddit
- Other tech news aggregators

The modular architecture allows adding new source handlers without changing core functionality.

## License

MIT
