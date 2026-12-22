---
name: update-github-info
description: Propose practical updates to the GitHub Info page from official GitHub Blog sources.
intent: Keep the GitHub Info page useful and current with concise, source-backed guidance for developers.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
strict: true
tools:
  edit: true
  web-fetch: {}
network:
  allowed:
    - defaults
    - copilot
    - github.blog
    - awesome-copilot.github.com
    - github.com
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    reviewers:
      - mona
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch both
`https://github.blog/latest/` and `https://github.blog/changelog/`, and web fetch
`https://awesome-copilot.github.com/workflows/`.

Identify recent, factual updates that fit Mona's practical developer-focused
editorial angle and the page's existing themes. Avoid repeating information
already covered. Keep additions concise, explain why each item is useful to
developers, and link each item to its original GitHub Blog, Changelog, or Awesome Copilot
workflows source.
Do not infer details that the sources do not support.

Edit only `site/content/github-info.md`. If there is a relevant update, create
one review-ready pull request for Mona (`mona`) to review using the configured
safe output, with a concise summary and links to the sources. Do not write
directly to the default branch or use another write mechanism.

If neither source provides a relevant, sufficiently supported update, or the
page would remain unchanged, call `noop` with a brief reason. If a required
source cannot be fetched or there is not enough evidence to make a safe update,
do not create a pull request; report the blockage with `report_incomplete`.
