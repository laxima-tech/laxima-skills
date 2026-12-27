# LAXIMA Skills

Skills marketplace for [Claude Code](https://claude.com/claude-code) by [LAXIMA Systems](https://laxima.tech).

Skills are folders of instructions and resources that Claude loads dynamically to perform specialized tasks. See [agentskills.io](https://agentskills.io) for the Agent Skills standard.

## Available Skills

| Skill | Description |
|-------|-------------|
| **company-branding** | Apply brand colors and typography to documents |
| **team-updates** | Write internal comms (3P updates, newsletters, status reports) |
| **skill-author** | Create or update skills (workflows, scripts, references) |
| **browser-testing** | Test local web apps with Playwright (screenshots, automation) |
| **frontend-design** | Production-grade web UIs |
| **canvas-design** | Visual art and posters via canvas with bundled fonts |
| **rattle** | Write Rattle code with `requires`/`ensures` contracts and AnTT proofs |
| **antt** | Write, check and fix definitions and proofs in AnTT (cubical type theory, Agda-like syntax) |
| **contract-diff** | Diff the contracts between two releases: emit and prove the semver refinement obligations |
| **antt-mcp** | The AnTT proof checker as an MCP server (check, report, type, normalise) |

## Installation Guide

Requires [Claude Code](https://claude.com/claude-code). For full details see the [plugin marketplace docs](https://code.claude.com/docs/en/plugin-marketplaces).

### Step 1: Add the LAXIMA marketplace

Open Claude Code and run:

```
/plugin marketplace add laxima-tech/laxima-skills
```

This registers our marketplace so Claude Code can discover and install skills from it.

### Step 2: Install the skills plugin

**Option A** -- Install directly by name:

```
/plugin install laxima-skills@laxima-skills
```

**Option B** -- Browse and pick interactively:

1. Run `/plugin` and select **Browse and install plugins**
2. Select **laxima-skills**
3. Select **laxima-example-skills**
4. Select **Install now**

### Step 3: Verify

After installation, the skills are available in Claude Code. Try any of them -- for example, ask Claude to write a team update and it will use the **team-updates** skill automatically.

### Updating

To get the latest skills after we publish updates:

```
/plugin marketplace update
```

Or reinstall the plugin:

```
/plugin install laxima-skills@laxima-skills
```

## Repository Structure

```
laxima-skills/
├── .claude-plugin/
│   └── marketplace.json
├── skills/
│   ├── browser-testing/
│   │   └── SKILL.md
│   ├── canvas-design/
│   │   ├── SKILL.md
│   │   └── canvas-fonts/
│   ├── company-branding/
│   │   └── SKILL.md
│   ├── frontend-design/
│   │   └── SKILL.md
│   ├── skill-author/
│   │   └── SKILL.md
│   └── team-updates/
│       └── SKILL.md
├── template/
│   └── SKILL.md
├── LICENSE
└── README.md
```

## Creating a Skill

Use `template/SKILL.md` as a starting point. Every skill needs:

- A folder under `skills/` with a `SKILL.md` file
- YAML frontmatter with `name` and `description`
- Markdown body with instructions for Claude

## About LAXIMA

LAXIMA Systems is an enterprise AI automation company. We build autonomous AI systems that drive measurable ROI through intelligent automation.

- Website: [laxima.tech](https://laxima.tech)
- Free AI Tools: [laxima.tech/tools](https://laxima.tech/tools)

## License

Apache 2.0 -- see [LICENSE](LICENSE).
