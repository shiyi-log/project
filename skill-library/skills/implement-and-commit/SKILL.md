---
name: implement-and-commit
description: Implement requested code changes, run focused validation, and create a scoped Git commit when the user asks for implementation work.
---

# Implement And Commit

Use this skill when the user asks to implement, fix, or change code and expects the work to be completed. After successful validation, automatically create a local commit without asking for a separate commit confirmation. A request to review, explain, plan, or investigate without implementation does not activate the commit workflow.

## Workflow

1. Read repository instructions and inspect the current branch, latest commit, and worktree before editing. Treat pre-existing modifications and untracked files as user-owned until their relationship to the request is clear.
2. Implement the smallest complete change through the feature's normal entry points. Follow repository conventions, preserve existing behavior outside the requested change, and observe any documented frozen areas or operational boundaries.
3. Run the checks required by repository instructions and focused tests that cover the changed behavior. Fix failures caused by the change and rerun the relevant checks. Report unrelated pre-existing failures accurately.
4. Review the final diff for correctness, accidental files, generated output, credentials, and scope. Do not discard user work.
5. Stage only changes that belong to this task. When a file contains unrelated or pre-existing edits, stage only the relevant hunks. If they cannot be isolated confidently, leave those edits unstaged and explain the limitation.
6. Create a commit after requested implementation and required validation succeed. Use the user's requested commit-message language and repository conventions. When no language is specified, follow the repository's commit convention. Do not push, publish, deploy, or merge unless the user requests it.
7. Confirm the commit identifier and inspect the remaining worktree so the user can see what was committed and what remains.

## Boundaries

- Code implementation requests covered by this skill include a local commit after successful validation. This does not authorize unrelated changes or external side effects.
- Do not stage secrets, local databases, logs, build output, or unrelated documentation changes.
- Respect explicit instructions to avoid committing, to stop after validation, or to use a particular branch or message format.
- If repository policy requires additional records or checks, complete them and include only the task-specific changes in the commit.
- If validation cannot pass for an environmental reason, do not claim success. Commit only when the repository's instructions and the user request still support doing so, and describe the failed or skipped checks.
