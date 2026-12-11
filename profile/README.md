# Agents Config

**One portable `.agents/` foundation for every AI coding assistant.**

Open-source specifications and CLI tools that unify how teams configure, share, and synchronize AI agent capabilities across editors and CLIs — built on emerging open standards like the **Model Context Protocol (MCP)**, **Agent Skills**, **Agent Plugins**, and **`AGENTS.md`**.

---

## The Vision

Modern software engineering is multi-agent. In the same repository, a team might use **Claude Code** or **OpenCode** in the terminal, **Cursor** or **VS Code** in the editor, **Zed** for fast edits, and **Windsurf** or **Antigravity** across different workflows.

Leading AI and developer-tool companies are steadily converging on open protocols and conventions — **MCP** for tool integrations, **Agent Skills** for reusable workflows, **Agent Plugins** for packaging, and **`AGENTS.md`** for repository instructions. Yet in practice, configuration remains fragmented across incompatible file paths, schemas, and variable syntaxes.

**Agents Config** exists to bridge that gap without inventing another proprietary lock-in:

```text
your-repo/
├── AGENTS.md                  # Shared repository instructions
└── .agents/
    ├── mcp.json               # Canonical MCP server definitions (@agents-config/mcp)
    ├── mcp-lock.json          # Deterministic, portable sync state
    ├── plugins/               # Standard Agent Plugins layout
    └── skills/                # Reusable cross-agent skills
```

Declare your agent setup **once** under `.agents/`, follow open community standards, and compile cleanly to every tool your team uses.

---

## Guiding Principles

- **Open Standards First** — Build on top of cross-vendor protocols and community specs (MCP, Agent Plugins, Agent Skills, `AGENTS.md`) instead of creating competing proprietary formats.
- **Single Source of Truth** — Keep one clean, schema-validated configuration in Git (project scope `.agents/` or user scope `~/.agents/`).
- **Non-Destructive by Design** — Update native tool configurations in place, preserving JSONC comments, unrelated keys, and manual user entries.
- **Secret Hygiene by Default** — Keep credentials out of version control using standardized environment variable placeholders and `.env` discipline.
- **Zero Lock-In** — Open schemas and transparent file layouts so any AI agent or editor can adopt native support at any time.

---

## Featured Project: `@agents-config/mcp`

[![npm version](https://img.shields.io/npm/v/@agents-config/mcp.svg)](https://www.npmjs.com/package/@agents-config/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/agents-config/mcp/blob/main/LICENSE)
[![Spec: CC0 1.0](https://img.shields.io/badge/Spec-CC0%201.0-emerald.svg)](https://github.com/agents-config/mcp/blob/main/spec/SPEC.md)

> **One `.agents/mcp.json` to rule them all.**

Our flagship tool — **[`agents-config/mcp`](https://github.com/agents-config/mcp)** (`agents-mcp`) — is a tool-agnostic specification and CLI compiler for managing **Model Context Protocol (MCP)** servers across **7 AI agents**:

**Claude Code** · **Cursor** · **VS Code** · **OpenCode** · **Windsurf** · **Zed** · **Antigravity** · (Codex coming soon...)

```text
                    ┌──────────────────────┐
                    │   .agents/mcp.json   │  ◄── Single Source of Truth (Git)
                    └──────────┬───────────┘
                               │
                  npx @agents-config/mcp sync
                               │
     ┌──────────────┬──────────┴──────────┬──────────────┐
     ▼              ▼                     ▼              ▼
 .mcp.json   .cursor/mcp.json     .vscode/mcp.json   opencode.json  (+ Zed, Windsurf, Antigravity)
```

### Highlights

- **Standards-Aligned:** Normatively based on **Agent Plugins MCP 1.0.0** (`stdio`, `streamable-http`, `sse`), automatically materializing `.agents/plugins/<name>/`.
- **Zero-Friction Migration (`import`):** Consolidates existing scattered MCP configs into `.agents/mcp.json` without deleting native files.
- **AST-Level Non-Destructive Sync (`sync`):** Translates paths, schemas, and env syntaxes (`${VAR}`, `${env:VAR}`, `{env:VAR}`) while preserving comments and unrelated settings.
- **Built-In Diagnostics (`doctor`):** Validates schemas, checks missing `.env` variables, verifies local runtimes, and detects configuration drift.
- **Portable Lockfile:** Deterministic `.agents/mcp-lock.json` designed for zero-diff team workflows across Linux, macOS, and Windows.

### Quick Start

```bash
# Consolidate existing MCP configs in your repository
npx @agents-config/mcp import

# Or start fresh and add a server
npx @agents-config/mcp init
npx @agents-config/mcp add modelcontextprotocol/server-github
npx @agents-config/mcp sync
```

→ Explore the **[Repository](https://github.com/agents-config/mcp)**, **[Formal Specification](https://github.com/agents-config/mcp/blob/main/spec/SPEC.md)**, and **[Agent Translation Matrix](https://github.com/agents-config/mcp/blob/main/spec/MATRIX.md)**.

---

## Ecosystem Roadmap

`@agents-config/mcp` is the first building block of a broader, modular toolchain centered around `.agents/`:

| Area | Scope | Status |
| :--- | :--- | :--- |
| **[`@agents-config/mcp`](https://github.com/agents-config/mcp)** | Canonical `.agents/mcp.json` specification, Agent Plugins layout, and multi-agent MCP compiler | **Available** |
| **Instructions & Rules** | Keeping `AGENTS.md` and tool-specific rule files aligned without copy-paste drift | **Exploring** |
| **Hooks, Prompts & Plugins** | Interoperable configuration and validation utilities as cross-vendor agent standards mature | **Exploring** |
| **Agent Skills** | Tooling to discover, install, validate, and synchronize portable `.agents/skills/` across assistants | **Exploring** |

Each tool in the organization is designed to stay **focused, composable, and optional** — adopt only what your workflow needs.

---

## For AI Agent & Editor Maintainers

Our goal is an interoperable ecosystem, not dependency on our CLIs. Specifications published under **Agents Config** are open and public-domain (CC0 1.0) so editors and coding agents can natively read `.agents/` conventions with minimal code.

If you maintain an AI coding assistant or want to help shape new adapters and standards, we would love to collaborate.

---

## Get Involved

- **Try the CLI:** `npx @agents-config/mcp --help` (requires Node.js 22+)
- **Contribute:** Open issues, suggest new agent adapters, or submit PRs in [`agents-config/mcp`](https://github.com/agents-config/mcp)
- **Follow the Ecosystem:** Star the repos and share ideas for upcoming `.agents/` tooling
