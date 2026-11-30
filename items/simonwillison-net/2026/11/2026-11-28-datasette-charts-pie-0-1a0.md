---
title: datasette-charts-pie 0.1a0
link: https://simonwillison.net/2026/Nov/28/datasette-charts-pie/
source: simonwillison-net
published: 2026-11-28T06:28:23Z
updated: 2026-11-28T06:28:23Z
first_seen: 2026-11-30T02:10:04.687371227Z
labels:
- datasette
- datasette-charts
- visualization
summary: 'Release: datasette-charts-pie 0.1a0 I don''t like pie charts or donut charts, so I left them out of datasette-charts - but then I needed to build a plugin to exercise the ability to add new chart types... and here we are! Here are live demos (in Datasette Lite) of Pie, Donut, Sunburst, Rose. Tags: datasette-charts, datasette, visualization'
content: extracted
html: 2026-11-28-datasette-charts-pie-0-1a0.html
remote_preview:
  url: https://raw.githubusercontent.com/datasette/datasette-charts-pie/refs/heads/main/screenshots/sunburst.png
  alt: Sunburst chart
---

[datasette-charts-pie 0.1a0](https://github.com/datasette/datasette-charts-pie/releases/tag/0.1a0) — Pie, Donut, Sunburst, and Rose charts for datasette-charts

I don't like pie charts or donut charts, so I left them out of [datasette-charts](https://charts.datasette.io) - but then I needed to build a plugin to exercise the ability to add new chart types... and here we are!

![Pie chart](https://raw.githubusercontent.com/datasette/datasette-charts-pie/refs/heads/main/screenshots/pie.png) ![Donut chart](https://raw.githubusercontent.com/datasette/datasette-charts-pie/refs/heads/main/screenshots/donut.png) ![Sunburst chart](https://raw.githubusercontent.com/datasette/datasette-charts-pie/refs/heads/main/screenshots/sunburst.png) ![Rose chart](https://raw.githubusercontent.com/datasette/datasette-charts-pie/refs/heads/main/screenshots/rose.png)

Here are live demos (in Datasette Lite) of [Pie](https://lite.datasette.io/?install=datasette-charts-pie#/content/pypi_packages#chart=%7B%22v%22%3A1%2C%22type%22%3A%22pie%22%2C%22encoding%22%3A%7B%22x%22%3A%7B%22column%22%3A%22license%22%2C%22limit%22%3A10%2C%22other%22%3Atrue%7D%2C%22y%22%3A%7B%22aggregate%22%3A%22count%22%7D%7D%2C%22options%22%3A%7B%22labels%22%3A%22percent%22%2C%22sweep%22%3A%22full%22%7D%7D), [Donut](https://lite.datasette.io/?install=datasette-charts-pie#/content/stats#chart=%7B%22v%22%3A1%2C%22type%22%3A%22donut%22%2C%22encoding%22%3A%7B%22x%22%3A%7B%22column%22%3A%22package%22%2C%22limit%22%3A6%2C%22other%22%3Atrue%7D%2C%22y%22%3A%7B%22column%22%3A%22downloads%22%2C%22aggregate%22%3A%22sum%22%7D%7D%2C%22options%22%3A%7B%22labels%22%3A%22percent%22%2C%22sweep%22%3A%22full%22%2C%22center%22%3A%22total%22%7D%7D), [Sunburst](https://lite.datasette.io/?install=datasette-charts-pie#/content/releases#chart=%7B%22v%22%3A1%2C%22type%22%3A%22sunburst%22%2C%22encoding%22%3A%7B%22x%22%3A%7B%22column%22%3A%22author%22%2C%22limit%22%3A6%7D%2C%22series%22%3A%7B%22column%22%3A%22repo%22%2C%22limit%22%3A5%7D%2C%22y%22%3A%7B%22aggregate%22%3A%22count%22%7D%7D%7D), [Rose](https://lite.datasette.io/?install=datasette-charts-pie#/content/releases#chart=%7B%22v%22%3A1%2C%22type%22%3A%22rose%22%2C%22encoding%22%3A%7B%22x%22%3A%7B%22column%22%3A%22published_at%22%7D%2C%22y%22%3A%7B%22aggregate%22%3A%22count%22%7D%7D%2C%22options%22%3A%7B%22cycle%22%3A%22hour%22%7D%7D).

Posted [28th November 2026](https://simonwillison.net/2026/Nov/28/) at 6:28 am
