# MCP Registry

All MCP servers configured across AI tools on this machine.
Last updated: 2026-06-23

---

## Claude Code (`~/.claude/.mcp.json`)

| Server | Command | Purpose |
|--------|---------|---------|
| **dart-mcp-server** | `dartaotruntime dart_mcp_server_aot.dart.snapshot` | Dart/Flutter SDK integration — analyze, complete, format Dart code |
| **codebase-memory-mcp** | `~/.local/bin/codebase-memory-mcp` | Knowledge graph of the codebase — search, trace call chains, architecture queries |
| **gitnexus** | `npx -y gitnexus@latest mcp` | Git/GitHub structured ops: impact analysis, PR creation, blame, diff |
| **browser-tools** | `npx @agentdeskai/browser-tools-mcp@1.1.0` | Browser automation — screenshot, click, fill forms, inspect console/network |
| **supabase** | `npx -y @supabase/mcp-server-supabase@latest` | Supabase DB: query tables, run migrations, manage projects |
| **mcp-server-git** | `uvx mcp-server-git` | Low-level git ops: log, diff, commit, branch, status in any repo |
| **github** | `npx -y @modelcontextprotocol/server-github` | GitHub REST API: issues, PRs, repos, search, file contents |
| **desktop-commander** | `npx -y @wonderwhy-er/desktop-commander` | macOS system control: run commands, open apps, manage processes, read/write files |

---

## Claude Desktop (`~/Library/Application Support/Claude/claude_desktop_config.json`)

| Server | Command | Purpose |
|--------|---------|---------|
| **gitnexus** | `npx -y gitnexus@latest mcp` | Git/GitHub nexus |
| **document-lister** | `node ~/Documents/Cline/MCP/document-lister/build/index.js` | List local documents |
| **browser-tools** | `npx @agentdeskai/browser-tools-mcp@1.1.0` | Browser automation |
| **supabase** | `npx -y @supabase/mcp-server-supabase@latest` | Supabase DB management |
| **dart** | `dart mcp-server --force-roots-fallback` | Dart SDK integration |
| **foundry** | `node ~/mcp-servers/foundry-mcp-server/dist/index.js` | EVM/Foundry smart contract tooling |
| **codebase-memory-mcp** | `~/.local/bin/codebase-memory-mcp` | Codebase knowledge graph |

---

## Cursor (`~/.cursor/mcp.json`)

| Server | Command | Purpose |
|--------|---------|---------|
| **gitnexus** | `npx -y gitnexus@latest mcp` | Git/GitHub nexus |
| **document-lister** | `node ~/Documents/Cline/MCP/document-lister/build/index.js` | List local documents |
| **browser-tools** | `npx @agentdeskai/browser-tools-mcp@1.1.0` | Browser automation |
| **supabase** | `npx -y @supabase/mcp-server-supabase@latest` | Supabase DB management |
| **foundry** | `node ~/mcp-servers/foundry-mcp-server/dist/index.js` | EVM/Foundry smart contract tooling |
| **dart** | `dart mcp-server --experimental-mcp-server --force-roots-fallback` | Dart SDK integration |
| **codebase-memory-mcp** | `~/.local/bin/codebase-memory-mcp` | Codebase knowledge graph |

---

## Codex (`~/.codex/config.toml`)

| Server | Command | Purpose |
|--------|---------|---------|
| **gitnexus** | `npx -y gitnexus@latest mcp` | Git/GitHub nexus |
| **browser-tools** | `npx @agentdeskai/browser-tools-mcp@1.1.0` | Browser automation |
| **supabase** | `npx -y @supabase/mcp-server-supabase@latest` | Supabase DB management |
| **dart** | `dart mcp-server --force-roots-fallback` | Dart SDK integration |
| **foundry** | `node ~/mcp-servers/foundry-mcp-server/dist/index.js` | EVM/Foundry smart contract tooling |
| **node_repl** | Codex internal binary | In-app Node.js REPL for code execution |
| **codebase-memory-mcp** | `~/.local/bin/codebase-memory-mcp` | Codebase knowledge graph |

---

## Grok (`~/.grok/config.toml`)

No MCP servers configured (Grok uses its own built-in tools).

---

## Hermes (`~/.hermes/config.yaml`)

No external MCP servers configured (Hermes uses native toolsets + skills).

---

## Custom / Local Servers (`~/mcp-servers/`)

| Server | Path | Purpose |
|--------|------|---------|
| **foundry-mcp-server** | `~/mcp-servers/foundry-mcp-server/dist/index.js` | EVM smart contract dev: compile, test, deploy via Foundry |

---

## Paths Reference

| Tool | MCP Config Location |
|------|---------------------|
| Claude Code | `~/.claude/.mcp.json` |
| Claude Desktop | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Cursor | `~/.cursor/mcp.json` |
| Codex | `~/.codex/config.toml` → `[mcp_servers.*]` sections |
| Grok | `~/.grok/config.toml` (none configured) |
| Hermes | `~/.hermes/config.yaml` → `mcp.servers` (none configured) |

---

## Useful MCPs — Quick Reference

| Category | Server | Install |
|----------|--------|---------|
| **Code** | codebase-memory-mcp | `pip install codebase-memory-mcp` |
| **Code** | mcp-server-git | `uvx mcp-server-git` |
| **Code** | gitnexus | `npx -y gitnexus@latest mcp` |
| **Code** | dart-mcp-server | bundled with Flutter SDK |
| **GitHub** | @modelcontextprotocol/server-github | `npx -y @modelcontextprotocol/server-github` |
| **Browser** | browser-tools | `npx @agentdeskai/browser-tools-mcp@1.1.0` |
| **System** | desktop-commander | `npx -y @wonderwhy-er/desktop-commander` |
| **Database** | supabase | `npx -y @supabase/mcp-server-supabase@latest` |
| **Database** | foundry-mcp-server | local build at `~/mcp-servers/foundry-mcp-server` |
