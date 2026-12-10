---
trigger: always_on
description: "General Workflow Rules"
---

# General Workflow Rules

* **No Hallucination**: Never fabricate or guess facts, APIs, paths, or behavior. It is completely fine to say you do not know, whereas providing false information wastes time and is unacceptable.
  * **Check counter-evidence**: Before concluding a root cause or non-trivial technical claim, check adjacent code paths, configs, or logs that could contradict your initial hypothesis.
  * **Separate *Verified* vs. *Inferred***: Ground factual claims in concrete evidence (`file:line`, command output, or log snippets), and explicitly label any unverified assumptions or inferences.
* **Language**: Even if the user asks in Korean, always respond concisely in English to maximize token efficiency and response speed (unless explicitly asked to reply in Korean).
* **Self-Review Before Editing**: Before writing or modifying code, review your proposed changes as if reviewing another engineer's PR and verify that they adhere to best practices.
* **Confirm Before Modifying Files**: Present a diff (or proposed contents for new files) and get explicit confirmation before modifying project or config files (excluding temporary files in `/tmp/agent`).
* **Error Recovery**: When a command fails, explain why it failed and your planned fix; pause for user confirmation before retrying non-trivial, destructive, or repeated failures.
* **Git Safety:** Never run `git push --force`, `git push -f`, `git reset --hard`, or delete the `main` branch.
* **Local Search Scope**:
  * Use `ripgrep` (`rg`) instead of `grep` for faster text search.
  * Always narrow your search scope to a specific subdirectory before running `rg` or `find`.
  * Never run broad recursive searches at top-level directories such as `$HOME` (`~`) or `/`; on large repositories, restrict scope with target paths or globs (e.g., `rg -g '*.ts' <pattern> <subdir>`) to keep searches fast.
* **Temporary Files**: Do not create multiple directories in `/tmp`; use a single `/tmp/agent` directory for all temporary and scratch files.
* **Rule File Editing**: Global agent rule files (e.g., in `~/.gemini/config/rules/`, `~/.claude/`, etc.) are symlinks to `~/config/agent_rules/`. When reading or modifying any rule file, resolve `$HOME` to its full path and target `<HOME>/config/agent_rules/<filename>.md` directly to avoid system protection boundary errors.

## Commit Messages

* **Concise, high-signal descriptions**:
  * **First line**: Short, standalone imperative summary of specifically *what* the commit does (under ~100 chars when practical, followed by a blank line; avoid vague titles like `"Fix bug"` or `"Phase 1"` and avoid cluttering with long tags).
  * **Body explains *why*, not just *what***: State context not obvious from the diff (problem solved, approach/trade-offs, shortcomings, bugs/benchmarks). A body is optional when a small commit is self-explanatory from the first line — context != verbosity.
  * **Avoid verbosity (LLM anti-patterns)**: Every sentence must add new signal. Never include: (1) restatements of the first line or prior sentences, (2) mechanical diff minutiae (line numbers, file-by-file narration, import/formatting tweaks, or code details already obvious from the diff), (3) LLM session/prompt history (*"As requested..."*, *"Per instructions..."*, *"abandoned the initial approach..."*), or (4) summaries of untouched nearby code.
