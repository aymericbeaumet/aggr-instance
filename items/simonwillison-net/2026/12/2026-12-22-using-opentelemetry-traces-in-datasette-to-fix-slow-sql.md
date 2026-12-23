---
title: Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)
link: https://simonwillison.net/2026/Dec/22/opentelemetry-traces/
source: simonwillison-net
published: 2026-12-22T23:58:27Z
updated: 2026-12-22T23:58:27Z
first_seen: 2026-12-23T03:35:14.770578276Z
labels:
- alex-garcia
- datasette
- opentelemetry
- youtube
summary: 'Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22) Alex Garcia added OpenTelemetry support to Datasette earlier this year. In today''s Datasette Advent video he uses it to track down a slow SQL query in a dashboard built on 7 million flights, then fixes it with indexes. The video features these plugins, all created by Alex: datasette-otel-viewer for debugging traces locally datasette-otel-otlp-exporter for sending them to OTLP endpoints datasette-otel-file-exporter for exporting traces to JSON or Parquet, locally or in S3 Tags: youtube, datasette, alex-garcia, opentelemetry'
content: extracted
html: 2026-12-22-using-opentelemetry-traces-in-datasette-to-fix-slow-sql.html
remote_preview:
  url: https://img.youtube.com/vi/37mhB09h6E4/maxresdefault.jpg
---

**[Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)](https://datasette.io/videos/day-22-opentelemetry-traces)**. Alex Garcia added [OpenTelemetry support to Datasette](https://docs.datasette.io/en/latest/internals.html#opentelemetry) earlier this year. In [today's Datasette Advent video](https://www.youtube.com/watch?v=37mhB09h6E4) he uses it to track down a slow SQL query in a dashboard built on 7 million flights, then fixes it with indexes.

The video features these plugins, all created by Alex:

- [datasette-otel-viewer](https://github.com/datasette/datasette-otel-viewer) for debugging traces locally
- [datasette-otel-otlp-exporter](https://github.com/datasette/datasette-otel-otlp-exporter) for sending them to OTLP endpoints
- [datasette-otel-file-exporter](https://github.com/datasette/datasette-otel-file-exporter) for exporting traces to JSON or Parquet, locally or in S3

[Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)](https://www.youtube.com/watch?v=37mhB09h6E4)
