---
name: close-project
description: End-of-project checklist for a Scrimba project, run as a read-only audit followed by an approved fix-and-publish pass. Covers project-type detection, build and console checks, head metadata, README, Netlify deploy (or repo-as-portfolio when there is no hosted URL), and the GitHub About fields. Use when the user says the project is done, asks to close, finish, ship, or audit the project, or types /close-project.
---

# Close a Scrimba project

Two passes. Pass 1 is a read-only audit: change nothing, report pass or fail for each item. Pass 2 runs only after the user approves the fix list.

Steps that leave the machine (push, Netlify, GitHub About) get the exact command stated first. Never disable commit signing; if a signed commit hangs, stop and tell the user. If a push fails, run `git remote -v` first (remotes are a mix of SSH and HTTPS).

## 0. Identify the project

1. Confirm the repo name with the user. Run `git remote get-url origin` and `gh repo view --json nameWithOwner,description,homepageUrl`. Folder names do not always match repo names.
2. Detect the type:

| Type | How to tell | Presentation |
|---|---|---|
| Static page | `index.html`, no build script | Netlify live site, publish the folder itself |
| Vite or build app | `package.json` with a `build` script | Netlify live site, build then publish `dist/` |
| No hosted URL | `manifest.json` (Chrome extension), CLI, anything that does not run from a URL | The GitHub repo is the portfolio piece; no Netlify |

3. For tone, read the READMEs of two similar recent public repos: `gh repo list jr-nyc212 --visibility public --limit 10 --json name,description`, then `gh api repos/jr-nyc212/<name>/readme --jq .content | base64 -d`. If offline, skip and say so. Model the About text on "X built with Y, from Scrimba's Z course".

## Pass 1: read-only audit

Report each item as pass or fail with the evidence. Do not fix anything yet.

1. **Build** (Vite or build apps). `npm install`, then `npm run build` exits 0. `dist/` contains JS and the images. The script tag is `type="module"`. Images referenced from JavaScript live in `public/images/` so they survive the build.
2. **Head metadata** (web pages). `lang`, charset, viewport, title, description.
3. **package.json.** `name` and `description` are the project's, not the Scrimba starter's.
4. **Console and accessibility.** Run it locally: no console errors. Run a Lighthouse accessibility and performance check and note the scores. Check `alt` text and contrast.
5. **Scrimba boilerplate gone.** Search for leftovers: `grep -rniE "scrimba\.com|scrim url|lorem ipsum" --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=.claude .`. The README credit paragraph is allowed.
6. **Repo hygiene.** `git status` is clean, `git fetch` then `main` matches `origin/main`, `gh pr list` and `gh issue list` show nothing open. No tokens, passwords, or private keys committed. For Firebase or similar, only public client config is committed.
7. **Deploy files.** `.gitignore` has `node_modules`, `dist`, `.netlify`, `.DS_Store`. `.gitattributes` has `.claude/** linguist-vendored`. Hosted projects also need `netlify.toml` (build command and publish directory). For no-hosted-URL projects, skip `netlify.toml` and the `.netlify` entry.
8. **README.** Written with the `scrimba-readme` skill. Hosted: live link near the top. No hosted URL: a screenshot or GIF at the top, a "How to run it" section (for a Chrome extension: build if needed, open `chrome://extensions`, turn on Developer mode, Load unpacked, pick the folder), and no invented demo link. A demo GIF or video is optional.
9. **PROGRESS.md and HISTORY.md.** Current. Use the `ops-session-handoff` skill if not.

End Pass 1 with the checklist and the proposed fixes. Stop and wait for approval.

## Pass 2: fix and publish (after approval)

10. **Fix** the failed items. Keep scope to the approved list.
11. **Publish** with the normal `github-flow` (issue, branch, commit, push, PR, merge).
12. **Netlify** (hosted projects only). State the command, then run it:
    ```
    netlify sites:create --name <site-name>
    netlify deploy --prod --build
    ```
    Static pages without a build step: `netlify deploy --prod --dir .`.
13. **GitHub About.** One sentence description; homepage only when there is a live URL:
    ```
    gh repo edit <owner/repo> --description "<text>" --homepage "<live url>"
    ```
    Leave `--homepage` out for no-hosted-URL projects.
14. **Smoke test.** Hosted: open the live URL, use the main interaction, and `curl -I` one image or asset for a 200. No hosted URL: follow the README's "How to run it" once on a clean checkout.
