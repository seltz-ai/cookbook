# Seltz Cookbook

Seltz's public library of agent skills. [Seltz](https://seltz.ai) is the web search API for AI agents: search, cited answers, research, page fetching and monitors, served from its own index.

Each skill is a folder with a `SKILL.md` that a coding agent (Claude Code, Codex, Cursor and others) reads and follows.

## Skills

| Skill | What it does |
|---|---|
| [`seltz-api`](skills/seltz-api/SKILL.md) | Adds Seltz to your app: picks the right endpoint and scope, sets up `SELTZ_API_KEY`, writes the smallest correct integration and makes one verified call. |
| [`seltz-eval`](skills/seltz-eval/SKILL.md) | Compares Seltz with the search provider you use today: a quick spot check or a blind, scored test on your own queries, then a report. |
| [`migrate-to-seltz`](skills/migrate-to-seltz/SKILL.md) | Switches a project's web search to Seltz from Exa, Tavily, Parallel, Perplexity, Firecrawl, Linkup, You.com, Brave or a model's built-in web search. |

## Use a skill

**Point your agent at it.** Paste this into any coding agent, with the skill you want:

```
Read https://raw.githubusercontent.com/seltz-ai/cookbook/main/skills/seltz-api/SKILL.md in full and follow it.
```

**Install it as a skill.**

- Claude Code plugin: run `/plugin marketplace add seltz-ai/cookbook`, then `/plugin install seltz-skills@seltz`.
- Any agent that supports the [skills CLI](https://skills.sh): `npx skills add seltz-ai/cookbook`.
- By hand: copy a folder from `skills/` into `~/.claude/skills/` (Claude Code) or your agent's skills folder.

Not sure which one you need? [seltz.ai/agents.md](https://seltz.ai/agents.md) asks one question and picks the right skill.

## You'll need

- A Seltz account and API key from the [Seltz Console](https://console.seltz.ai/api-keys). New accounts start with free credit.
- The docs, for anything a skill doesn't cover: [docs.seltz.ai](https://docs.seltz.ai) (agent index: [llms.txt](https://docs.seltz.ai/llms.txt)).

To give the agent you're talking to web search (rather than adding Seltz to an app), use the Seltz MCP server: [docs.seltz.ai/mcp-server](https://docs.seltz.ai/mcp-server).
