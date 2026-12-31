---
name: git-commit-plan
description: Analyze git changes, group related files into coherent commits, propose descriptive commit messages, and stage and commit them only after user confirmation. Use when the user wants to commit the current changed files, wants commit messages drafted from the actual changes, or wants to exclude specific files or folders from commit planning.
---
 
# Git Commit Plan
 
Analyze the current git worktree, cluster related changes into commit-sized groups, propose commit messages, let the user review the plan, and only then stage and commit each group.
 
## Workflow
 
1. Gather the git state.
- Run non-interactive git inspection commands such as `git status --short`, `git diff --stat`, `git diff --name-only`, and `git diff --cached --name-only`.
- Read diffs for the changed files that matter for grouping.
- Ask for exclusions only if the user did not already provide them and exclusions are necessary to avoid ambiguity.
- Treat excluded files and folders as out of scope for both analysis output and staging.
2. Group changes by intent.
- Group files by one coherent purpose per commit: feature, fix, refactor, test update, docs update, configuration change, generated artifact update, or similar.
- Prefer user-facing behavioral coherence over directory proximity. Two files in different folders may belong in the same commit if they implement one change.
- Keep unrelated changes out of the same commit even if they were edited together.
- If a file mixes unrelated edits that cannot be safely split with non-interactive commands, flag it clearly and ask the user how to proceed instead of guessing.
3. Draft commit messages from the diffs.
- Write commit messages that describe what changed in the grouped files.
- Keep messages descriptive, neither too short nor too long.
- Do not mention AI, Codex, assistants, or message generation.
- Use a single-line subject when the group is one narrow change.
- Use a subject plus a body when the group contains multiple related changes.
- When a body is needed, add a blank line after the subject and then list the items with `- ` bullets.
Example format:
 
```text
Add odontogram lesion condition renderers
 
- create lesion SVG components under the conditions folder
- wire the new condition renderers into the odontogram condition list
- keep imports aligned with the current component structure
```
 
4. Present the review plan before staging.
- Show the proposed commit list in order.
- For each proposed commit, include:
  - a short rationale for the grouping
  - the files in the group
  - the proposed commit message
- Ask the user to confirm, reorder groups, merge groups, split groups, edit messages, or adjust exclusions.
- Do not stage or commit anything until the user confirms.
5. Stage and commit one group at a time after confirmation.
- Stage only the files belonging to the current approved group.
- Use explicit path arguments such as `git add -- <file>...`.
- Avoid `git add -A`, `git add .`, or `git commit -a` unless the user explicitly asks for that behavior.
- Create the commit using non-interactive git commands.
- For multi-line messages, prefer repeated `-m` flags instead of interactive editors.
- After each commit, re-check the remaining worktree before continuing to the next group.
6. Finish with a concise summary.
- Report the commits created, in order.
- Mention any files intentionally left uncommitted.
- Mention any blocked files that could not be grouped safely.
## Safety Rules
 
- Never include excluded files or folders in a staged group.
- Never use destructive git commands unless the user explicitly asks.
- Never rewrite or squash commits unless the user explicitly asks.
- Prefer non-interactive commands only.
- If the worktree already contains staged changes from the user, inspect them separately and avoid silently reshaping them.
- If generated files are changed alongside source files, include them only when they are a direct consequence of the same logical change.
- Never stage or commits the files before user review and accepts the plan
## Output Shape For The Review Step
 
Use a compact structure like this:
 
```text
Proposed commit 1
Reason: one sentence explaining the shared intent.
Files:
- path/a
- path/b
Message:
<subject line>
 
- body item
- body item
 
Proposed commit 2
Reason: one sentence explaining the shared intent.
Files:
- path/c
Message:
<subject line>
```
 
Keep the review readable. The user should be able to edit the grouping without reconstructing the plan from raw diffs.