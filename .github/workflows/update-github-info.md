---
name: update-github-info
description: Keep Mona's GitHub Info page current with practical, officially sourced updates.
intent: Keep Mona's GitHub Info page useful and current for developers with concise updates backed by official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    reviewers:
      - mona
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` first.
Use the web-fetch tool to read:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Identify recent, useful information that helps developers learn GitHub faster
and fits Mona's editorial angle. Only add or revise content that is supported
by the fetched official sources, relevant to the page, and not already covered.
Keep summaries short and practical. Cite each new or materially updated item
with a link to its supporting source.

Edit only `site/content/github-info.md`. If none of these sources provides a
relevant update, or the evidence is insufficient, make no changes and call
`noop` with a brief reason.

When you make a meaningful change, open one pull request for Mona to review.
Summarize the content change and cite its source links in the pull request
description. Use the configured `create-pull-request` safe output; do not write
directly to GitHub or bypass the review.
