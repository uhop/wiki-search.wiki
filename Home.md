<!-- markdownlint-disable first-line-heading -->

# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[node-ci-img]: https://github.com/uhop/wiki-search/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/wiki-search/actions/workflows/tests.yml
[npm-img]: https://img.shields.io/npm/v/wiki-search-index.svg
[npm-url]: https://npmjs.org/package/wiki-search-index

# wiki-search

GitHub wikis are great for docs but have no real search. **wiki-search adds it** —
a bookmarklet (plus a hosted search page) that searches a wiki and takes you
straight to the matching section, without moving your docs off the wiki.

## Search

🔍 [Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/wiki-search) ·
[install the bookmarklet](https://uhop.github.io/wiki-search/) to search any wiki in place ·
or use GitHub's own search box.

## Add it to your own wiki

See **[Add Search](Add-Search)** — build an index from your Markdown with
`npx wiki-search-index`, commit it, and drop in a one-line Search section. You can
even fold your README's API docs into the same index (`--file README.md`). Keeping
it fresh (manual, agent, or a GitHub Action) is covered there too.

## Learn more

- **[Overview](Overview)** — the idea, the problem it solves, the guiding principle.
- **[Architecture](Architecture)** — how it works (the popup, the index, positioning).
- **[Design Decisions](Design-Decisions)** — what we chose, what we rejected, and the research behind it.
- **[Index Format](Index-Format)** — the versioned, self-describing JSON contract.
- **[Roadmap](Roadmap)** — the plan and current status.
- **[Release notes](Release-notes)** — version history (cliff-notes live in the README).
