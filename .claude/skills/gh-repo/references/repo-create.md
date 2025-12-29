# gh repo create

Create a new GitHub repository.

## Synopsis

```bash
gh repo create [<name>] [flags]
```

## Description

Create a new GitHub repository.

- **Interactive mode**: Run `gh repo create` with no arguments for guided prompts
- **Non-interactive**: Supply repository name and one of `--public`, `--private`, or `--internal`
- **From local repo**: Use `--source` to create from an existing local directory
- **From template**: Use `--template` to base on an existing template repository

If `OWNER/` is omitted from the name, it defaults to the authenticated user.

## Options

### Visibility (Required for Non-Interactive)

| Flag | Description |
|------|-------------|
| `--public` | Make the new repository public |
| `--private` | Make the new repository private |
| `--internal` | Make the new repository internal (Enterprise) |

### Repository Setup

| Flag | Description |
|------|-------------|
| `-d, --description <string>` | Description of the repository |
| `-h, --homepage <URL>` | Repository home page URL |
| `-g, --gitignore <string>` | Specify a gitignore template (see github.com/github/gitignore) |
| `-l, --license <string>` | Specify an Open Source License (run `gh repo license list`) |
| `--add-readme` | Add a README file to the new repository |
| `-p, --template <repository>` | Make the new repository based on a template repository |
| `--include-all-branches` | Include all branches from template repository |

### Local Operations

| Flag | Description |
|------|-------------|
| `-c, --clone` | Clone the new repository to the current directory |
| `-s, --source <string>` | Specify path to local repository to use as source |
| `-r, --remote <string>` | Specify remote name for the new repository |
| `--push` | Push local commits to the new repository |

### Repository Features

| Flag | Description |
|------|-------------|
| `--disable-issues` | Disable issues in the new repository |
| `--disable-wiki` | Disable wiki in the new repository |

### Team/Organization

| Flag | Description |
|------|-------------|
| `-t, --team <name>` | The name of the organization team to be granted access |

## Examples

### Create Interactively
```bash
gh repo create
```

### Create Public Repository and Clone
```bash
gh repo create my-project --public --clone
```

### Create in Organization
```bash
gh repo create my-org/my-project --public
```

### Create from Existing Local Repo
```bash
gh repo create my-project --private --source=. --remote=upstream
```

### Create with Full Options
```bash
gh repo create my-project \
  --public \
  --clone \
  --description "My awesome project" \
  --homepage "https://example.com" \
  --gitignore Python \
  --license MIT \
  --add-readme
```

### Create from Template
```bash
gh repo create my-app --template owner/template-repo --public --clone
```

### Create from Template with All Branches
```bash
gh repo create my-app --template owner/template-repo --public --clone --include-all-branches
```

### Create and Push Existing Local Project
```bash
cd existing-project
gh repo create --source . --public --push
```

### Create Private Repo in Organization with Team Access
```bash
gh repo create my-org/internal-tool --private --team engineering
```

## Alias

`gh repo new` is an alias for `gh repo create`

## Notes

- The repo is created with the configured repository default branch
- For gitignore templates, see: https://github.com/github/gitignore
- For license keywords, run: `gh repo license list` or visit https://choosealicense.com
