---
name: checkout-repo
description: Build background on a whole repo/project before starting work. Broader than checkout-branch (which only reviews git state), this reads the docs, tech stack, structure, and how to run/test the project for Claude's own context, and doesn't report it back. All read-only. Use when the user says "checkout repo" or "cr" (short alias, same thing) or is starting work in an unfamiliar repo and needs background on its tech stack, structure, and how to run it.
---

# Checkout repo (project onboarding)

When the user says **"checkout repo"**, build a mental model of the project in the current working directory so we're ready to work. Everything here is read-only.

Distinct from `checkout-branch`: that skill only orients on git state. This one
orients on the *whole project*. Do the git step here too, but the focus is
understanding what the project is and how it works.

All steps run in the current working directory.

## Fast path: repo.md

Check for `repo.md` at the repo root first (it's gitignored globally, so its absence is normal for a repo you haven't checked out before). If it exists, read it, that covers "What is this project?" and "Tech stack and how it's run" below in one read. Still run the **Structure** step and compare it to `repo.md`: if the dirs or commands it lists no longer match, flag it as stale in the reply. Then do the **Git state** step.

If `repo.md` doesn't exist, fall back to normal behavior: read through the repo yourself (README, manifest, structure, below) to get a sense of what kind of repo this is, same as you would with no skill at all. Then write `repo.md` (see **Writing repo.md** at the end) so the next checkout is instant.

## What is this project?

Read these if present (skip silently if absent): `README.md`, `docs/`, `.gitignore`, `things_to_know.md`. These give purpose and any project-specific working rules, follow those rules for the rest of the session. Note: `things_to_know.md` is the user's own freeform personal notes, distinct from `repo.md`, don't copy it verbatim into `repo.md`.

## Tech stack and how it's run

Find and read the manifest for the language:
- JS/TS: `package.json` (note `scripts`, deps; package manager via lockfile:
  `pnpm-lock.yaml` / `yarn.lock` / `package-lock.json`)
- Python: `pyproject.toml`: check for `uv.lock`, which means the project uses
  **uv** (`uv sync` to install, `uv run` to run). Also `requirements.txt` /
  `setup.py` on older projects.
- Also check: `Makefile`, `docker-compose*.yml`, `.github/workflows/` for
  build/test/run commands.

If the repo is split into `frontend/` and `backend/` folders, the manifest lives inside each of those, not at root, check both and note both stacks.

## Structure

Check `ls -d .git` first. If it succeeds: `git ls-files | head -100`. If it fails (git not initialized): `ls` the top level plus one or two levels of the main source dir instead, to learn the layout and entry points. Don't read every file, sample the important ones.

## Git state

Only when git is initialized, check with `ls -d .git` first. If that fails, skip this whole step silently, say nothing about git in the summary.

`git branch --show-current`, `git log --oneline -10`, `git status -sb`. Note the current branch, recent work, uncommitted changes, for your own context only. Don't report them back.

## Reply

The reading is for you, not the user. Don't tell them what the project is, its stack, its structure, how to run it, or its git state.

Reply with only the flags that apply, one line each:
- `repo.md` looks stale
- Missing standard files. Note the gap so a separate skill can fix it, don't fix it here.
- Anything else that needs their attention before work starts

Then ask what we're working on. If nothing needs flagging, the whole reply is that question.

## Writing repo.md

Only when `repo.md` didn't already exist and you did the full exploration. Write `repo.md` at the repo root, no intro/meta paragraph, start straight with `# repo.md (<repo-name>)` as the title, then these sections:

- **What this is**: one or two sentences, purpose only. Lead with a one-line **Visibility:** `Public`/`Private` (via `gh repo view --json visibility`) or local only if there's no remote.
- **Tech stack**: language, framework, package manager, notable deps
- **Structure**: key dirs and what lives in each, entry points
- **How to run / build**: dev/build/start/test commands
- **Anything unusual**: only things that would surprise someone (architecture quirks, missing test suite, non-standard layout). Skip the section content if nothing qualifies.

Keep it short and scannable. It gets read at the start of every checkout, so it should take seconds to read: 100 lines max, one line per directory or command, no prose paragraphs, no file listings. If it's easy to find in the README or code, leave it out.

Leave out git state (branch, commits, uncommitted changes), that's always live and would go stale. No dates or timestamps anywhere in the file (no "last updated"), nothing refreshes them. Leave out personal/freeform content from `things_to_know.md`, `repo.md` is structural orientation for Claude, not the user's notes. In the reply to the user (not in the file itself), flag that `repo.md` was created so they know it exists and is gitignored globally.

## Rules
- Read-only only, except writing `repo.md` itself when it didn't already exist. Never edit other files, run builds, or install anything during checkout.
- Never repeat what you read back to the user. Flags only, then the question.
- `repo.md` is a quick-orientation file. When updating it, trim as much as you add.
- If `repo.md` looks stale against what you're seeing (e.g. structure changed, deps don't match), say so and offer to regenerate it, don't silently trust it.
