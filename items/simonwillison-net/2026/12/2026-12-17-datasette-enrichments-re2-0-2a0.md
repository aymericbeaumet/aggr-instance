---
title: datasette-enrichments-re2 0.2a0
link: https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/
source: simonwillison-net
published: 2026-12-17T01:02:01Z
updated: 2026-12-17T01:02:01Z
first_seen: 2026-12-17T23:00:36.153777288Z
labels:
- datasette
- datasette-lite
- enrichments
- pyodide
- regular-expressions
summary: 'Release: datasette-enrichments-re2 0.2a0 Enrichment plugin for running regular expression transformations against data stored in SQLite, using Google''s re2 library. This version adds hints for Datasette Agent (see recent video), a preview of the expected edits, and uses my new re2-pyodide library when running in Pyodide/WebAssembly, which means I can link to this demo of the plugin running in Datasette Lite. Tags: regular-expressions, enrichments, pyodide, datasette, datasette-lite'
content: extracted
html: 2026-12-17-datasette-enrichments-re2-0-2a0.html
remote_preview:
  url: https://static.simonwillison.net/static/2026/datasette-enrichments-re2.webp
  alt: 'Screenshot of a modal dialog. Enrich data, with a "repos" label. 202 rows selected. Regular expressions: Run search-and-replace or extract data into new columns using regular expressions. Source column: full_name. Capture mode: Store first match in a single column. Regular expression: (\w+). Output'
---

[datasette-enrichments-re2 0.2a0](https://github.com/datasette/datasette-enrichments-re2/releases/tag/0.2a0) — Enrich data using regular expressions powered by re2

Enrichment plugin for running regular expression transformations against data stored in SQLite, using Google's [re2](https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/) library.

This version adds hints for Datasette Agent (see [recent video](https://simonwillison.net/2026/Dec/16/datasette-enrichments/)), a preview of the expected edits, and uses my new [re2-pyodide](https://simonwillison.net/2026/Dec/17/re2-pyodide/) library when running in Pyodide/WebAssembly, which means I can link to this demo of the plugin [running in Datasette Lite](https://lite.datasette.io/?install=datasette-enrichments-re2&root=1#/content/repos#enrich/re2?source_column=full_name&mode=single&regex=%28%5Cw%2B%29&single_column=first_match).

![Screenshot of a modal dialog. Enrich data, with a \"repos\" label. 202 rows selected. Regular expressions: Run search-and-replace or extract data into new columns using regular expressions. Source column: full_name. Capture mode: Store first match in a single column. Regular expression: (\w+). Output column: first_match. Preview, First 5 matching rows, a table with columns full_name and first_match: simonw/datasette, simonw. simonw/csvs-to-sqlite, simonw. simonw/datasette-cluster-map, simonw. simonw/datasette-leaflet-geojson, simonw. simonw/datasette-vega, simonw. Buttons at the bottom: Back, Cancel, Enrich data.](https://static.simonwillison.net/static/2026/datasette-enrichments-re2.webp)

Posted [17th December 2026](https://simonwillison.net/2026/Dec/17/) at 1:02 am
