# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **Claude Code Skill** (`gh-repo`) that provides complete Git and GitHub CLI repository management capabilities. It enables Claude Code to handle the full workflow from local git initialization to GitHub deployment.

## Skill Structure

```
GitHubCLI/
├── SKILL.md                      # Main skill definition (duplicated in .claude/skills/)
├── .claude/skills/gh-repo/
│   ├── SKILL.md                  # Skill entry point with frontmatter
│   └── references/               # Detailed command references
│       ├── auth.md               # gh auth commands
│       ├── repo-create.md        # gh repo create flags and examples
│       ├── repo-management.md    # All gh repo subcommands
│       └── gitignore-templates.md
├── auth.md                       # Authentication commands reference
├── gitignore-templates.md        # .gitignore templates for 14 languages/frameworks
├── repo-create.md                # Standalone reference copy
├── repo-management.md            # Standalone reference copy
└── scenario-example.md           # Real-world usage example
```

## Skill Capabilities

The skill handles:
- **gh auth**: Authentication management (login, logout, status, token, refresh, setup-git)
- **git init**: Local repository initialization
- **.gitignore generation**: Templates for Node.js, Python, Go, Rust, Java, C#/.NET, Ruby, PHP, Swift/iOS, Android, React/Vue/Angular, Data Science/ML
- **gh repo create**: All flags including `--source`, `--push`, `--template`, `--gitignore`, `--license`
- **gh repo edit**: Repository settings (issues, wiki, merge strategies, topics, visibility)
- **gh repo clone/fork/list/view/delete/archive/sync/rename**
- **gh repo deploy-key**: SSH key management
- **gh repo set-default**: Default repository configuration

## Key Patterns

### Project Type Detection
Detect project type via marker files to select appropriate .gitignore:
- `package.json` → Node.js
- `requirements.txt` / `pyproject.toml` → Python
- `go.mod` → Go
- `Cargo.toml` → Rust
- `pom.xml` / `build.gradle` → Java
- `*.csproj` → .NET

### Common Workflows

**Local to GitHub (one command):**
```bash
gh repo create my-project --public --source . --push
```

**Fork and contribute:**
```bash
gh repo fork owner/repo --clone
git checkout -b feature
# make changes
git push -u origin feature
gh pr create
```

### Exit Codes
- 0: Success
- 1: Error
- 2: Command canceled
- 4: Authentication required

## Prerequisites

Verify before using skill:
```bash
git --version     # Git installed
gh auth status    # GitHub CLI authenticated
```
