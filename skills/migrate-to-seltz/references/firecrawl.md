# Firecrawl to Seltz

## Find it
`firecrawl` or `firecrawl-py` / `from firecrawl import Firecrawl` (also `FirecrawlApp`, `AsyncFirecrawl`), npm `firecrawl` or `@mendable/firecrawl-js`, `api.firecrawl.dev` (`/v1/...` or `/v2/...`), `FIRECRAWL_API_KEY` (keys start `fc-`). Firecrawl can also run self-hosted or with no key.

`/v2/extract` was scheduled for removal on 2026-12-10. Projects that use it must move anyway.

## Map the settings (Search, `firecrawl.search`, `/v2/search`)

| Firecrawl | Seltz |
| --- | --- |
| `query` | `query` |
| `limit` | `max_results` |
| `sources=["web"]` | `scope="web"` (default) |
| `sources=["news"]` | `scope="news"` (a separate call if the app asks for web and news together) |
| `include_domains` / `exclude_domains` (`includeDomains` in REST) | same names |
| `tbs="qdr:d"`, `"qdr:w"`, `"qdr:m"`, `"qdr:y"` | `from_date`: `now-1d`, `now-7d`, `now-30d`, `now-365d` |
| `tbs="cdr:1,cd_min:MM/DD/YYYY,cd_max:MM/DD/YYYY"` | `from_date`, `to_date` (YYYY-MM-DD) |
| `highlights` (on by default) | `fields={"content": True, "snippets": True}` |
| `scrape_options={"formats": ["markdown"]}` | nothing to add: Seltz `content` is already the full page as Markdown |

## Map the other products

| Firecrawl | Seltz |
| --- | --- |
| `scrape(url, formats=["markdown"])` | `fetch` |
| `batch_scrape` | `fetch`, 20 URLs per call |
| `agent` (and the removed `extract`) | Agent (`POST /v1/agent/runs`) |

## Response fields
Search returns `web`, `news` and `images` lists. `web` items have `url`, `title`, `description`, `markdown` (when scraped); `news` items have `title`, `url`, `snippet`, `date` (relative text). Map `description` and `snippet` to `snippets[].text`, `markdown` to `content`, `date` to `published_date`.

## No Seltz equivalent
`crawl` (a whole site), `map` (a site's URLs), scrape formats other than Markdown (`html`, `rawHtml`, `screenshot`, `links`, `json`, `images`), `actions`, Interact / browser sessions, `parse` (file upload), page-change monitors, image search, `location` and `country`. Stop and ask before removing these.
