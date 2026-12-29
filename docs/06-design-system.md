# persianPerch — Design System (windowsill)

> 2026-12-29 · the single source for how persianPerch looks. The code is
> [`perch/windowsill/static/perch.css`](../perch/windowsill/static/perch.css).
> The look is the **lamp** look of the owner's `house-blend-design` skill, the one tabbyTally has, chosen from three
> drawings on 2026-12-29 ("Cat tree"). It replaces the cool neutrals of 2026-12-24. The four
> [mockups](../mockups/index.html) keep the look approved in 2026-10; they show what the pages hold, not how they look.

## 1. Design read

The overview answers one question, **"is everything all right?"**, and asks for one thing: the item that needs a look.
Its one loud thing is the **cat tree**: a branch per node, a bead per app, and the cat sitting where you are needed.
When nothing is wrong, it sleeps on the top branch. Every other page is quiet and answers its own question.

- Calm beats striking: one loud thing on a page, at most one filled button.
- One warm light behind the answer. No other colour decorates, and **no colour means a state**.
- The picture carries facts, and words carry them too: cover the cat and every name and figure is still there.
- Night is its own design. It follows the device; there is no switch.

## 2. Where the skills and this project disagree

| Tension | Decision |
|---|---|
| The old rule: "colour means state", with a green, blue, amber and red | **Retired.** The lamp has one light, so a state is a glyph and a word; tailFlick is outlined, hiss is filled. It also reads the same to every eye. |
| house-blend: glass panels, but never glass on glass | Cards and the navigation are glass. What lies inside a card is solid or a field. With reduced transparency they are solid. |
| house-blend: "no cat puns in labels" | perch's senses and levels are the owner's names (CLAUDE.md) and stay, beside a plain word: "Backups groom". |
| house-blend: Figtree for everything | For perch's own words. **Text quoted from the repo or a log stays in Fira Code**, so "the repo says" never looks like "perch says" ([ADR 0014](adr/0014-figtree-vendored.md)). |
| house-blend: a page's own glow behind the main number | Behind the tree on the overview; small, in the top right corner, elsewhere. |
| web-design-guidelines, Title Case for headings and buttons | Sentence case everywhere ("Apply filters"), as house-blend asks. |
| web-design-guidelines: `Intl.DateTimeFormat` | Times are formatted on the server in the owner's `PERCH_TZ`, so every view agrees. |
| ui-typography wants en and em dashes; design-taste-frontend and this repo ban them on the page | None on the page. Ranges say "to", or a hyphen inside a chart's label. |
| design-taste-frontend: icons from a library | Four small line icons for the phone's navigation, inline in `base.html`; the cat in `_cat.html`. Both decorative, both coloured by CSS. |

## 3. Tokens

All colours are CSS variables on `:root`; night redefines them under `@media (prefers-color-scheme: dark)`. Never write
a colour outside the token block (a test checks). One exception: the two `theme-color` tags in `base.html` can't read
variables and must equal `--base`.

| Token | Day | Night | Use |
|---|---|---|---|
| `--base` | `#cfdfff` | `#0b0f26` | the page |
| `--ink` | `#1f2547` | `#f4f5ff` | text, focus rings, a filled mark |
| `--ink-soft` | `#474c6b` | `#bec5e6` | secondary text, sparklines |
| `--warm…` | `rgb(255 210 61 / .85)` | `rgb(245 165 36 / .55)` | the one light, fading out in two steps |
| `--halo…`, `--far…` | white | blue, bottom right | what the light falls into |
| `--glass`, `--glass-solid` | white 60 %, `#fff` | `rgb(24 29 62 / .56)`, `#1a1f40` | cards and navigation; solid with reduced transparency |
| `--field`, `--field-edge` | white 66 %, ink 60 % | white 8 %, white 45 % | controls, quoted text |
| `--strong`, `--on-strong` | `#1f2547`, `#fff` | `#ffcf4d`, `#1f2547` | the one filled button |
| `--calm` | `#dfe6f7` | `#2a3158` | the disc of a night that went well |
| `--pic`, `--pic-mark`, `--pic-light` | `#8793bd` `#626d9c` `#d3d9ee` | `#ffcf4d` `#d3921c` `#fff0b8` | the cat, shelves, beads and bars |
| `--wood` | `#a9b4d6` | `#4a4f7d` | the trunk |

Where the light stands is per page: `--gx`, `--gy` and `--gr` on `body` and `.p-perch`.

**Radius:** 28 px panels, 16 px controls, pill for badges and the navigation.
**Breakpoints:** 760 px (phone: the navigation floats at the bottom, `.hide-sm` hidden), 1000 px (overview and groom
in two columns, the tree sidebar). An event row asks its container (46 rem).

## 4. Contrast (measured, WCAG 2.2)

Measured on 2026-12-29 in two ways. **In the pixels:** nine pages at 1280 and 390 px, day and night, each line of text
against what is really behind it, the light and the glass included. The lowest was **5.5 by day and 5.6 by night** (4.5
needed). **From the tokens**, where the light is strongest:

