# Release notes

Detailed release history for **`wiki-search-index`** (the npm builder). The README carries the one-line cliff-notes; this page carries the detail.

## 0.1.2 (2026-06-06)

**Fix: the published CLI bin had no execute bit.** `builder/wiki-index.mjs` was tracked in git as `100644`, and npm preserves the working-tree file mode on publish (it does not auto-chmod bins), so 0.1.0 and 0.1.1 both shipped the bin as `0o644`. `npx wiki-search-index` and global installs then failed with permission-denied — which npx surfaces as the misleading "command not found" — even though `node builder/wiki-index.mjs` and the test suite ran fine. The bin is now `100755`. No code change: the 0.1.1 entity-decoding behavior is unchanged; this purely makes the published CLI runnable.

## 0.1.1 (2026-06-06)

**HTML entity decoding in text extraction.** The builder now resolves HTML entities (`&mdash;`, `&rarr;`, `&#1234;`, `&#x1F50D;`, …) while reducing Markdown to searchable text. Previously they passed through verbatim and the tokenizer split them into junk terms (`&mdash;` → `mdash`, `&#128269;` → `128269`); snippets also showed the literal entity. Now: numeric entities decode generally, so a genuinely letter-valued entity like `&#945;` (α) is preserved as a real term while typographic/symbol entities (em dash, arrows, emoji) decode to characters the tokenizer discards — and snippets render the glyph. Indices for wikis written in literal Unicode (the common case) are byte-identical; only entity-using wikis change. Output stays deterministic, so the committed-index `git diff --exit-code` staleness gate still holds.

Related (the hosted app, not the npm package): the bookmarklet's `?from=` detection now resolves `owner/repo` from **any** `github.com/<owner>/<repo>` page — the repo root, `/actions`, `/pull/N`, etc. — not just `/wiki/…` pages, so the bookmarklet works from anywhere in a repo.

## 0.1.0

Initial release of the `wiki-search-index` CLI — compiles a GitHub wiki (or any Markdown docs) into a self-describing v1 search index (see **[Index Format](Index-Format)**):

- `npx wiki-search-index --wiki ./wiki` → `<wiki>/search-index.json`.
- GitHub-slugger-accurate anchors; deterministic output (sorted, no timestamps) so a CI `git diff --exit-code` can gate index staleness.
- Owner/repo inferred from the wiki dir's git origin; `--repo` / `--url-template` for explicit or non-GitHub sites.

Ships alongside the hosted search app + the install-from-origin bookmarklet on GitHub Pages.
