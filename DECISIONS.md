# DECISIONS.md: cattaneo
<!-- Newest first. One entry per decision. Append; never rewrite history, mark superseded instead. -->

## 2026-12-04: Bio names the school, the Gauntlet AI first cohort and past roles; Outros replaces Nova Video Studio
- Why: not recorded beyond the PR body, which quotes the new bio and says "Replace the Nova Video Studio project with Outros (outros.io)" [pr:#4] [sha:14d33e5].
- Status: active [path:index.html:83] [path:index.html:94].

## 2026-12-04: Drop "top of" from the Gauntlet AI line
- Why: PR body: "Removes "top of" and the Northeastern school name." [pr:#3] [sha:68fd99d].
- Status: "top of" stays out (active); the Northeastern removal was undone the same day by [pr:#4].

## 2026-12-04: Square 800x800 portrait replaces the 400x400 one
- Why: "a new square crop of the outdoor photo, framed on head and shoulders" and "There is no Open Graph image that uses the portrait." [pr:#2] [sha:0baac26].
- Status: active [path:portrait.jpg].

## 2026-12-01: Add Safe & Sound, Nova Video Studio, Cosign and Vril to the list
- Why: not recorded [sha:beff7ca] [sha:ac143cc] [sha:4b8fbff] [sha:0482d5c].
- Status: active except Nova, superseded by Outros on 2026-12-04 [pr:#4].

## 2026-12-01: Replace the site with an approved minimalist design and a portrait
- Why: subject only: "approved minimalist design"; deleted the Three.js torus, Space Grotesk and JetBrains Mono (824 lines) [sha:5649c4c].
- Status: active [path:index.html:12].

## 2026-12-01: Show only the five live products; drop Vril and older projects
- Why: not recorded [sha:b08a04c].
- Status: superseded the same day; Vril came back in [sha:0482d5c].

## 2026-12-01: Feature Alternative Health, Natural Homes, Natural Clothes and Natural Gyms; add a Gauntlet AI bio
- Why: not recorded [sha:c870d46].
- Status: active [path:index.html:102].

## 2026-10-21: Personal projects only; each card is a name, a link and one plain line
- Why: "Replace the old product list with verified personal projects. Each card has a name, a link, and one plain line from the live page." [sha:9a3d14c].
- Status: active, and now an owner rule [owner:2026-12-04].
- Open, not merged: "Show current personal projects only", a Cursor branch with the same aim, left open since 2026-10-21 [pr:#1].

## 2026-03-01: Torus proportions R_maj=1.1, R_min=0.95 ("the sweet spot")
- Why: tried 1.1/0.95, then a horn torus 0.35/1.2, reverted to 2.0/0.8, then back to 1.1/0.95 [sha:5a0698a] [sha:959a7e9] [sha:19aa97e] [sha:116310c].
- Status: superseded 2026-12-01; the torus was deleted [sha:5649c4c].

## 2026-02-24: Light "solar greco-futurism" gold palette after a dark cyberpunk rebuild the same day
- Why: not recorded [sha:9ee580a] [sha:102388c].
- Status: superseded 2026-12-01 by black on white [sha:5649c4c].

## 2026-02-24: Remove the ARR stat
- Why: not recorded [sha:9a043ba].
- Status: active; the page shows no revenue figures [path:index.html].

## 2026-02-24: Three.js wireframe torus hero, light mode, full mobile layout
- Why: not recorded [sha:98b4502].
- Status: superseded 2026-12-01 [sha:5649c4c].

## 2026-02-24: Ship the site as one static index.html
- Why: not recorded [sha:ac93827].
- Status: active; still one file, no build [path:index.html].

## Not found
- No closed-unmerged PRs; the only unmerged PR is still open [pr:#1].
- No commit or PR records why the minimalist redesign was chosen beyond "approved" [sha:5649c4c].
