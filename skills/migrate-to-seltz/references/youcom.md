# You.com to Seltz

## Find it
`youdotcom` / `from youdotcom import You` (Python), `ydc-index.io`, `api.ydc-index.io`, `api.you.com/v1`, `YDC_API_KEY` or `YOU_API_KEY_AUTH`, header `X-API-Key`, LangChain `langchain_youdotcom` or `YouSearchTool`, `YouSearchAPIWrapper`, `YouRetriever`, LlamaIndex `llama_index.retrievers.you`. There's no current JS SDK; JS code calls the REST API with `fetch`.

## Map the settings (`you.search`, `POST https://ydc-index.io/v1/search`)

| You.com | Seltz |
| --- | --- |
| `query` | `query` |
| `count` | `max_results` |
| `freshness`: `day`, `week`, `month`, `year` | `from_date`: `now-1d`, `now-7d`, `now-30d`, `now-365d` |
| `freshness="YYYY-MM-DDtoYYYY-MM-DD"` | `from_date`, `to_date` |
| `include_domains`, `exclude_domains` | same names |
| `extraction_mode="highlights"` | `fields={"content": True, "snippets": True}` |
| `extraction_mode="full_page"` (Markdown) | default `content` |
| `knowledge` people or companies | `scope="people"` or `"companies"` (structured fields in `properties`) |

News results come mixed into You.com's web results; with Seltz, use a separate `scope="news"` search when the app wants news.

## Map the other products

| You.com | Seltz |
| --- | --- |
| Answer API | `answer` |
| Research and Finance Research | Agent |
| Extract / Contents API | `fetch` (20 URLs per call) |

## Response fields
`results.web[]` items have `title`, `url`, `description`, `snippets[]` (strings), `page_age`, `contents` (`highlights`, `markdown`). Map `snippets` and `highlights` to Seltz `snippets[].text` (objects, not strings), `contents.markdown` to `content`, `page_age` to `published_date`. Derive the title from the first Markdown heading.

## No Seltz equivalent
`offset` (paging), `country`, `language`, `safesearch`, `boost_domains`, HTML output, thumbnails and favicons, the Images API, Enrich. Stop and ask before removing these.
