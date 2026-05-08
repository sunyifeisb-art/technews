# TechNews

Fetches top tech stories from TechMeme, summarizes linked articles, and highlights social media reactions.

## Features

- 📰 Scrapes top stories from TechMeme RSS
- 📝 Content extraction and summarization
- 💬 Hacker News integration (shows points and comments)
- 🔥 Extracts notable quotes and hot takes
- ⚡ Parallel article fetching

## Installation

```bash
pip install requests beautifulsoup4
```

## Usage

### CLI

```bash
# Fetch top 10 tech news stories
python scripts/technews.py

# Or specify a custom number
python scripts/technews.py 15
```

### As a library

```python
from techmeme_scraper import fetch_techmeme
from article_fetcher import fetch_multiple, summarize_content
from social_reactions import analyze_reactions

stories = fetch_techmeme(10)
articles = fetch_multiple([s["url"] for s in stories])
analyzed = analyze_reactions(stories)
```

## Architecture

```
technews/
├── SKILL.md                      # Skill definition
├── README.md
├── requirements.txt
└── scripts/
    ├── techmeme_scraper.py       # Fetches stories from TechMeme RSS
    ├── article_fetcher.py        # Parallel article fetching and extraction
    ├── social_reactions.py       # HN integration and quote extraction
    └── technews.py               # Main orchestrator
```

## How It Works

1. **Scrape** — fetches the TechMeme RSS feed and parses top stories
2. **Fetch** — retrieves article content in parallel (5 concurrent workers)
3. **Summarize** — generates concise summaries from article content
4. **Social** — checks Hacker News for discussion and extracts notable quotes
5. **Output** — presents results in a clean, readable format

## Extending

The modular architecture allows adding new sources by creating additional scraper modules and updating the orchestrator.

## Requirements

- Python 3.9+
- requests
- beautifulsoup4

## License

MIT
