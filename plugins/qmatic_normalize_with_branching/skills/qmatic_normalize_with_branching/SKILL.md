---
name: qmatic_normalize_with_branching
description: Normalize an existing Qmatic project and lock it to the branch+PR workflow — everything qmatic_normalize does (canonical CLAUDE.md, Kanban board, strip init and tech-stack sections), then everything qmatic_branching does (stable & main branches, stable as default, CI/CD on main only, policy block in CLAUDE.md)
user-invocable: true
---

Bring an existing Qmatic project up to our standard layout and then put it under the hardgated branch-and-PR workflow, in one run. This is the `qmatic_normalize` skill followed by the `qmatic_branching` skill.

This skill **does not redefine** how either part is done. It runs both skills as written, so any future change to `qmatic_normalize`, `qmatic_branching`, or anything they reference flows through automatically.

**Procedure:**

1. **Run `qmatic_normalize`:**
   - **Invoke the `qmatic_normalize` skill** and carry out its steps 1 and 2 exactly as written there: the full `normalize` run, then the tech-stack strip.
   - Hold back its final report (its step 3) — step 3 of this skill replaces it.
   - If the `qmatic_normalize` skill is not installed, tell the user to install it and STOP.
   - If `qmatic_normalize` stops for any reason (user declined repo creation, fetch failed, any error), STOP here too. Do not run step 2.

2. **Run `qmatic_branching`:**
   - **Invoke the `qmatic_branching` skill** against the same repo and let it run its whole procedure as written there, including its own pre-flight checks, its plan summary, and its confirmation dialog. Do not skip or pre-answer that dialog.
   - Hold back its final summary (its step 9) — step 3 of this skill includes it.
   - If the `qmatic_branching` skill is not installed, tell the user to install it, then go to step 3 and report that branching was not applied.
   - If the user cancels at `qmatic_branching`'s confirmation, or `qmatic_branching` stops on a failed check, do **not** undo step 1. Go to step 3 and report that normalization is done and branching was not applied, with the reason.

3. **Report summary:**
   - Everything `qmatic_normalize` reports in its step 3.
   - Everything `qmatic_branching` reports in its step 9, including both of its reminders — or "branching not applied" with the reason.

**Rules:**
- NEVER copy procedural steps from `qmatic_normalize`, `qmatic_branching`, or the skills they reference into this skill — always reference them so the sources stay in sync.
- The order matters: `qmatic_branching` runs **after** `qmatic_normalize`, because `normalize` replaces `CLAUDE.md` wholesale and would wipe a policy block written earlier. The policy block must land in the final, already stripped `CLAUDE.md`.
- Every rule of `qmatic_branching` still applies here, in particular: it never commits or pushes the `CLAUDE.md` edit on the user's behalf.
- NEVER roll back the normalization because the branching part was cancelled or failed.

$ARGUMENTS
