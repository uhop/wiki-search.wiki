# Add search to your wiki

Three steps — build an index, commit it, link search — then keep it fresh as your
wiki changes.

## 1. Build the index

Your wiki is a git repo. Clone it and run the builder. It needs
[Node](https://nodejs.org); `npx` fetches the tool on the fly, nothing to install:

```bash
git clone https://github.com/OWNER/REPO.wiki.git
cd REPO.wiki
npx wiki-search-index --wiki .          # → ./search-index.json
```

It infers `OWNER/REPO` from the wiki's git remote (add `--repo OWNER/REPO` if it
can't). No npm? Run from source instead:
`git clone https://github.com/uhop/wiki-search && node wiki-search/builder/wiki-index.mjs --wiki .`

## 2. Commit the index into your wiki

```bash
git add search-index.json
git commit -m "Add search index"
git push
```

It's now served at
`https://raw.githubusercontent.com/wiki/OWNER/REPO/search-index.json`
(CORS-open) — which is what the search app fetches.

## 3. Add a Search section

Drop this into your `Home.md` (and/or `_Sidebar.md`), replacing `OWNER/REPO`:

```markdown
## Search
🔍 [Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=OWNER/REPO) ·
[install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place ·
or use GitHub's own search box.
```

Done — readers can search via the link immediately, or install the bookmarklet
for in-page results.

## Also index your README (or other repo docs)

Many projects keep their real API docs in the `README.md` (or files under `docs/`),
not the wiki. Fold those into the **same** index with `--file` so a search jumps
straight to the right README section — results deep-link to the rendered file on
GitHub.

`--file` paths are read relative to the current directory and the link's branch is
taken from that repo, so run the builder **from your main repo's root** (where the
README lives) and point `--wiki` at your wiki checkout:

```bash
cd REPO                                   # your main repo (README.md is here)
npx wiki-search-index --wiki ../REPO.wiki --file README.md --repo OWNER/REPO
# → ../REPO.wiki/search-index.json   (commit it in the wiki, as in step 2)
```

- Repeat `--file` for more files: `--file README.md --file docs/API.md`.
- `--branch <name>` overrides the blob branch (default: the repo's current/default branch).
- It works **without** a wiki too — `--file README.md --repo OWNER/REPO` builds a
  README-only index.
- Same-host only: folded links resolve relative to the wiki URL, so the files must
  live in the same GitHub repo.

Rebuild whenever the README changes, just like the wiki pages.

## One bookmarklet, every wiki

The bookmarklet isn't per-wiki. It reads the page you're on **when you click it**
and searches *that* wiki — so you install it once (from the
[install page](https://uhop.github.io/wiki-search/)) and it works on every GitHub
wiki that has an index, including yours. That's why your Search section just
*points at the install page* instead of pasting install steps into every wiki.

## Keep the index fresh

The index is a snapshot taken at build time. When you add or edit pages,
**rebuild and commit it** or the new content won't be searchable. The builder is
deterministic, so a rebuild only changes `search-index.json` when the content
actually changed — which makes "only if anything changed" easy to automate.

**Manually (simplest):** rerun steps 1–2 after editing.

**Let an agent do it:** ask your coding agent (e.g. Claude Code) to rebuild and
commit whenever you touch the wiki — or run it on any periodic job, committing
only when the index changed:

```bash
npx wiki-search-index --wiki .
git diff --quiet -- search-index.json || { git commit -am "Update search index" && git push; }
```

**With GitHub Actions (optional):** a workflow in your **main** repo can rebuild
the wiki's index automatically. GitHub fires the `gollum` event when a wiki page
changes, and a nightly `schedule` is a loop-free safety net; the default
`GITHUB_TOKEN` (with `contents: write`) can push back to your own wiki.

```yaml
# .github/workflows/wiki-search-index.yml  — in your MAIN repo
name: Rebuild wiki search index
on:
  gollum:                      # a wiki page was created/edited
  schedule:
    - cron: '17 4 * * *'       # nightly safety net
  workflow_dispatch:
permissions:
  contents: write
jobs:
  reindex:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          repository: ${{ github.repository }}.wiki
          token: ${{ secrets.GITHUB_TOKEN }}
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npx --yes wiki-search-index --wiki . --repo ${{ github.repository }}
      - name: Commit if changed
        run: |
          git config user.name  "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git diff --quiet -- search-index.json && exit 0
          git commit -am "Update search index" && git push
```

`GITHUB_TOKEN`-authored pushes don't re-trigger `gollum`, so there's no loop. (The
wiki must already have at least one page — GitHub doesn't create the wiki repo
until then.)

## Non-GitHub wikis & docs sites

The index format, the builder, and the search app are **not** GitHub-only — only
the auto-detecting bookmarklet is (it recognizes `github.com/<owner>/<repo>/wiki/`
URLs). For any other site:

1. Build with an explicit URL template:
   ```bash
   npx wiki-search-index --wiki ./docs \
     --url-template 'https://example.com/docs/{page}' --name 'Example docs'
   ```
2. Host the resulting `search-index.json` anywhere CORS-readable.
3. Link readers to the app with that index:
   `https://uhop.github.io/wiki-search/app/?index=https://example.com/search-index.json`

The one-click bookmarklet won't auto-detect a non-GitHub site, but you can save a
site-specific bookmarklet that opens the app with your `?index=` URL — or just use
the direct link above.

---

See also: [Index Format](Index-Format) · [Architecture](Architecture) ·
[builder options](https://github.com/uhop/wiki-search/blob/main/builder/README.md).
