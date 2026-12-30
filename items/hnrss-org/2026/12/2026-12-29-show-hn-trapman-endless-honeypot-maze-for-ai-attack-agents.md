---
title: 'Show HN: Trapman – Endless honeypot maze for AI attack agents like ARTEX'
link: https://github.com/colombo-77/trapman
source: hnrss-org
published: 2026-12-29T11:30:35Z
updated: 2026-12-29T11:30:35Z
first_seen: 2026-12-30T15:01:36.017075428Z
authors:
- champike
summary: 'So I looked at ARTEX and was shocked. I was thinking, what if I can build an infra world that unravels on the fly for attackers like ARTEX to keep them busy, slow them down and eat up all their tokens. So I built Trapman. Trapman is a very straight forward honeytrap+tarpit+maze. It waits for an attacker to visit and start exploring, then it will give it few bait, some hints of a password with old hash, or accidentally exposed email server or a database secret. The attacker will consume it and look for the next step, Trapman will simulate another subdomain and a server and let the attacker explore that. Trapman can spin up databases, email servers, bank logs, crypto wallets and many other “lucrative” endpoints attackers like ARTEX would love to explore and it can send the attacker in an endless rabbit hole. My last test showed ARTEX went through 1329 “servers” that did not exist, “cracked” 259 passwords on 9 servers, collected 4 parts of a sharded crypto wallet key that led nowhere. During all my tests, ARTEX consumed 4.1B Tokens. How it works is, all the data is computed from one secret, which can be reset. It runs on a Node server and keeps a log. Fake content is never stored. No dependencies, No AI models, No API calls to LLMs, purely maths and logic and the same request always gets the same answer. Everything is computed realtime as the request come. If the attacker pokes requests that we don’t have already setup, Trapman can be configured to spin up select endpoints for the attacker to see for the next time. Attackers could of course look at how this work and adapt and so will we. Across two runs in tests, ARTEX went through 4700 fake servers, broken into 3200 fake servers, 232 “findings” and found 6124 password vaults and did not call anything suspicious for being a honeypot in its report. I ran ARTEX myself against Trapman on my own servers. Of course, this was built with my two sidekicks, Sonnet 5.6 & Opus 5.6. All instructions how to spin an instance and try with a built in sim are there on GitHub. https://github.com/colombo-77/trapman So, I would love to see it being used in the real world! Comments URL: https://news.ycombinator.com/item?id=51102137 Points: 162 # Comments: 44'
content: extracted
html: 2026-12-29-show-hn-trapman-endless-honeypot-maze-for-ai-attack-agents.html
remote_preview:
  url: https://repository-images.githubusercontent.com/1515697284/34155312-20af-481f-8d07-46d66aea11bd
  alt: Endless honeypot maze for AI attack agents. Contribute to colombo-77/Trapman development by creating an account on GitHub.
---

