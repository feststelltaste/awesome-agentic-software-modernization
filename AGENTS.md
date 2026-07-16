# AGENTS.md

Guidance for AI coding agents working in this repository — an awesome list about agentic software modernization. The only content file is `README.md`.

## Adding an entry

- Format: `- [Author(s): Title (Month Year)](url) - One-paragraph description.`
  - For tools, use the tool name instead of authors: `- [ToolName (Month Year)](url) - ...`
  - Optional trailing links in parentheses, e.g. `([slides](url))`.
  - Mark non-English resources with a flag emoji, e.g. 🇩🇪.
- Sort entries alphabetically within each category — by first author's surname, or by tool name.
- Pick the category based on the descriptions in the "Categories" section of the README.
- Descriptions should ideally have a personal recommender touch (why it's worth reading/watching), not just an LLM-generated summary.

## Checking links

After editing the README, validate links with:

```bash
python3 check_links.py
```

Requires `requests`. Exits non-zero if any link is broken.

## Commits

Keep commit messages short and informal, matching the existing style, e.g. `add John Doe's talk about using agents for SQL migrations`.
