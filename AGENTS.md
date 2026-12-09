# AGENTS.md: cattaneo

One static HTML page (Christian Cattaneo's personal site) served by Vercel at https://cattaneo.ai [path:index.html] [cmd:curl -sI https://cattaneo.ai: "server: Vercel"]. See BRAIN.md for the full index.

## Commands
```bash
python3 -m http.server 8765        # local preview; serves index.html unchanged
curl -s https://cattaneo.ai | diff - index.html   # after merge: live page equals the repo file
```
- No package.json, build, typecheck, lint or test exists: the repo is 3 files [cmd:git ls-files: .gitignore, index.html, portrait.jpg].
- Local preview verified: the served page is byte-identical to index.html [cmd:curl localhost:8765 | cmp - index.html: identical].
- Live verified 2026-12-07: https://cattaneo.ai equals main's index.html [cmd:diff index.html site/home.html: no output].

## Repo map
| Path | What |
|---|---|
| `index.html` | The whole site: inline CSS, bio, project rows, footer links. No JavaScript [path:index.html] [cmd:grep -c '<script' index.html: 0] |
| `portrait.jpg` | 800x800 square photo shown at 112px [path:portrait.jpg] [cmd:sips portrait.jpg: 800x800] |
| `.gitignore` | Ignores `.vercel` only [path:.gitignore:1] |

## Gotchas
- Adding a project means copying a whole `<li><a class="row">` block; there is no data file or template [path:index.html:90].
- The meta description names 6 projects; the page shows 9 (Outros, Cosign, Vril missing). Update both [path:index.html:7].
- The `<title>` holds an em dash, which the owner bans; fix it when you next touch the head [path:index.html:6] [owner:2026-10-07].
- The portrait must already be a square crop: `object-fit: cover` will silently cut a non-square photo [path:index.html:26] [pr:#2].
- The bio changed three times in four days; the PR body quotes the exact new text. Copy it word for word [sha:041c65b] [pr:#3] [pr:#4].
- "top of" Gauntlet AI Cohort 1 was removed from the bio on purpose; do not put it back [pr:#3].
- PR #1 (Cursor branch, 2026-10-21) is still open and stale: its list was replaced by [sha:5649c4c]. Do not merge it [pr:#1].
- No favicon, robots.txt or sitemap: all return 404 [cmd:curl -w '%{http_code}' /favicon.ico /robots.txt /sitemap.xml: 404].

## Boundaries
### Always
- Personal projects only; each a link plus at most one short line; black text on white; square cropped photo [owner:2026-12-04].
- No em dashes in anything you write [owner:2026-10-07].
- Commits and PRs appear only as Christian Cattaneo, with no "Generated with" footers or Co-Authored-By trailers [owner:2026-10-19].
- Open a PR per change with the new copy quoted in the body, as PRs #2 to #4 did [pr:#2] [pr:#3] [pr:#4].
### Ask first
- Adding any script, tracker or embed: the page runs zero scripts today [cmd:grep -c '<script' index.html: 0].
- Rewriting the bio or a project line: each wording landed via its own PR [pr:#3] [pr:#4].
### Never
- Work or employer projects in the project list [owner:2026-12-04] [sha:9a3d14c].
- Commit `.vercel` [path:.gitignore:1].
- Revenue figures on the page; the ARR stat was removed [sha:9a043ba].

## Definition of done
- Open the page locally at 1440px and 390px; the 560px breakpoint stacks header and domain [path:index.html:60].
- PR body quotes any new user-facing text [pr:#4].
- After merge, the live diff above prints nothing [cmd:diff index.html site/home.html: no output].
- No CI runs on PRs [cmd:ls .github: No such file or directory].

## Not found
- No CI, tests, linter or package.json: `git ls-files` lists 3 files [cmd:git ls-files].
- No vercel.json or deploy script; how merges reach Vercel is not recorded in the repo [path:.gitignore:1].
- No env vars referenced anywhere [cmd:gather-evidence.sh: env-names.txt empty].
