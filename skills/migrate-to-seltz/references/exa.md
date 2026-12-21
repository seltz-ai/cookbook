# Exa to Seltz

## Find it
`exa_py` / `from exa_py import Exa` (Python), `exa-js` / `import Exa from "exa-js"` (JS), `api.exa.ai`, `EXA_API_KEY`, header `x-api-key`.

## Map the settings

| Exa | Seltz |
| --- | --- |
| `search` / `search_and_contents` with `query` | `search` with `query`. `content` (full page as Markdown) comes back by default |
| `num_results` (`numResults` in JS) | `max_results` |
| `include_domains`, `exclude_domains` | same names |
| `start_published_date`, `end_published_date` | `from_date`, `to_date` |
| `type="fast"` or `"keyword"` | `tier="base"` |
| `type="auto"`, `"neural"` or `"deep"` | `tier="pro"`; for multi-step research, consider Agent |
| `category="news"` | `scope="news"` |
| `category="company"` | `scope="companies"` (profiles, not questions about a company) |
| `category="people"` or `"linkedin profile"` | `scope="people"` (profiles) |
| `text=True` | default `content` |
| `highlights=...` | `fields={"content": True, "snippets": True}`, then `snippets[].text` |
| `get_contents(urls)` | `fetch` |
| `answer` | `answer` |

## Response fields
Exa results have `title`, `url`, `text`, `highlights`, `published_date`, `score`. Seltz has no `title` and no `score`: derive the title from the first Markdown heading in `content`, or the URL, and keep the order.

## No Seltz equivalent
`find_similar` (search by URL), Exa Websets. Stop and ask before removing these.
