# Underrail Wiki - static mirror

An unofficial, read-only mirror of the [Underrail
Wiki](https://www.stygiansoftware.com/wiki/), captured because the original has
been intermittently unavailable.

**Content as of 25 November 2026.** Not affiliated with or endorsed by Stygian Software.
All wiki content belongs to its original authors; this is a preservation copy.
If you are the rights holder and want it taken down, open an issue.

## What is here

| | |
|---|---|
| Pages | 16,022 |
| Images | 21,157 |
| Search | client-side, over every page title and an extract of its text |

## What is not

Editing, page history, user accounts and Special pages. MediaWiki's JavaScript
is stripped, so sortable tables do not sort; collapsed sections are rendered
already expanded, so nothing is hidden.

Images are re-encoded to WebP to fit the 1 GB GitHub Pages limit. The untouched
originals are not in this repository.

## Rebuilding it

Produced from a local MediaWiki import of the wiki's own XML export, exported to
static HTML with `urstatic.py`. Both the dump tool and the exporter are in the
source project, not here.
