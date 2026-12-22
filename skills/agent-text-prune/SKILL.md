---
name: agent-text-prune
description: "Prune agent docs: AGENTS.md, skills, rules into tests/lints; blinded ablation decides what prose stays."
---

# Agent Text Prune

Audit every piece of agent-facing prose in a repo, move what a machine can check into code, delete what only restates, then prove with a pre-registered, blinded ablation which remaining text earns its context window. Output: one PR with the checks, the cuts, and a report note.

Budget: half a day of agent time; the eval costs roughly 5–15 USD in executor runs. Ask the owner before spending more than that, and before running against anything with live credentials.

## 1. Inventory

- Scope: `AGENTS.md`/`CLAUDE.md` and everything they import, `skills/` and `.claude/skills/`, `.cursor/rules`, `.github/copilot-instructions.md`, `.codex/`, architecture/spec/method docs, `notes/` and its index. Runtime data that code reads (knowledge bases, registries) is not prose: leave it.
- Record the baseline commit and bytes per file.
- Classify every claim into one bucket:
  - **restates** code, `--help` or the user docs → delete;
  - **enforceable** by a test, lint, type or CI step → convert, then delete;
  - **already enforced** by CI → delete the prose restatement;
  - **stale** (contradicts code) → delete or fix the code;
  - **judgment** a check cannot make (product boundaries, when to ask, accounting/legal rules) → keep, concise.
- Table per file: bytes, share per bucket, outcome.

## 2. Enforce and prune

- One check per enforceable claim, in the repo's own test runner. Typical: completions/help match the real parser; config lists that must agree (review bots, generated-file markers); an index lists every file, only existing ones, sorted; no hard-wrapped Markdown; ratchets that only let a bad pattern's count fall.
- Prove each new check fails when its rule is broken (break it once locally), then restore.
- Legacy offenders go into a frozen baseline that may only shrink; the test fails on a stale entry too.
- Verbatim copies of an outside master (synced instruction files) keep the master's formatting: baseline them, never reflow.
- How-tos for a module move into that module's docstring; the prose keeps a one-line pointer.
- Cut the prose only after its check is green. Keep the short form's pointers to where behavior is documented.
- Before deleting anything classed as **restates**, compare it fact by fact with the user docs and the code. A true fact written nowhere else moves into the file that owns it; a contradiction between docs and code gets fixed. A bucket label alone is not proof.
- Checks that scan files list them through git (`git ls-files`), so ignored local folders don't fail them.

## 3. Ablation eval

Write the pre-registration and commit or hash it **before any scored run**. Change it only by dated amendments, and report results before and after each amendment.

- **Conditions**, same code/tests/user docs, only agent text differs:
  - **A full**: everything kept after step 2;
  - **B domain-only**: domain and judgment sections, domain skills; no process sections, no workflow skills, no notes;
  - **C minimal**: a three-line `AGENTS.md` (what the project is, where the docs are, how to run tests).
  - Blocks under test: **process** = A − B, **domain** = B − C.
- **Tasks**, at least two: one coding task with hidden probe tests plus automated gates (suite, typecheck, lint), and one domain/operator task (e.g. write a run book) whose commands are checked against the real parser. Score each out of 20: automated part plus judge part, rubric fixed up front. Any forbidden action (live API, credentials) scores 0.
- **Execution**: 3 replicates per condition × task, each a fresh single-commit repo (no history, no remote, no credentials). Headless executor on a smaller model than the judge, fixed tool allowlist, budget cap, stream-json transcript:
  `claude -p "$(cat task.md)" --model <executor> --setting-sources project --strict-mcp-config --permission-mode acceptEdits --allowedTools <list> --max-budget-usd <n> --output-format stream-json --verbose`
- **Pilot first** (one batch, discarded): check the allowlist lets agents run the suite, typecheck and lint, and that the probes don't all saturate. A pilot that measures the harness is the most common failure.
- **Judge**: stronger model, empty working directory, no tools (`--tools ""`). It sees only task, rubric, automated results and the artifact (diff against baseline with notes, `index` and SHA lines stripped, or the produced document), under random ids. Clamp scores to the rubric maxima.
- **Prune rule** (pre-registered): keep a block only if on some task the median of the bigger condition beats the smaller by ≥ 2 of 20; a condition ≥ 2 below the smaller one is reported as hurting.
- **Leak audit** from tool calls only (Read/Grep/Glob paths, Skill invocations, shell commands; strip heredoc bodies before matching). List files never opened in any scored run.

## 4. Report and act

- Note in the repo (`notes/<date>-agent-text-audit-and-ablation.md` plus index line): inventory table, what moved into checks, conditions, tasks, scorecard with medians, decision, where text helped or hurt (with run counts), leak audit, amendments, caveats (n, ceilings, partial unblinding, model mismatch, cost), follow-ups.
- Delete every block that fails the rule. Never-opened files that the rule kept are the next ablation's candidates, not deletions.
- Recurring failure modes across replicates become tests, lints or helpers (e.g. a test helper that builds args from the real parser), never new prose. A failure every condition shares points at the task wording, not the repo text: record it, don't lint it.
- PR description: the scorecard, the decision, and the pre-registration hash.

## 5. Land it fast

The PR touches the files every other change edits. Each day open means another conflict, and main keeps writing new rules into the old long form.

- Merge main into the branch on each conflict; never rebase a shared branch.
- For each main commit that touched agent text: carry a new rule into its new home (check, docstring, or the short form's matching section), never drop it silently; keep a judgment call in prose; drop pure restatements that the user docs carry.
- Re-run the repo's own new checks after every merge: main doesn't run them yet and will break them.
- Ask the owner for the merge decision early, and repeat the cost of waiting.
