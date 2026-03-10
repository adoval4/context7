# Context7 Skill for Claude Code

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) that gives your agent access to up-to-date library and framework documentation via the [Context7](https://context7.com) API.

## What It Does

- Retrieves current, version-specific API documentation for any library
- Searches libraries by name and fetches relevant documentation snippets
- Helps agents avoid hallucinated APIs and outdated information
- Works with or without an API key (authenticated access has higher rate limits)

## Installation

Using [skills CLI](https://skills.sh):

```bash
npx skills install adoval4/context7
```

Or manually: copy `SKILL.md` into your project's `.claude/skills/context7/` directory.

## Configuration (Optional)

Set a Context7 API key for higher rate limits:

```bash
# In your .env or environment
CONTEXT7_API_KEY=ctx7sk_your_api_key_here
```

Get a free API key at: https://context7.com/dashboard

The skill works without an API key -- unauthenticated requests have lower rate limits.

## How It Works

The skill teaches Claude Code to use the Context7 API in two steps:

1. **Search** for a library by name to get its ID
2. **Fetch** documentation context using the library ID and a query

Example flow:
```bash
# Find the library
curl "https://context7.com/api/v2/libs/search?libraryName=react&query=hooks"

# Get docs
curl "https://context7.com/api/v2/context?libraryId=/facebook/react&query=useEffect&type=txt"
```

## Resources

- [Context7 API Docs](https://context7.com/docs/api-guide)
- [Context7 Dashboard](https://context7.com/dashboard)
- [Context7 GitHub](https://github.com/upstash/context7)
- [Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/skills)
