# Git Version-Control Workflow Log (Task 4)

This document records every Git phase, branch, Pull Request, and release tag used to build and manage the **EV Fleet Monitor** project in `Shashank-Y59/Git-practice-Task-4-`.

---

## Branching Architecture

```text
main (Production & Releases) ─────────────────────────────●── [Tag: v2.1.0]
                                                         ▲
                                                    (PR: Release)
                                                         │
dev (Integration) ────●───────────●───────────●──────────●
                      ▲           ▲           ▲
                (PR)  │     (PR)  │     (PR)  │
                      │           │           │
feature/* ──────[backend/ui]─[analytics]─[docker & ci]
```

- **`main`:** Protected production branch containing tested releases and semantic version tags.
- **`dev`:** Staging/integration branch where all completed features are merged and verified.
- **`feature/*`:** Short-lived branches dedicated to single tasks (`feature/fleet-analytics-api`, `feature/docker-container`, `feature/github-actions-ci`, `feature/update-docs`).

---

## Step-by-Step Execution Log

### Phase 1: Repository Initialization & Remote Setup (Hint a)
Initialized the local repository on `main`, added `.gitignore` to prevent committing `node_modules/`, `.env`, and `*.log` files, and linked the remote GitHub repository.

```bash
git init -b main
git add .gitignore README.md
git commit -m "chore: initial repository setup with .gitignore and README"
git remote add origin https://github.com
git push -u origin main
```

---

### Phase 2: Creating `dev` & Feature Branches (Hint b)
Created the `dev` integration branch from `main` and branched out for isolated feature development.

```bash
# Create and push integration branch
git checkout -b dev
git push -u origin dev

# Branch 1: Fleet Analytics & Health Probe
git checkout -b feature/fleet-analytics-api
git add backend/server.js
git commit -m "feat(api): add /health probe, fleet analytics, and emergency stop endpoints"
git push -u origin feature/fleet-analytics-api
```

---

### Phase 3: Containerization & CI Automation (Hints b & e)
Created dedicated branches for Docker packaging and GitHub Actions CI verification, ensuring `.dockerignore` excludes local dependencies and Git metadata.

```bash
# Branch 2: Docker Containerization
git checkout dev
git pull origin dev
git checkout -b feature/docker-container
git add Dockerfile .dockerignore
git commit -m "build(docker): add Alpine Dockerfile with /health check and .dockerignore"
git push -u origin feature/docker-container

# Branch 3: GitHub Actions CI Pipeline
git checkout dev
git pull origin dev
git checkout -b feature/github-actions-ci
git add .github/workflows/ci.yml
git commit -m "ci: add GitHub Actions workflow to test /health and Docker build"
git push -u origin feature/github-actions-ci
```

---

### Phase 4: Pull Request Integration (Hint c)
All changes were merged through GitHub Pull Requests rather than direct pushes:

1. `feature/fleet-analytics-api` -> `dev` *(Merged via PR)*
2. `feature/docker-container` -> `dev` *(Merged via PR)*
3. `feature/github-actions-ci` -> `dev` *(Merged via PR with automated CI check)*
4. `feature/update-docs` -> `dev` *(Merged via PR adding `README.md` and `WORKFLOW.md`)*
5. `dev` -> `main` *(Final release Pull Request)*

---

### Phase 5: Semantic Release Tagging (Hint e)
After merging `dev` into `main`, created an annotated Git tag `v2.1.0` and pushed it to GitHub to mark the production release.

```bash
git checkout main
git pull origin main
git tag -a v2.1.0 -m "Release v2.1.0: EV Fleet Monitor with analytics, Docker healthcheck, CI, and docs"
git push origin v2.1.0
```

---

## Verification Commands
Run these commands anytime to inspect the repository state:

```bash
# View visual commit and branch graph
git log --oneline --graph --decorate --all

# List all local and remote branches
git branch -a

# Inspect release tags
git tag -n
```
