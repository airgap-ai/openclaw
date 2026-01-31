---
name: free-web-search
description: Free web search using Hacker News API and other free sources. No API key required.
metadata:
  clawdbot:
    emoji: 🔍
---

# Free Web Search

Use this skill to search the web for free without any API keys.

## Sources

### Hacker News Search
Search tech news and discussions:
```bash
curl -s "https://hn.algolia.com/api/v1/search?query=YOUR_QUERY&tags=story&hitsPerPage=10"
```

### Recent Stories (last 24h)
```bash
curl -s "https://hn.algolia.com/api/v1/search_by_date?query=AI&tags=story&numericFilters=created_at_i>NOW-86400"
```

## Usage Examples

Search for AI agent news:
```bash
curl -s "https://hn.algolia.com/api/v1/search?query=AI+agent&tags=story&hitsPerPage=20" | jq -r '.hits[] | "\(.title)\n  URL: \(.url)\n  Points: \(.points) | Comments: \(.num_comments)\n"'
```

Search for company news:
```bash
curl -s "https://hn.algolia.com/api/v1/search?query=OpenAI&tags=story&hitsPerPage=10" | jq -r '.hits[] | "\(.title)"'
```

## Notes
- Hacker News API is free and requires no authentication
- Rate limits: 1000 requests per hour per IP
- Results include story title, URL, points, and comment count
