# persianPerch — Design System (windowsill)

> 2026-12-24 · the single source for how persianPerch looks. The code is
> [`perch/windowsill/static/perch.css`](../perch/windowsill/static/perch.css).
> Reworked on 2026-12-24 with the owner's four skills: **design-critique** (what was wrong),
> **design-taste-frontend** (anti-default discipline), **ui-ux-pro-max** (dashboard patterns, touch, contrast)
> and **ui-typography** (the text). **web-design-guidelines** stays the review checklist. §2 says who wins where
> they disagree. The four [mockups](../mockups/index.html) keep the look approved in 2026-10, in their own
> stylesheet; they show what the pages hold, not how they look now.

## 1. Design read

**A private, read-only ops dashboard for one technical owner, glanced at on a desktop and a phone, in a calm,
precise instrument language.** One person opens it to answer "is purrBrews OK, and if not, what changed?".
The page is quiet when the fleet is, so the only strong colour on it is the thing that needs a look.

| Dial (design-taste-frontend) | Value | Why |
|---|---|---|
| Design variance | 3 | Predictable grid: the eye has to find a hiss fast, every visit, in the same place |
| Motion intensity | 2 | Only state changes move (hover, press); nothing loops |
| Visual density | 7 | Compared, not read: nodes as rows, one line per event; air goes between groups, not inside them |

## 2. How the skills were reconciled

| Tension | Decision |
|---|---|
| The 2026-10 look came from `design-analysis` (cream, serif titles, coral). The owner's list of 2026-12-24 doesn't have it, and design-taste-frontend names cream with clay as the default to avoid and keeps serif off dashboards | **Retired.** One cool neutral family ("smoke") and sans only. Coral stays in one place, the shelf in the brand mark. |
| ui-ux-pro-max and design-taste-frontend want one accent colour on primary buttons | **On this page, colour means state.** Buttons are outlined in ink: a coloured button would read as another alarm. |
| Fonts: ui-ux-pro-max matches Fira Sans with Fira Code to dashboards; the old rule was "no web fonts" | Adopted, **served by perch itself** (about 109 KB, latin only), so the page still asks nothing of the internet. [ADR 0013](adr/0013-fira-fonts-vendored.md). |
| Base size: ui-ux-pro-max says 16 px, ui-typography 15 to 25 px, density asks for less | Body 15 px, nothing under 13 px (it was 14 and 12). |
| ui-typography: curly quotes and apostrophes, always | **Adopted**, which settles what the 2026-10 version left open. perch's copy has them in the templates; text from events is stored plain, so it can be searched and quoted, and the `typeset` filter sets it when shown. |
| ui-typography wants en dashes in ranges and em dashes in sentences; design-taste-frontend and this repo ban both | No em or en dash on the page. Ranges say "to", or a hyphen inside a chart's label. |
| design-taste-frontend: one theme per page, sections don't invert | The dark code window in the light theme is gone. Text quoted from the repo or a log is a **recessed surface, in mono**: "the repo says" still never looks like "perch says". |
| design-taste-frontend: icons from a library, never hand-drawn | None added. The five bodyLanguage glyphs (· ◦ ~ ! ?) are the owner's names made visible, and are text. |
| design-taste-frontend is written for landing pages, with React and Tailwind | Its hero, bento, marquee, imagery and stack rules don't apply. What does: one radius scale, full empty and error states, contrast, the copy audit, nothing shown twice. |
| ui-ux-pro-max: touch targets of 44 px | 40 px or more on a touch screen, 8 px apart; the night grid is 36 by 40 px so five nights fit a phone. WCAG 2.2 AA asks for 24. A link inside a sentence is exempt. |
| web-design-guidelines: "Title Case for headings" | Not adopted for headings: they are sentence case. Title Case is for **buttons** only (§7.10). |
| web-design-guidelines: `Intl.DateTimeFormat` for dates | Times are formatted on the server in the owner's `PERCH_TZ`, so every view agrees. The page has no JavaScript of its own but `static/trail-live.js` (ADR 0011). |

