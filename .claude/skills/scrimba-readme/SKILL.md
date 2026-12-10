---
name: scrimba-readme
description: Rewrite the boilerplate README that ships with a Scrimba course project into a portfolio README that describes what the project shows and what the user actually built. Use when the user asks to replace, rewrite or improve a Scrimba README, or says the README is just an advert for Scrimba.
---

# Scrimba README rewrite

Scrimba starters ship with a README that is mostly an advert for Scrimba. The
user publishes each course project to GitHub as portfolio work, so the README
should describe the project for a visitor such as a recruiter or another
developer, not the course.

## Process

1. Gather the facts before drafting. Read the current README, package.json
   and the commit history (`git log --format='%s' --no-merges`). The
   "what was built" list must come from the commits, never from guesses.
   Check `gh repo view --json description,homepageUrl` for an empty
   description field.
2. Show the full draft in a fenced code block and ask for approval. Do not
   write the file until the user approves the text.
3. Once approved, write README.md locally. The user runs git themselves;
   give them the commit and push commands and do not run them.
4. If the repo description is empty, offer a one-liner and the
   `gh repo edit <owner/repo> --description "..."` command.

## Rules

- Keep the Scrimba credit, but one short paragraph at the bottom under a
  "Course" heading, with a link to the course. State plainly that the
  starter code is Scrimba's and the work is the user's.
- Lead with what the project demonstrates. For a course project the point
  is the skills shown, not the install steps.
- Never invent a live demo link. Add one only if a deployed URL exists.
- Match the run commands to package.json scripts.
- Bold the first words of each bullet, one or two sentences per bullet.
- British spelling is fine (the user has used "colour").

## Template

Replace everything in angle brackets. Drop any section that does not apply.

```markdown
# <Project name> – <one-line description>

<Two to four sentences: what the page or app is, where the starter came
from, and how the work was organised (for example one issue, branch and
pull request per lesson so the history is a log of the changes).>

## What was <fixed | built>

- **<Topic>.** <What was done and why it matters, one or two sentences.>
- **<Topic>.** <...>

## Run it locally

```
npm install
npm run dev
```

<Tool> serves the page at http://localhost:<port>.

## Built with

<Languages, tools. Say "No frameworks" when that is true.>

## Course

Built while working through Scrimba's
[<Course name>](<course url>).
The starter code is Scrimba's; the <fixes | features> are mine.
```

## Reference

The first README written to this pattern is in
github.com/jr-nyc212/WCAG_project (Skynet Eats accessible landing page).
Read it if an example helps.
