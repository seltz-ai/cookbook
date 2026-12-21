# Perplexity to Seltz

## Find it
`perplexityai` / `from perplexity import Perplexity` (Python), `@perplexity-ai/perplexity_ai` (JS), `pplx-srch-sdk`, `api.perplexity.ai`, `PERPLEXITY_API_KEY`, `Authorization: Bearer`. Sonar code often uses the OpenAI SDK with `base_url="https://api.perplexity.ai"` and `model="sonar"`, `"sonar-pro"`, `"sonar-reasoning-pro"` or `"sonar-deep-research"`.

Sonar chat completions were retired on 2026-09-27; Perplexity now routes them to its Agent API, and async Sonar no longer works. Projects still calling Sonar are a good moment to switch.

## Map the settings (Search API, `client.search.create`, `POST /search`)

| Perplexity | Seltz |
| --- | --- |
| `query` (string) | `query` |
| `query` (list of up to 5) | one Seltz call per query (Perplexity bills the list as one request) |
| `max_results` | `max_results` |
| `search_type="fast"` | `tier="base"` |
| `search_type="web"` (default) | `tier="pro"`, or `base` after checking quality |
| `search_type="people"` | `scope="people"` |
| `search_recency_filter`: `day`, `week`, `month`, `year` | `from_date`: `now-1d`, `now-7d`, `now-30d`, `now-365d` |
| `search_after_date_filter`, `search_before_date_filter` (MM/DD/YYYY) | `from_date`, `to_date` (convert to YYYY-MM-DD) |
| `search_domain_filter` (one list, `-` prefix means exclude) | split into `include_domains` and `exclude_domains` |
| `max_tokens_per_page` | `fields={"content": {"max_characters_per_result": N}}`, or snippets |

## Map the other products

| Perplexity | Seltz |
| --- | --- |
| Sonar / Agent API `effort="fast"` or `"low"` (one cited answer) | `answer` |
| `sonar-deep-research` / Agent `effort="high"` or above | Agent (`POST /v1/agent/runs`) |
| `search_mode="sec"` | `scope="financial-reports"` |
| Context API (up to 50 URLs) | `fetch`, in batches of 20 |
| Monitor API search monitors | `monitor.create` |

## Response fields
Search results have `title`, `url`, `snippet`, `date`, `last_updated`. Map `snippet` to `snippets[].text` and `date` to `published_date`. Sonar answers put sources in `citations` and `search_results`; with Seltz Answer, read its citations instead.

## No Seltz equivalent
`country`, `search_language_filter`, `last_updated_*` filters, `snapshot_as_of`, `search_mode="academic"`, page-change monitors, and the Agent API's model gateway features (choosing models, sandbox, custom tools). Stop and ask before removing these.
