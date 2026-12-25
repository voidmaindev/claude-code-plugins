---
name: qmatic_normalize
description: Normalize an existing Qmatic project — everything normalize does (canonical CLAUDE.md, GitHub Projects Kanban board, strip init sections), then also strip the opening tech-stack sections (Tech Stack, Go Preferences, React Preferences) from the new CLAUDE.md
user-invocable: true
---

Bring an existing Qmatic project up to our standard layout. This is the `normalize` skill plus one extra step: after the init sections are stripped, the opening tech-stack sections (backend / Go, frontend / React) are removed from the new CLAUDE.md too, because Qmatic projects do not use that default stack.

This skill **does not redefine** how normalization is done. It runs `normalize` as written, so any future change to `normalize`, `new-project`, `post-init`, or the canonical CLAUDE.md flows through automatically.

**Procedure:**

1. **Run `normalize` steps 1–4:**
   - **Invoke the `normalize` skill** and carry out its steps 1 through 4 exactly as written there: detect the GitHub repo, back up and replace CLAUDE.md, create the Kanban board, strip init sections via `post-init`.
   - Hold back `normalize`'s own final report (its step 5) — step 3 of this skill replaces it.
   - If the `normalize` skill is not installed, tell the user to install it and STOP.
   - If `normalize` stops for any reason (user declined repo creation, fetch failed, any error), STOP here too. Do not run step 2.

2. **Strip the opening tech-stack sections from the new CLAUDE.md:**
   - Open the project's `CLAUDE.md` as `post-init` left it.
   - Remove the tech-stack block the canonical file opens with. At the time of writing that is these three top-level sections:
     - `# Tech Stack`
     - `# Go Preferences`
     - `# React Preferences`
   - Identify them by what they are, not only by these names: any top-level section in that opening block whose sole purpose is to name the backend / frontend stack or pin language- and framework-specific library choices. The block ends at the first section that is not about stack choice (currently `# Code Quality`).
   - Remove each section whole — its heading and its body, up to the next top-level heading.
   - Leave everything else exactly as it is (content, formatting, ordering). Stack mentions **inside other sections** (for example Go or React lines under Testing, Code Quality, or Tools) are **not** removed — only note them for the report.
   - Trim leftover blank lines so the file starts at the first remaining heading.
   - This step is independent of what `post-init` did: run it even if `post-init` found nothing to remove or the user declined its removal.
   - If no tech-stack sections are found, note "no tech-stack sections found" and continue.

3. **Report summary:**
   - Everything `normalize` reports in its step 5.
   - Which tech-stack sections were removed (or "no tech-stack sections found").
   - Any stack-specific lines left in other sections, listed with their section name, so the user can decide whether to edit them by hand.

**Rules:**
- NEVER copy procedural steps from `normalize`, `new-project`, `post-init`, or the default CLAUDE.md into this skill — always reference them so the sources stay in sync.
- NEVER remove anything outside the opening tech-stack block in step 2.
- The order matters: the tech-stack strip runs **after** `post-init`, and only on the freshly fetched CLAUDE.md — never on `CLAUDE.md.bak`.
- If any step fails, report the error and STOP — do not continue with partial state.

$ARGUMENTS
