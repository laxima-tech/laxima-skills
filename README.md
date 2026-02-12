# LAXIMA Skills

Public skills marketplace for [Claude Code](https://claude.com/claude-code) by [LAXIMA Systems](https://laxima.tech).

Skills are folders of instructions, scripts, and resources that Claude loads dynamically to perform specialized tasks. For more on the Agent Skills standard, see [agentskills.io](https://agentskills.io).

## Example skills

- **company-branding** – Apply brand colors and typography to documents and slides
- **team-updates** – Write internal comms (3P updates, newsletters, status reports, incident reports)
- **skill-author** – Create or update skills (workflows, scripts, references)
- **browser-testing** – Test local web apps with Playwright (screenshots, automation)
- **frontend-design** – Distinctive, production-grade web UIs (avoid generic AI aesthetics)
- **canvas-design** – Visual art and posters via design philosophy (.pdf / .png)

## Install from LAXIMA marketplace

Register the LAXIMA marketplace in Claude Code:

```
/plugin marketplace add Laxima-Systems/laxima-skills
```

Then install skills:

1. **Browse**: Select **Browse and install plugins**, then **laxima-skills**
2. **Choose**: Select **laxima-example-skills** (or another plugin)
3. **Install**: Select **Install now**

Or install the example plugin directly:

```
/plugin install laxima-example-skills@laxima-skills
```

## Repository Structure

```
laxima-skills/
├── .claude-plugin/
│   └── marketplace.json   # Plugin marketplace manifest
├── skills/                # Individual skills
│   └── <skill-name>/
│       ├── SKILL.md       # Instructions and metadata (required)
│       ├── scripts/       # Executable code (optional)
│       ├── reference/     # Documentation (optional)
│       └── assets/        # Templates, icons, etc. (optional)
├── template/
│   └── SKILL.md           # Skill template for contributors
├── LICENSE
└── README.md
```

## Creating a Skill

Use the template in `template/SKILL.md` as a starting point:

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it.
---

# My Skill Name

[Instructions here]
```

Every skill needs:
- A folder under `skills/` with a `SKILL.md` file
- YAML frontmatter with `name` and `description`
- Markdown body with instructions Claude will follow

See [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills) for full details.

## About LAXIMA

LAXIMA Systems is an enterprise AI automation company. We build autonomous AI systems that drive measurable ROI through intelligent automation.

- Website: [laxima.tech](https://laxima.tech)
- Free AI Tools: [laxima.tech/tools](https://laxima.tech/tools)

## Publish (maintainers)

After changing skills or `marketplace.json`, push to the default branch so the marketplace stays in sync:

```bash
git add .
git commit -m "Update skills or marketplace"
git push origin main
```

Users then see updates after re-opening **Browse and install plugins** or re-adding the marketplace.

## License

Apache 2.0 — see [LICENSE](LICENSE).