| Pair | Day | Night | Needs |
|---|---|---|---|
| `--ink` on the page / at the light's centre / on a card | 11.1 / 10.3 / 13.3 | 17.4 / 5.0 / 16.2 | 4.5 |
| `--ink-soft` on the page / on a card / on a card over the light | 6.2 / 7.5 / 7.2 | 11.1 / 10.3 / 6.2 | 4.5 |
| a filled mark or badge (`--base` on `--ink`) | 11.1 | 17.4 | 4.5 |
| the glyph of a good night on `--calm` | 6.7 | 7.3 | 4.5 |
| the filled button | 14.9 | 10.1 | 4.5 |
| a control's edge on the page / on a card | 3.7 / 3.9 | 4.5 / 4.5 | 3 |
| a vitals bar on its track | 3.3 | 3.8 | 3 (the number beside it carries the value) |
| a bead on the page / at the light's centre | 3.7 / 3.5 | 7.1 / 2.0 | none: "16 of 17 up" is written under it |

`--ink-soft` never stands on the bare light: text on the glow is `--ink`.

## 5. Type

Figtree for perch's words, Fira Code for quoted text; both served by perch. Sizes are in `rem`, so the page follows the
reader's text size: at 320 px and twice the size nothing is cut off or overlaps.

| Role | Size / weight |
|---|---|
| The overview's verdict (`.big`) | 56 to 84 px / 600 |
| Page title (`h1`) | 36 to 48 px / 600 |
| Card title (`h2`) | 20 px / 600 |
| Body | 17 px / 400, line height 1.45, at most 68 characters wide |
| Tables, controls | 16 px |
| Captions, badges | 15 px |
| The phone's navigation | 13 px, the smallest |

Emphasis is size or weight, never colour or capitals. Figures are tabular wherever they line up.

## 6. Components

- **Cat tree (`.cattree`):** an ordered list of nodes, left and right in turn. A shelf is as long as the node has apps,
  with a bead for each app perch watches (`aria-hidden`: the line under it says "16 of 17 up"). An app that is down hangs
  lower, as a ring; one perch can't see is hollow. A node in trouble has a mark, and its note when every app is up. An
  app never started has no bead and is said in words. The whole branch is the link's target.
- **The cat (`_cat.html`):** two poses, drawn once as SVG. Awake on the branch of the item in the card; asleep on the top
  branch when nothing needs a look. If perch can't see, it stays awake: it never says "all well" about something unseen.
- **Needs a look (`.needs`):** one item with its level, "1 of 7", what and for how long, **Acknowledge** (only when a litter is
  open for it) and its links. "Show next" is a plain link, `/?look=<subject>`: it moves the cat too, works without
  JavaScript, and the 30 s refresh stays on it. An item that has cleared falls back to the first.
- **Also watched (`.watching`):** Backups, Endpoints, Disks and Home, one line each, linked to the detail.
- **Everything perch watches (`/senses`):** the whole needs-a-look list, the alerts with their Acknowledge buttons, a card per
  sense and the legend. The overview's details live here.
- **Badge and mark:** the level's glyph (· ◦ ~ ! ?) with its word (badge) or with the word as its label (mark). tailFlick is
  outlined as a badge and filled as a mark, hiss is always filled, the rest is plain, so trouble comes first.
- **Header:** the name, four pages, purr's age and the fleet's state. The overview's title already says the state, so
  there the fleet badge is for screen readers only. purr's age says how stale the page is: `purr 12 s ago`, `purr late, 2 min ago`,
  `purr starting`, `purr off`. On a phone the other pages leave it out.
- **Chip and button:** 48 px high, with an edge; a chosen chip has a ✓ and a thicker edge. The filled button is the page's
  one main action (Acknowledge, Apply filters); on `/senses`, where there are several, none is filled.
- **Vitals (`.vitals`) and history (`.sparks`), on a node's page:** CPU, RAM and disk; the number is the information, the bar
  its shape. The bar is `--ink` when purr's own disk rule fired (85 %, 95 %). Lines are inline SVG drawn on the server
  (`windowsill/spark.py`), 0 to 100 %, 7 and 90 days, always `--muted`, with a text alternative; a column with no data
  is a gap, never interpolated.
- **Event row (scentTrail):** time, badge, sense, title, subject. One line where there is room, stacked where there isn't.
- **Grooming grid (`table.nights`):** a row per job, a column per night, a disc per judged cell with the level's glyph on it.
  A good night is a soft disc and a failed one is filled. The disc links to that run, shown below the grid. A night with
  nothing to judge is a dash with its reason; one the timer doesn't fire is empty. The last 5 nights show on a phone.
- **Quoted text (`.codewin`, `.quote`):** README, backup file or log, in Fira Code. The class `mono` marks an identifier in
  the markup and has no style of its own.
