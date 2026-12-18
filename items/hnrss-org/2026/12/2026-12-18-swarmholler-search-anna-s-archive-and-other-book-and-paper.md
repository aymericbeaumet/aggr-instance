---
title: 'Swarmholler: Search Anna''s Archive and other book and paper catalogs offline'
link: https://github.com/emberian/swarmholler
source: hnrss-org
published: 2026-12-18T18:04:36Z
updated: 2026-12-18T18:04:36Z
first_seen: 2026-12-18T23:33:20.993076668Z
authors:
- rendx
summary: '"Swarmholler is a local search engine for books and papers. It builds SQLite indexes from Anna’s Archive database dumps and other catalogs. You can search them offline from a browser or terminal. When you pick a file, Swarmholler can look up which torrent contains it, fetch the pieces it needs, and check the result against the catalog hash. For papers with a DOI, it can also look for an open-access PDF via OpenAlex." Comments URL: https://news.ycombinator.com/item?id=50954980 Points: 175 # Comments: 10'
content: extracted
html: 2026-12-18-swarmholler-search-anna-s-archive-and-other-book-and-paper.html
remote_preview:
  url: https://opengraph.githubassets.com/77c58e1920cc30ef21f6293fc81063ac44b7c61a264fcc83143377c0c9541388/emberian/swarmholler
  alt: Search Anna’s Archive and other book and paper catalogs offline. Retrieve individual files via BitTorrent or find open-access PDFs by DOI. - emberian/swarmholler
---

Swarmholler is a local search engine for books and papers. It builds SQLite indexes from Anna’s Archive database dumps and other catalogs. You can search them offline from a browser or terminal.

When you pick a file, Swarmholler can look up which torrent contains it, fetch the pieces it needs, and check the result against the catalog hash. For papers with a DOI, it can also look for an open-access PDF via OpenAlex.

## Try it

On macOS or Linux you’ll need Python 3.11+ with SQLite FTS5 and curl. You can fetch an open-access paper before building any indexes.

```shell
git clone https://github.com/emberian/swarmholler.git
cd swarmholler
./swarmholler --doi 10.21105/joss.00024
```

That asks OpenAlex where to find the [corner.py paper](https://doi.org/10.21105/joss.00024) and saves a PDF in `downloads/`.

To try offline search, build the starter catalog. Our first build put 11.86 million records in a 1.71 GiB SQLite file. Allow about 11 GiB free during the build, including 4.5 GB of metadata downloaded over HTTPS.

```shell
python3 -m venv .venv
.venv/bin/python -m pip install duckdb==2.0.1
.venv/bin/python fetch.py
.venv/bin/python build.py
./swarmholler --author 'Le Guin' --title darkness
./swarmholler --open
```

At this point you can unplug the network and keep searching. The starter catalog combines a [Z-Library snapshot through August 2022](https://huggingface.co/datasets/P1ayer-1/annas-archive-index) with Project Gutenberg. DuckDB reads the Parquet files during import. SQLite FTS5 handles search.

## Why does a 200 kB paper need a 639 MB download?

Take [this BMJ paper about swallowed coins](https://doi.org/10.1136/bmj.b5066). The [SciMag index](https://github.com/emberian/swarmholler/blob/main/GUIDE.md#other-indexes) maps its DOI to record 44,768,452 and an MD5. The PDF is 200,751 bytes. It lives in `libgen.scimag44768000-44768999.zip`, a 639,239,745-byte ZIP inside a torrent covering 100,000 paper IDs.

Swarmholler checks the torrent manifest against the archived infohash, requests the one ZIP, then checks the PDFs inside against the expected MD5. It keeps the matching PDF and discards the ZIP. That’s a lot of bandwidth for a paper that fits on a floppy.

Other collections have one file per book. Some use a hash as the filename. Others use a numeric ID. The two LibGen fiction collections share 945 torrent filenames. Each of those names refers to two different torrents. That’s why the [resolver](https://github.com/emberian/swarmholler/blob/main/releases.py) cares which collection a record came from.

A catalog hit can outlive every seed. The hash tells you whether you got the expected bytes. It can’t make somebody come online.

## How much should I download?

| What you want                                                  | Where to start                                                                                                                                                                                              |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Search Anna’s February 2026 snapshot without building an index | [Optional online search via Scry](https://github.com/emberian/swarmholler/blob/main/GUIDE.md#search-the-hosted-snapshot). Requires a key and sends your query to Scry.                                     |
| Add LibGen, Sci-Hub DOI lookups and book-to-torrent mappings   | [Selected tables from Anna’s export](https://github.com/emberian/swarmholler/blob/main/GUIDE.md#import-annas-archive-metadata), about 1.73 GiB compressed                                                  |
| Search the original book and journal indexes locally           | [Import one shard at a time](https://github.com/emberian/swarmholler/blob/main/GUIDE.md#expand-the-local-search-index). The 24 compressed shards take about 260 GB. Leave room for the SQLite indexes too. |
| Add arXiv, IACR ePrint or SciMag                               | [Other indexes](https://github.com/emberian/swarmholler/blob/main/GUIDE.md#other-indexes)                                                                                                                  |
| Inspect a manifest or retrieve a file                          | [Download commands and privacy notes](https://github.com/emberian/swarmholler/blob/main/GUIDE.md#save-a-file)                                                                                              |

Open **Local index coverage** in the browser or run `python3 inventory.py` to see what’s actually on your machine. The collections overlap. Adding up their row counts will give you an impressively wrong answer.

Swarmholler is an independent project unaffiliated with Anna’s Archive.
