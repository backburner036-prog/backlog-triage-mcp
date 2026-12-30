# Backlog Triage MCP — FAQ

## What is this?

Atlassian Forge app exposing Jira backlog triage as MCP tools (rovo:mcp), so MCP-compatible agents can answer what needs attention first from real backlog data. Codegeist 2026.

## Who made it?

AKAS (Aksara Labs). See the README for the full story and credits.

## How do I check it works?

Run the project check from the repository root:

```bash
npm test
```

CI runs the same path on every pull request.

## Is it safe to use with real money / real data?

Runs inside Atlassian Forge with the permissions declared in manifest.yml. Do not widen scopes or commit Atlassian API tokens.

## Can I copy or modify it?

Check the `LICENSE` file in this repository; it states the terms. Keep the
copyright and licence notices when you reuse the code.

## Where do I report a bug or ask for a feature?

Open a GitHub issue using the templates in `.github/ISSUE_TEMPLATE/`.
Never paste secrets or personal data into an issue.
