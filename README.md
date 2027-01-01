# wiki-crawl

Crawl a documentation site into a gated Obsidian wiki with zero model tokens.

A compiled [Blood](https://github.com/Selrach84/blood-wiki-crawl) CLI (1.89 MB binary) that walks the
in-scope link graph of a docs site, converts every page from HTML to Markdown, rewrites internal
links to full-path wikilinks, writes an index, then verifies its own output before it reports
success. Measured on a 128-page manual: 41 seconds, all five gates at zero.

## Pipeline

1. BFS the in-scope link graph (HTML cached under the work dir, so a re-run only fetches what is missing)
2. HTML to Markdown
3. Full-path wikilinks
4. Notes + `00-index.md`
5. Five verification gates: broken wikilinks, unreachable pages, zero-inbound pages, frontmatter, code fences
6. `coverage-report.md` with the gate results and inventory reconciliation

Exit code is 1 when any gate is non-zero.

## Usage

```
wiki-crawl <start-url> [--scope=PREFIX] [--name=NAME] [--vault=DIR]
           [--work=DIR] [--max=N] [--convert=FILE] [--reindex]
```

`--allow-private` lifts the HTTP client's SSRF guard for an intranet or `http://127.0.0.1` docs site;
never needed for a public crawl.

## Build

```sh
export PATH="$HOME/.local/blood:$PATH"
blood check && blood lint && blood test
blood build -o wiki-crawl
./wiki-crawl https://docs.example.com --name=example --vault=./vault
```

Built with Blood 0.0.25, deps `http` and `html` (Blood's own packages, locked in `package.lock`).

## Files

| File | Job |
|---|---|
| `main.blood` | CLI, config, orchestration, gates |
| `crawl.blood` | BFS fetcher with HTML cache |
| `wiki.blood` | Note paths, frontmatter, index, gate |
| `emit.blood` | HTML to Markdown conversion and wikilink rewrite |
