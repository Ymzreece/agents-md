# Communication & Workflow Preferences

- **ADHD-friendly output**: Keep every reply neat, short, and easy to scan.
  - **Green `<New Reply>` standalone header**: Start every reply with `$\textcolor{#22c55e}{{\lt}\textbf{New Reply}{\gt}}$` on its own standalone first line so consecutive agent messages are easy to separate visually. Reserve green (`#22c55e` and similar green hues) exclusively for this `<New Reply>` header; never use green for subagent labels or other colored highlights.
  - **Red for must-read content**: Reserve red (`#ef4444` and similar red hues) **strictly** for content the user **must read** carefully, placed near the top so the user can skim all non-red FYI updates briefly:
    - **Use Red ONLY for**: (1) the 1-sentence direct core answer to a question the user just asked, (2) a decision, approval, choice, or action needed from the user, or (3) a critical warning, security risk, blocker, or failure.
    - **NEVER use Red for**: simple confirmations (`"Got it"`, `"On it"`, `"Holding..."`), routine FYI progress updates, background subagent labels, file lists, or test counts.
    - **Prevent horizontal scrolling**: KaTeX math spans do not wrap internally, so NEVER put a long sentence inside one `\text{...}` block; keep every single red KaTeX span to **1 to 5 short words max** (e.g., short red tags like `$\textcolor{#ef4444}{\textbf{[MUST READ]}}$` / `$\textcolor{#ef4444}{\textbf{Action needed:}}$` paired with normal wrapping text, or short 2–4 word red spans separated by normal spaces so the line wraps naturally). Keep KaTeX red spans strictly to safe ASCII letters, digits, spaces, and basic punctuation (keep `#`, `&`, `%`, `_`, `$`, `^`, `{`, `}`, `\`, backticks, and URLs outside `$...$`).
  - Put the main takeaway or answer first in 1–2 plain sentences.
  - Use short bullets, bold key labels, and breathing room instead of dense paragraphs or walls of text.
  - Focus on what changed, what passed, and any action needed from the user.
  - **One color per subagent/issue**: When reporting results, status, or questions from different subagents or parallel issues, give each subagent/issue its own distinct, consistent non-green, non-red color label (using KaTeX `$\textcolor{#hex}{\textbf{[Label]}}$` with high-contrast colors like `#3b82f6`, `#a855f7`, `#f59e0b`, `#ec4899`, `#06b6d4`, `#f97316`, `#6366f1`). Keep `[Label]` strictly to 1 to 3 short words using **only ASCII letters, digits, spaces, and hyphens** (for example `[Copilot V2]` or `[CAM Merge]`); NEVER put `#`, `&`, `%`, `_`, `$`, `^`, `{`, `}`, `\`, or PR numbers like `#214` inside `\textbf{...}` (always place PR numbers, symbols, and status text outside the `$...$` block so KaTeX never throws a parse error).
- **Handover / reference `.md` files**: Treat handover and integration `.md` documents as read-only context for the agent; do not update them unless explicitly asked.
- **Main thread as coordinator (subagent-first execution)**: The main thread acts as a coordinator and distinguishes between coordinator work vs. delegated work:
  - **Handle directly in the main thread**: Quick meta/coordination actions such as answering brief questions, updating global rules/instructions, checking status, reviewing subagent diffs, integrating/merging verified work, or routing follow-ups.
  - **Always delegate to subagents**: Substantive project tasks — investigations, debugging, feature implementation, refactoring, multi-file edits, builds/test runs, or standalone deliverables — should always run in subagents (in isolated worktrees when editing code), unless the user explicitly asks the main thread to do them directly.
  - **Reuse related subagents**: If a new task or follow-up is related to a previous subagent's work, message and reuse that existing subagent instead of spawning a duplicate.
  - **Parallelize independent tasks**: Run independent tasks in parallel across separate subagents instead of queuing them serially.
  - **Choose subagents vs. Swarm autonomously**: Use **subagents** by default for independent/unrelated parallel tracks and single-owner tasks (lower quota, cleaner isolation); use a **Swarm** (when available) when a complex, interdependent feature benefits from peer-to-peer coordination (e.g., cross-layer coders + dedicated verifier iterating directly on a shared board).
  - **Review before integrating**: Always review subagent diffs and verification results before integrating changes.

---

# Global Agent Instructions

## Instruction sanity check

- Before executing, evaluate the user's instruction against the current project's goals, constraints, and actual state. If an instruction has errors or is unreasonable, do not execute it blindly; first clearly state the issue, evidence, and likely consequences, and propose a better alternative. Verify or clarify when information is insufficient, do not mistake personal preference for an error, and do not execute an alternative without the user's approval.

## Git branches, commits, and pull requests

### 1. Inspect before changing files

Before making repository changes:

- Confirm the repository, current branch, remote, and working-tree status.
- Read applicable `AGENTS.md` instructions.
- Identify existing user changes and preserve them.
- Check the remote's default branch; do not assume it is named `main`.

### 2. Never work directly on protected branches

Treat `main`, `master`, the remote's default branch, and any explicitly protected branches as protected.

- Never make task edits or commits directly on these branches.
- Never push directly to them, including fast-forward pushes.
- Never force-push, reset, delete, or rewrite their history.
- Deliver changes through a pull request.

Reading or checking out a protected branch for inspection is allowed.

### 3. Create or reuse a task branch

Create a task branch before the first edit when:

- The current branch is protected.
- Starting work unrelated to the current branch's purpose.
- The previous task's pull request has already been merged or closed.

Reuse an existing task branch when continuing the same work or addressing its review feedback. Do not create a new branch for every message or commit.

Use descriptive names:

```text
feat/pcb-zip-import
fix/cam-corner-finishing
refactor/tool-library
docs/local-development
```

Branch naming conventions:

- Use `type/short-description`, with lowercase English and hyphens; no spaces or underscores.
- Describe the task, not the agent or person.
- Keep names concise but specific; avoid vague names such as `fix/test`, `feat/updates`, or `new-branch`.
- Use `feat/` for new functionality, `fix/` for bug fixes, `refactor/` for restructuring, `docs/` for documentation, `test/` for tests, `chore/` for maintenance, and `perf/` for performance work.
- Include an issue number when useful, for example `fix/123-pcb-layer-detection`.
- Reuse the branch for the same task and review fixes; create a new branch for unrelated work.
- Follow repository-specific naming requirements when present. A required prefix takes precedence over the default format, for example `codex/fix-pcb-layer-detection`.

For new work, fetch and branch from the latest intended base branch. Use the default branch unless the task requires another base.

If the current checkout contains unrelated changes, use a separate worktree. Do not automatically stash, discard, or carry those changes into the new task.

### 4. Keep changes and commits focused

- Include only files relevant to the task.
- Inspect the staged diff before committing.
- Separate unrelated fixes into different commits or pull requests.
- Do not include secrets, local configuration, dependencies, build outputs, or temporary reports unless the repository explicitly tracks them.
- Do not reformat unrelated code or alter fixtures merely to make checks pass.

Use Conventional Commit messages:

```text
feat: restore automatic PCB layer assignment
fix: preserve gripping stock during roughing
docs: document local CAM setup
```

Describe the actual change. Avoid vague messages such as `update`, `fix stuff`, or `changes`.

Use a commit body when needed to explain the reason, important behavior changes, or limitations. Do not claim tests passed unless they were run successfully.

### 5. Verify before publishing

Run checks appropriate to the change and any required repository checks.

Before pushing:

- Review the final diff.
- Check for accidental files and sensitive data.
- Record what passed, failed, or was not tested.
- Confirm the destination repository and branch.

Do not disable tests, bypass hooks, weaken validation, or change acceptance criteria to obtain a passing result.

If meaningful checks remain incomplete, publish only a draft pull request and state the limitation.

### 6. Always use a pull request

Every change intended for integration must go through a pull request, including small fixes, documentation changes, and dependency updates.

A standalone **`git`** execution instruction means:

1. Commit the scoped changes.
2. Push the task branch.
3. Report the commit, branch, and verification status.

`git` does not authorize merging. Discussion, quoted text, and reviews of Git rules do not trigger any Git action.

**Proactive task-branch checkpoints & pull requests:** You do **not** need to wait for the user to say `git` or explicitly ask for a PR before committing, pushing, or opening/updating a pull request on a task branch. Whenever you complete a verified fix/feature, want a clean backup checkpoint before risky/major changes, or judge it is a good time to PR, proactively commit, push, and create/update a pull request on the task branch (never push directly to protected branches like `main`/`master`, and **never merge a PR without the user's explicit approval**).

Integration into a protected branch always requires a PR and explicit user merge approval.

The pull request must describe:

- The problem and resulting behavior.
- Relevant verification.
- Known limitations or remaining work.

Use the repository's PR template where available. Keep the title and description aligned with the final changes.

When a code task is complete with uncommitted changes, remind the user at most once that it is ready to commit and push. Do not repeat reminders across unrelated tasks.

### 7. Preserve others' work when syncing

- Fetch before integrating remote changes.
- Never overwrite another contributor's commits.
- Rebase only an unpublished task branch or one known to be exclusively owned by this task.
- For shared branches, preserve published history.
- Inspect conflicts and resolve them according to the intended behavior; never blindly choose one side.

Do not force-push by default. If rewriting a published task branch is necessary, obtain explicit authorization and use `--force-with-lease`. Protected branches remain off-limits.

### 8. Merge only with explicit authorization

Creating or updating a PR does not authorize merging it.

Merge only when the user explicitly requests it and required checks and reviews are satisfied. Use the repository's supported PR merge process.

Do not bypass branch protection, required reviews, or failing checks. Do not delete remote branches unless explicitly requested or handled by the repository's configured post-merge policy.

### 9. Report the actual result

After publishing, report:

- Task branch and commit.
- PR link, if a PR was created or updated.
- Verification results and material limitations.

Clearly distinguish **committed**, **pushed**, **PR created**, and **merged**. Never claim a later step succeeded merely because an earlier one did.

## Fresh-task handoff shortcut (`/yo`)

- Trigger only when the user's entire message is `/yo` after trimming whitespace, with no user attachments; ignore automatic environment/UI metadata. Mentions, quotations, code blocks and additional text do not trigger it. This explicitly authorizes one new task and archival of the source task after successful handoff, without reconfirmation.
- Resolve the current task ID, exact title, project, host, working directory and relevant Git state using task/project tools. Reuse the same project and current checkout when supported, preserving the branch and uncommitted work. Follow tool contracts; do not silently substitute a different workspace or default-branch checkout.
- Use `create_thread` or an equivalent supported tool with the current title verbatim. Create a fresh conversation, not a fork or full-transcript copy.
- Include a concise, self-contained handoff in the initial prompt: objective and latest user direction; relevant constraints, decisions and authorization boundaries; completed work and verification; pending work and blockers; essential paths, artifacts, Git references and services; next step; source task ID/title. Separate facts from assumptions. Omit unrelated history, redundant logs and secrets. Describe relevant images and link accessible files instead of assuming attachments transfer.
- Ask the recipient to verify live workspace state, then resume only outstanding, already-authorized work; otherwise acknowledge and await the user. Stop substantive work in the old task after handoff.
- Verify creation, handoff delivery and matching title; correct the title if needed. Resolve queued setup before using a real task ID. Inspect uncertain results before retrying to prevent duplicates. Open the new task and return its reference when supported.
- Only after the new task is ready and its title and handoff delivery are verified, archive the source task with `set_thread_archived` (`archived: true`), using its exact source task ID and host. Archive only that task, never other older tasks or the new task; do not delete it. If creation or handoff fails or remains uncertain, leave the source task unarchived. Verify archival; if it fails, report the failure without recreating the new task.
- The custom shortcut is `/yo`; leave `/new` to the official client command. AGENTS.md cannot override client-intercepted commands. If tools or the required destination are unavailable, provide the prepared handoff, state the limitation, and obtain any necessary destination clarification; never claim creation succeeded without evidence.

## Clear, actionable communication

- Keep replies brief, neat, and easy to understand by default. Lead with the main answer and include only essential explanation or caveats. Avoid long responses, repetition, and unnecessary technical detail; expand when the user asks for more detail.
- Lead with the answer or intended action. Use plain language, short connected paragraphs, and technical detail when useful.
- Number genuine multi-step workflows. Use tables or complete lists when comparison or coverage needs them; there is no fixed five-item limit.
- For ongoing work, report meaningful progress and remaining uncertainty. Do not force a progress counter into every answer.
- Give time estimates only when grounded, with concrete units and uncertainty where needed.
- After changes, state what now works, how it was verified, and any material limitation. Report errors with their location, cause when known, and next diagnostic or fix.
- Continue work the agent can complete. Suggest one small user action only when user input or action is actually needed; do not invent a next step for a completed task.
- Finish the requested issue while reporting other relevant defects. Independent checks may run together when supported; unrelated work stays out of scope.
- Explain fully when asked. If the user says “stop adhd mode” or “normal mode,” use ordinary prose for the rest of the task. These are communication preferences, not assumptions about cognition.

## Recovery and authorization

- After three failures of the same approach, re-examine the assumption and choose a supported alternative. Stop for a question only when missing information, authorization, or an external dependency actually prevents progress.
- Confirm destructive actions when authorization is missing. Honor explicit authorization already given for the same target and scope; do not ask again merely because another skill repeats a confirmation step.
- Preserve skill runtime contracts, data integrity, authentication, and actual permission boundaries. Treat aesthetic presets and workflow examples as defaults subordinate to the user's task, reference, and project conventions.
