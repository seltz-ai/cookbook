# Brave Search API to Seltz

## Find it
`api.search.brave.com`, header `X-Subscription-Token`, `BRAVE_API_KEY` or `BRAVE_SEARCH_API_KEY`. There's no official SDK; look for `requests`/`fetch` calls, the community packages `brave-search` (`from brave import Brave`) and `brave-search-python-client`, LangChain `BraveSearchWrapper` or `BraveSearch`, npm `brave-search`, and the MCP servers `@brave/brave-search-mcp-server` or `@modelcontextprotocol/server-brave-search`.

## Map the settings (`GET /res/v1/web/search`)

| Brave | Seltz |
| --- | --- |
| `q` | `query` |
| `count` | `max_results` |
| `freshness`: `pd`, `pw`, `pm`, `py` | `from_date`: `now-1d`, `now-7d`, `now-31d`, `now-365d` |
| `freshness="YYYY-MM-DDtoYYYY-MM-DD"` | `from_date`, `to_date` |
| `site:` / `NOT site:` in `q` | `include_domains` / `exclude_domains` (take them out of the query) |
| `extra_snippets=True` | `fields={"content": True, "snippets": True}` |
| `/res/v1/news/search` | `search` with `scope="news"` |
| `/res/v1/llm/context` | `search` with `fields={"content": True, "snippets": True}` |
| Answers (`/res/v1/chat/completions`) | `answer`; `enable_research` maps to Agent |

## Response fields
`web.results[]` items have `title`, `url`, `description`, `extra_snippets[]`, `page_age`, `age`. Map `description` and `extra_snippets` to `snippets[].text`, `page_age` to `published_date`, and compute "2 days ago" from `published_date` if the app shows it. News results come nested in the web response; with Seltz they're a separate `scope="news"` search. Derive the title from the first Markdown heading.

## No Seltz equivalent
`offset` (paging), `country`, `search_lang`, `ui_lang`, location headers, `safesearch`, Goggles (custom re-ranking), images, videos, local places, suggest, spellcheck, infobox, FAQ and discussions. Stop and ask before removing these.
