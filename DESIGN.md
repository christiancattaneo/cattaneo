---
version: alpha
name: cattaneo
description: One-page personal site, black text on white, serif name and bio, sans rows.
colors:
  ink: "#111111"     # index.html:12 --ink
  muted: "#666666"   # index.html:12 --muted
  line: "#e5e5e5"    # index.html:12 --line
  bg: "#ffffff"      # index.html:12 --bg
typography:
  display: { family: "Newsreader, Georgia, 'Times New Roman', serif", size: 44px, weight: 400, lineHeight: 1.1, letterSpacing: -0.015em }  # index.html:30
  about: { family: "Newsreader, Georgia, serif", size: 21px, lineHeight: 1.6 }  # index.html:41
  body: { family: "Inter, 'Helvetica Neue', Helvetica, Arial, sans-serif", size: 16px, lineHeight: 1.65 }  # index.html:17
  label: { size: 12px, weight: 500, letterSpacing: .08em, transform: uppercase }  # index.html:37
  small: { size: 15px }   # .sub and .desc, index.html:33,52
  meta: { size: 14px }    # .domain and footer, index.html:51,57
rounded:
  portrait: 14px   # index.html:26, the only radius
spacing:
  pageMax: 720px              # index.html:22
  pagePad: 120px 24px 72px    # index.html:22
  section: 72px               # index.html:35
  row: 22px 0                 # index.html:48
  footerTop: 80px             # index.html:57
  breakpoint: 560px           # index.html:60
motion:
  arrow: "transform .15s ease, color .15s ease; translateX(3px) on hover"  # index.html:53-54
components:
  row: "grid 1fr auto, name + domain + desc, arrow at right, 1px --line bottom border"  # index.html:46
---

## Overview
- Black text on a white page, one 720px column, a square portrait beside a serif name [path:index.html:22] [owner:2026-12-04].
- Screenshot is ground truth: white is 96.0% of the 1440px view and 89.5% at 390px; every other color is under 2% and comes from the photo or text [cmd:screenshot-share.py shot-1440.png shot-390.png].
- Taste DNA, from the 2026-12-01 redesign that replaced a gold Three.js torus page [sha:5649c4c]:
  - Trigger: a list of projects. Decision: rows with hairline dividers, no cards. Reason: the eye scans names, not boxes. Evidence [path:index.html:46].
  - Trigger: the name. Decision: serif at 44px, everything else sans and small. Reason: one focal point. Evidence [path:index.html:29].
  - Trigger: section titles. Decision: 12px uppercase muted label over a rule. Reason: structure without competing with the name. Evidence [path:index.html:36].
  - Trigger: hover. Decision: only the arrow moves 3px and the name underlines. Reason: feedback without decoration. Evidence [path:index.html:54].

## Colors
- Four tokens and nothing else; no accent color [path:index.html:12] [cmd:grep -oE '#[0-9a-fA-F]{3,6}' index.html: only the 4 tokens].
- `--muted` #666666 on white is 5.74:1, `--ink` is 18.88:1; both pass 4.5:1 [cmd:python3 contrast calc].
- The palette arrived with [sha:5649c4c]; before it the site was gold on light, and before that dark neon [sha:102388c] [sha:9ee580a].

## Typography
- Newsreader for the name and About, Inter for everything else, both from Google Fonts [path:index.html:10].
- Mobile drops the name to 36px and About to 19px [path:index.html:63].
- The previous Space Grotesk and JetBrains Mono were removed in [sha:5649c4c].

## Layout
- Single column, max 720px, centered; 120px top padding on desktop, 64px under 560px [path:index.html:22] [path:index.html:61].
- Header stacks portrait over name under 560px; the domain drops under the project name [path:index.html:62] [path:index.html:66].

## Elevation & Depth
- None: no shadows anywhere; depth comes from 1px `--line` rules only [path:index.html:38] [path:index.html:48].

## Shapes
- One radius, 14px, on the portrait only [path:index.html:26].
- Portrait is a 112px square with a 1px `--line` border [path:index.html:26] [pr:#2].

## Motion & Micro-interaction
- One transition: the row arrow, .15s ease, moves 3px right and darkens on hover [path:index.html:53].
- No scroll or load animation since the torus was deleted [sha:5649c4c].

## Voice & Content Strategy
- See VOICE.md [path:index.html:83].

## Components
| Component | Spec | Source |
|---|---|---|
| Header | 112px portrait, h1, muted sub-line | [path:index.html:72] |
| Section label | 12px uppercase muted text over a 1px rule | [path:index.html:36] |
| Project row | Name 16/500, domain 14 muted, desc 15 muted, arrow | [path:index.html:46] |
| Footer | 3 muted links, 24px gap, ink on hover | [path:index.html:57] |

## Do's and Don'ts
| One-system check | Result | Evidence |
|---|---|---|
| One button pair | Pass: no buttons at all | [path:index.html] |
| One card style | Pass: one row style, no cards | [path:index.html:46] |
| One radius scale | Pass: a single 14px radius | [path:index.html:26] |
| One link look | Pass: rows and footer both go muted to ink on hover | [path:index.html:54] [path:index.html:58] |
| One heading scale | Fail: only an h1; section labels are `<div>`, so there is no h2 for screen readers | [path:index.html:81] |
| Text contrast | Pass: 5.74:1 minimum | [path:index.html:12] |
- Do keep black on white and a square photo [owner:2026-12-04].
- Don't add colored edges, cards, gradients or a per-project accent; the redesign removed all of them [sha:5649c4c].
- Drift candidate: make section labels `<h2 class="label">` so the heading order exists [path:index.html:81].
- Drift candidate: fonts load from Google; self-hosting would drop the third-party request [path:index.html:10].

## Drift
- Mobile-only sizes 36px and 19px are used once each; fine as breakpoint overrides [path:index.html:63] [path:index.html:64].
- `.row .desc` caps at 540px inside a 720px column; the only max-width besides the page [path:index.html:52].

## Not found
- No Tailwind, CSS files or theme module; all tokens come from one inline `:root` [path:index.html:12].
- Taste skill and Playwright run skipped; tokens come from source CSS and two headless-shell screenshots [cmd:chrome-headless-shell --screenshot at 1440 and 390].
- `npx @google/design.md lint` not run: the session's permission check blocked fetching the package [cmd:npx -y @google/design.md lint DESIGN.md: denied].
- No favicon or OG image [cmd:curl /favicon.ico: 404] [pr:#2].
