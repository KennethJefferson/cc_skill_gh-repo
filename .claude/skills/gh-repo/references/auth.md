# gh auth Commands

Manage GitHub CLI authentication.

## Table of Contents

1. [gh auth status](#gh-auth-status)
2. [gh auth login](#gh-auth-login)
3. [gh auth logout](#gh-auth-logout)
4. [gh auth token](#gh-auth-token)
5. [gh auth refresh](#gh-auth-refresh)
6. [gh auth setup-git](#gh-auth-setup-git)

---

## gh auth status

Display authentication status for all known GitHub hosts.

### Synopsis
```bash
gh auth status [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-h, --hostname <string>` | Check status for specific hostname |
| `-t, --show-token` | Display the authentication token |
| `-a, --active` | Show only the active account |

### Examples
```bash
# Check authentication status
gh auth status

# Show status with token
gh auth status --show-token

# Check specific host
gh auth status --hostname github.example.com

# Check only active account
gh auth status --active
```

### Output
```
github.com
  ✓ Logged in to github.com account username (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: ghp_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

---

## gh auth login

Authenticate with a GitHub host.

### Synopsis
```bash
gh auth login [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-h, --hostname <string>` | GitHub hostname to authenticate with |
| `-p, --git-protocol <string>` | Protocol for git operations: {ssh\|https} |
| `-s, --scopes <strings>` | Additional authentication scopes to request |
| `-w, --web` | Open browser to authenticate |
| `--with-token` | Read token from standard input |
| `--insecure-storage` | Save token in plain text instead of keyring |
| `--skip-ssh-key` | Skip SSH key generation prompt |

### Examples
```bash
# Interactive login (recommended)
gh auth login

# Login with browser
gh auth login --web

# Login to GitHub Enterprise
gh auth login --hostname github.example.com

# Login with specific protocol
gh auth login --git-protocol ssh

# Login with token from stdin
echo $GH_TOKEN | gh auth login --with-token

# Login with additional scopes
gh auth login --scopes "read:project,admin:org"

# Login without keyring (not recommended)
gh auth login --insecure-storage
```

### Interactive Flow
1. **Select host**: GitHub.com or GitHub Enterprise
2. **Select protocol**: HTTPS or SSH
3. **Authenticate**: Browser (OAuth) or paste token
4. **SSH key**: Generate new key or skip (if SSH selected)

### Token Scopes
Default scopes requested:
- `repo` - Full repository access
- `read:org` - Read organization membership
- `gist` - Create gists
- `workflow` - Update GitHub Actions workflows

---

## gh auth logout

Remove authentication for a GitHub host.

### Synopsis
```bash
gh auth logout [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-h, --hostname <string>` | Hostname to log out of |
| `-u, --user <string>` | User account to log out |

### Examples
```bash
# Logout (interactive - select account)
gh auth logout

# Logout from specific host
gh auth logout --hostname github.example.com

# Logout specific user
gh auth logout --user myusername
```

---

## gh auth token

Print the authentication token for a GitHub host.

### Synopsis
```bash
gh auth token [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-h, --hostname <string>` | Hostname for the token |
| `-u, --user <string>` | User account for the token |

### Examples
```bash
# Print token for default host
gh auth token

# Print token for specific host
gh auth token --hostname github.example.com

# Use token in scripts
export GH_TOKEN=$(gh auth token)
```

---

## gh auth refresh

Refresh stored authentication credentials.

### Synopsis
```bash
gh auth refresh [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-h, --hostname <string>` | Hostname to refresh credentials for |
| `-s, --scopes <strings>` | Additional scopes to request |
| `--reset-scopes` | Reset token scopes to default |
| `--remove-scopes <strings>` | Remove scopes from token |
| `--insecure-storage` | Save token in plain text |

### Examples
```bash
# Refresh credentials
gh auth refresh

# Add additional scopes
gh auth refresh --scopes "admin:org,delete_repo"

# Reset to default scopes
gh auth refresh --reset-scopes

# Remove specific scopes
gh auth refresh --remove-scopes "delete_repo"
```

---

## gh auth setup-git

Configure git to use GitHub CLI as credential helper.

### Synopsis
```bash
gh auth setup-git [flags]
```

### Options
| Flag | Description |
|------|-------------|
| `-h, --hostname <string>` | Hostname to configure git for |
| `-f, --force` | Force setup even if already configured |

### Examples
```bash
# Setup git credential helper
gh auth setup-git

# Setup for specific host
gh auth setup-git --hostname github.example.com

# Force reconfiguration
gh auth setup-git --force
```

This configures git to use `gh auth token` for HTTPS authentication, eliminating the need to enter credentials for git operations.

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `GH_TOKEN` | Authentication token (overrides stored token) |
| `GITHUB_TOKEN` | Alternative to GH_TOKEN |
| `GH_ENTERPRISE_TOKEN` | Token for GitHub Enterprise |
| `GH_HOST` | Default GitHub host |

### Using Environment Token
```bash
# Set token for current session
export GH_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Use in CI/CD (GitHub Actions)
env:
  GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

## Troubleshooting

### Check Current Auth
```bash
gh auth status
```

### Re-authenticate
```bash
gh auth logout
gh auth login
```

### Verify Token Permissions
```bash
gh auth status --show-token
# Check "Token scopes" in output
```

### Add Missing Scopes
```bash
gh auth refresh --scopes "missing_scope"
```
