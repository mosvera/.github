# Contributing To Mosvera

Thanks for helping improve Mosvera.

## Before You Start

- For anything beyond a typo, open an issue first.
- Keep changes focused and repo-appropriate.
- Do not include secrets, local paths, private notes, generated media, or
  provider credentials in public commits.
- Use the existing verification commands in the repository you are editing.

## Commits

Mosvera uses the Developer Certificate of Origin. Sign commits with:

```sh
git commit -s -m "Describe the change"
```

## Where Work Belongs

- Specification, schemas, compliance, glossary, and MEPs belong in
  `mosvera/spec`.
- Runtime implementation work belongs in `mosvera/runtime` or
  `mosvera/python`.
- Agent-facing MCP tools belong in `mosvera/mcp`.
- Provider payload compilers belong in `mosvera/providers`.
- Public pack gallery content belongs in `mosvera/examples`.
- Website, schema hosting, and AI-agent discovery surfaces belong in
  `mosvera/mosvera.io`.

## Security

Do not report vulnerabilities in public issues. See `SECURITY.md`.

