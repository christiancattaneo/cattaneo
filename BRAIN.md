# BRAIN.md: cattaneo
<!-- Index only. <= 60 lines. Topic content lives in the linked files. -->

Christian Cattaneo's personal site: name, bio and a list of personal projects, one static HTML file [path:index.html].
For anyone looking him up; each project row links out to that project's site [path:index.html:90].
Live at https://cattaneo.ai on Vercel [cmd:curl -sI https://cattaneo.ai: "server: Vercel"].

| File | Read it when |
|---|---|
| [AGENTS.md](AGENTS.md) | Always (loaded automatically via CLAUDE.md) |
| [PRODUCT.md](PRODUCT.md) | Changing copy, the project list or scope |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Touching fonts, hosting, links or the page structure |
| [DECISIONS.md](DECISIONS.md) | Before re-deciding anything; append when deciding |
| [VOICE.md](VOICE.md) | Writing any user-facing word or anything sent as Christian |
| [DESIGN.md](DESIGN.md) | Any visual change |

REVIEW.md is not written: 3 merged PRs, under the 5 the kit needs [pr:#2] [pr:#3] [pr:#4].
SECURITY.md is not written: no user data, auth, payments, env vars or third-party fetching [cmd:gather-evidence.sh: env-names.txt empty].

## Other docs in this repo
- None: no Markdown existed before this pass [cmd:gather-evidence.sh: docs.txt empty].

## Current state
- 2026-12-07: live page equals main's index.html, 9 projects listed [cmd:diff index.html site/home.html: no output].
- Last change 2026-12-04: bio rewrite and Outros replaces Nova [pr:#4].
- In flight: PR #1 open since 2026-10-21, stale [pr:#1].
- Known small fixes: meta description lists 6 of 9 projects; em dash in the title [path:index.html:7] [path:index.html:6].