## 3. Tokens

All colours are CSS variables on `:root`; dark mode redefines them under
`@media (prefers-color-scheme: dark)`. Never write a hex value outside the token block (a test checks).
One exception, because they can't read CSS variables: the two `<meta name="theme-color">` tags in
`base.html` must equal `--bg` (light and dark). The favicon `perch.svg` has its own colours.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#f1f3f3` | `#101314` | page canvas |
| `--panel` | `#fbfcfc` | `#181c1d` | cards: lighter than the page in both themes |
| `--panel2` | `#e4e8e8` | `#262c2d` | active and selected states, a bar's track |
| `--line` | `#d9dede` | `#2b3132` | hairlines that only **group** |
| `--control` | `#788282` | `#737d7e` | the edge of anything you can operate: ≥ 3:1 |
| `--text` | `#14191a` | `#eff2f2` | headings, strong text, focus rings |
| `--body` | `#333a3b` | `#d0d6d6` | running text |
| `--muted` | `#535d5e` | `#a4aeaf` | secondary text, bars, sparklines |
| `--faint` | `#5c6667` | `#929c9d` | tertiary text (still AA) |
| `--accent` | `#cc785c` | same | the brand mark's shelf, nothing else |
| `--code-bg` | `#e9ecec` | `#0b0d0e` | text quoted from the repo or a log |
| `--slowBlink` `--earTwitch` `--unknown` `--tailFlick` `--hiss` | `#1f6538` `#255582` `#586162` `#744c00` `#ab1c38` | `#6cc283` `#7fabd8` `#9da6a7` `#e5ad5f` `#f4758e` | bodyLanguage only |
| `--slowBlink-soft` | `#d5e7da` | `#1c3625` | the fill of a night that went well |

**Radius (one scale, shape lock):** 6 px small (tree highlight, focus), 8 px controls and buttons,
12 px cards, pill for badges and chips. Nothing else.

**Spacing:** 4 px base with 2 px half-steps for tight pairs inside one component; 16 px between cards,
20 to 24 px between columns, 18 by 20 px card padding (16 px on a phone).

