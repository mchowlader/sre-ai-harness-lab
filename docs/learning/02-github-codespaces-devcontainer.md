# 02 — GitHub Codespaces & `.devcontainer` Sandbox (`Phase 0.2`)

**Date:** 2026-12-03  
**Scope:** `Step 0.2` (`Lightweight GitHub Codespaces Sandbox`)  
**Workspace:** `sre-ai-harness-lab` (`dev` branch)

---

## 1. Simple Core Theory & Mental Model

### What Is GitHub Codespaces?
- **Plain Words:** GitHub Codespaces is a temporary, pre-configured **Linux computer inside GitHub's cloud** (a Docker container hosted on a cloud VM) that you operate directly from Chrome (VS Code + bash terminal).
- **DevOps Analogy:** It combines a `Dockerfile` / `docker-compose.yml` dev environment with a remote IDE—similar to GitHub Actions runners, except interactive.

### What `.devcontainer/devcontainer.json` Does
- Acts as the **cloud workspace blueprint**:
  - Boots Microsoft's `python:1-3.12-bookworm` Linux image (pre-cached on GitHub for fast startup).
  - Installs `uv` (`ghcr.io/devcontainers-extra/features/uv:1`) and `gh` (`ghcr.io/devcontainers/features/github-cli:1`).
  - Automatically executes `postCreateCommand: "uv sync"` on container creation so dependencies install immediately into the cloud `.venv/`.

### `pyproject.toml`, `uv.lock`, and `.venv/` Flow
- `pyproject.toml` declares loose minimum bounds (e.g., `httpx>=0.29.0`, like `.csproj`).
- `uv sync` resolves compatible versions, installs packages into `.venv/` **strictly inside the cloud container** (ignored by `.gitignore`, consuming **0 MB** on the local Windows SSD), and generates `uv.lock` with exact tested versions.
- `uv sync --locked` is a strict CI/production guard that fails loudly if `uv.lock` is missing or out of sync—so initial bootstrap uses plain `uv sync` until `uv.lock` exists.
- **Stop vs. Delete vs. Git:** Anything committed and pushed (`git push`) stays safe on GitHub forever. **Stopping** a Codespace pauses billing on the free 120 core-hours/month quota while preserving uncommitted files (`uv.lock`); **deleting** removes the cloud container.

```text
[Windows IDE: Edit Files] ──(/git-ship)──► [GitHub Repo: dev branch]
                                                   │
                                  (Create codespace on dev)
                                                   ▼
                                     [GitHub Cloud VM (Linux)]
                                      ├── Reads .devcontainer/devcontainer.json
                                      ├── Installs Python 3.12 + uv + gh CLI
                                      ├── Runs `uv sync` -> builds .venv/ + uv.lock
                                      └── Ready to run Phase 0-5 Python code
```

---

## 2. Hands-On Practice & Commands

### Files Created / Updated
- `.devcontainer/devcontainer.json` — Cloud container image, `uv` + `gh` features, `postCreateCommand: "uv sync"`, and VS Code Python/Ruff settings.
- `docs/LEARNING_PLAN.md` — Marked Step `0.2` as `[x]`.

### Local Validation & Ship to `origin/dev`
```powershell
python -m json.tool ".devcontainer/devcontainer.json"
# Output: valid JSON (exit code 0)

# Shipped via /git-ship to origin/dev (commit 79faad9):
git add -A
git commit -m "chore(phase0): initialize python hygiene, devcontainer, and learning plan"
git push -u origin dev
```

### Live Verification Inside GitHub Codespaces (`solid-fishstick`)
```bash
python --version && uv --version && uv run python -c "import httpx, pydantic; print('DEPS OK')"
# Observed Output:
# Python 3.12.11
# uv 0.13.12 (x86_64-unknown-linux-gnu)
# DEPS OK
```
- Also observed in Codespaces Explorer: `.venv/` grayed out (ignored by `.gitignore`) and `uv.lock` generated as untracked (`U`) by `uv sync`.
