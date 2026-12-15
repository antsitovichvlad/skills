# skills

Personal agent skills for Cursor and other agents that support [Agent Skills](https://agentskills.io).

## Install with the skills CLI

```bash
# List skills without installing
npx skills add antsitovichvlad/skills --list

# Install one skill
npx skills add antsitovichvlad/skills --skill do-pr

# Install all skills globally
npx skills add antsitovichvlad/skills --all -g
```

## Install in Cursor

1. Open **Customize**.
2. Import **From GitHub Repository**: `antsitovichvlad/skills`.
3. Install the `skills` plugin. Skills from this repo appear alongside your other skills.

The repo includes `.cursor-plugin/marketplace.json` so Cursor can treat it as a marketplace.

## Catalog

| Skill | Description |
| --- | --- |
| `do-pr` | Prepare and create a pull request, or write only a local PR description. Explicit approval before commit, push, and PR creation. |
| `plan-review-loop` | Drafts an implementation plan and runs it through a chain of fresh reviewer subagents until two in a row find nothing blocking. |
| `review-comment-triage` | Validates review comments against the code, drafts a paste-ready reply, and produces an ordered fix plan. |
| `successful-app-playbook` | Premium-feel UX, failure-path design, demand validation, launch funnel, and paywall/monetization tactics, with a pre-ship checklist. |

## Add a skill

1. Create `skills/<name>/SKILL.md` with YAML frontmatter (`name` matching the folder, plus `description`).
2. Add a row to the catalog table above.
3. Verify discovery: `npx skills add . --list` from this repository.

See [AGENTS.md](AGENTS.md) for authoring conventions.

## Layout

```text
.
├── .cursor-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── skills/
│   ├── do-pr/
│   │   └── SKILL.md
│   ├── plan-review-loop/
│   │   └── SKILL.md
│   ├── review-comment-triage/
│   │   ├── SKILL.md
│   │   └── examples.md
│   └── successful-app-playbook/
│       └── SKILL.md
├── AGENTS.md
├── LICENSE
└── README.md
```