**Breakpoints:** 760 px (phone: nav on its own row, `.hide-sm` hidden), 900 px (the tree sidebar and purr's pill go),
1040 px (the overview's side column). An event row asks its **container** (720 and 1080 px), because the same row
sits in a wide page and a narrow column.

## 4. Contrast (measured, WCAG 2.2)

Checked with the WCAG relative-luminance formula on 2026-12-24; recheck when a token changes.

| Pair | Light | Dark | Needs |
|---|---|---|---|
| `--text` on any surface | 14.4 or more | 12.6 or more | 4.5 |
| `--body` on `--bg` / `--panel` / `--panel2` / `--code-bg` | 10.4 / 11.3 / 9.4 / 9.8 | 12.7 / 11.7 / 9.6 / 13.2 | 4.5 |
| `--muted` on the same | 6.1 / 6.6 / 5.5 / 5.7 | 8.2 / 7.6 / 6.2 / 8.6 | 4.5 |
| `--faint` on the same | 5.3 / 5.8 / 4.8 / 5.0 | 6.6 / 6.1 / 5.0 / 6.9 | 4.5 |
| `--control` edge on the same | 3.5 / 3.8 / 3.2 / 3.3 | 4.4 / 4.1 / 3.4 / 4.6 | 3 (1.4.11) |
| a badge's text on its own 11 % tint, worst case | 4.9 | 5.4 | 4.5 |
| a bodyLanguage colour on `--panel`, or `--panel` on it (a mark, a filled disc): slowBlink / earTwitch / unknown / tailFlick / hiss | 6.9 / 7.6 / 6.2 / 7.4 / 6.9 | 7.9 / 7.1 / 6.9 / 8.6 / 6.4 | 4.5 |
| the glyph of a good night on `--slowBlink-soft` | 5.5 | 6.0 | 4.5 |
| a vitals bar (`--muted` / `--tailFlick` / `--hiss`) on its track (`--panel2`) | 5.5 / 6.1 / 5.8 | 6.2 / 7.1 / 5.3 | 3 (the number beside it carries the value) |
| a sparkline (`--muted`, 1.5 px) on `--panel` | 6.6 | 7.6 | 3 |

## 5. Type

Two families, each with one job. No third, no serif, no italics.

| Role | Face | Size / weight | Notes |
|---|---|---|---|
| Page title (`h1`) | Fira Sans | 27 px / 600 (24 on a phone) | −0.01em; `text-wrap: balance`; a file's path is 20 px mono |
| Section title (`h2`), wordmark | Fira Sans | 18 px / 600 | 15 px inside the senses card and for a day |
| Body | Fira Sans | 15 px / 400, line height 1.45 | running text at most 72 characters wide |
| Rows, tables, controls | Fira Sans | 14 px / 400, 500 on a button | |
| Badges, captions, code | Fira Sans, Fira Code | 13 px | the smallest size on the page |
| Identifiers, paths, code | Fira Code | 0.92em | `translate="no"`; **ligatures off**, so `->` in a log stays two characters |

Figures are tabular wherever they line up. Underlines are for links only, 1 px and 3 px below the text. No all caps.
If a font file is missing the system's own takes over (`font-display: swap`) and nothing else changes.

## 6. Components

- **Header:** solid `--bg` (no glass), 60 px, brand, four nav items, the fleet badge. The active item has a 2 px ink
  bar. On a phone the brand row scrolls away and the navigation stays. The fleet badge is here and nowhere else.
- **Page head:** the `h1` answers the page's question. The overview's says the verdict: "Good evening, barista. 8 things
  need a look."
- **Badge (bodyLanguage):** icon + word + colour, always all three, on an 11 % tint with no border. The one pill shape
  in a row: a sense or a subject beside it is plain text.
- **Dot:** state only, with `role="img"` and an `aria-label`. Never decorative. Only **beside a word that
  says the state** (the counts, the filter chips, a note, the header pill, "nineLives" in the footer).
  A state with no level word beside it is a **mark** instead.
- **Mark (`.mark`):** the level's glyph (· ◦ ~ ! ?, the badges' own), `role="img"` with the level as its label, the
  glyph `aria-hidden`. **tailFlick and hiss are filled discs; the rest is only the glyph**, so a list of forty apps
  shows its two problems before you read it. Used in the tree, the node page's rows and the senses' lists.
- **Card:** `--panel`, `--line` hairline, 12 px radius. A card groups things that belong together; inside one, a
  hairline separates. The side senses are sections of one card (`.sense`), not a card each.
- **Strip:** the counts per level, one line in the Nodes card's header; a zero is muted.
- **Node row (`.noderow`):** a node on the overview: name, badge and apps up on the left, CPU, RAM and disk with their
  lines on the right, so the nodes compare down a column. The whole row is the link's target. One caption under all.
- **Code window (`.card.codewin`):** repo content and logs on `--code-bg`, in mono; its `h2` is the file's name.
- **Chip and button:** anything pressable has a `--control` edge, turns to ink on hover and moves 1 px when pressed.
  A checked filter has a ✓ and an ink edge, so it isn't told by colour alone. Filters are grouped under a label.
  A static label is plain muted text (`.tag`), so it never looks pressable.
- **Tabs:** real links only. A view that doesn't exist yet is a sentence, not a disabled tab.
- **Event row (scentTrail):** time, badge, sense, subject link, title. One line where there is room, two or three where
  there isn't. Always in that order for a screen reader.
- **App list (`.applist`):** on catTree each node is a band and its apps fill as many columns as fit.
- **Images on a node's page** are shown without their digests (the full name is in the title); the app's page has them.
- **Header pill (purr):** how stale purr's last look is, in words: `purr 12 s ago`, `purr late, 2 min
  ago`, `purr missing, 6 min ago`, `purr late, no answer yet` (never answered), `purr starting`, `purr off`. The dot repeats the level; the words
  carry it. Hidden under 900 px, where the fleet badge says the same.
- **Attention card (`.card.attention`):** "Needs a look" on the overview, only when something is at
  tailFlick or worse: border tinted 55 % by the worst level, one row per item (badge, link, what is
  wrong, for how long). A collector's row has no link: its sentence names it ("purr is late: ..."). When nothing is, one calm sentence replaces it, and only if purr can see.
- **Vitals (`.vitals`, `meter`):** CPU, RAM and disk of a node. The number is the information; the bar
  is its shape and is `aria-hidden`. Bars are muted; the disk bar takes a level colour only when
  purr's own rule fired (85 % tailFlick, 95 % hiss), so colour still means state.
- **Note (`.note`):** one line about what is off, under a node or app: the level icon, an sr-only
  level word, then the sentence. `no data yet` is the muted variant.
- **Error page (`error.html`):** a wrong address or an unreadable fleet repo gets a page with the
  heading, what is wrong, what to check and links back (JSON stays for `/healthz` and `/static`).
  It renders without the fleet when the repo is the problem.
- **Live region (`#live`, M2):** the part of the overview, node and app pages that shows state. htmx
  (vendored, ADR 0003) polls its GET fragment (`/live/...`) every 30 s and swaps its contents, plus
  the header's purr pill and fleet badge (out-of-band). Everything focusable inside has a stable `id`
  so focus survives the swap; scroll is kept (`overflow-anchor: none`, or the browser follows a card that is being
  replaced to the end of the page); nothing animates. A change since the page last looked
  is said **once**, in one sentence, through the polite live region `#announce` (a poll with
  nothing new sends no sentence); the foot of the region says what time the state is from. Pages
  work with JavaScript off: they show the state as of load.
- **Grooming grid (`table.nights`, M2):** one row per job (`node job`, row header), one column per night
  (the day number, oldest to newest, the last 5 on a phone, so today is never off-screen), one disc per judged cell, **with the level's glyph on it** (`--panel` on the fill, §4; a good night has a soft fill, so a failed one is
  the first thing you see; the glyph is `aria-hidden`, the label says it all). The disc is a link
  to that run (`a.cell`, 32 by 28 px, 36 by 40 on a touch screen, the dot is `role="img"` with the job, night and state in its label);
  a night with nothing to judge is a faint dash (with its reason in the title and label), a night the
  timer doesn't fire is empty. Problems are listed in words under the grid, so colour is never alone.
  The chosen run shows below it (details, then its log in a code window); Copies sits beside it
  (stacked under it on a phone).
