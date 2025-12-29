# Usage Guide

This document provides example scenarios and trigger phrases that activate the gh-repo skill.

## Trigger Phrases

The skill activates when users mention:

- `git init`, `initialize git`, `initialize a repo`
- `.gitignore`, `gitignore`, `ignore file`
- `gh repo`, `github repo`, `create repo`, `new repo`
- `clone`, `fork`, `push to github`
- `github cli`, `gh cli`
- `gh auth`, `github login`, `github logout`, `authenticate github`
- `gh token`, `github token`, `check auth`, `auth status`

---

## Scenario 0: Authentication

### User Phrases

> "Login to GitHub"

> "Am I logged into GitHub?"

> "Check my GitHub auth status"

> "I need to authenticate with GitHub CLI"

> "Logout of GitHub"

> "Get my GitHub token"

> "Setup git to use GitHub credentials"

> "Add more permissions to my GitHub token"

### Expected Actions

1. Check authentication status
2. Login/logout as requested
3. Display token or configure git

### Example Interactions

**User**: Am I logged into GitHub?

**Claude**: I'll check your GitHub CLI authentication status:

```bash
gh auth status
```

Output:
```
github.com
  ✓ Logged in to github.com account username (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

You're authenticated as `username` with standard scopes.

---

**User**: Login to GitHub

**Claude**: I'll start the GitHub authentication process:

```bash
gh auth login
```

This will prompt you to:
1. Choose GitHub.com or GitHub Enterprise
2. Select HTTPS or SSH protocol
3. Authenticate via browser or paste a token

---

**User**: I need to add the delete_repo permission to my token

**Claude**: I'll refresh your credentials with the additional scope:

```bash
gh auth refresh --scopes "delete_repo"
```

This will open your browser to authorize the additional permission.

---

**User**: Setup git to use my GitHub credentials

**Claude**: I'll configure git to use GitHub CLI as the credential helper:

```bash
gh auth setup-git
```

Now git will automatically use your `gh` authentication for HTTPS operations. No more password prompts.

---

## Scenario 1: New Project Setup

### User Phrases

> "Initialize a git repo for my new project"

> "Set up git for this folder and create a GitHub repo"

> "I need a new private repo called my-app with issues enabled"

> "Create a GitHub repository for this Node.js project"

### Expected Actions

1. Run `git init`
2. Detect project type and generate appropriate `.gitignore`
3. Create initial commit
4. Create GitHub repository with specified settings
5. Push to remote

### Example Interaction

**User**: Create a new GitHub repo for this Python project. Make it private with a good .gitignore.

**Claude**: I'll set up your Python project with Git and GitHub.

```bash
# Initialize git
git init

# Create Python .gitignore
# (generates comprehensive Python template)

# Stage and commit
git add .
git commit -m "Initial commit"

# Create private GitHub repo and push
gh repo create my-python-project --private --source . --push
```

---

## Scenario 2: Generate .gitignore

### User Phrases

> "Create a .gitignore for Go"

> "I need a gitignore file for my React project"

> "Generate ignore patterns for a Node.js TypeScript app"

> "What should I put in .gitignore for Rust?"

### Expected Actions

1. Identify language/framework
2. Generate appropriate template from references
3. Write `.gitignore` file

### Example Interaction

**User**: Generate a .gitignore for my Java Maven project

**Claude**: I'll create a comprehensive .gitignore for Java with Maven:

```gitignore
# Compiled class files
*.class

# Build directories
target/
build/

# Maven
pom.xml.tag
pom.xml.releaseBackup
...
```

---

## Scenario 3: Clone and Contribute

### User Phrases

> "Fork this repo and clone it"

> "I want to contribute to owner/project"

> "Clone owner/repo so I can make changes"

> "Set me up to contribute to this open source project"

### Expected Actions

1. Fork repository (if contributing)
2. Clone to local machine
3. Set up remotes correctly
4. Create feature branch if requested

### Example Interaction

**User**: I want to contribute to facebook/react. Set me up.

**Claude**: I'll fork and clone React for you to contribute:

```bash
# Fork and clone in one command
gh repo fork facebook/react --clone

# Navigate to project
cd react

