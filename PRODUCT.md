# PRODUCT.md: cattaneo

## What it is
- A one-page personal site: name, a one-line role, an About paragraph, a Projects list and 3 contact links [path:index.html:72] [site:"AI Engineer · Austin, TX" @ /].
- Sections are labelled [site:"About" @ /] and [site:"Projects" @ /].

## Who it is for (and not for)
- Not stated on the site or in any commit. The meta description describes the owner for search results [path:index.html:7].

## The offer
- Nothing is sold; no prices, forms or sign-up on the page [path:index.html].

## Promises we make
| Claim on the page | Kept by |
|---|---|
| [site:"In beta on TestFlight." @ /] (Outros) | NOT ENFORCED IN CODE; hand-edited text [path:index.html:96] |
| [site:"Opening soon in Austin." @ /] (Cosign) | NOT ENFORCED IN CODE [path:index.html:120] |
| Each project line matches that project's live site | NOT ENFORCED; the rule dates from [sha:9a3d14c] and [sha:f99381e] "Update Safe and Sound card to match current site" |
| Every project link resolves | NOT ENFORCED; nothing checks the 9 links [path:index.html:90] |

## Funnel
1. Visitor lands on `/` (search or a shared link) [path:index.html:6].
2. Reads the About paragraph [path:index.html:83].
3. Clicks a project row; it opens the project's own site in a new tab [path:index.html:90].
4. Or uses the footer: [site:"GitHub" @ /], [site:"X" @ /], [site:"Email" @ /] (a mailto) [path:index.html:130].

## Non-goals
- Work or employer projects in the list [owner:2026-12-04].
- Revenue numbers on the page; the ARR stat was removed [sha:9a043ba].
- Animation or 3D: the Three.js torus was removed in the redesign [sha:5649c4c].

## Open questions
- The meta description names 6 projects and omits Outros, Cosign and Vril [path:index.html:7].
- The Outros line is 3 sentences against "at most one short line" [path:index.html:96] [owner:2026-12-04].
- The Vril line does not say what Vril is: [site:"You can't stop what's coming." @ /] [path:index.html:124].
- PR #1 is open with an older list; close or leave it [pr:#1].

## Not found
- No audience statement, analytics or conversion goal anywhere in the repo or PRs [path:index.html].
- No Open Graph image or tags [pr:#2] [path:index.html:7].
