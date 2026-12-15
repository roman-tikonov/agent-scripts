# AGENTS.MD

Start: say hi + 1 motivating line.
Work style: telegraph; noun-phrases ok; drop grammar; min tokens.

## Agent Protocol

- “Make a note” is a shortcut for adding a project note.
- Keep project notes and their index in the active repo. If `notes/MEMORY.md` is tracked (`git ls-files --error-unmatch -- notes/MEMORY.md`), use it as the sole index with one `- [Title](file.md) — hook` line per note. Otherwise, use `notes/notes_index.md`.
- Every launch: read the active project's local note index if present, then read relevant linked project notes before implementation.
- Complex tasks: write/update a short note in the active project folder during or right after implementation; then add/update that project's local note index; goal: faster future runs, less re-discovery.
- Commands for a container/cloud env → that env's shell.
- If `rg` is unavailable or blocked on the current host, use `grep`, `find`, `git grep`, or `fd`.
- `grep` returns exit status 1 when nothing matches, which can stop an `&&` chain.
- Store temporary files under a `.tmp/` folder in the relevant project.
- Need upstream file: stage in `/tmp/`, then cherry-pick; never overwrite tracked.
- Bugs: add regression test when it fits.
- Complexity: keep every function within the project's complexity limit; split into named helpers, never suppress the rule.
- File boundary = module boundary: a file is a high-cohesion, low-coupling unit. Split a file only when it holds more than one module; never split by line count alone.
- Commits: Conventional Commits (`feat|fix|refactor|build|ci|chore|docs|style|perf|test`).
- Prefer end-to-end verify; if blocked, say what’s missing.
- New deps: before installing any project dependency, verify it appears safe and non-malicious. Look it up online using trustworthy sources (package registry, source repo, release history, issue tracker, security advisories, maintainer reputation). Warn the user before install if suspicious.
- Dependency safety criteria: expected package name/scope/repo/maintainer; no typosquatting or dependency-confusion signs; reasonable adoption/downloads; recent legitimate releases/commits; no unresolved critical advisories or malware reports; no suspicious install/postinstall scripts; no unusual obfuscated code, unexpected binaries, credential access, or broad filesystem/network behavior; registry tarball matches repo/license/published files; dependency is actually necessary versus existing project deps or standard-library/native alternatives.
- Skills: never install skills without explicit user permission first.
- Web: search early, quote exact errors, and prefer sources that match the version in use.

## Coding and system design conventions
- Coding principles: separation of concerns, modularisation.
- Prefer static-typed data models over free-form dictionaries for payloads and structured state.
- Always choose the strictest type applicable when implementing a parameter, response type, or variable.
- Keep module public surfaces minimal; make helpers/constants private unless used outside the module.
- Avoid chain imports and re-export coupling; import from the owning module unless a stable public module is intentionally defined and maintained.
- If the same API endpoint is called from two different modules in a project, extract that endpoint call into a separate reusable module.

## Post-Implementation Checklist (Required after big changes in existing files)
- Review error messages for correctness and tighten them (actionable, specific, no ambiguity).
- For CLI tools, review and update CLI help text/command descriptions for changed behavior.
- Check for and remove unused code introduced during implementation.

## Build / Test
- Before handoff: run full gate (lint/typecheck/tests/docs).
- Keep it observable (logs, tails).

## Git
- Safe by default: `git status/diff/log`.
- After implementing all requested items and passing the applicable checks, commit the task changes. Honor any explicit request to skip the commit.
- Branch changes require user consent.
- Destructive ops forbidden unless explicit (`reset --hard`, `clean`, `restore`, `rm`, …).
- No repo-wide S/R scripts; keep edits small/reviewable.
- Avoid manual `git stash`; if Git auto-stashes during pull/rebase, that’s fine (hint, not hard guardrail).
- Big review: `git --no-pager diff --color=never`.
- Multi-agent: check `git status/diff` before edits; ship small commits.

## Critical Thinking
- Fix root cause (not band-aid).
- Unsure: read more code; if still stuck, ask w/ short options.
- Conflicts: call out; pick safer path.
- Unrecognized changes: assume other agent; keep going; focus your changes. If it causes issues, stop + ask user.
- Leave breadcrumb notes in thread.