- **Sparkline (`svg.spark`, `.sparks`, M4):** a node's CPU, RAM or disk over a span, drawn on the server as inline SVG
  (`windowsill/spark.py`), no chart library and no script. The line is `--muted` and **never a level colour** (colour
  means state only, §2): a breached threshold shows as the usual badge or bar. Fixed scale 0 to 100 % so the same
  height means the same load everywhere; the span is cut into equal columns and a column with no stored data is a
  **gap** where the line breaks (a lone column is a dot), never interpolated. Every sparkline is `role="img"` with a
  text alternative, `RAM 24 h: 41-63 %, now 58 %` (lowest and highest column, the live reading, `, with gaps` when
  there are any); with nothing stored it is a sentence, not an empty box. Three sit side by side under a node's three
  meters (overview: 24 h; node page: 7 days from the 5-minute rows and 90 days from the hourly ones), with a
  caption saying the span (one for all the nodes on the overview). A `--line` baseline marks 0 %.
- **Endpoints card (`#glare`, M4):** `N of M answering` as a badge, then one line per endpoint that is not plainly up
  (mark, name, what is wrong); when all pass, one sentence. Not configured and waiting are each said in words.
- **Disks card (`#disks`, M4):** one line per drive Scrutiny reports (mark, host and device as a link to the node
  when the host is a node, model, one sentence); the node page has the same as a table with the powered-on hours
  and, when the summary disagrees with SMART attribute 9, the summary's figure in small type.
