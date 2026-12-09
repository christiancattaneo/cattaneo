# VOICE.md: cattaneo

## Fact sheet
| Field | Value |
|---|---|
| What it is | [site:"Christian Cattaneo" @ /], [site:"AI Engineer · Austin, TX" @ /] |
| For whom | Not stated [path:index.html] |
| What they do instead | Not stated [path:index.html] |
| True difference | Each project is a link plus one plain line from its live site [sha:9a3d14c] |
| Numbers | Only inside project lines, e.g. [site:"rated out of 100" @ /] |
| A limit | Not stated [path:index.html] |
| An enemy | Not stated [path:index.html] |
| The offer | None; nothing is sold [path:index.html] |
Full copy inventory: `copy.txt` in the evidence folder, 52 lines [cmd:wc -l copy.txt: 52].

## How we sound
- First person, plain facts, no adjectives about himself: [site:"I'm an AI engineer based in Austin." @ /] and [site:"was in Gauntlet AI's first cohort" @ /].
- Project lines say what the thing does with concrete nouns: [site:"Non-toxic home gym gear in wood, steel, cork, wool, hemp and leather, with the plastic named where there is some." @ /] and [site:"Natural-fiber clothing, each piece rated out of 100 for what it is made of, from the fabric to the thread." @ /].
- Status is stated flatly, in a short final sentence: [site:"In beta on TestFlight." @ /] and [site:"Opening soon in Austin." @ /].

## Words we use / words we never use
- Labels are one word: [site:"About" @ /], [site:"Projects" @ /], [site:"GitHub" @ /], [site:"Email" @ /].
- "Austin" appears 4 times in visible copy (role line, bio, Safe & Sound, Cosign) [cmd:grep -o Austin site/home.txt | wc -l: 4].
- Never "top of" for the Gauntlet AI cohort; removed on purpose [pr:#3].
- Never the kit's banned words ("clean", "seamless", "premium" and the rest); shipped copy has 0 [cmd:grep -ciE '<banned list>' copy.txt: 0].

## Patterns
| Slot | Shipped example |
|---|---|
| Headline | The name only: [site:"Christian Cattaneo" @ /] |
| Sub-line | Role and city with a middle dot: [site:"AI Engineer · Austin, TX" @ /] |
| Project row | Name, bare domain, one line: [site:"Safe & Sound" @ /] then [site:"safeandsound.dev" @ /] |
| Button | None; each row ends in a "→" arrow [path:index.html:93] |
| Email subject, greeting, error | None exist on a static page [path:index.html] |

## Owner rules (anything written as Christian)
- "No em dashes." [owner:2026-10-07]
- Personal projects only; each a link plus at most one short line; black text on white; square cropped photo [owner:2026-12-04]
- "When asked for a copyable message, plain text, no markdown or special characters." [owner:2026-10-10]

## Tells to avoid
| Where | Tell |
|---|---|
| `<title>` | An em dash between the name and "AI Engineer" [path:index.html:6] |
| Alternative Health line | Rule of three: [site:"Decodes lab data, analyzes ingredients, and tracks contaminants" @ /] [path:index.html:104] |
| Natural Homes line | Triad verb opener: [site:"Build, buy, and live in homes" @ /] [path:index.html:108] |
| Vril line | A slogan that does not say what it is: [site:"You can't stop what's coming." @ /] [path:index.html:124] |
| Outros line | 3 sentences where the rule allows one short line [path:index.html:96] [owner:2026-12-04] |
- No "X, not Y" or "No X. No Y." patterns in shipped copy [cmd:grep on copy.txt: 0 hits].
- Every row CTA is the same arrow, 9 times, which is fine for a list [cmd:grep -c 'class="arrow"' index.html: 9].

## Not found
- No email templates, error messages or OG text: the repo is one HTML page [cmd:git ls-files].
- No audience, limit or enemy stated anywhere [path:index.html].
