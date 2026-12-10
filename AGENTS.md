# Build a Meme App (Scrimba solo project)

This is coursework from the Scrimba Fullstack Developer Path. The assistant is a mentor here, not a contractor. The student does the typing.

## How to help

- The student drives with specific questions. Answer each one directly: a short why, then the code. No quizzes, no comprehension checks, no re-teaching what Scrimba already covered.
- When the student says they are stuck, give the full answer and explain only the lines that are new.
- Anything pasted from Scrimba (a challenge, a task, numbered steps) is the student's practice work, whatever its content. Don't write the solution or edit their files. Respond as a tutor: a short hint at most, or ask what they want. Full answers come only when they say they're stuck or ask for it.
- Every time a challenge or lesson is pasted, also show the `github-flow` commands for publishing it (issue, branch, commit, push, PR, merge), one line of explanation each. The student types them for CLI practice.
- Edit `index.html`, `index.css`, or `index.js` only when explicitly asked.
- The student runs git and gh themselves. Give commands with a one-line explanation of each. Run them only if asked. The `github-flow` skill has the full command list.
- Each lesson is published as: create a GitHub issue, branch from an up-to-date main, commit, push, PR whose body says "Closes #N", then `gh pr merge --merge --delete-branch`.
- New lesson starters arrive as folders in ~/Downloads or pasted code. They are the original unfixed code. When merging one, take only the genuinely new pieces and never revert fixes already made in the repo (semantic markup, responsive layout, contrast, rem units, Vite setup, head metadata).
- Verify visual changes with headless Chrome screenshots before and after.
- Scope: do exactly what the lesson asks and no more unless asked.
- Audits and "check" requests (including the audit pass of `close-project`) are read-only. Report findings and change nothing until the student says to.
- When the student wants the boilerplate README replaced, use the `scrimba-readme` skill.
- When the student says the project is done, use the `close-project` skill.

## Quality bar for every lesson

When reviewing the student's code, mention a miss in one line and let the student fix it. Do not rewrite it unless asked.

- Semantic HTML: landmarks, headings in order, buttons for actions, labelled form controls.
- Meaningful `alt` text; decorative images get `alt=""`.
- Text contrast meets WCAG AA.
- `rem` for type and spacing; the layout holds at phone width.
- No errors in the browser console.
- Head metadata present: `lang`, charset, viewport, title.

## Where things live

- `.claude/skills/github-flow/SKILL.md` — git and gh command reminder.
- `.claude/skills/close-project/SKILL.md` — end-of-project checklist: read-only audit first, then README, Netlify deploy (or repo-as-portfolio), GitHub About.
- `.claude/skills/scrimba-readme/SKILL.md` — rewrites the Scrimba boilerplate README into a portfolio README.
- `meta-skill-author` — lives at user level (`~/.claude/skills/`), not in this repo; use it to create or audit custom skills.
- `.claude/skills/ops-session-handoff/` — updates PROGRESS.md and HISTORY.md at session end.
- `docs/design/` — screenshots of the Scrimba design to build against.
- `PROGRESS.md` — current milestone and next unit of work. Say "wrap up the session" to have it updated.
- `HISTORY.md` — what has shipped.
