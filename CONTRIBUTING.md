# Contributing to Backlog Triage MCP

Thanks for looking. This is a small open project by AKAS (Aksara Labs).

## Ground rules

- Read `README.md` first; it is the source of truth for what this project is.
- Runs inside Atlassian Forge with the permissions declared in manifest.yml. Do not widen scopes or commit Atlassian API tokens.
- Never commit secrets, tokens, keys, `.env` files, or personal data.
- Keep changes small and explain why in the pull request description.

## Before you open a pull request

Run the project check and make sure it passes:

```bash
npm test
```

CI runs the same smoke/test path on every pull request. A red CI means the
change is not ready to merge yet.
