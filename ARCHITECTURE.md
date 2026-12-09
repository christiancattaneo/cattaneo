# ARCHITECTURE.md: cattaneo

## Stack
- Hand-written HTML with one inline `<style>` block; no framework, bundler or JavaScript [path:index.html:11] [cmd:grep -c '<script' index.html: 0].
- Fonts: Inter and Newsreader from Google Fonts [path:index.html:10].
- Hosting: Vercel, static, HSTS on [cmd:curl -sI https://cattaneo.ai: "server: Vercel", "strict-transport-security: max-age=63072000"].

## Map
| Path | Lines | Job |
|---|---|---|
| `index.html` | 136 | Head and CSS (1-68), header with portrait (72-78), About (80-85), Projects list (87-127), footer links (129-133) [path:index.html:136] |
| `portrait.jpg` | binary | 800x800 JPEG, 94,362 bytes [cmd:curl -sI /portrait.jpg: content-length 94362] |
| `.gitignore` | 1 | `.vercel` [path:.gitignore:1] |

## Request and data flow
1. Browser GETs `/`; Vercel serves index.html from its edge cache [cmd:curl -sI: "x-vercel-cache: HIT", "cache-control: public, max-age=0, must-revalidate"].
2. The head preconnects to Google Fonts and loads the stylesheet [path:index.html:8].
3. `portrait.jpg` loads at 112x112 with fixed width and height attributes [path:index.html:73].
4. Each project row is one `<a>` opening the project in a new tab with `rel="noopener"` [path:index.html:90].
5. Footer links: GitHub, X and a mailto [path:index.html:130].

## External services
| Service | For | Where | Env var |
|---|---|---|---|
| Vercel | Hosting and TLS | live headers [cmd:curl -sI https://cattaneo.ai] | none |
| Google Fonts | Inter, Newsreader | [path:index.html:10] | none |
| GitHub, X | Outbound links only | [path:index.html:130] | none |

## Invariants
| Invariant | Enforced | Breaks when |
|---|---|---|
| The repo file is the live page (no build) | By having no build step [cmd:diff index.html site/home.html: no output] | Someone adds a framework without a build config |
| Portrait is square | NOT ENFORCED; `object-fit: cover` hides a bad crop [path:index.html:26] | A 4:3 photo is committed and the face gets cropped |
| One short line per project | NOT ENFORCED [owner:2026-12-04] | Outros already has 3 sentences [path:index.html:96] |
| Meta description matches the list | NOT ENFORCED [path:index.html:7] | Already broken: 6 named, 9 shown |
| Every outbound link has `target="_blank" rel="noopener"` | By hand, 11 of 11 today [cmd:grep -c 'target="_blank" rel="noopener"' index.html: 11] | A new row copied from elsewhere drops `rel` |
| Page works with fonts blocked | Fallback stacks [path:index.html:17] [path:index.html:30] | A new font-family without a fallback |
| Layout stacks under 560px | Media query [path:index.html:60] | A new element with a fixed width over 350px |
| Text contrast passes 4.5:1 | `--muted` #666666 is 5.74:1 on white [path:index.html:12] [cmd:python3 contrast calc: 5.74] | Muted color lightened past #767676 |
| No secrets or env | No env reads exist [cmd:gather-evidence.sh: env-names.txt empty] | A form or API call is added |

## Hot spots
- `index.html`: 30 of 34 commits touch it; the other 4 are 3 merges and the portrait swap [cmd:gather-evidence.sh: churn.txt "30 index.html"].
- The 2026-03-01 torus shape went fix, fix, revert, revert in one day [sha:5a0698a] [sha:959a7e9] [sha:19aa97e] [sha:116310c]; all of it was deleted by [sha:5649c4c].
- The bio paragraph: added in [sha:c870d46], then reworded in [sha:041c65b] [sha:23d89d5] [sha:68fd99d] [sha:14d33e5].

## If we deleted half
- It already happened: the redesign removed 824 lines including Three.js from cdnjs [sha:5649c4c].
- What remains could lose the Google Fonts lines and use the existing fallback stacks [path:index.html:8].
- Nothing else is removable without changing what a visitor sees [path:index.html].

## Not found
- No server code, API routes, forms or database: index.html has no `<form>` or script [path:index.html].
- No vercel.json, redirects or headers config in the repo [cmd:git ls-files].
