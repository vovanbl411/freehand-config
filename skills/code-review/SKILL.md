---
name: code-review
description: "Review a Git commit, branch, pull request, or working-tree change for material defects, regressions, and gaps against accepted requirements."
---

# Code review

Identify the requested scope and resolve the relevant refs to commits. Use the PR target or stated base for a branch review; state any inferred base. If the range is still materially ambiguous, ask. For examples below, substitute the resolved commits for uppercase placeholders.

- **Single commit:** Use `git show COMMIT` for an ordinary commit, including a root commit. For a merge, compare `PARENT` to `COMMIT` with `git diff PARENT COMMIT`; use the intended parent (normally the first for what landed on the target) and state which one you used.
- **Branch or PR:** Resolve the target and tip, inspect `git log BASE..TIP`, and use `git diff BASE...TIP` for the net change since their merge base. For an explicitly requested endpoint comparison, use `git diff BASE TIP` instead. Do not mix in local edits unless requested.
- **Working tree:** Use `git diff --cached` and `git diff` to inspect staged and unstaged layers separately, including changes that cancel in the net diff. List relevant untracked candidates with `git ls-files --others --exclude-standard -z`; handle paths as data and do not stage them. If reviewing WIP relative to a branch, also examine committed changes from the merge base to `HEAD` and trace the resulting working-tree behavior. Respect any narrower requested scope.

Check the change against accepted requirements and applicable project instructions. If no requirements are available, review what can be verified and note the limitation. Trace affected callers, data flows, interfaces, and tests where needed to establish impact. Prioritize correctness, security, regressions, compatibility, scope, and meaningful validation gaps over style. Run only targeted checks that are authorized and safe; do not execute untrusted code merely to confirm a finding.

Report material findings highest severity first. For each, cite `file:line` (or the closest relevant source reference), show the evidence, and explain when it matters and what breaks. Note any validation or coverage limitations that affect confidence. If no material findings remain, say so and conclude.