- **Error page:** what is wrong, what to check and a way on. It renders without the fleet when the repo is the problem.
- **Live region (`#live`, M2):** the part of the overview, node and app pages that shows state. htmx
  (vendored, ADR 0003) polls its GET fragment (`/live/...`) every 30 s and swaps its contents, plus
  the header's purr pill and fleet badge (out-of-band). Everything focusable inside has a stable `id`
  so focus survives the swap; scroll is kept (`overflow-anchor: none`, or the browser follows a card that is being
  replaced to the end of the page); nothing animates. A change since the page last looked
  is said **once**, in one sentence, through the polite live region `#announce` (a poll with
  nothing new sends no sentence); the foot of the region says what time the state is from. Pages
  work with JavaScript off: they show the state as of load.
- **Live trail (`#new-events`, M5):** on `/trail`, above the day groups, "Since you opened this page": the events
  that arrived while the page was open, newest first, in the same rows as the list below, delivered by a
  server-sent stream ([ADR 0011](adr/0011-live-scenttrail-sse-extension.md)) through the page's own filters. Each
  message replaces the whole list (so a reconnect never doubles a row); the rows' links have stable ids, so focus
  and scroll stay; nothing is announced except one sentence for a new hiss; nothing animates. With JavaScript off the
  section is hidden and the page is the list as of load.
- **Unknown is a state with a reason.** The overview never says "Nothing needs a look" when purr can't see: it says "Not the
  whole picture yet" and why.

## 7. Rules for every change (the checklist)

From web-design-guidelines and the skills in §2, applied to this product; a reviewer checks these.

1. Every new colour pair is added to §4 with its measured ratio, both themes.
2. Severity is a glyph and a word, never a colour. Where there is no room for the word (a grid cell, a row
   with only a name), the **glyph** goes on or instead of the dot: a bare coloured dot is not allowed (M3).
   Playwright checks the grid: every judged cell has a visible glyph at 4.5:1 against its fill.
3. Focus: `:focus-visible` ring, never removed without a replacement; skip link stays.
4. Semantics before ARIA: `<a>` navigates, `<button>` acts, breadcrumbs are
   `<nav aria-label="Breadcrumb">`, headings don't skip levels.
5. Decorative glyphs and drawings (`▸`, the cat, the beads) are `aria-hidden="true"`.
6. Transitions list their properties (never `transition: all`); everything stops under
   `prefers-reduced-motion`.
7. Numbers that compare are `tabular-nums`; identifiers are `translate="no"`.
8. Native `<select>` and inputs set `background-color` and `color` explicitly.
9. Filters live in the URL (GET form), so every view of the trail is a link.
10. Buttons say what they do, in sentence case (`Apply filters`, `Acknowledge`). At most one is filled.
11. Copy: active voice, numerals for counts, the middle dot at most once per line, `…` not `...`,
    curly quotes and apostrophes, no em or en dash in perch's own copy (tests check the pages).
12. Empty states say what will fill them and when; long text wraps (`overflow-wrap: anywhere`),
    flex children get `min-width: 0`.
13. No hex outside the token block; no new radius; no third typeface; no colour that decorates or means a state.
14. A page that shows state says how old it is and never shows green by default: with no data, or
    when purr can't see, it says unknown and why (M1).
15. Before a milestone gate: `scripts\test.ps1` passes, including the Playwright layout check
    at 1400 px dark/light, 768, 390 and 320 px (no horizontal scroll, no console errors). By hand: 320 px with text at
    twice the size, and reduced transparency.
16. Anything perch links to outside itself leaves no trace of where perch lives: `base.html` sets
    `<meta name="referrer" content="same-origin">`, so the private address never reaches GitHub.
17. A list is a list: events, counts and attention rows are `ul > li` (with `role="list"` where CSS
    removes the bullets); the first cell of a table row that names the row is `th scope="row"`.
18. A number and its unit never split across lines: the `ago` and `span` filters glue with U+00A0,
    `typeset` glues the ones in event text, and vitals numbers are `nowrap`. Stored event text keeps plain spaces so it stays searchable.
19. Errors are pages: HTML with what is wrong, what to check and a way on, never bare JSON.
20. A region that refreshes keeps `id`s on what can hold focus, says when its state is from, never
    announces a poll that found nothing new, and has no motion of its own (M2, ADR 0003). The live trail follows
    the same rule: a stream announces a new hiss once and nothing else (M5, ADR 0011).
21. A name with no break points (an image, an endpoint, a release) wraps: `overflow-wrap: anywhere` on the row's
    body and `min-width: 0` on its flex children. Playwright measures `scrollWidth <= clientWidth` at 0, 5 and 12 %
    wider glyphs, because a phone's fonts are not ours (M5, task 0).
22. A fact has one place on a page, except what the cat tree draws, which is written too, and what needs a look comes first in the source order too.
23. Anything wider than its card scrolls inside `.tablewrap`, never the page (a 90-night grid at any width).
