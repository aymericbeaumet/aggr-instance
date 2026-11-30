---
title: datasette-charts 0.5a0
link: https://simonwillison.net/2026/Nov/28/datasette-charts/
source: simonwillison-net
published: 2026-11-28T02:50:55Z
updated: 2026-11-28T02:50:55Z
first_seen: 2026-11-30T02:10:04.687371227Z
labels:
- datasette
- datasette-charts
- visualization
summary: 'Release: datasette-charts 0.5a0 After some extensive prototyping, I added three new chart types to Datasette Charts: Calendar heatmaps, where density of dates over a year is represented as a heatmap calendar. Box plots, capturing the variance of a numeric value by representing the quartiles, median, minimum and maximum values. Active over time, which detects start/end date pairs and uses them to determine how many records were active during different time periods. Here''s a calendar heat map demo in Datasette Lite, showing the publish dates of releases in the Datasette package ecosystem. Tags: datasette-charts, datasette, visualization'
content: extracted
html: 2026-11-28-datasette-charts-0-5a0.html
remote_preview:
  url: https://static.simonwillison.net/static/cors-allow/2026/calendar-heatmap-demo.webp
  alt: 'Calendar heatmap chart titled "Rows per day of published_at". A legend labeled "Rows" shows a color scale from pale blue to dark navy, marked 0, 5 and 10. Month labels run across the top: Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec. Three year-long grids are stacked, labeled 2026, 202'
---

After some extensive prototyping, I added three new chart types to Datasette Charts:

- [Calendar heatmaps](https://charts.datasette.io/gallery/#calendar_heatmap), where density of dates over a year is represented as a heatmap calendar.
- [Box plots](https://charts.datasette.io/gallery/#box_plot), capturing the variance of a numeric value by representing the quartiles, median, minimum and maximum values.
- [Active over time](https://charts.datasette.io/gallery/#active_count), which detects `start`/`end` date pairs and uses them to determine how many records were active during different time periods.

Here's [a calendar heat map demo](https://lite.datasette.io/?install=datasette-charts#/content/releases%23chart=%7B%22v%22%3A1%2C%22type%22%3A%22calendar_heatmap%22%2C%22encoding%22%3A%7B%22x%22%3A%7B%22column%22%3A%22published_at%22%7D%2C%22y%22%3A%7B%22aggregate%22%3A%22count%22%7D%7D%2C%22options%22%3A%7B%22years%22%3A%223%22%7D%7D) in Datasette Lite, showing the publish dates of releases in the Datasette package ecosystem.

![Calendar heatmap chart titled \"Rows per day of published_at\". A legend labeled \"Rows\" shows a color scale from pale blue to dark navy, marked 0, 5 and 10. Month labels run across the top: Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec. Three year-long grids are stacked, labeled 2026, 2025 and 2024, each with one column per week and seven rows for days of the week, labeled Mon, Wed, Fri. Gray squares are days with no rows; blue squares get darker as the count rises. 2026 has activity scattered fairly evenly through the year, ending in late November. 2025 is busy from January to May, almost empty from June to mid-October, then has the single darkest square in the chart in late October followed by a dense cluster in November. 2024 is busiest of all from January to May, with sparser activity through the rest of the year.](https://static.simonwillison.net/static/cors-allow/2026/calendar-heatmap-demo.webp)
