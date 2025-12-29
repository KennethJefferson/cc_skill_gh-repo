# gh repo Management Commands

Complete reference for all `gh repo` management subcommands.

## Table of Contents

1. [gh repo edit](#gh-repo-edit)
2. [gh repo clone](#gh-repo-clone)
3. [gh repo fork](#gh-repo-fork)
4. [gh repo list](#gh-repo-list)
5. [gh repo view](#gh-repo-view)
6. [gh repo delete](#gh-repo-delete)
7. [gh repo archive](#gh-repo-archive)
8. [gh repo unarchive](#gh-repo-unarchive)
9. [gh repo sync](#gh-repo-sync)
10. [gh repo rename](#gh-repo-rename)
11. [gh repo set-default](#gh-repo-set-default)
12. [gh repo deploy-key](#gh-repo-deploy-key)

---

## gh repo edit

Edit repository settings. Use `--<flag>=false` to toggle settings off.

### Synopsis
```bash
gh repo edit [<repository>] [flags]
```

### Options

#### Repository Information
| Flag | Description |
|------|-------------|
| `-d, --description <string>` | Description of the repository |
| `-h, --homepage <URL>` | Repository home page URL |
| `--default-branch <n>` | Set the default branch name |
| `--visibility <string>` | Change visibility to {public,private,internal} |
| `--accept-visibility-change-consequences` | Required when using --visibility |

#### Topics
| Flag | Description |
|------|-------------|
| `--add-topic <strings>` | Add repository topic |
| `--remove-topic <strings>` | Remove repository topic |

#### Features
| Flag | Description |
|------|-------------|
| `--enable-issues` | Enable issues |
| `--enable-wiki` | Enable wiki |
| `--enable-discussions` | Enable discussions |
| `--enable-projects` | Enable projects |
| `--template` | Make repository available as a template |

#### Merge Settings
| Flag | Description |
|------|-------------|
| `--enable-merge-commit` | Enable merge commit strategy |
| `--enable-rebase-merge` | Enable rebase merge strategy |
| `--enable-squash-merge` | Enable squash merge strategy |
| `--enable-auto-merge` | Enable auto-merge functionality |
| `--delete-branch-on-merge` | Delete head branch when PRs are merged |
| `--allow-update-branch` | Allow PR head branch to be updated if behind |

#### Security
| Flag | Description |
|------|-------------|
| `--enable-advanced-security` | Enable advanced security |
| `--enable-secret-scanning` | Enable secret scanning |
| `--enable-secret-scanning-push-protection` | Enable secret scanning push protection |

#### Organization
| Flag | Description |
|------|-------------|
| `--allow-forking` | Allow forking of organization repository |

### Examples
```bash
# Enable issues and wiki
gh repo edit --enable-issues --enable-wiki

# Disable projects
gh repo edit --enable-projects=false

# Add topics
gh repo edit --add-topic cli --add-topic automation

# Change default branch
gh repo edit --default-branch main

# Change visibility (requires confirmation)
gh repo edit --visibility private --accept-visibility-change-consequences

# Configure merge strategies
gh repo edit --enable-squash-merge --enable-merge-commit=false
```

---

## gh repo clone

Clone a repository locally.

### Synopsis
```bash
gh repo clone <repository> [<directory>] [-- <gitflags>...]
```

### Options
| Flag | Description |
|------|-------------|
| `-u, --upstream-remote-name <string>` | Upstream remote name when cloning a fork (default "upstream") |

### Description
- If `OWNER/` is omitted, defaults to authenticated user
- If repository is a fork, parent is added as `upstream` remote
- Supports `@owner` value for `--upstream-remote-name` to name remote after parent owner
- Pass additional git clone flags after `--`

### Examples
```bash
# Clone a repository
gh repo clone cli/cli

# Clone your own repo
gh repo clone myrepo

# Clone to custom directory
gh repo clone cli/cli workspace/cli

# Clone with git flags
gh repo clone cli/cli -- --depth=1

# Clone using URL
gh repo clone https://github.com/cli/cli
```

---

## gh repo fork

Create a fork of a repository.

### Synopsis
```bash
gh repo fork [<repository>] [-- <gitflags>...]
```

### Options
| Flag | Description |
|------|-------------|
| `--clone` | Clone the fork |
| `--remote` | Add remote for fork {true\|false} |
| `--remote-name <string>` | Specify name for fork's new remote (default "origin") |
| `--org <string>` | Create the fork in an organization |
| `--fork-name <string>` | Rename the forked repository |

### Description
- Without arguments, forks the current repository
- New fork is set as `origin` remote; existing origin renamed to `upstream`
- Pass additional git clone flags after `--`

### Examples
```bash
# Fork current repository
gh repo fork

# Fork and clone
gh repo fork cli/cli --clone

# Fork to organization
gh repo fork cli/cli --org my-org

# Fork with custom name
gh repo fork cli/cli --fork-name my-cli-fork

# Fork without remote setup
gh repo fork --remote=false
```

---

## gh repo list

List repositories owned by user or organization.

### Synopsis
```bash
gh repo list [<owner>] [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-L, --limit <int>` | Maximum number of repositories to list (default 30) |
| `--visibility <string>` | Filter by visibility: {public\|private\|internal} |
| `--fork` | Show only forks |
| `--source` | Show only non-forks |
| `--archived` | Show only archived repositories |
| `--no-archived` | Omit archived repositories |
| `-l, --language <string>` | Filter by primary coding language |
| `--topic <string>` | Filter by topic |
| `--public` | Show only public repositories |
| `--private` | Show only private repositories |
| `-q, --jq <string>` | Filter JSON output using a jq expression |
| `--json <fields>` | Output JSON with specified fields |
| `-t, --template <string>` | Format JSON output using a Go template |

### Examples
```bash
# List your repositories
gh repo list

# List organization repos
gh repo list my-org

# List with limit
gh repo list --limit 100

# List only public repos
gh repo list --public

# List Python repos
gh repo list --language Python

# List repos with specific topic
gh repo list --topic cli

# List as JSON
gh repo list --json name,description,isPrivate
```

---

## gh repo view

Display repository description and README.

### Synopsis
```bash
gh repo view [<repository>] [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-b, --branch <string>` | View a specific branch |
| `-w, --web` | Open in web browser |
| `-q, --jq <string>` | Filter JSON output using a jq expression |
| `--json <fields>` | Output JSON with specified fields |
| `-t, --template <string>` | Format JSON output using a Go template |

### Examples
```bash
# View current repository
gh repo view

# View specific repository
gh repo view cli/cli

# Open in browser
gh repo view --web

# View specific branch
gh repo view --branch develop

# Output as JSON
gh repo view --json name,description,url
```

---

## gh repo delete

Delete a repository.

### Synopsis
```bash
gh repo delete [<repository>] [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `--yes` | Skip confirmation prompt |

### Examples
```bash
# Delete with confirmation prompt
gh repo delete owner/repo

# Delete without prompt
gh repo delete owner/repo --yes
```

**Warning**: This action is irreversible.

---

## gh repo archive

Archive a repository.

### Synopsis
```bash
gh repo archive [<repository>] [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-y, --yes` | Skip confirmation prompt |

### Examples
```bash
# Archive current repository
gh repo archive

# Archive specific repository
gh repo archive owner/repo

# Archive without prompt
gh repo archive owner/repo --yes
```

---

## gh repo unarchive

Unarchive a repository.

### Synopsis
```bash
gh repo unarchive [<repository>] [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-y, --yes` | Skip confirmation prompt |

### Examples
```bash
# Unarchive repository
gh repo unarchive owner/repo

# Unarchive without prompt
gh repo unarchive owner/repo --yes
```

---

## gh repo sync

Sync a repository.

### Synopsis
```bash
gh repo sync [<destination-repository>] [flags]
```

### Description
Syncs destination repository from source repository using the main branch. Uses fast-forward by default; use `--force` for hard reset.

Without arguments, syncs local repository. Source defaults to parent of destination.

### Options
| Flag | Description |
|------|-------------|
| `-b, --branch <string>` | Branch to sync (default: main branch) |
| `--force` | Hard reset destination branch |
| `-s, --source <string>` | Source repository |

### Examples
```bash
# Sync local fork with upstream
gh repo sync

# Sync specific branch
gh repo sync --branch develop

# Force sync
gh repo sync --force

# Sync from specific source
gh repo sync --source upstream/repo

# Sync remote fork
gh repo sync owner/fork --source owner/upstream
```

---

## gh repo rename

Rename a repository.

### Synopsis
```bash
gh repo rename [<new-name>] [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-y, --yes` | Skip confirmation prompt |
| `-R, --repo <owner/repo>` | Select repository |

### Examples
```bash
# Rename interactively
gh repo rename

# Rename to new name
gh repo rename new-name

# Rename specific repository
gh repo rename new-name -R owner/old-name

# Rename without prompt
gh repo rename new-name --yes
```

---

## gh repo set-default

Configure default repository for the current directory.

### Synopsis
```bash
gh repo set-default [<repository>] [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-u, --unset` | Unset the current default repository |
| `-v, --view` | View the current default repository |

### Examples
```bash
# Set default interactively
gh repo set-default

# Set specific default
gh repo set-default owner/repo

# View current default
gh repo set-default --view

# Unset default
gh repo set-default --unset
```

---

## gh repo deploy-key

Manage deploy keys in a repository.

### Subcommands

#### gh repo deploy-key add
```bash
gh repo deploy-key add <key-file> [flags]
```

| Flag | Description |
|------|-------------|
| `-t, --title <string>` | Title of the key |
| `-w, --allow-write` | Allow write access |

#### gh repo deploy-key delete
```bash
gh repo deploy-key delete <key-id> [flags]
```

#### gh repo deploy-key list
```bash
gh repo deploy-key list [flags]
```

### Examples
```bash
# List deploy keys
gh repo deploy-key list

# Add read-only key
gh repo deploy-key add ~/.ssh/id_rsa.pub --title "CI Server"

# Add key with write access
gh repo deploy-key add ~/.ssh/id_rsa.pub --title "Deploy" --allow-write

# Delete key
gh repo deploy-key delete 12345
```

---

## Additional Commands

### gh repo gitignore

List and view gitignore templates.

```bash
gh repo gitignore list          # List available templates
gh repo gitignore view Python   # View specific template
```

### gh repo license

Explore repository licenses.

```bash
gh repo license list            # List available licenses
gh repo license view MIT        # View specific license
```

### gh repo autolink

Manage autolink references (links external references to URLs).

```bash
gh repo autolink list                           # List autolinks
gh repo autolink create TICKET- "https://jira.example.com/browse/TICKET-<num>"
gh repo autolink delete <id>
gh repo autolink view <id>
```
