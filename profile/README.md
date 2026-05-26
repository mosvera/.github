# Mosvera

Mosvera is open aesthetic infrastructure for AI-native tools.

It gives teams a shared way to describe, exchange, resolve, and compile
aesthetic direction without depending on a hosted Mosvera runtime.

## Public Surfaces

- [mosvera.io](https://mosvera.io/) - website, schema host, pack gallery, and AI-agent install router.
- [spec](https://github.com/mosvera/spec) - schemas, compliance vectors, MEPs, glossary, and guides.
- [runtime](https://github.com/mosvera/runtime) - TypeScript/JavaScript runtime.
- [python](https://github.com/mosvera/python) - Python peer runtime.
- [mcp](https://github.com/mosvera/mcp) - local MCP server for Claude Desktop, Claude Code, Codex, and other MCP hosts.
- [providers](https://github.com/mosvera/providers) - deterministic provider payload compilers.
- [examples](https://github.com/mosvera/examples) - public aesthetic packs, gallery metadata, and thumbnail assets.

## Install

```sh
npm install @mosvera/runtime
pip install mosvera
codex mcp add mosvera -- npx -y @mosvera/mcp@latest
claude mcp add mosvera -- npx -y @mosvera/mcp@latest
```

Claude Desktop users should start with the latest `.mcpb` bundle from
[`mosvera/mcp` releases](https://github.com/mosvera/mcp/releases/latest).

## Trust And Safety

Mosvera runs locally in user-owned tools and registries. The MCP server can
compile provider payloads, but it does not call provider APIs. Aesthetic packs
carry registry documents only, not secrets or provider credentials.

Security contact and disclosure policy: [mosvera.io/security](https://mosvera.io/security).
