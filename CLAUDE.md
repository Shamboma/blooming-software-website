# Blooming Software website

Public marketing website for Blooming Software. Part of Blooming Software.

- **Type:** internal tool
- **Client:** internal
- **Status:** see `status.md`. Settled decisions: see `decisions.md`.
- **Plans:** `~/projects/_plans/blooming-software-website/` (shared folder; plans are written in Austin's planning chats). `_repo.md` there is the repo map.

Business context (offer, clients, pricing) lives in the Business HQ folder, `C:\Users\Austin\OneDrive\Blooming Software` (in WSL: `/mnt/c/Users/Austin/OneDrive/Blooming Software`). Read its `CLAUDE.md` only if this task needs business context and that folder is connected. Don't copy business facts into this project.

## Stack
- Language / runtime: [e.g. TypeScript, Node]
- Framework: [e.g. Next.js / Astro]
- Hosting: [e.g. Vercel]
- Integrations: [e.g. contact form, analytics]

## Commands
- Setup: `[command]`
- Run: `[command]`
- Test: `[command]`
- Lint / format: `[command]`

## Layout
- `[folder]/`: [what lives here]

## Rules
- Connect the client's existing tools. Don't rebuild what already exists.
- AI features start read-only. Any action (emails, invoices, writes) gets a confirm step.
- Anything reusable across clients belongs in the hub kit. Flag it instead of burying it here.
- Never commit secrets. Keys go in `.env`, which is git-ignored, and `.env.example` lists the names.
- Client data stays out of git, logs and prompts unless I say otherwise.
- Site copy about the offer and pricing comes from the Business HQ folder. Don't invent claims, clients or prices.

## How we work
This repo is built through a Claude Code project. The coordinator only starts and tracks threads; each thread runs on HomeBase in its own worktree.
1. **Plan:** in Austin's planning chats. Plans land in the Plans folder as `NN-slug.md`.
2. **Build:** one thread per plan runs `/feature-implement <number>` on branch `feature/<slug>`.
3. **Done means:** the plan's checks, tests and lint pass, a draft PR is open, the plan is set to `review`, and `_repo.md` is updated. Austin reviews and merges on GitHub. Threads don't merge and don't edit `status.md`.
- Read only the files the task needs. Ask before large refactors or new dependencies.
- When we settle something, add it to `decisions.md` with the date and tell me in one line.

## Shortcuts
- **"status"**: read `status.md` and tell me what's done, what's next and what's blocked.
- **"remember this"**: add it to `decisions.md` with today's date.