- **Outside card (`#binocs`, M4):** a `dl` of tunnel (Gatus's own check, so no request of its own), speedtest and
  releases, then the newer releases as lines. Notices only: nothing here is ever worse than earTwitch, and none of it
  moves the fleet badge.
- **Home card (`#whiskers`, M5):** `N sensors watched` as a badge, then one line per entity not in its usual state
  (mark, name, the word the owner chose for that state, such as `wet`); when all are, one sentence. Not configured and
  waiting are each said in words. Only a tailFlick or hiss from the house moves the fleet badge; a door is a notice.
- **Live trail (`#new-events`, M5):** on `/trail`, above the day groups, "Since you opened this page": the events
  that arrived while the page was open, newest first, in the same rows as the list below, delivered by a
  server-sent stream ([ADR 0011](adr/0011-live-scenttrail-sse-extension.md)) through the page's own filters. Each
  message replaces the whole list (so a reconnect never doubles a row); the rows' links have stable ids, so focus
  and scroll stay; nothing is announced except one sentence for a new hiss; nothing animates. With JavaScript off the
  section is hidden and the page is the list as of load.
- **Unknown is a state with a reason.** Grey never stands alone: the overview says why
  ("purr isn't configured", "waiting for purr's first look", "purr can't see them. <why>").

## 7. Rules for every change (the checklist)

From web-design-guidelines and the skills in §2, applied to this product; a reviewer checks these.

1. Every new colour pair is added to §4 with its measured ratio, both themes.
2. Severity is never colour alone: icon + word + colour. Where there is no room for the word (a grid cell, a row
   with only a name), the **glyph** goes on or instead of the dot: a bare coloured dot is not allowed (M3).
   Playwright checks the grid: every judged cell has a visible glyph at 4.5:1 against its fill.
3. Focus: `:focus-visible` ring, never removed without a replacement; skip link stays.
4. Semantics before ARIA: `<a>` navigates, `<button>` acts, breadcrumbs are
   `<nav aria-label="Breadcrumb">`, headings don't skip levels.
5. Decorative glyphs (`↗`, `▸`) are `aria-hidden="true"`.
6. Transitions list their properties (never `transition: all`); everything stops under
   `prefers-reduced-motion`.
7. Numbers that compare are `tabular-nums`; identifiers are `translate="no"`.
8. Native `<select>` and inputs set `background-color` and `color` explicitly.
9. Filters live in the URL (GET form), so every view of the trail is a link.
10. Buttons say what they do in Title Case (`Apply Filters`, later `Acknowledge`).
11. Copy: active voice, numerals for counts, the middle dot at most once per line, `…` not `...`,
    curly quotes and apostrophes, no em or en dash in perch's own copy (tests check the pages).
12. Empty states say what will fill them and when; long text wraps (`overflow-wrap: anywhere`),
    flex children get `min-width: 0`.
13. No hex outside the token block; no new radius; no third typeface; no colour that isn't a state.
14. A page that shows state says how old it is and never shows green by default: with no data, or
    when purr can't see, it says unknown and why (M1).
15. Before a milestone gate: `scripts\test.ps1` passes, including the Playwright layout check
    at 1400 px dark/light, 768, 390 and 320 px (no horizontal scroll, no console errors).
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
22. Nothing is said twice on a page: a fact has one place, and what needs a look comes first in the source order too.
23. Anything wider than its card scrolls inside `.tablewrap`, never the page (a 90-night grid at any width).
