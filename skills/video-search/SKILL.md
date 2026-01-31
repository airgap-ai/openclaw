---
name: video-search
description: Search and share videos from various platforms. Supports tech talks, educational content, and knowledge sharing.
metadata:
  clawdbot:
    emoji: 🎬
---

# Video Search

Search videos from free APIs without authentication.

## Bilibili Search (bilibili.com)

Search for Chinese videos:
```bash
# Search videos
curl -s "https://api.bilibili.com/x/web-interface/search/type?keyword=KEYWORD&search_type=video" | jq -r '.data.result[] | "\(.title | gsub("<[^>]+>"; ""))\n  Bvid: \(.bvid)\n  Link: https://www.bilibili.com/video/\(.bvid)\n"'

# Get popular tech videos
curl -s "https://api.bilibili.com/x/web-interface/ranking/v2?rid=36&type=all" | jq -r '.data.list[] | "\(.title)\n  Link: https://www.bilibili.com/video/\(.bvid)\n"'
```

## YouTube Search (via piped instances)

Search without API key using Piped:
```bash
# Search videos
curl -s "https://pipedapi.kavin.rocks/search?q=KEYWORD&filter=videos" | jq -r '.items[] | "\(.title)\n  Duration: \(.duration)\n  Link: https://youtube.com/watch?v=\(.url | split("/")[-1])\n"'
```

## Alternative: SerpAPI (free tier available)

```bash
# YouTube search via SerpAPI (requires API key)
curl -s "https://serpapi.com/search.json?engine=youtube&search_query=KEYWORD&api_key=YOUR_KEY"
```

## Usage Examples

**Search AI conference talks:**
```bash
curl -s "https://api.bilibili.com/x/web-interface/search/type?keyword=AI%20agent%20talk&search_type=video" | jq -r '.data.result[0:3][] | "\(.title | gsub("<[^>]+>"; ""))\n  https://www.bilibili.com/video/\(.bvid)\n"'
```

**Search tech tutorials:**
```bash
curl -s "https://pipedapi.kavin.rocks/search?q=rust+tutorial&filter=videos" | jq -r '.items[0:3][] | "\(.title)\n  https://youtube.com/watch?v=\(.url | split("/")[-1])\n"'
```

## Notes
- Bilibili API: Chinese content, no auth required
- Piped API: YouTube mirror, no auth required, may have rate limits
- Results may vary based on API availability
- Recommended for tech talks, tutorials, educational content
