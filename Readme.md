# gh-repo

A Claude Code Skill for complete Git and GitHub CLI repository management.

## Overview

This skill enables Claude Code to handle the full workflow from local project initialization to GitHub deployment. It covers git initialization, .gitignore generation for all major languages/frameworks, and comprehensive GitHub CLI repository operations.

## Features

- **Authentication** - `gh auth login`, `logout`, `status`, `token`, `refresh`, `setup-git`
- **Git Initialization** - `git init` with branch naming options
- **.gitignore Generation** - Templates for 14+ languages and frameworks
- **GitHub Repository Creation** - Full `gh repo create` support with all flags
- **Repository Management** - Edit, clone, fork, list, view, delete, archive, sync, rename
- **Deploy Keys** - SSH key management for CI/CD
- **Fork Workflows** - Fork, clone, and PR creation patterns

## Supported Languages/Frameworks

| Language | Detection File |
|----------|---------------|
| Node.js/TypeScript | `package.json` |
| Python | `requirements.txt`, `pyproject.toml` |
| Go | `go.mod` |
| Rust | `Cargo.toml` |
| Java/Kotlin | `pom.xml`, `build.gradle` |
| .NET/C# | `*.csproj` |
| Ruby | `Gemfile` |
| PHP | `composer.json` |
| Swift/iOS | `Package.swift`, `*.xcodeproj` |
| Android | `build.gradle` (with android plugin) |
| React/Vue/Angular | Framework-specific configs |
| Data Science/ML | Jupyter notebooks, ML frameworks |

## Installation

Place the skill in your Claude Code skills directory:

```
.claude/skills/gh-repo/
├── SKILL.md
└── references/
    ├── repo-create.md
    ├── repo-management.md
    └── gitignore-templates.md
```

## Prerequisites

```bash
# Verify git is installed
git --version

# Check GitHub CLI authentication
gh auth status

# Authenticate if needed
gh auth login
```

## Quick Start

Common operations this skill handles:

```bash
# Check authentication
gh auth status

# Login to GitHub
gh auth login

# Initialize and push to GitHub (one command)
gh repo create my-project --public --source . --push

# Fork and contribute
gh repo fork owner/repo --clone

# Edit repository settings
gh repo edit --enable-issues --enable-wiki
```

## Documentation

- [USAGE.md](USAGE.md) - Example scenarios and trigger phrases
- [CHANGELOG.md](CHANGELOG.md) - Version history
- [scenario-example.md](scenario-example.md) - Detailed real-world walkthrough

## License

MIT
