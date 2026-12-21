# Parallel to Seltz

## Find it
`parallel-web` / `from parallel import Parallel` (Python and JS), `api.parallel.ai`, `PARALLEL_API_KEY`, MCP `mcp.parallel.ai` or `search.parallel.ai`.

## Map the settings

| Parallel | Seltz |
| --- | --- |
| `search` with `objective` and `search_queries` | one `search` per keyword query, or one search with the clearest query |
| `mode="turbo"` or `"fast"` | `tier="base"` |
| `mode="basic"` or `"advanced"` | `tier="pro"` |
| `advanced_settings.max_results` | `max_results` |
| `advanced_settings.source_policy.include_domains`, `exclude_domains` | `include_domains`, `exclude_domains` |
| `advanced_settings.source_policy.after_date` | `from_date` |
| Extract | `fetch` |
| Responses | `answer` |
| Task | `answer` for one cited answer, Agent for multi-step research |
| Monitor | `monitor.create` with the same queries |

## Response fields
Parallel results have `title`, `url`, `publish_date`, `excerpts`. Map `excerpts` to `snippets[].text` (request `fields={"content": True, "snippets": True}`). Derive the title from the first Markdown heading.

## No Seltz equivalent
Decisions, FindAll, Task output schemas with enrichment fields. Stop and ask before removing these.
