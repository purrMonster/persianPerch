# ADR 0013 - Fira Sans and Fira Code, vendored and served by perch

- Status: proposed - 2026-12-24 - accepted when the owner merges the UI rework's pull request
- Partly superseded by [ADR 0014](0014-figtree-vendored.md) (2026-12-29): Figtree took Fira Sans's place and its three
  files left the repo. Fira Code stays as decided here.
- Context: docs/06-design-system.md 2 and 5; the owner's request of 2026-12-24 to rework the UI with
  design-critique, design-taste-frontend, ui-ux-pro-max and ui-typography. Overrides docs/06's "No web fonts".

## Context

perch used each device's own fonts, so the page had other widths and other shapes on every device, and once ran
3 px past a phone's edge because of it (M5 task 0). The rule against web fonts had three reasons: the page is
self-contained, it loads fast over Tailscale, and it looks the same with no network. All three are about
where a font comes from, not about having one.

ui-ux-pro-max's search for a dashboard's typography returns Fira Sans with Fira Code: made for screens, with
tabular figures, and a mono of the same family for names and paths.

## Options

| Option | For | Against |
|---|---|---|
| **A. Fira Sans and Fira Code, vendored** | the same page on every device; nothing asked of the internet; open licence | four files, about 109 KB, once per browser |
| B. The same from Google Fonts | nothing to commit | a third party learns when perch is opened; breaks without internet |
| C. System fonts, as before | no files | another page on every device |

## Decision

**A.** Copied byte for byte from the npm packages `@fontsource/fira-sans` 5.3.1 (latin, 400, 500 and 600) and
`@fontsource-variable/fira-code` 5.3.1 (latin), each with its licence beside it. Both are under the **SIL Open Font
License 1.1**, which allows copying and serving them with the licence included.

| File in `perch/windowsill/static/vendor/` | Bytes | SHA-256 |
|---|---|---|
| `fira-sans-5.3.1-latin-400.woff2` | 23,872 | `3e38d8c01fe97529fbf0a086bf958d724b723ca7fc8be77b4ba5745f6259b6ca` |
| `fira-sans-5.3.1-latin-500.woff2` | 24,056 | `88d3e420adee3fa99ae50c15b123e3c9a07ce0ec0c03a01bd6bdd5232822da28` |
| `fira-sans-5.3.1-latin-600.woff2` | 24,844 | `55e09735e30d8492afac5d59ac433c6b367bb7dd00c46e157cfe95c9fb29e833` |
| `fira-code-5.3.1-latin.woff2` | 36,276 | `771bf4b79a97fc005d12866168bd39d868a9dd3d5903008fe8b796723c8a56f4` |

## Consequences

- The 400 and 600 weights are preloaded; `font-display: swap` shows the system's font until they arrive, and for good
  if a file is missing. Characters outside latin fall back to the system's font.
- A test checks that each font the stylesheet names is there, is the file above, and has its licence.
- To go back: delete the `@font-face` block and the two preload lines in `base.html`.
