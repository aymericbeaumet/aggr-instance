---
title: 'Show HN: Free EU stock prices API thanks to EU reg. MiFID II'
link: https://sparcero.com/apis/eu-uk-exchanges/
source: hnrss-org
published: 2026-12-21T08:55:01Z
updated: 2026-12-21T08:55:01Z
first_seen: 2026-12-22T11:21:29.752400763Z
authors:
- janmo
summary: 'This is a project I started building in mid 2025 and I believe could be of interest for people building stock related apps or do backtesting on EU and UK stock market data. Under MiFIR and the older MiFID II rules stock exchanges in the EU and the UK are required to publish free of charge post-trade stock data. One example here: dmd.lseg.com/dmd/TurquoiseUKPost-TradeDocuments The catch is that the data is typically available only for two business days (the minimum required) and is distributed as unstandardised CSV or JSON files. This API is intended to enable easier stock price and transaction recovery, including for dates back to September 2025. ESMA, the European Securities and Markets Authority, confirmed to me that the data can be used and redistributed freely as long as no fee is charged for it. This is why the API is completely free. Gaining an indirect commercial benefit is allowed, so for example you can display the data or its derivatives freely on a website while generating revenue through ads or upsells. Comments URL: https://news.ycombinator.com/item?id=50987780 Points: 193 # Comments: 29'
content: extracted
html: 2026-12-21-show-hn-free-eu-stock-prices-api-thanks-to-eu-reg-mifid-ii.html
---

01

### One file, every venue

The last price of every instrument across all covered venues in a single download, refreshed through the trading day. Or ask for up to 500 instruments at a time.

02

### Keyed by ISIN and MIC

Every price names the instrument and the venue it traded on, so you can join it with your own reference data directly.

03

### Prices, trades, bars

The last price, every intraday trade and daily OHLCV history come from the same API, with the same identifiers.

## Every venue, on the map

25 countries · 38 venues

From London to Vilnius, every venue we cover publishes its trades under MiFID II. Select a city to see what trades there.

Frankfurt, Germany 3 venues

- XETR Xetra
- XFRA Frankfurt Stock Exchange
- XEUR Eurex from 9 November 2026

Larger dots host more venues.

[All exchanges →](https://sparcero.com/exchanges/)

## Intraday history, trade by trade

Transactions & OHLCV

Every trade and every daily bar is stored, across all 38 venues. The history starts between **September and October 2025** for most of them, [exact dates are listed per exchange](https://sparcero.com/exchanges/). Pick a day and replay it trade by trade, or pull clean OHLCV bars for backtests and charts. Recently added venues start later: Frankfurt (XEUR) from 9 November 2026, Vienna (XWBO) from 2 January 2026, Prague (XPRA) from 29 September 2026, Luxembourg (XLUX) from 29 September 2026, Valletta (XMAL) from 2 December 2026, Bratislava (XBRA) from 1 December 2026.

History from

Sep 2025

Venues

38

Transactions

Every trade

Bars

Daily OHLCV

Sample instrument · weekly OHLCV Sep 2025 – today

Trades are stored one by one, so bars like these can be rebuilt for any instrument from the day its exchange joined. Markers show venues joining or leaving coverage.

01 · Transaction log

### Every trade, as it printed

Price, quantity, venue and timestamp for each transaction, delivered as one JSON line per trade. Replay a session, measure liquidity or rebuild your own bars.

```
{
  "venue": "XETA",
  "operatingVenue": "XETR",
  "volume": 205,
  "price": 183.48,
  "currency": "EUR",
  "isin": "DE0007164600",
  "tradingDateTime": 1797318001.539374
}
```

[Transaction log endpoint →](https://sparcero.com/documentation/mifid-ii-api/#transactions)

02 · OHLCV

### Daily bars, ready to chart

Open, high, low, close and volume for each instrument and venue, every trading day. Unadjusted, exactly as traded.

```
{
  "EUR": {
    "2026-12-15": {
      "o": 185.34,
      "h": 185.78,
      "l": 182.06,
      "c": 183.58,
      "v": 1826717,
      "n": 11728
    }
  }
}
```

[OHLCV endpoint →](https://sparcero.com/documentation/mifid-ii-api/#ohlcv)

## Free to use, free to share

MiFID II data licence

Use the data in commercial products and redistribute it, **as long as nobody pays for the data itself**.

### Why this data is free

Under MiFID II and MiFIR, European trading venues must make their post-trade data (the price, volume and time of every trade) available to the public free of charge once it is 15 minutes old. Article 13(2) of MiFIR sets this rule, and ESMA has confirmed that it also covers the ISINs in the data. For data published before 17 February 2026, [ESMA Guideline 19](https://sparcero.com/mifid-ii-data-licence/#guideline-19) is the reference. Read more about the [MiFID II data licence](https://sparcero.com/mifid-ii-data-licence/).

The same principle applies to UK venues, under UK law and the terms of each venue. One difference: if you use UK data in a service that you charge for, you need [a licence from the venue](https://sparcero.com/mifid-ii-data-licence/#uk).

Sparcero collects that delayed data from each venue’s dissemination service and serves it in one format. The same conditions travel with it: it stays free, so it has to stay free for whoever you pass it on to.

You may

- **Use it commercially.** Build it into a product, a trading tool or an internal system.
- **Redistribute it**, on your site, in your app or through your own API, as long as you do so free of charge.
- **Earn indirect income**, for example from advertising on a page that shows the data, or from a product where the data is not what customers pay for.
- **Use it for research**, personal projects and teaching.

You may not

- **Charge for the data.** No resale, no access fee, no paywall in front of it.
- **Charge a general fee to display it.** A subscription whose purpose is access to these prices counts as resale.

A summary, not legal advice. The full terms are in the [data licence](https://sparcero.com/documentation/mifid-ii-api/#licence) section of the documentation; each venue may add its own conditions.

## One request away

Sample response

Every call is a plain HTTPS GET with your API key. No SDK, no client library, nothing to install.

GET https://mifid.sparcero.com/api/1.0/cgi/last-prices/?pairs=XETR:DE0007164600,XPAR:FR0000120271&api_key=…

```
{
  "DE0007164600": {
    "XETR": {
      "EUR": {"p": 181.82, "t": 1797420944.859273}
    }
  },
  "FR0000120271": {
    "XPAR": {
      "EUR": {"p": 73.51, "t": 1797420705.950025}
    }
  }
}
```
