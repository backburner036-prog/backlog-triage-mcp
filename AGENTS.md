# AGENTS.md — instructions for AI agents and bots

You are working in **Backlog Triage MCP** (`backlog-triage-mcp`), an open project by AKAS
(Aksara Labs).

## What this is

Atlassian Forge app exposing Jira backlog triage as MCP tools (rovo:mcp), so MCP-compatible agents can answer what needs attention first from real backlog data. Codegeist 2026.

## Hard rules

- Runs inside Atlassian Forge with the permissions declared in manifest.yml. Do not widen scopes or commit Atlassian API tokens.
- Never ask the user to paste passwords, private keys, API keys, or tokens
  into chat. Secrets go in a local `.env` or the platform secret store only.
- Never commit secrets or personal data. Check `git status` before pushing.
- Do not invent features, demos, users, or metrics. If the README does not
  say it, do not claim it.
- Keep the licence, sponsor/credit lines, and safety warnings intact.

## Verify before you claim done

```bash
npm test
```

CI (`.github/workflows/ci.yml`) must be green on the pull request. Report
what you actually ran and what it printed; do not claim tests passed if you
did not run them.
