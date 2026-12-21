---
name: migrate-to-seltz
description: "Switch a project's web search from Exa, Tavily, Parallel, Perplexity, Firecrawl, Linkup, You.com, Brave or a model's built-in web search to Seltz completely, keeping the app's behavior: SDK and REST calls, request settings, response handling, model tools, dependencies, environment variables, tests and docs. Use when replacing one of these providers, finishing a half-done switch, or checking for leftover provider code. To add Seltz without removing anything, use seltz-api; to compare first, use seltz-eval."
metadata:
  author: seltz
---

# Switch to Seltz

Replace the old provider end to end. A successful Seltz response is the midpoint, not the finish: the request, every consumer of the response, dependencies, configuration and tests all move over.

## Rules

1. **Keep the app's behavior** unless the user approves a change. Never silently drop a filter, a content field, a date window or an answer the app shows.
2. **Run both side by side before switching the default.** The old provider stays until Seltz passes on the app's real queries.
3. **Never print, log or commit a key,** and never ask the user to paste one into the chat. Check only whether a key is present.
4. **Don't touch provider accounts or hosted secrets** unless the user asks. Remove the old provider's references from code and checked-in templates only.
5. **Stop before a destructive edit** when the old provider does something Seltz has no equivalent for (for example crawling a whole site, browser actions or parsing private files). Name the gap and the smallest decision needed, and keep migrating the other calls.
6. **Don't commit or push** unless the user asks. Leave unrelated work alone.
7. **Always set `scope` on Seltz Search,** and start on `tier: "base"` unless the old setting was a deep or advanced tier.

## Onboarding

Follow this section when a Seltz setup prompt or the seltz-api skill sends you here.

How to talk to the user:
- Work quietly. Don't announce what you're about to do (no "I'll read…", "I'll check…", "I'll use the … skill"), and don't explain commands, files or your reasoning. Every message I see is either one of the quoted messages below, word for word with <placeholders> filled in, or a question you need answered. These rules override any habit of sending a short note before running commands.
- Your last message is the final message the steps quote, word for word, and nothing else: no summary, table, headings or extra links before or after it, even if your app usually formats a final answer differently.
- Anywhere else, write at most two short lines. Name things ("the Seltz server", "your project") instead of writing "it", say what an action will do, and avoid jargon such as OAuth, header or config unless I need the word to act.
- Ask one question at a time. If you have a question UI, put the question only there, word for word, and send nothing else until I answer: no text copy of it before or after, and no follow-up message. Without a question UI, write the question as text. Then stop and wait for my answer: don't keep working and don't assume the answer. If I answer with just "yes" or "ok", take the first option.
- Never ask me to paste an API key into this chat, and never print a key back to me.

1. **Inventory first.** Find every use of the old provider (see "Find the old provider"). Then tell the user, in one message:
   "<provider> is used in <n> places: <short list>. Plan: replace each with Seltz, run both side by side on your queries, then remove <provider>. Go ahead?"
2. **Check the Seltz key** without printing it, before you edit anything. If it's missing, send exactly this message, then stop and wait for the reply. Never finish the switch without a live Seltz test because the Seltz key is missing:
   "Seltz needs an API key:
   1. Sign in at https://console.seltz.ai. Your key is in the API tab on the console home page, or at https://console.seltz.ai/api-keys.
   2. Add SELTZ_API_KEY=<your key> to <file>.
   3. Reply done."
3. **Migrate each call** with the tables below, keeping the old call behind the same interface until step 4 passes.
4. **Side by side:** run 5 of the app's real queries through both. If the app has fewer than 5, add similar ones to make 5; don't ask. Show the top results next to each other and any query where Seltz returned nothing. If the old provider's key (or the model provider's key, for built-in search) isn't available, don't ask for it: run Seltz alone and note it in the Test line of step 7.
5. **Switch and clean up:** make Seltz the default, then remove the old SDK, env vars, config, mocks and docs.
6. **Re-scan.** No calls to the old provider may remain, except ones the user chose to keep.
7. **Send exactly this as your final message,** with nothing before or after it and no rewording, even when some checks couldn't run (say which in the Test line):
   "<project> now uses Seltz instead of <provider>.
   Changed: <files>
   Test: <one-line result> (<source URL>)
   Kept: <anything not migrated, and why, or none>
   Next: <one suggestion>"
   <project> is the project folder's name. <provider> is the old provider's name; for more than one, join them with "and" (for example "Exa and Tavily").
8. **If Seltz caused a problem,** ask in a separate message: "One issue came up during the switch: <one-line description>. Would you like me to send the Seltz team feedback?" Use the Seltz feedback tool if it's in your tool list, and show the note before sending it.

