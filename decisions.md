# Decisions

Settled decisions for this project, newest first. Each entry is dated. Treat everything here as settled unless I reopen it.

## 2026-12-06
- **Hosting: GitHub Pages, domain bloomingsoftware.ca.** DNS at Porkbun, HTTPS from GitHub (ignore the registrar's SSL certificate).
- **No analytics.** Visitors are people I sent the link to; Google Search Console covers search numbers.
- **Absolute URLs are hard-coded** as https://bloomingsoftware.ca (no build step to read a setting). A grep check confirms they match.
- **Plain HTML and CSS, no framework or build.** Pages deploys straight from main. No CI: checks (HTML validator, contrast) run locally and get reported in the PR.
- **Moved to the GitHub-issues workflow.** Plans are issues, built with `/issue <n>`. The old plans folder and `/feature-implement` are gone.
- **Scope: one page plus SEO basics.** No blog, pricing, testimonials or contact form yet. Contact is a mailto link.
- **Copy and look follow HQ `brand.md`.** Golf appears only as the demo; examples stay generic.

## 2026-12-04
- **Project set up from the Blooming Software templates.**
