<div align="center">

```
 ██████╗ ██╗████████╗██╗  ██╗██╗   ██╗██████╗
██╔════╝ ██║╚══██╔══╝██║  ██║██║   ██║██╔══██╗
██║  ███╗██║   ██║   ███████║██║   ██║██████╔╝
██║   ██║██║   ██║   ██╔══██║██║   ██║██╔══██╗
╚██████╔╝██║   ██║   ██║  ██║╚██████╔╝██████╔╝
 ╚═════╝ ╚═╝   ╚═╝   ╚═╝  ╚═╝ ╚═════╝ ╚═════╝
```

# Technical Workshop

**INUNITY**

[![GitHub](https://img.shields.io/badge/GitHub-Workshop-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com)
[![Level](https://img.shields.io/badge/Level-Beginner_Friendly-22c55e?style=for-the-badge)](.)
[![Mode](https://img.shields.io/badge/Mode-Hands--On-3b82f6?style=for-the-badge)](.)
[![Focus](https://img.shields.io/badge/Focus-Version_Control-f97316?style=for-the-badge)](.)

<br/>

> *"We build technology that serves people — not just portfolios."*

</div>

---

## ⚡ Overview

This workshop is your **zero-to-functional** guide to Git & GitHub — the backbone of every real-world software project. Whether you're building alone or with a team of 50, version control is non-negotiable.

By the end of this session, you'll stop emailing yourself code and start shipping like a developer.

---

## 🧭 What You'll Learn

| # | Topic | Why It Matters |
|---|-------|---------------|
| 1 | Why GitHub exists | Understand the problem it solves |
| 2 | Repos & Commits | The atomic unit of every project |
| 3 | Branching | Build features without breaking things |
| 4 | Pull Requests | How teams review and ship code |
| 5 | Core Git commands | Your daily toolkit |
| 6 | Real-world collaboration | How it works in industry |

---

## ⚙️ Setup Guide

> Complete all 4 steps before the hands-on session begins.

### 1 — Install Git

Download: **https://git-scm.com/**

Verify the install:

```bash
git --version
# Expected: git version 2.x.x
```

---

### 2 — Configure Your Identity

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

# Confirm settings
git config --list
```

---

### 3 — Create a GitHub Account

👉 [https://github.com](https://github.com)

Use your **personal email** — this account follows you throughout your career.

---

### 4 — Install VS Code *(Recommended)*

👉 [https://code.visualstudio.com](https://code.visualstudio.com)

Install the **GitLens** extension for a supercharged Git experience inside your editor.

---

## 🧠 Core Concepts

### Git vs GitHub

```
┌─────────────────────────────┬──────────────────────────────────┐
│           GIT               │            GITHUB                │
├─────────────────────────────┼──────────────────────────────────┤
│  Local version control      │  Cloud platform for Git repos    │
│  Works completely offline   │  Collaboration & code review     │
│  Tracks every file change   │  Issue tracking, CI/CD, Pages    │
│  Lives on your machine      │  Social network for developers   │
└─────────────────────────────┴──────────────────────────────────┘
```

**Analogy:** Git is the engine. GitHub is the road.

---

### Repository States

```
📁 Normal Folder          →   No tracking
       ↓  git init
💻 Local Repository       →   Git is watching
       ↓  git push
☁️  Remote Repository     →   Live on GitHub
```

---

### The 3 Pillars

```
📸 COMMIT          🌿 BRANCH           🔁 PULL REQUEST
──────────         ──────────          ───────────────
Snapshot of        Parallel            Code review &
your code at       workspace for       merge process
a moment in        a feature or fix    between branches
time
```

---

## 💻 Essential Git Commands

```bash
# ── Repository Setup ──────────────────────────────────────────
git init                    # Turn any folder into a Git repo
git clone <url>             # Copy a remote repo to your machine

# ── Daily Workflow ────────────────────────────────────────────
git status                  # See what's changed
git add .                   # Stage everything
git add <file>              # Stage a specific file
git commit -m "feat: add login page"   # Save a snapshot

# ── Remote Sync ───────────────────────────────────────────────
git push                    # Upload commits to GitHub
git pull                    # Fetch + merge latest changes
git fetch                   # Download without merging

# ── Branching ─────────────────────────────────────────────────
git branch                  # List all branches
git checkout -b feature-xyz # Create + switch to new branch
git merge feature-xyz       # Merge branch into current
git branch -d feature-xyz   # Delete a merged branch

# ── Inspection ────────────────────────────────────────────────
git log --oneline           # Compact commit history
git diff                    # See unstaged changes
```

---

## 🌿 Branching Workflow

```
main ──●──────────────────────────────●── stable production
       │                              ↑
       └──● feature/login ──●──●──●──┘   (pull request)
```

```bash
# Start a new feature
git checkout -b feature/user-auth

# ... write your code ...

git add .
git commit -m "feat: implement JWT authentication"
git push origin feature/user-auth

# Then open a Pull Request on GitHub ↑
```

**Why branch?** You protect `main` from half-finished code. Your team can keep shipping while you build.

---

## 🔁 Pull Request Workflow

```
  1. 🌿 Create branch        →  git checkout -b feature-name
  2. 💾 Make commits         →  git commit -m "..."
  3. 🚀 Push to GitHub       →  git push origin feature-name
  4. 🔁 Open Pull Request    →  via GitHub UI
  5. 👀 Code Review          →  teammates leave comments
  6. ✅ Merge & Delete       →  squash + merge into main
```

> Pull Requests aren't just about merging — they're about **communication**.

---

## ⚠️ Common Mistakes (and Fixes)

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| Forgetting to `git pull` before starting work | Always pull first: `git pull origin main` |
| Vague commit messages like `"fix"` or `"update"` | Use semantic commits: `"fix: resolve null pointer in auth"` |
| Committing directly to `main` | Always work on a feature branch |
| No README in your repo | A README is the face of your project — write it |
| Committing `node_modules` or `.env` | Add a `.gitignore` immediately |

---

## ✅ The Golden Workflow

```
PULL  →  BRANCH  →  CODE  →  COMMIT  →  PUSH  →  PR
  ↑                                               ↓
  └──────────── repeat after merge ───────────────┘
```

1. **Pull** — get the latest code
2. **Branch** — isolate your work
3. **Code** — build the feature
4. **Commit** — save meaningful checkpoints
5. **Push** — share your branch
6. **PR** — get it reviewed and merged

---

## 🧪 Hands-On Activity

### Mission: Ship Your First Repository

```bash
# Step 1 — Create a repo on github.com (click "New")

# Step 2 — Clone it to your machine
git clone https://github.com/your-username/your-repo.git
cd your-repo

# Step 3 — Create a file
echo "# My First Repo" > README.md
echo "Hello, Git!" >> README.md

# Step 4 — Stage and commit
git add .
git commit -m "feat: initial commit with README"

# Step 5 — Push to GitHub
git push origin main

# Step 6 — Visit your repo on GitHub and see it live 🎉
```

**Bonus Challenge:** Create a new branch, make a change, and open your first Pull Request.

---

## 🎮 Learn Git the Fun Way — Gitopia

<div align="center">

**[🚀 github.com/sathwikshetty0/Gitopia](https://github.com/sathwikshetty0/Gitopia)**

</div>

Gitopia transforms Git learning into a **hacker-themed mission game**. Forget passive documentation — here you learn by *doing* inside a live terminal environment.

```
┌──────────────────────────────────────────────────────────────┐
│  GITOPIA  ▓  MISSION CONTROL  ▓  TERMINAL ONLINE            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  > git init                        [XP +10]  ████░░░  LVL 1 │
│  > git add .                       [XP +10]  ████░░░  LVL 1 │
│  > git commit -m "first mission"   [XP +25]  ██████░  LVL 2 │
│  > git push origin main            [XP +50]  ████████ LVL 3 │
│                                                              │
│  🏆 Badge Unlocked: First Commit                            │
│  🔓 New Module: Branching & Merging                         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**What makes it different:**

- **Real Git commands** — run actual Git in a simulated terminal, not multiple-choice quizzes
- **Live commit graph** — watch your branch tree update in real time as you work
- **XP & badges** — earn points and unlock achievements as you progress
- **Progression tree** — modules unlock sequentially: init → commit → branch → merge → PR
- **Cyberpunk aesthetic** — dark terminal UI, neon green accents, glassmorphism panels, and pixel fonts inspired by Hacknet and GitHub CLI

> Built for learners who think docs are boring and tutorials move too slow.


---

## 📢 Share Your Feedback

Your input shapes the next workshop.

- ⭐ What clicked for you today?
- 🔧 What could be explained better?
- 💡 What topic should we cover next?

---

<div align="center">

## 🙌 Found this useful?

**Star the repo · Fork it · Share it · Contribute to it**

`git commit -m "start: my dev journey begins today"`

---

*Building technology that serves people.*

</div>
