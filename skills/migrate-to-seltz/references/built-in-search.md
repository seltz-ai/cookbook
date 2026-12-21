# A model's built-in web search to Seltz

Some apps don't call a search API: they switch on the model provider's own web search. Replacing it means giving the model a Seltz search tool to call instead.

## Find it

| Provider | Look for |
| --- | --- |
| OpenAI | Responses API tools `{"type": "web_search"}`, `web_search_2025_08_26`, `web_search_preview`; Chat Completions models `gpt-5-search-api` or `*-search-preview` with `web_search_options`; Agents SDK `WebSearchTool`; Vercel AI SDK `openai.tools.webSearch(`; `url_citation` |
| Anthropic | tools `web_search_20250305`, `web_search_20260209`, `web_search_20260318` (name `web_search`); `anthropic.tools.webSearch_`; `web_search_tool_result`, `web_search_result_location` |
| Gemini | `types.Tool(google_search=types.GoogleSearch())`, `{"googleSearch": {}}`, `{"google_search": {}}`, `{"type": "google_search"}`, `google_search_retrieval`; `groundingMetadata`; `google.tools.googleSearch(` |

## Replace it
1. Remove the built-in tool (or switch the search model to the regular model).
2. Add a function tool named `seltz_search` with `query` (string, required) and `max_results` (integer, default 5). Follow the guide for the app's provider:
   - Anthropic: https://docs.seltz.ai/integrations/anthropic-tool-calling.md
   - OpenAI: https://docs.seltz.ai/integrations/openai-tool-calling.md (Chat Completions; for the Responses API, use a `{"type": "function", ...}` tool and send back `function_call_output` items)
   - Gemini: a function declaration, answered with a function response
3. In the handler, call Seltz Search and return the results. Keep fixed settings in the handler, not in the model's schema: allowed or blocked domains become `include_domains` / `exclude_domains`; a time range becomes `from_date` / `to_date`; a context size becomes `max_results` and `fields={"content": {"max_characters_per_result": N}}`.
4. Loop while the model keeps calling the tool. The docs' guides show a single round; real apps need the loop.
5. Citations change:
   - Anthropic: return each result as a `search_result` block (`source` = URL, `title` = first Markdown heading or hostname, `content` = text) so Claude keeps citing natively.
   - OpenAI and Gemini: there are no more `url_citation` annotations or `groundingMetadata`. Tell the model to cite the URLs it used, and update any code that reads those fields.
   - Gemini's Search Suggestions display requirement goes away.

## No Seltz equivalent
`user_location`, image search, Gemini Search Suggestions. Tell the user what's dropped.
