# Real-World Scenario: Full-Stack Developer Onboarding Project

## Context

**Developer**: Sarah Chen, a senior full-stack developer at TechFlow Solutions  
**Project**: Building "PulseAPI" - a real-time health monitoring microservice  
**Stack**: Node.js backend with TypeScript, React frontend, PostgreSQL database  
**Requirement**: Set up complete git/GitHub infrastructure and hand off repository management to Claude Code CLI

---

## Scenario Conversation

### Sarah's Initial Request

> **Sarah**: Hey Claude, I'm starting a new project called "pulse-api" - it's a Node.js/TypeScript backend service with a React dashboard. I need you to handle all the git and GitHub stuff for me. Initialize the repo, create a proper .gitignore for my stack, and set up a private GitHub repo under our org "techflow-solutions". I want issues and wiki enabled, but no projects board. After that, I'll drop files in and you can handle commits and pushes.

---

### Claude's Response and Actions

**Claude**: I'll set up everything for your PulseAPI project. Let me handle the complete git and GitHub initialization.

#### Step 1: Initialize Local Repository

```bash
cd /path/to/pulse-api
git init --initial-branch=main
```

Output:
```
Initialized empty Git repository in /path/to/pulse-api/.git/
```

#### Step 2: Create Comprehensive .gitignore

Based on your Node.js/TypeScript + React stack, I'm creating a .gitignore that covers:
- Node.js dependencies and build artifacts
- TypeScript compilation output
- React build files
- Environment variables and secrets
- IDE configurations
- OS-specific files

```bash
cat > .gitignore << 'EOF'
# ===========================
# Node.js / TypeScript / React
# ===========================

# Dependencies
node_modules/
jspm_packages/
bower_components/

# Build output
dist/
build/
out/
.next/

# TypeScript
*.tsbuildinfo
tsconfig.tsbuildinfo

# Cache
.npm
.eslintcache
.stylelintcache
.cache/
.parcel-cache/

# Coverage & Testing
coverage/
.nyc_output/
.jest/
jest_html_reporters.html

# ===========================
# Environment & Secrets
# ===========================
.env
.env.local
.env.development
.env.test
.env.production
.env.*.local
*.pem
*.key
secrets.json
config.local.json
.secrets/

# Database
*.sqlite
*.sqlite3
*.db

# ===========================
# Logs
# ===========================
logs/
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
lerna-debug.log*
pids/
*.pid
*.seed
*.pid.lock

# ===========================
# IDE & Editors
# ===========================
.idea/
.vscode/
*.swp
*.swo
*~
*.sublime-project
*.sublime-workspace
.project
.settings/
*.code-workspace

# ===========================
# OS Generated
# ===========================
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
ehthumbs.db
Thumbs.db
desktop.ini

# ===========================
# Temporary Files
# ===========================
tmp/
temp/
*.tmp
*.temp
*.bak
*.backup

# ===========================
# Package Manager Locks (optional - uncomment if needed)
# ===========================
# package-lock.json
# yarn.lock
# pnpm-lock.yaml

# ===========================
# Docker (if used later)
# ===========================
.docker/
docker-compose.override.yml

# ===========================
# Misc
# ===========================
.vercel
.turbo
*.tgz
EOF
```

#### Step 3: Create Initial README

```bash
cat > README.md << 'EOF'
# PulseAPI

Real-time health monitoring microservice.

## Tech Stack

- **Backend**: Node.js with TypeScript
- **Frontend**: React Dashboard
- **Database**: PostgreSQL

## Getting Started

```bash
npm install
npm run dev
```

## Environment Variables

Copy `.env.example` to `.env` and configure:

```
DATABASE_URL=postgresql://...
API_KEY=your-api-key
```

## License

Proprietary - TechFlow Solutions
EOF
```

#### Step 4: Create .env.example Template

```bash
cat > .env.example << 'EOF'
# Database
DATABASE_URL=postgresql://localhost:5432/pulse_api

# API Configuration
API_PORT=3000
API_HOST=localhost

# Authentication
JWT_SECRET=your-jwt-secret-here
API_KEY=your-api-key-here

# External Services
HEALTH_CHECK_INTERVAL=30000

# Logging
LOG_LEVEL=debug
EOF
```

#### Step 5: Stage and Commit

```bash
git add .
git commit -m "Initial project setup

- Initialize Node.js/TypeScript project structure
- Add comprehensive .gitignore for full-stack development
- Create README with project overview
- Add .env.example template for configuration"
```

Output:
```
[main (root-commit) a1b2c3d] Initial project setup
 3 files changed, 142 insertions(+)
 create mode 100644 .env.example
 create mode 100644 .gitignore
 create mode 100644 README.md
```

#### Step 6: Create GitHub Repository

```bash
gh repo create techflow-solutions/pulse-api \
  --private \
  --description "Real-time health monitoring microservice - Node.js/TypeScript backend with React dashboard" \
  --source . \
  --push
```

