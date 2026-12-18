# CLAUDE.md - Claude Code plugin marketplace

This repository is only the marketplace `claude-code-commands`. Each plugin lives in its own GitHub repository and is listed in `.claude-plugin/marketplace.json`.

## Layout

```
claude-code/
├── README.md                      # Install instructions, plugin table, overviews
├── CLAUDE.md                      # This file
├── .claude-plugin/marketplace.json
├── .gitignore                     # Ignores claude-code-*/
└── claude-code-<name>/            # Independent clone of tx2z/claude-code-<name>
```

The `claude-code-<name>/` folders are separate repositories, gitignored by this one. Never mix changes across them; commit or push only when the operator asks.

`claude-code-code-review/` and `claude-code-doc-gen/` are retired clones, not in the marketplace.

## Plugin layout

```
claude-code-<name>/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/<name>/
│   ├── SKILL.md                   # Orchestrator skill
│   ├── agents/*.md                # Plain prompt files, read via ${CLAUDE_SKILL_DIR}
│   └── templates/                 # Report templates
├── README.md
└── LICENSE
```

## Conventions

- Verify every Claude Code format (`plugin.json`, `marketplace.json`, `SKILL.md` frontmatter) against https://code.claude.com/docs before writing it.
- `claude plugin validate .` must pass in each plugin repo.
- Plugin name = marketplace entry name; a single-skill plugin uses the same name for its skill.
- Heavy audit skills set `disable-model-invocation: true`.
- Public repos never name clients or private projects.
- Written text uses the first person singular ("I"), never "we".

### Adding a plugin

1. Create the repository `tx2z/claude-code-<name>`, using `claude-code-security-scan` as the reference.
2. Add an entry to `.claude-plugin/marketplace.json`: `{"name": "<name>", "source": {"source": "github", "repo": "tx2z/claude-code-<name>"}, "description": "..."}`.
3. Add a row to the plugin table in `README.md`.

### Testing a plugin locally

```
claude --plugin-dir ./claude-code-<name>
```

### Finding Output Format

All agents use a standardized output format:
```
FINDING: [CATEGORY-ID] Title
SEVERITY: Critical|High|Medium|Low
FILE: path/to/file.ts:lineNumber
DESCRIPTION: Detailed explanation
CODE:
```language
code snippet
```
REMEDIATION: Step-by-step fix
```

## Notes for Claude

1. Each agent prompt states its tools on its first line; most are read-only, a few run audit or test commands or write files (e.g. the changelog agent).
2. **`gh` (GitHub CLI) is the tool for GitHub operations** (credentials via `gh auth setup-git`, PRs, issues). Use it only when the operator asks for such an action.
