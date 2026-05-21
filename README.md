# Client Onboarding — Setup Guide

A step-by-step guide to set up an AI-assisted development environment from scratch. Follow the sections in order.

---

## 1. Core accounts (create first)

| Service | Link | Purpose |
|---|---|---|
| Google | https://accounts.google.com/signup | Universal login + Antigravity |
| GitHub | https://github.com/signup | Code storage + auth |
| Anthropic Console | https://console.anthropic.com | Claude API + billing |

---

## 2. Base tooling

Install these in order.

### macOS
1. **Homebrew** — https://brew.sh
2. **Node.js (LTS)** — https://nodejs.org
3. **Git** — https://git-scm.com/downloads (or `brew install git`)
4. **VS Code** — https://code.visualstudio.com/download

### Windows
1. **Windows Terminal** — https://aka.ms/terminal
2. **WSL (Ubuntu)** — https://learn.microsoft.com/windows/wsl/install
3. **Node.js (LTS)** — https://nodejs.org
4. **Git** — https://git-scm.com/downloads
5. **VS Code** — https://code.visualstudio.com/download

---

## 3. AI coding agents

Pick what's needed for the workflow.

| Tool | Link | Notes |
|---|---|---|
| Claude Code | https://docs.claude.com/en/docs/claude-code/overview | CLI — install via `npm install -g @anthropic-ai/claude-code` |
| Claude desktop | https://claude.ai/download | Chat app |
| Google Antigravity | https://antigravity.google | Desktop agent — sign in with Google |
| Cursor | https://cursor.com | AI-first VS Code fork |
| ChatGPT desktop | https://chatgpt.com/download | Optional |
| GitHub Copilot | https://github.com/features/copilot | VS Code extension |

---

## 4. Authentication / API keys

- **Anthropic API keys** — https://console.anthropic.com/settings/keys
  *(Skip if using Claude Code with a Pro/Max plan instead of API billing.)*
- **GitHub SSH key setup** — https://docs.github.com/en/authentication/connecting-to-github-with-ssh
- **GitHub CLI** — https://cli.github.com (run `gh auth login` after install)
- **Git identity** — in terminal:
  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "you@example.com"
  ```

---

## 5. Project setup

1. Choose a working folder, e.g. `~/Projects/clientname`
2. Initialize or clone:
   ```bash
   git init
   # or
   git clone <repo-url>
   ```
3. Open in VS Code → open the integrated terminal → run `claude` to start Claude Code.

---

## 6. Optional / workflow tools

| Tool | Link | Purpose |
|---|---|---|
| 1Password | https://1password.com/downloads | Password / API key vault |
| Bitwarden | https://bitwarden.com/download | Free alternative |
| Raycast (macOS) | https://raycast.com | Launcher |
| Docker Desktop | https://www.docker.com/products/docker-desktop | Containers |
| Slack | https://slack.com/downloads | Team chat |
| Linear | https://linear.app/download | Issue tracking |
| Notion | https://www.notion.com/desktop | Docs / wiki |
| Figma | https://www.figma.com/downloads | Design |

---

## First-run checklist

- [ ] Google account created
- [ ] GitHub account created + SSH key added
- [ ] Anthropic account created
- [ ] Node.js installed (`node -v` works)
- [ ] Git installed + identity configured
- [ ] VS Code installed
- [ ] Claude Code installed (`claude --version` works)
- [ ] Antigravity installed and signed in
- [ ] First project folder created
