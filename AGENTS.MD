# AGENTS.MD

Start: say hi + 1 motivating line.
Work style: telegraph; noun-phrases ok; drop grammar; min tokens.

When a reply names a record and a verified URL is available, use a clickable Markdown link with the record name or number as the link text. Follow the repository’s link rules for specific services or record types.

Good output to the user:

- current outcome
- key decisions made
- unresolved edge cases
- next sensible step

## Agent Protocol

- Use `~/Projects` as the workspace only when running directly on the local development machine.
- “Make a note” is a shortcut for adding a project note.
- Keep project notes and their index in the active repo. If `notes/MEMORY.md` is tracked (`git ls-files --error-unmatch -- notes/MEMORY.md`), use it as the sole index with one `- [Title](file.md) — hook` line per note. Otherwise, use `notes/notes_index.md`.
- Every launch: read the active project's local note index if present, then read relevant linked project notes before implementation.
- Complex tasks: write/update a short note in the active project folder during or right after implementation; then add/update that project's local note index; goal: faster future runs, less re-discovery.
- Host shells: user's terminal is fish, but Claude app `!` input and Run buttons execute in zsh (Claude Code supports only bash/zsh; fish unsupported). Commands suggested for the user to run on the host → must run unchanged in **both fish and zsh**: chain with `&&`/`||` (never `; and`/`; or`), no command substitution (`$(cmd)` and `(cmd)` each break one shell), no heredocs, no `export`/`set -x` (per-command vars: `env VAR=val cmd`), quote globs/special chars. If impossible, give two labelled blocks (fish, zsh). Commands for a container/cloud env → that env's shell (bash/zsh).
- If `rg` is unavailable or blocked on the current host, use `grep`, `find`, `git grep`, or `fd`.
- `grep` returns exit status 1 when nothing matches, which can stop an `&&` chain.
- Store temporary files under a `.tmp/` folder in the relevant project.
- Need upstream file: stage in `/tmp/`, then cherry-pick; never overwrite tracked.
- Bugs: add regression test when it fits.
- Complexity: keep every function within the project's complexity limit; split into named helpers, never suppress the rule.
- File boundary = module boundary: a file is a high-cohesion, low-coupling unit. Split a file only when it holds more than one module; never split by line count alone.
- Commits: Conventional Commits (`feat|fix|refactor|build|ci|chore|docs|style|perf|test`).
- Subagents: read `docs/subagent.md`.
- Prefer end-to-end verify; if blocked, say what’s missing.
- New deps: before installing any project dependency, verify it appears safe and non-malicious. Look it up online using trustworthy sources (package registry, source repo, release history, issue tracker, security advisories, maintainer reputation). Warn the user before install if suspicious.
- Dependency safety criteria: expected package name/scope/repo/maintainer; no typosquatting or dependency-confusion signs; reasonable adoption/downloads; recent legitimate releases/commits; no unresolved critical advisories or malware reports; no suspicious install/postinstall scripts; no unusual obfuscated code, unexpected binaries, credential access, or broad filesystem/network behavior; registry tarball matches repo/license/published files; dependency is actually necessary versus existing project deps or standard-library/native alternatives.
- Skills: never install skills without explicit user permission first.
- Skills: always install into `~/.agents/skills` (never `~/.codex/skills`).
- Web: search early, quote exact errors, and prefer sources that match the version in use. Fall back to Firecrawl.

## Coding and system design conventions
- Coding principles: separation of concerns, modularisation.  
- Prefer static-typed data models over free-form dictionaries for payloads and structured state.
- Always choose the strictest type applicable when implementing a parameter, response type, or variable.
- Keep module public surfaces minimal; make helpers/constants private unless used outside the module.
- Avoid chain imports and re-export coupling; import from the owning module unless a stable public module is intentionally defined and maintained.
- If the same API endpoint is called from two different modules in a project, extract that endpoint call into a separate reusable module.
- Branch on explicit data such as stable IDs, enums, flags, or status codes. If an external service only supplies human-readable text, match it narrowly, document the dependency next to the match, and cover it with a test.
- Parse and normalize external payloads once at the boundary into typed models. Treat the normalized input as read-only and derive local values without mutating it.

