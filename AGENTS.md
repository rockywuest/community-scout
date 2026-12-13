# AGENTS.md

Instructions for AI coding agents and contributors. Details: `README.md`, `SKILL.md`.

## Purpose

Community Scout is a Bash skill that collects raw posts from Reddit, Hacker News, GitHub Trending and
X/Twitter (via Grok API) so an AI agent can filter and summarize what matters.

## Layout

- `community-scout.sh` — the scanner; sources and keywords are configured in the script header
- `SKILL.md` — skill definition for agents
- `README.md` — usage and scheduling

## Run and check

```bash
bash -n community-scout.sh    # syntax check
./community-scout.sh          # real run (needs network; X/Twitter needs a Grok API key)
```

There is no CI workflow in this repository.

## Rules

- Keep the script dependency-light (Bash + common CLI tools).
- Keep output plain Markdown that any LLM can parse.
- Document configuration changes in `README.md` and `SKILL.md`.

## Pull requests

- Work on a feature branch, open a pull request against `master`.

## Never

- Commit API keys (e.g. Grok/xAI key) or personal data.
