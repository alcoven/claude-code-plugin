# Publishing & Submission Guide: Claude Code Marketplace and `skills.sh`

Verified workflow for shipping this plugin kit to a public GitHub repository, submitting to Anthropic's official Claude Code plugin directory, and indexing Alcoven's open skills on `skills.sh`.

---

## 1. Local validation (run before publishing)

Validate the plugin manifest, MCP configuration, and bundled skill strictly using the local Claude Code CLI:

```sh
claude plugin validate --strict /path/to/claude-code-plugin
```

Expected result: exit code `0` with zero errors and zero warnings.

Next, smoke-test the plugin live in Claude Code:

```sh
claude --plugin-dir /path/to/claude-code-plugin
```

Inside the session:
1. Run `/mcp` and verify `alcoven` (`https://app.alcoven.co/mcp`) connects via OAuth.
2. Run a read call (`open_project` and `what_changed`) against a test project.
3. Confirm the `project-memory` skill appears under `/skills` (or triggers when asked to open project memory).

---

## 2. Publish the public GitHub repository (`alcoven/claude-code-plugin`)

Create a public repository under the `alcoven` GitHub organization named `claude-code-plugin`.

### Option A: Single-plugin repository (recommended for Anthropic directory submission)

Push the contents of `growth/dev-wedge/claude-code-plugin/` to the repository root:

```text
alcoven/claude-code-plugin/
├── .claude-plugin/
│   └── plugin.json
├── .mcp.json
├── skills/
│   └── project-memory/
│       └── SKILL.md
├── LICENSE
└── README.md
```

### Option B: Self-serve marketplace wrapper (lets developers install immediately)

To let developers run `/plugin marketplace add alcoven/claude-code-plugin` before or alongside Anthropic's official directory listing, place the plugin inside `plugins/alcoven/` and add a marketplace manifest at `.claude-plugin/marketplace.json`:

```json
{
  "$schema": "https://www.schemastore.org/claude-code-marketplace.json",
  "name": "alcoven",
  "owner": {
    "name": "Deep Node Studios Yazılım ve Teknoloji Limited Şirketi (Alcoven)",
    "email": "info@alcoven.co"
  },
  "plugins": [
    {
      "name": "alcoven",
      "source": "./plugins/alcoven"
    }
  ]
}
```

Validate the marketplace root with:

```sh
claude plugin validate --strict /path/to/marketplace-root
```

Tag releases cleanly with semantic versions (`claude plugin tag ./plugins/alcoven` creates `alcoven--v0.1.0`).

---

## 3. Submit to Anthropic's official Claude Code plugin marketplace

Anthropic migrated third-party plugin submissions away from manual pull requests to `anthropics/claude-plugins-official` and legacy forms (`claude.ai/settings/plugins/submit`, `platform.claude.com/plugins/submit`) to the centralized developer portal.

1. Sign in at **[https://claude.ai/directory/manage](https://claude.ai/directory/manage)** using the Alcoven Claude account (Pro, Max, Team, or Enterprise; use the `alperen@deepnodestudios.com` Chrome profile).
2. Click **Submit new** and select **Plugin bundle** (separate from the existing MCP connector listing at `claude.ai/directory/manage/alcoven`).
3. Link the public GitHub repository (`https://github.com/alcoven/claude-code-plugin`), branch (`main`), and plugin path.
4. Run the portal's automated validator (checks `.claude-plugin/plugin.json`, `.mcp.json`, and `SKILL.md` frontmatter).
5. Fill in listing metadata matching `claude-directory/fields.md`:
   - **Publisher:** `Deep Node Studios Yazılım ve Teknoloji Limited Şirketi (Alcoven)`
   - **Documentation URL:** `https://alcoven.co/connect`
   - **Privacy Policy URL:** `https://alcoven.co/privacy`
   - **Support Contact:** `info@alcoven.co`
   - **Icon:** `claude-directory/icon.png` (512x512)
6. Provide reviewer test instructions pointing to the existing review account (`info+claude-review@alcoven.co`, sample project `bank-app-relaunch`; keep that account and sample project untouched during review).
7. Submit for Anthropic review. Future version bumps sync from the GitHub repository without manual form resubmission.

---

## 4. Index on `skills.sh` (`vercel-labs/skills`)

`skills.sh` has no manual submission form. It automatically indexes public GitHub repositories with valid `SKILL.md` files based on `npx skills add` installation telemetry.

1. Verify `alcoven/skills` (already public with 20 MIT skills) and `alcoven/claude-code-plugin` (`skills/project-memory/SKILL.md`) are public on GitHub and have valid YAML frontmatter (`name` and `description`) in every `SKILL.md`.
2. Run a dry check / install locally with the official CLI:

```sh
npx skills add alcoven/skills --list
npx skills add alcoven/skills --skill product-coach
npx skills add alcoven/claude-code-plugin --skill project-memory
```

3. Include `npx skills add alcoven/skills --skill product-coach` across `@alcoven/init` CLI output, `alcoven.co/skills`, and README docs so organic installs populate and lift the `skills.sh` directory ranking.

---

## 5. Checklist before clicking Publish / Submit

- [ ] `claude plugin validate --strict` exits `0` with zero warnings.
- [ ] Live OAuth test against `https://app.alcoven.co/mcp` succeeds in `claude --plugin-dir`.
- [ ] Public GitHub repo `alcoven/claude-code-plugin` is live with `MIT` license and clean commit history.
- [ ] `https://claude.ai/directory/manage` plugin submission filed (and existing MCP connector listing updated if tool count changed).
- [ ] `npx skills add alcoven/skills --list` and `npx skills add alcoven/claude-code-plugin --list` both discover skills cleanly.
