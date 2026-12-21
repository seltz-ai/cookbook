# Linkup to Seltz

## Find it
`linkup-sdk` / `from linkup import LinkupClient` (Python), npm `linkup-sdk` / `import { LinkupClient } from "linkup-sdk"`, `api.linkup.so`, `LINKUP_API_KEY`, `Authorization: Bearer`.

## Map the settings (`client.search`, `/v1/search`)

| Linkup | Seltz |
| --- | --- |
| `query` (`q` in REST) | `query` |
| `depth="flash"`, `"fast"` or `"standard"` | `tier="base"` |
| `depth="deep"` | `tier="pro"`; if the query is a multi-step instruction ("find X, then read Y"), Agent |
| `output_type="searchResults"` | `search` |
| `output_type="sourcedAnswer"` | `answer` |
| `max_results` (default 10) | `max_results` |
| `from_date`, `to_date` | same names (YYYY-MM-DD) |
| `include_domains`, `exclude_domains` | same names |
| `max_tokens_per_snippet` | snippets, trimmed in code |

## Map the other products

| Linkup | Seltz |
| --- | --- |
| `fetch` (one URL) | `fetch` (up to 20 URLs) |
| `research` | Agent |

## Response fields
`searchResults` items have `name` (the title), `url`, `content` (a query-matched snippet), `publishedAt`. Map Linkup `content` to `snippets[].text` (request `fields={"content": True, "snippets": True}`), not to Seltz `content`, which is the whole page and much longer. Derive the title from the first Markdown heading.

## No Seltz equivalent
`output_type="structured"` with a schema, `include_images`, fetch with `render_js` or a schema, `tasks` batches, extract, rewind (search as of a past date). Stop and ask before removing these.
