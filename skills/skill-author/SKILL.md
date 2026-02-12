---
name: skill-author
description: Guide for creating or updating skills that extend Claude with specialized knowledge, workflows, or tool use. Use when the user wants to build a new skill or improve an existing one.
---

# Skill Author

Guidance for writing effective skills.

## What skills are

Skills are modular packages that add specialized knowledge, workflows, and tools. They act as onboarding for a domain or task.

They provide:
1. **Workflows** - Multi-step procedures for specific domains
2. **Tool use** - How to work with file formats or APIs
3. **Domain knowledge** - Schemas, business logic, company-specific details
4. **Resources** - Scripts, references, assets for repeatable tasks

## Principles

### Be concise

Context is shared. Only add what Claude does not already know. Prefer short examples over long explanations.

### Set the right freedom

- **High freedom**: Multiple valid approaches; use prose and guidelines.
- **Medium freedom**: Preferred pattern exists; use pseudocode or parameterized scripts.
- **Low freedom**: Fragile or critical path; use specific scripts and strict steps.

### Skill layout

```
skill-name/
├── SKILL.md (required: frontmatter + markdown body)
├── scripts/   (optional) - Executable code
├── reference/ (optional) - Docs to load when needed
└── assets/    (optional) - Templates, icons, fonts for output
```

**SKILL.md**: YAML frontmatter with `name` and `description` (required). The description drives when the skill is used; put all "when to use" there. Body = instructions loaded after the skill triggers.

**scripts/**: For repeated or fragile operations. Call with `--help` first; avoid reading full source unless customizing.

**reference/**: Domain docs, schemas, API specs. Reference from SKILL.md so Claude loads only what is needed.

**assets/**: Files used in output (templates, images). Not loaded into context; used as resources.

Do not add README, INSTALL guides, or changelogs inside the skill folder.

## Writing the description

Include what the skill does and when to use it. Example:

"Comprehensive DOCX creation and editing. Use when the user needs to create, edit, or analyze .docx files, including tracked changes and comments."

## Process

1. Clarify usage with concrete examples.
2. Plan scripts, references, and assets from those examples.
3. Create the folder and SKILL.md (use template if available).
4. Implement resources; keep SKILL.md under ~500 lines; split into reference files if larger.
5. Test on real tasks and iterate.
