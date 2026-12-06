# Blooming Software website

Public marketing site for Blooming Software: a one-pager for network leads, with SEO basics. Part of Blooming Software.

- **Type:** internal tool
- **Client:** internal
- **GitHub:** Shamboma/blooming-software-website. Work is planned as GitHub issues.
- **Status:** see `status.md`. Settled decisions: see `decisions.md`.

Business context (offer, clients, pricing) lives in the Business HQ folder, `/mnt/c/Users/Austin/OneDrive/Blooming Software`. Read its `CLAUDE.md` only if a task needs business context. Don't copy business facts into this project.

## Stack
_To be picked in issue #1 (static site, e.g. Astro). Fill these in then._
- Language / runtime: [ ]
- Framework: [ ]
- Hosting: GitHub Pages via GitHub Actions, domain bloomingsoftware.ca (issue #3)
- Integrations: Cloudflare Web Analytics (cookieless, issue #3)

## Commands
- Setup: `[command]`
- Run: `[command]`
- Test: `[command]`
- Lint / format: `[command]`

## Layout
- `[folder]/`: [what lives here]

## Rules
- Site copy follows `brand.md` in the Business HQ folder (one-liner, voice, examples, colours). Copy in the issue is the source; don't invent claims, clients or prices.
- First person ("I"), plain words, no hype. Accent `#5B21B6`, lavender `#EDE9FE`. No stock photos.
- Content must be in the HTML (works with JavaScript off) and meet WCAG AA.
- Never commit secrets. Keys go in `.env` (git-ignored); `.env.example` lists the names.
- Needs my go-ahead: merging, force-pushing, CI changes, new dependencies, buying a domain or changing DNS.
- When something is missing, say exactly what and stop. Don't mock, substitute or guess.

## How we work
1. **Plan:** in Claude chats. Each piece of work becomes one GitHub issue (goal, scope, done when, likely files, depends on).
2. **Build:** `/issue <n>`: read the issue, check it against the code, show me a plan and wait for my OK, build on branch `<n>-<slug>`, run tests and lint, open a draft PR with `Closes #<n>`.
3. **Done means:** the build check passes and the draft PR is open. I review and squash-merge; the issue closes itself.
- One issue per session. `/clear` between issues.
- Read only the files the task needs. Ask before large refactors.
- When we settle something, add it to `decisions.md` with the date and tell me in one line.

## Shortcuts
- **"status"**: read `status.md` and list open issues and PRs (`gh issue list`, `gh pr list`); tell me what's next and what's blocked.
- **"remember this"**: add it to `decisions.md` with today's date.
