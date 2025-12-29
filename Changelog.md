# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2024-12-29

### Added

- GitHub CLI authentication commands reference (`references/auth.md`)
  - `gh auth status` - Check authentication status
  - `gh auth login` - Authenticate with GitHub
  - `gh auth logout` - Remove authentication
  - `gh auth token` - Print authentication token
  - `gh auth refresh` - Refresh credentials and manage scopes
  - `gh auth setup-git` - Configure git credential helper
- Authentication trigger phrases in USAGE.md
- Authentication scenario (Scenario 0) with example interactions
- Environment variables documentation (GH_TOKEN, GITHUB_TOKEN, GH_ENTERPRISE_TOKEN)

### Changed

- Updated skill description to include authentication commands
- Added Authentication section to SKILL.md with quick reference

## [1.0.0] - 2024-12-29

### Added

- Initial release of gh-repo skill
- Complete `git init` support with branch naming options
- Comprehensive .gitignore templates for 14 languages/frameworks:
  - Universal (all projects)
  - Node.js / JavaScript / TypeScript
  - Python
  - Java / Kotlin
  - Go
  - Rust
  - C / C++
  - .NET / C#
  - Ruby
  - PHP
  - Swift / iOS
  - Android
  - React / Vue / Angular
  - Data Science / ML
- Full `gh repo create` documentation with all flags
- Repository management commands reference:
  - `gh repo edit` - Repository settings
  - `gh repo clone` - Clone repositories
  - `gh repo fork` - Fork and contribute workflows
  - `gh repo list` - List repositories with filters
  - `gh repo view` - View repository details
  - `gh repo delete` - Delete repositories
  - `gh repo archive` / `unarchive` - Archive management
  - `gh repo sync` - Sync forks with upstream
  - `gh repo rename` - Rename repositories
  - `gh repo set-default` - Configure default repository
  - `gh repo deploy-key` - SSH deploy key management
  - `gh repo gitignore` - List/view gitignore templates
  - `gh repo license` - Explore licenses
  - `gh repo autolink` - Manage autolink references
- Project type auto-detection via marker files
- Real-world scenario example (PulseAPI project walkthrough)
- CLAUDE.md for Claude Code integration guidance
- README.md with quick start guide
- USAGE.md with trigger phrase examples