# Create a feature branch for your changes
git checkout -b my-feature
```

Your fork is ready. The original repo is set as `upstream` remote for syncing.

---

## Scenario 4: Repository Settings

### User Phrases

> "Enable wiki on my repo"

> "Turn off issues for this project"

> "Make my repo a template"

> "Add topics to my repository"

> "Change my repo to private"

### Expected Actions

1. Use `gh repo edit` with appropriate flags
2. Confirm changes

### Example Interaction

**User**: Enable discussions and disable the wiki on my-org/my-project

**Claude**: I'll update your repository settings:

```bash
gh repo edit my-org/my-project --enable-discussions --enable-wiki=false
```

Settings updated:
- Discussions: Enabled
- Wiki: Disabled

---

## Scenario 5: List and Find Repositories

### User Phrases

> "List my GitHub repos"

> "Show me all my Python repositories"

> "Find my private repos"

> "What repos do I have with the 'cli' topic?"

### Expected Actions

1. Use `gh repo list` with appropriate filters
2. Format and display results

### Example Interaction

**User**: Show me all my public Go repositories

**Claude**: I'll list your public Go repositories:

```bash
gh repo list --public --language Go --limit 50
```

| Repository | Description | Updated |
|------------|-------------|---------|
| my-cli | Command line tool | 2 days ago |
| api-server | REST API in Go | 1 week ago |
| ... | ... | ... |

---

## Scenario 6: Sync Fork with Upstream

### User Phrases

> "Sync my fork"

> "Update my fork from upstream"

> "My fork is behind, sync it"

> "Pull latest changes from the original repo"

### Expected Actions

1. Use `gh repo sync` to fast-forward from upstream
2. Report sync status

### Example Interaction

**User**: My fork of cli/cli is behind. Sync it.

**Claude**: I'll sync your fork with the upstream repository:

```bash
gh repo sync
```

Your fork has been synced with cli/cli. You're now up to date with the main branch.

---

## Scenario 7: Archive/Delete Repository

### User Phrases

> "Archive my old project"

> "Delete the test-repo repository"

> "I want to unarchive my-archived-project"

### Expected Actions

1. Confirm destructive action (especially for delete)
2. Execute archive/unarchive/delete command

### Example Interaction

**User**: Archive my-old-project, it's no longer maintained

**Claude**: I'll archive the repository. This will make it read-only but preserve all data:

```bash
gh repo archive my-old-project --yes
```

Repository archived. It's now read-only and marked as archived on GitHub.

---

## Scenario 8: From Template Repository

### User Phrases

> "Create a new repo from my template"

> "Use owner/template-repo as a template for my new project"

> "Start a new project based on the starter template"

### Expected Actions

1. Create repository using `--template` flag
2. Optionally include all branches
3. Clone if requested

### Example Interaction

**User**: Create a new repo called my-app from our company's starter-template

**Claude**: I'll create your new repository from the template:

```bash
gh repo create my-app --template my-org/starter-template --private --clone
```

Created `my-app` from template and cloned locally. The repo includes all files from the template but starts with a clean commit history.

---

## Scenario 9: Deploy Keys

### User Phrases

> "Add a deploy key for CI"

> "Set up SSH access for my deployment server"

> "List the deploy keys on my repo"

### Expected Actions

1. Add/list/delete deploy keys as requested
2. Configure write access if needed for deployments

### Example Interaction

**User**: Add a deploy key with write access for our CI server

**Claude**: I'll add a deploy key with write permissions:

```bash
gh repo deploy-key add ~/.ssh/ci_server.pub --title "CI Server" --allow-write
```

Deploy key added. Your CI server can now push to this repository.

---

## Scenario 10: Complete Project Handoff

### User Phrases

> "Handle all the git stuff for my project"

> "Set up everything for my new app - git, GitHub, the works"

> "I just want to code, you handle version control"

### Expected Actions

1. Initialize git
2. Generate appropriate .gitignore
3. Create README if missing
4. Create .env.example if environment variables detected
5. Initial commit
6. Create GitHub repo with sensible defaults
7. Push and configure repository settings

### Example Interaction

**User**: I'm starting a new TypeScript backend called pulse-api. Handle all the git and GitHub setup. Private repo, enable issues, no wiki.

**Claude**: I'll set up everything for pulse-api:

1. **Git init** with main branch
2. **Generate .gitignore** for Node.js/TypeScript
3. **Create GitHub repo** (private, issues enabled, wiki disabled)
4. **Push initial commit**

```bash
git init --initial-branch=main
# Create .gitignore (Node.js/TypeScript template)
git add .
git commit -m "Initial commit"
gh repo create pulse-api --private --source . --push
gh repo edit --enable-issues --enable-wiki=false
```

Done! Repository: https://github.com/username/pulse-api

---

## Multi-Command Workflows

### Create, Configure, and Invite Collaborator

**User**: Create a private repo called internal-tools, enable projects, and set up squash-only merging

```bash
gh repo create internal-tools --private --source . --push
gh repo edit internal-tools \
  --enable-projects \
  --enable-squash-merge \
  --enable-merge-commit=false \
  --enable-rebase-merge=false \
  --delete-branch-on-merge
```

### Fork, Branch, and PR Workflow

**User**: Fork owner/project, create a branch called fix-bug, and set me up to make a PR

```bash
gh repo fork owner/project --clone
cd project
git checkout -b fix-bug
# After changes:
git add . && git commit -m "Fix bug description"
git push -u origin fix-bug
gh pr create --title "Fix: Bug description" --body "Description of changes"
```
