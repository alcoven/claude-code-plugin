# Alcoven Plugin for Claude Code

Open your team's Alcoven project directly inside Claude Code. This plugin wires up Alcoven's remote HTTP MCP server (`https://app.alcoven.co/mcp`) with OAuth sign-in and adds the `project-memory` workflow skill so Claude checks settled decisions and writes outcomes back under your name.

## What is included

- **`.mcp.json`**: configures the remote HTTP MCP server `alcoven` at `https://app.alcoven.co/mcp` (OAuth 2.0 with PKCE; one sign-in covers every Alcoven project you belong to).
- **`skills/project-memory/SKILL.md`**: guides Claude Code to open the project, check `what_changed` and decisions on record, respect `who_sees` folder permissions, and confirm edits before changing existing documents.

## Prerequisites

- Claude Code CLI installed.
- A free Alcoven account at [app.alcoven.co/signup](https://app.alcoven.co/signup) and at least one project (or scaffold a local plain-file folder first with `npx @alcoven/init`).

## Install

### Test locally from a checkout

```sh
claude --plugin-dir ./path/to/claude-code-plugin
```

### Install from the Alcoven GitHub marketplace (once published)

```text
/plugin marketplace add alcoven/claude-code-plugin
/plugin install alcoven@alcoven
```

### Alternative: add the MCP server directly

If you only want the MCP server without the bundled skill:

```sh
claude mcp add --scope user --transport http alcoven https://app.alcoven.co/mcp
```

## First run

1. Start Claude Code and run `/mcp` to authenticate with Alcoven in your browser (sign in once and approve access).
2. Ask Claude:
   - `"Open my Alcoven project and tell me what changed since I last looked."`
   - `"Check this proposal against the decisions on record in my project."`
   - `"Save this settled decision to the project and update the open task."`

Every write is attributed to your account and marked as coming from Claude, so colleagues on Claude web, Codex, Cursor, or ChatGPT Business see the update immediately.

## Permissions and privacy

- Alcoven enforces your existing account and folder permissions (`ACCESS.md`) on every read and write.
- Existing documents, folder access rules, invitations, and linked repository sends require your explicit confirmation (`confirm`) before applying.
- Privacy policy: [alcoven.co/privacy](https://alcoven.co/privacy)
- Setup docs: [alcoven.co/connect](https://alcoven.co/connect)
- Support: [info@alcoven.co](mailto:info@alcoven.co)

## License

MIT. Copyright (c) 2026 Deep Node Studios Yazılım ve Teknoloji Limited Şirketi (Alcoven).