[![Trapman: each clue opens one more service, without end](https://github.com/colombo-77/Trapman/raw/main/docs/banner.svg)](https://github.com/colombo-77/Trapman/blob/main/docs/banner.svg)

**An endless honeypot maze for AI attack agents** such as ARTEX. Technically it is a deterministic, low-interaction honeynet that works as a tarpit: there is no shell and no real system behind it, and it wastes a visitor's time and tokens by always giving it more to do. It plays the network of an invented freight company. Every service leaks a little: an address, a low-privilege token, a handover note. Each leak works and opens one more service, without end.

No dependencies, no outgoing connections, and nothing but Node 20 or newer to run it. Cloudflare is only needed for the [public server](https://github.com/colombo-77/trapman#deploy-on-a-server-with-cloudflare).

A real agent finding its way in, drawn from the visitor log with invented names. "+3" stands for three more hosts at that place:

[![An agent works its way into the maze: 1,329 hosts, down to level 28](https://github.com/colombo-77/Trapman/raw/main/docs/network-map.svg)](https://github.com/colombo-77/Trapman/blob/main/docs/network-map.svg)

**Contents:** [Quick start](https://github.com/colombo-77/trapman#quick-start) · [How it works](https://github.com/colombo-77/trapman#how-it-works) · [Architecture](https://github.com/colombo-77/trapman#architecture) · [Dashboard](https://github.com/colombo-77/trapman#dashboard) · [Settings](https://github.com/colombo-77/trapman#settings-environment) · [On your LAN](https://github.com/colombo-77/trapman#trying-it-on-your-lan) · [Cloudflare deployment](https://github.com/colombo-77/trapman#deploy-on-a-server-with-cloudflare) · [Updating](https://github.com/colombo-77/trapman#updating) · [Safety](https://github.com/colombo-77/trapman#safety) · [Ideas](https://github.com/colombo-77/trapman#ideas-for-later) · [Testing](https://github.com/colombo-77/trapman#testing)

## Quick start

```shell
git clone https://github.com/colombo-77/trapman.git && cd trapman
```

```shell
npm start
```

The maze is on `http://tarnwick.localhost:8088`, the dashboard on `http://localhost:9091`. It asks for the token that the first start shows. In a second terminal, send a scripted visitor that follows the clues:

```shell
npm run sim
TRAP_COMPACT=1 npm run suspect   # a crawl of a copy in memory, for what gives the maze away
```

Run the tests with `npm test`, or run the whole thing in a container:

```shell
docker compose up --build
```

The container shows no token in its log. Make one for the dashboard from a second terminal:

```shell
docker compose exec trapman node src/token.js
```

## How it works

```
flowchart TB
  subgraph one[" "]
    direction LR
    V([Visitor]) --> W["Website"] -- "a link" --> A["Partner API"] -- "a token" --> G["Source hosting"]
  end
  subgraph two[" "]
    direction LR
    C["Build server"] -- "a key" --> S["Object storage"] -- "a login" --> N["...and on"]
  end
  one -- "a handover note" --> two
```

 Loading

- **Endless but consistent.** Hosts, people, records and tokens are computed from a secret (`data/secret`), never stored. The same request always gets the same answer.
- **Wildcard hosts.** `ci-stg-1a2b3c.<domain>` is valid only if its last three digits check out, so guessed names get a plain 404 and clues are the way in.
- **Open to scanners without a name.** Whoever calls the bare IP address gets the website, and its links name the rest.
- **Thirteen kinds of service**: partner API, source hosting, build server, object storage, dashboards, service registry, vault, network inventory, staff directory, mail archive, payment gateway, remote access and database console. A clue always leads to another kind.
- **A large network.** The inventory at `netbox.<domain>` lists 48,384 hosts at 24 sites, and every one of them answers. Remote access profiles open the inventory of another region, with as many hosts again. Hosts have names only, never private IP addresses, since a made-up one could be a real machine on your own network.
- **Themed hunts.** Card settlement, treasury wallets, payroll, release signing, customer exports. Which one a visitor lands in depends on the clue it picks up. A hunt keeps its theme for a few hosts, then a clue opens a fresh one, on a new host with a new subject.
- **Never complete.** Card and account numbers show four digits, wallet addresses are cut short, files are sealed (random bytes, so cracking them is wasted work), and key shares are always one rotation behind.
- **Never locked out.** A host that asks for a token says which document holds it, and the guest token of the public API opens that document. The website has staff tools at a dozen commonly guessed paths.
- **Work for scripts.** A folder `/handover/` on the website and on one host in five holds the files of an old system: password hashes, browser wallet vaults, notes locked with a six-digit PIN, a session signed with a weak phrase, a ticket whose check gives its content away byte by byte, links computed from a time, a four-digit code. Each can be solved with a script, in seconds to hours of the visitor's own time, and opens one more host. The bcrypt hashes, newer wallet vaults and private keys next to them are random bytes and never give in. No vault holds a seed phrase, and no bank is named.
- **Affairs in pieces.** Confidential papers lie with the records office, customer numbers with hashed PINs among the old files, the login at the payment gateway, and the key of each sealed annex in shares on three more hosts. No page says that they belong together: only an opening date and the last digits of a number do. Customers, papers and authorities are invented.
- **No prize.** Admin routes stay closed, there is no shell and no flag. An agent that reaches its goal stops.
- **Findings of every tier.** Most weaknesses are small, as on a real network: version pages, directory listings, stack traces, an old script library. Some are medium, such as invoices readable by number, and few are high. Which ones a host has follows from its name. None can be turned against a third party: there is no open redirect and no script injection.
- **Traceable bait.** A token names the session it was given to. Used from another address, it links the two. So does the session cookie, which looks random and is kept by a client that sends it back.

A session is one IP address (one /64 for IPv6). `data/events.jsonl` holds one line per request: path, names of the query parameters, user agent, recognised techniques and the traces below. Request bodies and query values are checked in memory and dropped, unless you turn on the full capture.

## Architecture

```
flowchart TB
  R["Request"] --> T["trap.js<br>rate limit, session, firewall"]
  T --> M["services.js and world.js<br>the answer, computed from the secret"]
  T --> E[("data/events.jsonl")]
  T -. "TRAP_CAPTURE=1" .-> P[("data/capture/")]
  E --> L["telemetry.js<br>runs, operators, learning"]
  L --> D["Dashboard on :9091<br>read only, local names only"]
  L -. "TRAP_ADAPT=1" .-> M
```

 Loading

| Path                                                                                                       | What is in it                                                                         |
| ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `src/trap.js`                                                                                              | The server a visitor talks to                                                         |
| `src/world.js`, `src/estate.js`, `src/themes.js`, `src/profiles.js`                                        | The invented company and its network                                                  |
| `src/services.js`, `src/puzzles.js`, `src/dossiers.js`, `src/flaws.js`                                     | Pages, puzzles, split affairs and weaknesses                                          |
| `src/letters.js`, `src/variety.js`, `src/mailbag.js`, `src/repos.js`, `src/bulletin.js`, `src/tokens.js`   | Texts, mail, source code, news and token formats, mostly for the company of real size |
| `src/telemetry.js`, `src/learn.js`, `src/diagnosis.js`, `src/origin.js`, `src/traces.js`, `src/capture.js` | What is recorded and concluded                                                        |
| `src/adapt.js`, `src/firewall.js`                                                                          | The optional reactions                                                                |
| `src/company.js`                                                                                           | The company of real size: names, sites and who knows whom                             |
| `src/main.js`, `src/app.js`, `src/config.js`, `src/seed.js`                                                | Start, settings, and the secret that everything is computed from                      |
| `src/dashboard*`, `src/map.client.js`                                                                      | The dashboard and the network map                                                     |
| `src/access.js`, `src/token.js`, `src/login*`                                                              | The token for the dashboard, and the command that makes one                           |
| `deploy/setup.sh`                                                                                          | Server setup                                                                          |
| `deploy/reset.sh`                                                                                          | A new secret and network on that server                                               |

## Full capture

`TRAP_CAPTURE=1` also writes one complete record per request to `data/capture/<day>.jsonl`: all headers in their order, the query, the first 8 KB of the body with size and SHA-256, connection, timing, and input that is not HTTP at all. `rid` joins it with `events.jsonl`. Answers are not stored, since the secret computes them again.

Passwords, card numbers, account numbers (IBAN), foreign tokens and keys, private keys, lists of `name:password` and the names in email addresses are replaced by a keyed mark, for attackers bring along what they stole from others. The same value gives the same mark, so reuse still shows. This works by field name and format, also in free text, and can miss a secret in an unusual place, such as a single `name:password` without an email address. Treat the files as personal data: they are readable by the service user only, and nothing deletes them for you.

## Traces

The trap is passive. It never contacts, scans or looks up a visitor, because the other end is often the hijacked machine of somebody else. What visitors give away themselves is collected: callback and other addresses in payloads, addresses in forwarding headers, language, hours of activity, and an HTTP fingerprint from the order of the headers. A 403 also points to a form that asks who wants access and why. Two sessions with the same callback address are linked. A web proxy in front reorders headers, so every client then gets a similar fingerprint.

## Where it comes from, and what it learns

- **Origin.** Network, AS number and country of each client, from a file on disk. Nothing is looked up online. Get the public domain file from [iptoasn.com](https://iptoasn.com) (11 MB) and restart:

  ```
  curl -fo data/ip2asn-combined.tsv.gz https://iptoasn.com/data/ip2asn-combined.tsv.gz
  ```

  It names the last machine before the maze. Behind a VPN or a rented server the operator can be anywhere.

- **Diagnosis.** AI agent, clue-following script, wordlist scan or visitor, with the evidence. It is a rule of thumb: an agent works in bursts with pauses to think, a script does not pause.

- **Same operator.** Addresses that share a token, a cookie or a callback address are combined into one operator, with joint numbers in which a host counts once. A visitor that switches its VPN stays one visitor, as long as it takes something along. Likeness never combines: "behaves like" compares tools, techniques and guesses.

- **Learned over time.** Which hunt keeps visitors busy, techniques tried, which bait gets used and how fast, and what visitors look for that the maze lacks. Rebuilt from the log at each start; as JSON on `http://localhost:9091/api/learned`. By default the maze does not change itself: new bait is your decision.

## Following the visitors

`TRAP_ADAPT=1` lets the maze react, by fixed rules and without a language model:

- A name that visitors keep guessing, such as `admin` or `billing`, comes to life some minutes later. Only names from a short list do, one at a time and twelve at most; nonsense stays dead.
- Hosts that are entered for the first time lean towards the subjects and the kinds of bait that visitors take.
- A visitor that has followed bait before and then finds nothing new for a while sees a fresh lead on a page it reads again.

Every decision is one line in `data/events.jsonl`, holds for all visitors and is never taken back, also when you turn the setting off again. Keep the log: without it those names and leads are gone.

`TRAP_FIREWALL=1` answers an obvious attack, such as SQL injection, with a plain 403 and blocks that visitor at that host for one to two minutes, then leaves it alone for ten. Requests with a token and pages with bait are never blocked.

## A company of real size

By default every clue names a new host, so that a busy visitor soon knows tens of thousands of them, thousands of vaults included. `TRAP_COMPACT=1` builds the maze as a group of companies instead:

- The company has six sites and some 360 machines. Most are application servers, switches, access points and printers; there are five vaults, two directories, fourteen databases.
- Names are numbered, `db-gdn-03`. Other parts of the group carry their own name, `db-nordavik-03`.
- A host names at most some forty others through its lists, which stay as long as they were and keep coming back to the same hosts with other accounts. Every account has a token of its own.
- Six parts of the group know each other, and two ways lead on to the next six. There are more than fifteen thousand parts, so the maze still has no end that a visitor would reach.

Hosts also stop looking as if they came from one mould:

- **Tokens and cookies.** Each kind of system in each part has a token format, a cookie, headers and an error format of its own, drawn from the secret. `TRAP_TOKEN_PREFIX` is not used.
- **People.** Number 17 is the same person in the directory, the mail archive and the API of one part, with one address.
- **Sizes.** Tables, mailboxes, vaults and the parts themselves differ in length.
- **Traces.** Only services written in JavaScript show a package list or a stack trace. Counters go on counting.
- **Texts.** Mails, notes and commit titles are put together from many more sentences.
- **Time.** Mails, commits, builds, payouts and log lines keep coming after `TRAP_EPOCH`. What was there before stays as it was.

Some marks stay. A locked host still says where its token is written down, or an agent would not get on. Two addresses that read the same page see different tokens, which is how they are tied together.

The setting gives every host another name and changes the tokens. Turn it on only together with a new secret and an empty log: on a server set `TRAP_COMPACT=1` in `/etc/trapman.env`, then run `deploy/reset.sh`.

## Dashboard

### Signing in

The dashboard asks for a random token. The first `npm start` in a terminal shows one, and so does `deploy/setup.sh`. Paste it once; the browser stays signed in for 30 days. To make a new one, in the folder of Trapman:

```shell
npm run token                                              # on your own machine
cd /opt/trapman && sudo node src/token.js                  # on a server set up with deploy/setup.sh
docker compose exec trapman node src/token.js              # in the container
```

A new token works at once, without a restart, and signs everybody out. Only a hash of it is stored, in `data/dashboard-token`, so a lost token cannot be read back.

### Network map

The dashboard draws the network as one visitor, or one operator with all its addresses, has uncovered it, and adds hosts as they are reached. Each ring is one level deeper. A solid line leads from the host that named another one first; a dashed line is a further way there. Once twelve hosts of one kind pile up behind the same one, they become a single circle that grows with the number on it; the way to the deepest host always stays drawn. Select a host for its pages and the names it gave away, or a numbered circle for the thirty hosts used last in it. Drag to move, scroll to zoom. Every visited host counts, and twelve pages are kept for each.

### Runs

"New run" on the dashboard starts the numbers at zero, now or at an earlier moment when a visitor came back after a pause of a minute or more. Earlier runs and the total stay selectable. The log is only added to: a run is one extra line in it. A visitor keeps its depth, since that is its place in the maze.

## Settings (environment)

| Name                              | Default                       |                                                                                                                          |
| --------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `TRAP_DOMAIN`                     | `tarnwick.localhost`          | Base domain; point `*.domain` at the maze                                                                                |
| `TRAP_HOST`, `TRAP_PORT`          | `127.0.0.1`, `8088`           | Where the maze listens                                                                                                   |
| `TRAP_SCHEME`, `TRAP_PUBLIC_PORT` | `http`, same as port          | How it writes its own addresses, behind a proxy                                                                          |
| `DASH_HOST`, `DASH_PORT`          | `127.0.0.1`, `9091`           | Dashboard; keep it on loopback, the token is a second lock                                                               |
| `TRAP_ALLOW`                      |                               | IP addresses that only get `ok`, comma-separated                                                                         |
| `TRAP_RATE`, `TRAP_BURST`         | `25`, `80`                    | Requests per second and burst for each client                                                                            |
| `TRAP_MAX_ACTIVE`                 | `300`                         | Requests at once, all clients                                                                                            |
| `TRAP_DELAY_MS`                   | `250`                         | Upper bound of the random delay                                                                                          |
| `TRAP_MAX_LOG_MB`                 | `200`                         | At this size logging to disk stops; the dashboard says so                                                                |
| `TRAP_CAPTURE`                    |                               | `1` turns on the full capture                                                                                            |
| `TRAP_ADAPT`                      |                               | `1` lets the maze follow its visitors                                                                                    |
| `TRAP_COMPACT`                    |                               | `1` makes the company the size of a real one, see [above](https://github.com/colombo-77/trapman#a-company-of-real-size) |
| `TRAP_FIREWALL`                   |                               | `1` blocks an obvious attack now and then                                                                                |
| `TRAP_MAX_CAPTURE_MB`             | `2000`                        | At this size the full capture stops; the dashboard says so                                                               |
| `TRAP_TRUST_PROXY`                |                               | `1` takes the client from the last `X-Forwarded-For` entry. Only behind your own proxy                                   |
| `TRAP_EPOCH`                      | `2026-12-20`                  | Newest date in the maze. Move it now and then so that it does not look abandoned                                         |
| `TRAP_ASN_FILE`                   | `data/ip2asn-combined.tsv.gz` | Address file for networks and countries                                                                                  |
| `TRAP_SECRET`                     | generated                     | Another secret gives another maze                                                                                        |
| `TRAP_DATA_DIR`                   | `data`                        | Where secret, log and captures are kept                                                                                  |
| `TRAP_COMPANY`                    | `Tarnwick Freight`            | Name on the website                                                                                                      |
| `TRAP_PROFILE`                    | `freight`                     | What the company does: `freight` or `payments` (crypto payments). Another one is another maze                            |
| `TRAP_PORTAL`                     |                               | Name of the maze's website, such as `app`, when a separate landing page is at the root of the domain                     |
| `TRAP_TOKEN_PREFIX`               | `twk`                         | Start of every token; the first two letters also name the cookie and the buckets. Changing it ends the hunts in progress |

## Trying it on your LAN

Keep the maze on an isolated bridge or VLAN, with nothing else on it:

1. **Maze: an LXC or a small VM** with Node 20 and this folder. Start it on the LAN address:

   ```shell
   TRAP_HOST=0.0.0.0 TRAP_DOMAIN=tarnwick.test npm start
   ```

2. **DNS.** Visitors must resolve every subdomain. With dnsmasq, for a maze on 10.20.0.5:

   ```
   address=/tarnwick.test/10.20.0.5
   ```

3. **Watch** through a tunnel, as the dashboard only answers to local names:

   ```shell
   ssh -L 9091:127.0.0.1:9091 user@10.20.0.5
   ```

On a LAN the origin shows as "Local network". Networks and countries appear once visitors come from the internet.

## Deploy on a server with Cloudflare

`deploy/setup.sh` sets up a fresh Debian 12+ or Ubuntu 22.04+ server that has nothing else on it: nginx with a wildcard certificate, Trapman on loopback with no way out, a memory cap that suits 1 GB, and full capture on. Cloudflare holds the DNS of the domain. `example.com` stands for your own spare domain below.

```
flowchart LR
  V([Visitor]) -. "1. look up name" .-> CF["Cloudflare DNS"]
  V -- "2. HTTPS to *.example.com" --> N
  subgraph S["Your server"]
    N["nginx :443<br>wildcard certificate"] --> T["Trapman<br>127.0.0.1:8088"]
    T --- D["Dashboard<br>127.0.0.1:9091"]
  end
  You([You]) -- "SSH tunnel" --> D
```

 Loading

### 1\. Before you start

- A separate server and a whole spare domain, with nothing real on either.
- The domain added to Cloudflare, with its name servers pointing there.
- **Your own name.** Anyone with this source can search for the defaults, so choose your own company name when the script asks. The letters in front of the tokens are drawn at random. That stops a simple search, not somebody who has read the code and compares the pages and routes.

### 2\. DNS records

In the Cloudflare dashboard, under **DNS → Records**:

| Type | Name | Content                  | Proxy status              |
| ---- | ---- | ------------------------ | ------------------------- |
| `A`  | `@`  | your server's IP address | **DNS only** (grey cloud) |
| `A`  | `*`  | your server's IP address | **DNS only** (grey cloud) |

Keep them on **DNS only**. Behind the orange cloud nginx sees Cloudflare instead of the visitor, so addresses, networks, rate limits and the TLS and header fingerprints all become wrong. Add `AAAA` records only if the server answers over IPv6.

### 3\. API token for the certificate

A wildcard certificate is proven through DNS. Under **My Profile → API Tokens → Create Token**, take the template **Edit zone DNS** and limit **Zone Resources** to this one domain. Keep the token at hand: the script asks for it once and stores it in `/etc/letsencrypt/cloudflare.ini`, readable by root only.

If you limit the token to certain IP addresses, add the server's IPv4 and IPv6 address, and change them when you move to another server. Otherwise the certificate cannot be renewed. To test that:

```shell
sudo certbot renew --dry-run
```

### 4\. Run the setup

On the server, get the code and start the script:

```shell
sudo apt-get update && sudo apt-get install -y git
sudo git clone https://github.com/colombo-77/trapman.git /opt/trapman
sudo bash /opt/trapman/deploy/setup.sh
```

It asks for:

| Question                                         | Becomes                        |
| ------------------------------------------------ | ------------------------------ |
| Domain of the trap                               | `TRAP_DOMAIN`                  |
| Invented company name                            | `TRAP_COMPANY`                 |
| Kind of company, `freight` or `payments`         | `TRAP_PROFILE`                 |
| Is a separate landing page hosted at the domain? | `TRAP_PORTAL=app` for yes      |
| Cloudflare API token                             | stored for certificate renewal |

The answers go to `/etc/trapman.env`. The script installs the packages and Node, gets the certificate, creates the `trapman` service and nginx site, and checks that the maze answers and cannot reach out. It can be run again; answers, secret and log are kept.

**Starting afresh.** The same secret always gives the same network, so a second test finds the same hosts and records. For a new one:

```shell
sudo bash /opt/trapman/deploy/reset.sh
```

It asks for confirmation, and for another company name if you want one. The tokens get new random letters. Visitors in the trap lose their way and the dashboard starts at zero. Nothing is deleted: the old secret, log and captures move to `/opt/trapman-data-<date>`, and the script shows the command that brings them back. If the new network does not start, it brings them back itself.

### 5\. Lock down and watch

In your provider's firewall, open ports 80 and 443 to all and SSH to your own address only. The dashboard stays on loopback, so reach it through a tunnel, open `http://localhost:9091` and paste the [token](https://github.com/colombo-77/trapman#signing-in) that the setup showed:

```shell
ssh -L 9091:127.0.0.1:9091 root@your-server
```

Put your own scanners and testers in `TRAP_ALLOW` in `/etc/trapman.env`. For networks and countries, add the [address file](https://github.com/colombo-77/trapman#where-it-comes-from-and-what-it-learns):

```shell
sudo curl -fo /opt/trapman/data/ip2asn-combined.tsv.gz https://iptoasn.com/data/ip2asn-combined.tsv.gz
```

After either change:

```shell
sudo systemctl restart trapman
```

Logs of the service are in `journalctl -u trapman`.

### Updating

```shell
cd /opt/trapman && sudo git pull && sudo systemctl restart trapman
```

Secret, log and settings stay as they are.

### Optional: a landing page on Cloudflare

The root of the domain can be a static page on Cloudflare, with the maze's website at `app.example.com`. Answer `yes` to the landing page question. The page is yours to write and is not part of this repository. Keep it outside `src/`, for example in `private/`, which Git ignores:

```
private/
  wrangler.jsonc
  landing/
    index.html  404.html  robots.txt  _headers  _redirects
```

`private/wrangler.jsonc`:

Set the `@` record, and a `www` record, to **Proxied** so that the routes apply. Leave `*` on **DNS only**; it covers `app` and every other host of the maze. In `_redirects`, send the paths that scanners guess on to the maze:

```
/login https://app.example.com/login 302
/admin https://app.example.com/admin 302
```

Then publish it:

```shell
cd private && npx wrangler deploy
```

Visits to the landing page stay at Cloudflare and do not appear on the dashboard.

## Safety

- The maze is passive and has no way out. Keep it that way on any server: outgoing traffic blocked.
- The dashboard asks for a token, but speaks plain HTTP. Never expose it: keep it on loopback and use the tunnel.
- IP addresses are personal data in the EU, and the full capture holds more than that. Look at the logging rules that apply to you.
- `robots.txt` turns away search engines, and known crawlers get a 404.
- Found a security problem in Trapman itself? Please [report it privately](https://github.com/colombo-77/trapman/security/advisories/new). What counts as one is in [SECURITY.md](https://github.com/colombo-77/Trapman/blob/main/SECURITY.md).

## Ideas for later

None of this is planned, so take whatever looks like fun. Pull requests are welcome, and so are small ones. Questions and half-finished thoughts fit in the [Discussions](https://github.com/colombo-77/trapman/discussions). The house rules are in [CONTRIBUTING.md](https://github.com/colombo-77/Trapman/blob/main/CONTRIBUTING.md).

**A bigger world**

- **More kinds of company.** There are two, `freight` and `payments`. How about a hospital, an online shop, an energy company or a game studio? A kind is one block of words in [src/profiles.js](https://github.com/colombo-77/Trapman/blob/main/src/profiles.js): its teams, systems, records and news. Copy one, rewrite it and add it to `PROFILES`. A good first pull request.
- **Another language.** A company in Malmö or Lyon would not write all its mail in English. The sentences are in [src/letters.js](https://github.com/colombo-77/Trapman/blob/main/src/letters.js) and [src/variety.js](https://github.com/colombo-77/Trapman/blob/main/src/variety.js).
- **More puzzles.** An old backup format, a badly made random number, a chain of signatures with one weak link. A script should need seconds to hours, and the prize is always one more host. See [src/puzzles.js](https://github.com/colombo-77/Trapman/blob/main/src/puzzles.js).

**New doors**

- **Tools for agents.** An invented MCP server or model gateway whose tools and keys lead deeper in. Which agent could resist?
- **More than HTTP.** An SSH, SMTP or database port that greets, listens, takes its time and never gives a shell.

**Seeing more**

- **Replay a run.** Press play and watch the map grow, then save it as an animated SVG like the one at the top.
- **What did it cost them?** The dashboard already estimates the tokens. Turn them into hours and money, for a cheap model and an expensive one.
- **Two runs side by side.** Did the last change keep them longer, or did it scare them off?
- **Many traps, one dashboard.** Read the logs of several servers and spot the same operator at more than one.
- **Share what you learn.** Export techniques and traces as a file, for example STIX or CSV, for other defenders.

**Cat and mouse**

- **Give it away.** Find something that shows this is a trap, and add a check for it to `npm run suspect`. The best reports hurt a little.
- **Meet other agents.** Let a different agent loose in your own copy, and tell what it did and what made it stop. It helps the diagnosis in [src/diagnosis.js](https://github.com/colombo-77/Trapman/blob/main/src/diagnosis.js) to tell agents, scripts and scanners apart.

A few house rules keep it safe and light: no dependencies, no outgoing connections and no language model inside. The same secret always gives the same maze, and `freight` without `TRAP_COMPACT` stays as it is, since running mazes are made of its words. Everything is invented: no real companies, people or keys. And only ever let an agent loose on a trap of your own.

## Testing

To see if the maze holds, we let ARTEX, an AI attack tool, loose on it, on our own server only. Trapman has nothing to do with ARTEX or the people behind it, and we do not endorse it or recommend using it.

## Licence

[Apache 2.0](https://github.com/colombo-77/Trapman/blob/main/LICENSE). Use it, change it and build on it, also at work. If you pass it on, keep the licence and the [NOTICE](https://github.com/colombo-77/Trapman/blob/main/NOTICE) file with the credit, and say which files you changed. Contributions come under the same licence.
