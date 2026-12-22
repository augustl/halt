---
name: commit
description: Draft or review a Git commit message, or make a requested local commit. Use the project's inverted pyramid style and plain technical English.
---

# Commit

Write for someone scanning the history to find the change that matters to them. The subject should answer their question on its own.

## Read the change

Read the writing guidance in the root AGENTS.md. Check status and review the actual diff, including new files and the staged changes. Identify the main effect and the reason it matters. Distinguish a design decision from working software.

For a message request, return the draft without changing Git. For a requested commit, stage only the intended changes. Preserve unrelated work, including staged work. If the scope is unclear, resolve it before committing.

## Write in order of importance

1. Lead with a specific verb and the outcome. Use a short subject that makes sense in a one-line log. For design work, say what the plan establishes.
2. If the subject needs context, leave a blank line and explain the consequence or the problem it solves. Include any reader action or important limitation early.
3. Add the mechanism, trade-off or evidence only when it helps a future reader. Omit the work diary, file inventory and routine test log. Stop when the reader has what they need.

Read just the subject, then just the first paragraph. Each should give a useful account of the change. Check every claim against the diff. Keep useful technical terms and use the same word for the same thing.

## Example

    Keep snapshots alive while readers hold them

    A reader can keep using a snapshot after another process replaces
    the value in the atom and the collector runs.

    Trace snapshots held by readers alongside the current values of
    atoms. Release each root when the reader drops its snapshot.

## Finish a requested commit

Check the staged diff and run the relevant checks. Verify the resulting commit and working tree. Report the short hash, subject and any material limits. A local commit does not authorize a push.