## Find the old provider

Search the project, skipping dependency folders and build output (`node_modules`, virtual environments, `dist`, `build`, `.next`, `.git`). Check manifests and lockfiles separately for dependencies.

```bash
grep -rniE "exa_py|exa-js|api\.exa\.ai|EXA_API_KEY|tavily|TAVILY_API_KEY|parallel-web|api\.parallel\.ai|PARALLEL_API_KEY|perplexity|api\.perplexity\.ai|PERPLEXITY_API_KEY|sonar|firecrawl|FIRECRAWL_API_KEY|linkup|LINKUP_API_KEY|youdotcom|ydc-index|YDC_API_KEY|api\.you\.com|api\.search\.brave\.com|X-Subscription-Token|BRAVE_(SEARCH_)?API_KEY|web_search_preview|\"web_search\"|web_search_20|search-preview|search-api|GoogleSearch\(|google_search|googleSearch" . \
  --exclude-dir={node_modules,.venv,venv,dist,build,.next,.git}
```

For each hit, note the file and line, what the call sends, which response fields the app uses, and where those fields go (UI, model context, storage, tests).

## Load the right reference

Read the page for each provider you found, in full, before editing. They map every setting and response field, and list what has no Seltz equivalent.

| Found | Read |
| --- | --- |
| Exa | https://raw.githubusercontent.com/seltz-ai/cookbook/main/skills/migrate-to-seltz/references/exa.md |
| Tavily | https://raw.githubusercontent.com/seltz-ai/cookbook/main/skills/migrate-to-seltz/references/tavily.md |
| Parallel | https://raw.githubusercontent.com/seltz-ai/cookbook/main/skills/migrate-to-seltz/references/parallel.md |
| Perplexity (Search API or Sonar) | https://raw.githubusercontent.com/seltz-ai/cookbook/main/skills/migrate-to-seltz/references/perplexity.md |
| Firecrawl | https://raw.githubusercontent.com/seltz-ai/cookbook/main/skills/migrate-to-seltz/references/firecrawl.md |
| Linkup | https://raw.githubusercontent.com/seltz-ai/cookbook/main/skills/migrate-to-seltz/references/linkup.md |
| You.com | https://raw.githubusercontent.com/seltz-ai/cookbook/main/skills/migrate-to-seltz/references/youcom.md |
| Brave Search API | https://raw.githubusercontent.com/seltz-ai/cookbook/main/skills/migrate-to-seltz/references/brave.md |
| A model's built-in web search (OpenAI, Claude, Gemini) | https://raw.githubusercontent.com/seltz-ai/cookbook/main/skills/migrate-to-seltz/references/built-in-search.md |

A provider not listed here: read its current docs and Seltz's (https://docs.seltz.ai/llms.txt), and map each setting the same way. Never guess a parameter.

### Seltz results, in short

Seltz returns `documents`, each with `url`, `content` (the full page as Markdown), `published_date` (where known) and `properties` (a `person` or `company` object for those scopes). With `fields={"content": True, "snippets": True}`, each also has `snippets`, a list of objects with `text`: the passages that best match the query (web, news and wikipedia scopes only). Asking for snippets alone drops `content`. There's no title and no relevance score: keep the order, and when the app shows a title, use the first Markdown heading in `content`, or the URL. Most other providers' "content", "snippet" or "excerpt" fields are short passages: map them to `snippets[].text`, not to Seltz `content`, which is much longer.

## Code

```python
from seltz import Seltz

client = Seltz()  # reads SELTZ_API_KEY
response = client.search("query", scope="web", tier="base", max_results=10)
for document in response.documents:
    document.url, document.content, document.published_date
```

```typescript
import { Seltz } from "seltz";

const client = new Seltz(); // reads SELTZ_API_KEY
const result = await client.search({ query: "query", scope: "web", tier: "base", maxResults: 10 });
```

Install: `pip install seltz` or `npm install seltz`. Docs: https://docs.seltz.ai/search/guides/basic-search.md

## Errors

Branch on `error.code`: `UNAUTHENTICATED` (check the key), `INSUFFICIENT_CREDITS` (add a payment method at https://console.seltz.ai), `RATE_LIMITED` and 5xx (retry with backoff), `INVALID_REQUEST` (fix the request; a date filter on `people` or `companies` is refused). Full list: https://docs.seltz.ai/api-reference/errors.md

## Reference

- Docs index: https://docs.seltz.ai/llms.txt
- Pricing: https://docs.seltz.ai/pricing