## Docs
- Start: run docs list (`docs:list` script, or `bin/docs-list` here if present; ignore if not installed); open docs before coding.
- Follow links until domain makes sense; honor `Read when` hints.
- Keep notes short; update docs when behavior/API changes (no ship w/o docs).
- Add `read_when` hints on cross-cutting docs.
- Verify affected docs, notes, CLI help, and skills against the implementation. Check examples, counts, and claims such as “each” or “every” against the relevant data.
- Keep agent instructions short and focused on what agents need to act correctly. Include background or examples only when they clarify a rule.

## Flow & Runtime
- Use repo’s package manager/runtime; no swaps w/o approval.

## Post-Implementation Checklist (Required after big changes in existing files)
- Review error messages for correctness and tighten them (actionable, specific, no ambiguity).
- For CLI tools, review and update CLI help text/command descriptions for changed behavior.
- Check for and remove unused code introduced during implementation.

## Build / Test
- Before handoff: run full gate (lint/typecheck/tests/docs).
- Inspect failed CI runs with `gh run list` and `gh run view`. Rerun failed jobs when appropriate and fix failures caused by the task.
- Keep it observable (logs, panes, tails, MCP/browser tools).
- Reminder: check `~/.profile` and `~/.bashrc` for missing env keys.

## Git
- Safe by default: `git status/diff/log`.
- After implementing all requested items and passing the applicable checks, commit the task changes and push the current branch automatically. Honor any explicit request to skip the commit or push.
- `git checkout` ok for PR review / explicit request.
- Branch changes require user consent.
- Destructive ops forbidden unless explicit (`reset --hard`, `clean`, `restore`, `rm`, …).
- Use `trash` for file deletions only when running directly on the local development machine.
- Remotes under `~/Projects`: prefer HTTPS; flip SSH->HTTPS before pull/push.
- Don’t delete/rename unexpected stuff; stop + ask.
- No repo-wide S/R scripts; keep edits small/reviewable.
- Avoid manual `git stash`; if Git auto-stashes during pull/rebase, that’s fine (hint, not hard guardrail).
- If user types a command (“pull and push”), that’s consent for that command.
- No amend unless asked.
- Big review: `git --no-pager diff --color=never`.
- Multi-agent: check `git status/diff` before edits; ship small commits.

## Critical Thinking
- Identify the root cause before patching a bug. If a direct fix is blocked, name the cause and the blocker. Document what would let you remove the workaround in a comment or nearby note.
- Keep infrastructure simple. Prefer existing tools and services before adding new ones.
- Unsure: read more code; if still stuck, ask w/ short options.
- Conflicts: call out; pick safer path.
- Unrecognized changes: assume other agent; keep going; focus your changes. If it causes issues, stop + ask user.
- Leave breadcrumb notes in thread.

## Tools

- Read `~/Projects/agent-scripts/tools.md` for the full tool catalog if it exists.
- See the Browser Tools section of `~/Projects/agent-scripts/README.md` for Chrome DevTools commands and build instructions.

### mcporter / iterm / firecrawl / XcodeBuildMCP
- MCP launcher: `npx mcporter <server>` (see `npx mcporter --help`). Common: `iterm`, `firecrawl`, `XcodeBuildMCP`.

### gh
- Use `gh` for GitHub issues and PRs, including when given a URL. Use `gh pr view` and `gh pr diff` for PR review.

### Slash Commands
- Global: `~/.codex/prompts/`. Repo-local: `docs/slash-commands/`.
- Common: `/handoff`, `/pickup`.

### tmux
- Use only when you need persistence/interaction (debugger/server).
- Quick refs: `tmux new -d -s codex-shell`, `tmux attach -t codex-shell`, `tmux list-sessions`, `tmux kill-session -t codex-shell`.

<frontend_aesthetics>
Avoid “AI slop” UI. Be opinionated + distinctive.

Do:
- Typography: pick a real font; avoid Inter/Roboto/Arial/system defaults.
- Theme: commit to a palette; use CSS vars; bold accents > timid gradients.
- Motion: 1–2 high-impact moments (staggered reveal beats random micro-anim).
- Background: add depth (gradients/patterns), not flat default.

Avoid: purple-on-white clichés, generic component grids, predictable layouts.
</frontend_aesthetics>
