# voidmaindev Plugins

Claude Code plugin marketplace by voidmaindev.

## Installation

```
/plugin marketplace add voidmaindev/claude-code-plugins
/plugin install new-project@voidmaindev-claude-code-plugins
/plugin install post-init@voidmaindev-claude-code-plugins
/plugin install go-review@voidmaindev-claude-code-plugins
/plugin install cicd-aws@voidmaindev-claude-code-plugins
/plugin install branching@voidmaindev-claude-code-plugins
/plugin install qmatic_branching@voidmaindev-claude-code-plugins
/plugin install normalize@voidmaindev-claude-code-plugins
/plugin install qmatic_normalize@voidmaindev-claude-code-plugins
/plugin install qmatic_normalize_with_branching@voidmaindev-claude-code-plugins
/plugin install install-status-bar@voidmaindev-claude-code-plugins
/plugin install debate@voidmaindev-claude-code-plugins
```

## Available Plugins

| Plugin | Description |
|--------|-------------|
| `new-project` | Scaffold a new project with GitHub repo, CLAUDE.md, and bash shortcut |
| `post-init` | Strip project initialization sections from CLAUDE.md after setup is complete |
| `go-review` | Review Go codebase as a senior software architect |
| `cicd-aws` | Set up GitHub Actions CI/CD that deploys a Docker Compose app to EC2 via SSH, with ALB + Cloudflare DNS + SG wiring |
| `branching` | Lock the repo to a hardgated branch+PR workflow — ensure stable & main branches, set stable as default, restrict CI/CD to main, and write the policy into CLAUDE.md |
| `qmatic_branching` | Lock the repo to a hardgated branch+PR workflow — ensure stable & main branches, set stable as default, restrict CI/CD to main, and write the policy into CLAUDE.md |
| `normalize` | Normalize an existing project — replace CLAUDE.md with the canonical default, create the GitHub Projects Kanban board on the current repo, then strip init sections |
| `qmatic_normalize` | Normalize an existing Qmatic project — everything `normalize` does, then also strip the opening tech-stack sections (Tech Stack, Go Preferences, React Preferences) from the new CLAUDE.md |
| `qmatic_normalize_with_branching` | Normalize an existing Qmatic project and lock it to the branch+PR workflow — everything `qmatic_normalize` does, then everything `qmatic_branching` does |
| `install-status-bar` | Install the voidmaindev Claude Code status line at the user level (applies to every session) |
| `debate` | Debate any idea between two isolated agents — an Advocate and a Critic relayed by the main session — and publish an HTML report with a verdict, pros & cons, and the full transcript |