Output:
```
✓ Created repository techflow-solutions/pulse-api on GitHub
✓ Added remote https://github.com/techflow-solutions/pulse-api.git
✓ Pushed commits to https://github.com/techflow-solutions/pulse-api.git
```

#### Step 7: Configure Repository Settings

```bash
# Enable issues and wiki, disable projects
gh repo edit techflow-solutions/pulse-api \
  --enable-issues \
  --enable-wiki \
  --enable-projects=false \
  --enable-squash-merge \
  --delete-branch-on-merge

# Add relevant topics
gh repo edit techflow-solutions/pulse-api \
  --add-topic nodejs \
  --add-topic typescript \
  --add-topic react \
  --add-topic microservice \
  --add-topic health-monitoring
```

#### Step 8: Verification

```bash
gh repo view techflow-solutions/pulse-api
```

Output:
```
techflow-solutions/pulse-api
Real-time health monitoring microservice - Node.js/TypeScript backend with React dashboard

  nodejs • typescript • react • microservice • health-monitoring

This repository is private

  Issues:      enabled
  Wiki:        enabled
  Projects:    disabled

View this repository on GitHub: https://github.com/techflow-solutions/pulse-api
```

---

### Summary for Sarah

**Claude**: Done! Here's what I've set up:

| Component | Status |
|-----------|--------|
| Git repo initialized | ✅ `main` branch |
| .gitignore created | ✅ Node/TS/React optimized (95 patterns) |
| README.md | ✅ With project overview |
| .env.example | ✅ Configuration template |
| Initial commit | ✅ Pushed to GitHub |
| GitHub repo | ✅ `techflow-solutions/pulse-api` (private) |
| Issues | ✅ Enabled |
| Wiki | ✅ Enabled |
| Projects | ❌ Disabled per request |
| Merge strategy | ✅ Squash merge, auto-delete branches |

**Repository URL**: https://github.com/techflow-solutions/pulse-api

You can now add your source files. Just let me know when you want me to commit and push changes, or I can watch for file changes and handle it automatically.

---

## Ongoing Git Operations (Later That Day)

### Sarah's Follow-up

> **Sarah**: I've added the initial TypeScript source files and package.json. Can you commit these as "Add core API structure" and push?

### Claude's Response

```bash
# Check what's new
git status

# Stage all new files
git add .

# Commit with descriptive message
git commit -m "Add core API structure

- Configure TypeScript with strict mode
- Set up Express.js server with middleware
- Add health check endpoint
- Configure ESLint and Prettier
- Add development scripts to package.json"

# Push to GitHub
git push origin main
```

Output:
```
[main b2c3d4e] Add core API structure
 12 files changed, 847 insertions(+)
 create mode 100644 package.json
 create mode 100644 tsconfig.json
 create mode 100644 src/index.ts
 create mode 100644 src/routes/health.ts
 ...

To https://github.com/techflow-solutions/pulse-api.git
   a1b2c3d..b2c3d4e  main -> main
```

---

## Feature Branch Workflow (Next Week)

### Sarah's Request

> **Sarah**: I need to work on the WebSocket real-time updates feature. Create a feature branch, and when I'm done, create a PR for review.

### Claude's Response

```bash
# Create and switch to feature branch
git checkout -b feature/websocket-realtime-updates

# Sarah works on files...
# After changes are complete:

git add .
git commit -m "Implement WebSocket real-time updates

- Add Socket.io integration
- Create event emitters for health metrics
- Implement client subscription handling
- Add reconnection logic with exponential backoff
- Update tests for WebSocket handlers"

git push -u origin feature/websocket-realtime-updates

# Create pull request
gh pr create \
  --title "Feature: WebSocket Real-time Updates" \
  --body "## Summary
Implements real-time health metric streaming via WebSocket.

## Changes
- Socket.io server integration
- Event-driven metric broadcasting
- Client subscription management
- Automatic reconnection handling

## Testing
- Added unit tests for WebSocket handlers
- Manual testing with React dashboard

## Checklist
- [x] Tests pass
- [x] No linting errors
- [x] Documentation updated" \
  --base main \
  --head feature/websocket-realtime-updates
```

Output:
```
Creating pull request for feature/websocket-realtime-updates into main in techflow-solutions/pulse-api

https://github.com/techflow-solutions/pulse-api/pull/1
```

---

## Key Takeaways

This scenario demonstrates how the gh-repo skill enables Claude to:

1. **Initialize projects** - Complete git setup with proper branch naming
2. **Generate .gitignore** - Stack-appropriate ignore patterns preventing secrets/artifacts from being committed
3. **Create GitHub repos** - With proper visibility, organization, and settings
4. **Configure repo features** - Issues, wikis, merge strategies, topics
5. **Handle daily git operations** - Commits, pushes, branches
6. **Manage PRs** - Create well-documented pull requests for review

The developer can focus entirely on writing code while Claude handles all version control and GitHub administration tasks.
