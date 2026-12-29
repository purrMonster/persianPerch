# ADR 0014 - Figtree replaces Fira Sans, vendored the same way

- Status: proposed - 2026-12-29 - accepted when the owner merges the cat tree redesign's pull request
- Context: docs/06-design-system.md 2 and 5; the owner's request of 2026-12-29 to redesign the UI with his
  house-blend-design skill. Supersedes the Fira Sans part of [ADR 0013](0013-fira-fonts-vendored.md).

## Context

house-blend is the look the purrBrews apps share (meowGram, tabbyTally). It sets everything in Figtree, bundled with
the app and never loaded from another site. ADR 0013's reasons for serving fonts from perch still hold; only the
family changes.

## Options

| Option | For | Against |
|---|---|---|
| **A. Figtree, vendored; keep Fira Code for quoted text** | the ecosystem's own face; one variable file of 19 KB instead of three of 73 KB | a second family stays for logs and repo files |
| B. Keep Fira Sans | nothing to change | perch looks like no other purrBrews app |
| C. Figtree for logs too | one family | columns in a log no longer line up, and "the repo says" looks like "perch says" |

## Decision

**A.** Copied byte for byte from the npm package `@fontsource-variable/figtree` 6.0.0 (latin, weights 300 to 900),
with its licence, the **SIL Open Font License 1.1**, beside it.

| File in `perch/windowsill/static/vendor/` | Bytes | SHA-256 |
|---|---|---|
| `figtree-6.0.0-latin.woff2` | 19,472 | `85d7f36bea5381fb9d47b8bf214dcac04a358c7f8676cb186cf0ecbc4ca3968f` |

## Consequences

- One file is preloaded instead of two. All fonts together are 56 KB; they were 109 KB.
- Fira Code is for text quoted from the repo or a log. Names, paths in a sentence and images are in Figtree.
- The test that checks each font against its ADR reads both records.
- To go back: restore the three Fira Sans files from git and the `@font-face` block.
