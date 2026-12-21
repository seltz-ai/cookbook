# Tavily to Seltz

## Find it
`tavily-python` / `from tavily import TavilyClient` (or `AsyncTavilyClient`), `@tavily/core` (JS), `api.tavily.com`, `TAVILY_API_KEY`, LangChain `TavilySearchResults` / `langchain_tavily`.

## Map the settings

| Tavily | Seltz |
| --- | --- |
| `search` with `query` | `search` with `query` |
| `max_results` | `max_results` |
| `include_domains`, `exclude_domains` | same names |
| `topic="news"` | `scope="news"` |
| `topic="finance"` | `scope="financial-reports"` for filings, else `scope="news"` |
| `days`, `time_range`, `start_date`, `end_date` | `from_date` (for example `now-7d`), `to_date` |
| `search_depth="basic"` or `"fast"` | `tier="base"` |
| `search_depth="advanced"` | `tier="pro"` |
| `include_answer=True` | a separate `answer` call, or let the app's model answer from the results |
| `include_raw_content=True` | default `content` |
| `extract(urls)` | `fetch` |

## Response fields
Tavily results have `title`, `url`, `content` (a snippet), `score`, `raw_content`. Map Tavily `content` to Seltz `snippets[].text` (request `fields={"content": True, "snippets": True}`), not to Seltz `content`, which is the whole page. No `title` or `score` in Seltz: derive the title from the first Markdown heading, keep the order.

## No Seltz equivalent
Tavily `crawl` and `map`. Stop and ask before removing these.
