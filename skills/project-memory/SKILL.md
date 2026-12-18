---
name: project-memory
description: Work from a shared Alcoven project over MCP or local project memory files. Use when opening a project, checking decisions on record, reviewing what changed since your last visit, or writing settled outcomes and task updates back under the asking person's name.
---

# Alcoven Project Memory Workflow

Use this workflow when working inside an Alcoven project (opened through the `alcoven` MCP server at `https://app.alcoven.co/mcp`) or a local plain-file project scaffolded with `npx @alcoven/init`.

## 1. Open before acting

- **Over MCP:** call `open_project` first to read the project's overview, folder structure, and open tasks waiting on the person. Call `what_changed` to see what colleagues or agents updated since the last visit.
- **Locally:** read `overview.md`, `AGENTS.md`, `decisions/README.md`, and `tasks/README.md`.
- **Check settled decisions:** use `search`, `grep`, and `read` (or local decision files) before proposing architectural, scope, or copy changes. When new information conflicts with a decision on record, stop that step, cite the section address or file path, and ask the owner before changing direction.

## 2. Cite exact sources

- Reference documents and passages by their Alcoven section address (or local file path and line range) and check `history` when ownership or prior reasoning matters.
- Check `who_sees` before copying content from one folder into another so restricted files never move into wider folders without explicit approval.

## 3. Write back clearly and confirm edits

- Add new records with `add_document`, `add_file`, `add_note`, or `task` under the asking person's account.
- Before modifying existing documents (`edit_document`), changing folder access (`set_access`), inviting people (`invite`), moving or renaming projects (`move_project`, `rename_project`), or sending code changes (`send_change`), show the exact proposed change and its reason, then call `confirm` only after the person says yes.
- Close finished tasks by changing their status to `done` rather than deleting them so the team keeps an accurate record of what happened.

## 4. Keep specialist skills in the project

- When a task calls for specialist judgment (product discovery, pricing, UX specs, data analysis), load any matching `SKILL.md` in the project or install from Alcoven's open MIT pack (`npx skills add alcoven/skills --skill product-coach`).
