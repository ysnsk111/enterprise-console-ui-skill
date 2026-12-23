# enterprise-console-ui-skill

English | [简体中文](README.zh-CN.md)

An agent skill for designing, refactoring and reviewing consoles, admin panels, back offices, team workspaces, dashboards and SaaS settings pages.

It aims for the rigorous, clear, scannable structure of cloud provider consoles (Google Cloud, Oracle, AWS) instead of a patchwork of cards. It is not meant for landing or marketing pages, and it works alongside [ui-aesthetics](https://github.com/ysnsk111/ui-aesthetics-skill).

## What it does

- Reads the existing code, roles and component library before changing anything, and never invents data or features the backend does not have.
- Defines a standard app shell: top bar, grouped left navigation, breadcrumbs, one primary action per page.
- Maps each page to a type (List, Detail, Create/Edit, Overview, Settings) with a matching pattern.
- Prefers tables and dividers over card grids, with clear rules for buttons, forms, errors and destructive actions.
- Covers loading, empty, no-results, error and no-permission states.
- Provides a neutral visual baseline for projects without a design system, plus responsive and accessibility checks.
- Ends with a short pre-delivery checklist.

## Install

### Claude Code

```bash
git clone https://github.com/ysnsk111/enterprise-console-ui-skill.git
mkdir -p ~/.claude/skills
cp -r enterprise-console-ui-skill/skills/enterprise-console-ui ~/.claude/skills/
```

For project-only use, copy the skill into the project's `.claude/skills/` directory instead.

For best results, install [ui-aesthetics](https://github.com/ysnsk111/ui-aesthetics-skill) as well.

### Other agents

Use `skills/enterprise-console-ui/SKILL.md` as the skill instructions for your agent, or adapt its contents to the agent's project-rules format (for example, `AGENTS.md` or `.cursor/rules`).

## Repository layout

```text
enterprise-console-ui-skill/
├── skills/
│   └── enterprise-console-ui/
│       └── SKILL.md
├── CHANGELOG.md
├── LICENSE
├── README.md
└── README.zh-CN.md
```

## License

MIT. See [LICENSE](LICENSE).
