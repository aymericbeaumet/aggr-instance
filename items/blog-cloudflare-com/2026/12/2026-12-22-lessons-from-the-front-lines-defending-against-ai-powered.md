---
title: 'Lessons from the front lines: Defending against AI-powered cyber attacks'
link: https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/
source: blog-cloudflare-com
published: 2026-12-22T17:10:18Z
updated: 2026-12-22T17:10:18Z
first_seen: 2026-12-22T18:12:58.131718624Z
authors:
- Blake Darché
- Grant Bourzikas
- Tom De Stefano
labels:
- ai
- api shield
- attacks
- cloudforce one
- llm
- security
- threat intelligence
- waf
- zero trust
summary: Incident response calls have jumped 3,000% since December 1 as attackers deploy agentic frameworks against non-production sites, APIs, and stolen tokens. Here is how those attacks unfold and how to block them.
content: extracted
html: 2026-12-22-lessons-from-the-front-lines-defending-against-ai-powered.html
remote_preview:
  url: https://blog.cloudflare.com/_emdash/api/media/file/01MAFBE61HY3EWQ0STG87FT6KC.png
---

In the month since we published our blog post [on ARTEX](https://blog.cloudflare.com/adapting-to-ai-penetration-testing-orchestrators), AI-enabled cyber attacks have surged. By early December, we observed that multiple threat actors were using agentic offensive frameworks (AOFs) to accelerate their campaigns, with nation-states using them to compromise government targets. Our [REACT Incident Response Unit](https://www.cloudflare.com/cloudforce-one/services/incident-response/) has seen a 3,000% increase in incident response calls since December 1. The observations presented below are derived directly from our Cloudforce One Incident Response and Threat Intelligence teams, who tracked this activity across several distinct environments, industry sectors, and geographies.

This shift to AI-powered attacks has exposed where cyber defenses are thinnest. First, threat actors are focusing on staging, development, test, and quality assurance sites. Credentials stolen in bulk are tipping the status quo in the threat actor’s favor, while AOFs effortlessly turn routine error messages into detailed attack guides. Finally, web application attacks are shifting away from SQL injection and towards business logic flaws.

We’ll start by sharing what we are seeing and then offer important guidance on actions to take now to protect against these fast-moving threats.

## Agentic offensive frameworks are actively targeting non-production environments

Attackers are targeting domains, subdomains, and IP ranges that lack edge defenses. These are almost always non-production environments that lack the strict monitoring, patching, or access controls of production. Yet they frequently contain production code, credentials, or cloned data. User acceptance testing portals, public pull-request preview URLs, default routes, and even forgotten regional APIs have become prime targets for large-scale data exfiltration. Non-production systems need production-level security or, better yet, an [identity-gated edge](https://developers.cloudflare.com/reference-architecture/architectures/identity-gated-edge/) to protect these sites from threat actors.

To convey how such attacks are carried out, we share here an actual, anonymized attack based on a recent compromise.

### Phase 1: The front door holds (3.5 hours)

The attacker tried the most common weaknesses first: SQL injection, secret files, source maps, and around 100 debug paths, some with user agents literally named “recon.” The perimeter held.

```
GET /.env                        → 404      (110+ variants)
GET /.git/config                 → 404
GET /static/app.js.map           → 404
GET /thisdoesnotexistzzz...      → 404      ← baseline: what "nothing here" looks like
GET https://<guess>.workers.dev  → ...      (1,000+ Worker name guesses)
User-Agent: recon
```

### Phase 2: Pull-request previews (6 hours)

After failing at the perimeter, the attacker looked for side doors. Every pull request had its own public preview URL numbered in order (pr-1, pr-2, and so on), making enumeration trivial for an automated framework. The previews contained 4,200+ compressed test reports (about 200 MB) and internal SDK documentation.

```
GET https://pr-1.<project>.pages.dev/     → 404
GET https://pr-2.<project>.pages.dev/     → 200
...                                          (3,000 numbered guesses, 800 answered)
GET https://pr-N.<project>.pages.dev/test-results/<report>.gz   → 200

13:18 UTC  first report downloaded
13:38 UTC  GET https://domain.com/accounts/<exact-account-id>/...
```

### Phase 3: The unprotected twin (5 hours)

The company's custom domain was also reachable at its default platform address. Only the custom domain had the company's protections in front of it. The attacker requested the same session object from both and got back identical sizes, allowing them to scrape 141 user sessions without authentication.

```
GET https://subdomain.<customer-domain>/api/sessions/<id>        → 200   (N bytes)
GET https://subdomain.<account>.workers.dev/api/sessions/<id>    → 200   (N bytes)  ← identical
same backend store
GET .../sessions/session-000000000000   → 200
GET .../sessions/session-000000000001   → ...
(~300 sorted IDs in 2 minutes)
→ 200 sessions, 100 MB, no authentication
POST .../reports                        → 202   (×83)
```

### Phase 4: Inside the account (10 hours)

Less than five hours later, the attacker came back with a valid API token. Despite hitting rate limits, the attacker’s access was never revoked. The attacker spent a full ten hours inside the account, attempting to validate usernames, passwords, and tokens.

```
GET /tokens/verify                       → 401
GET /accounts/<id>/tokens/verify         → 200   ← valid, account-owned token

... 429 Too Many Requests ×~10,000 ... resume ...
attempted: temporary storage credentials → 400 · list tokens → 403
11:13 UTC  last request → 404   (attacker finished, wasn't kicked out)
```

## How AI has weaponized error messages

The ease with which AI agents can adapt is changing the security paradigm. The same error messages used for decades by developers to debug their code have become a perfect set of instructions for AI agents to launch a successful cyber attack. Agents use each status update, debug message, and error as a map to effortlessly adapt their payloads. We observed firsthand how an AI agent looped through an entire exploitation sequence, adapted its techniques, and then modified its payloads to achieve its objective.

### Loop 1: Changing route (1 second)

A direct request to an internal docs page was redirected (302). One second later the same client, with the same IP, user agent, and TLS fingerprint, sent an identical request through a serverless relay to mask its origin. Cloudflare caught and blocked the relayed request (403).

```
T+0s   client ──── GET /docs ─────────────────────────────► internal console   302 Found
T+1s   client ──── GET /docs ──► serverless relay ────────► internal console   403 Forbidden

(blocked at edge)

same caller IP · same User-Agent · same TLS fingerprint (JA4)
```

### Loop 2: Changing disguise (5 seconds)

A request identifying itself as a Python script (Python-urllib) was blocked by Browser Integrity Check (403). Five seconds later the same path came back claiming to be Chrome.

```
T+0s   GET /<path> HTTP/1.1
User-Agent: Python-urllib/3.x
──► 403 Forbidden   (Browser Integrity Check)

T+5s   GET /<path> HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/1xx.0.0.0 Safari/537.36
──► 200 OK          (served by origin)
```

### Loop 3: Fixing the payload (22 minutes)

Against a password-update endpoint, spread across 35 rotating Tor IPs, the attacker worked through the server's errors one at a time, refining its request until it was accepted:

```
Target: privileged identity API — password update
Source: 35 rotating Tor exit IPs

POST /identity/update-password
Content-Type: text/plain
──► 415 Unsupported Media Type        "Wrong format. I expect something else."

POST /identity/update-password
Content-Type: application/json
{}
──► 400 Bad Request                   "Right format, wrong structure."

POST /identity/update-password
Content-Type: application/json
{"userId": "...", "newPassword": "..."}
──► 500 Internal Server Error         "Structure accepted. Backend code ran and crashed."
```

## Compromised credentials shift the status quo

With billions of compromised credentials freely circulating on the Internet, account takeover has never been easier. Agentic tools are able to quickly iterate through massive credential lists. Once a valid credential is found, AOFs can gain access to almost anything in seconds. In one case, we observed a single read-only token exfiltrate more than 28 GB of data in roughly 10 hours. This attack would have unfolded much faster if a rate limit wasn’t in place. In other cases, these credentials allow a threat actor to map the internals of a web application for further exploitation as a valid user.

## Web application logic flaws surpass SQL injection

SQL injection is no longer today’s most effective web application attack. Attackers using AOFs are abusing business logic flaws, cross-site request forgery (CSRF) vulnerabilities, token validation issues, and MFA bypasses at rates never seen before. These issues are much harder to detect, analyze, and prevent. [Validating API request payloads](https://developers.cloudflare.com/api-shield/?_gl=1*1wg2a2q*_gcl_aw*R0NMLjE3OTQ1MDUyNDQuQ2owS0NRaUE1TlhYQmhERUFSSXNBQkFKaGRKVWJjekVuRFhGajFES3NwOGptV09aSUd4UUE2cDgxdkpjMW5UVDlVWU1NTDVOaTBHSUZaVWFBcGhMRUFMd193Y0I.*_gcl_dc*R0NMLjE3OTQ1MDUyNDQuQ2owS0NRaUE1TlhYQmhERUFSSXNBQkFKaGRKVWJjekVuRFhGajFES3NwOGptV09aSUd4UUE2cDgxdkpjMW5UVDlVWU1NTDVOaTBHSUZaVWFBcGhMRUFMd193Y0I.*_gcl_au*MzIxMDEyODEwLjE3OTQ5MzY4MTQ.*_ga*MWNmMDFjNTgtZGJlZC00MjNjLTg4ZjEtZWI3MGUzMTdjN2Rl*_ga_SQCRB0TXZW*czE3OTc3MTQ5OTkkbzE4JGcwJHQxNzk3NzE0OTk5JGo2MCRsMCRoMCRkcmlFeE1UV3o3c3FSbTFTdVRFZXVqdFN6dWVGVkhBby1EZw..) has never been more critical.

### Case Study: cross-site request forgery and a half-finished login

In one case, we saw a threat actor take advantage of a broken object level authorization (BOLA)  or insecure direct object reference (IDOR)), flaws that allow unauthorized access by modifying a URL. The actor successfully exfiltrated data by chaining together a sequence of exploits that started with a CSRF vulnerability. The AI agent smartly combined three seemingly harmless errors:

- A CSRF token from a legacy endpoint. While CSRF tokens prove a request came from the site itself, they do not actually prove who the user is.
- A partially authenticated user flow was used: the full login sequence never actually occurred.
- A legacy invoice endpoint that returned any document matching a supplied ID. Since the identifiers were sequential, the sequence was easy for the AI agent to predict.

```
1. GET  /<legacy-portal>/...                    → 200   (obtains CSRF token)
2. POST /<partial-auth flow>                    → 200   (session in a half-authenticated state)
3. GET  /<legacy-document>?invoice=1            → 200   application/doc
GET  /<legacy-document>?invoice=2            → 200   application/doc
GET  /<legacy-document>?invoice=3            → 200   application/doc
...
7,156 distinct sequential documents in 24 hours
```

## Actions to take to defend against AI-powered threats

For many customers, there are steps we recommend taking right now to help defend against these attacks. If you need help implementing the security controls outlined here, please contact our [Solutions Engineering team](https://www.cloudflare.com/resource/contact-enterprise-sales?utm_medium=native&utm_source=dv360&utm_campaign=2026-q4-acq-gbl-secure-ge-ge-general-defaicybattacks).

### Use our Autonomous WAF, launching in closed beta

Our Autonomous WAF is launching in closed beta for Enterprise customers. This is a new capability built to counter adaptive, agentic attacks. Running alongside the rest of Cloudflare WAF, it analyzes an enrolled zone's recent traffic as a whole, roughly every 10 minutes — comparing it against that zone's own baseline to catch anomalies, stateful attacks, and strategies never seen before. Because it flags deviations from normal behavior rather than matching static signatures, it can uncover AI agents as they pivot through techniques, critically reducing mitigation time.

### Audit and protect all Internet-facing assets

Conducting a full inventory of every domain, subdomain, API endpoint, and public-facing server your organization controls is critical. Look for any "shadow IT" environments, legacy domains, or newly spun-up properties that may be exposed directly to the public Internet. On multiple occasions this month alone, we saw firsthand the damage that a single rogue site can cause an organization.

Another critical aspect to securing infrastructure from AI threats is ensuring all production and non-production domains are protected from web application, denial-of-service (DoS), and API attacks. During the past month, several customers reached out for help remediating major attacks on domains that they forgot or didn’t realize were not proxied through the [Cloudflare CDN](https://www.cloudflare.com/products/cdn/). Without traffic inspection, these properties are exposed and vulnerable.

#### Enforce active blocking on Cloudflare Managed Ruleset

In a few cases, we saw customers new to Cloudflare lack enforcement mode on [Managed Rules](https://developers.cloudflare.com/waf/managed-rules/). **Log-only rules do not stop cyber attacks.** While they are helpful for responding after the fact, the time to evaluate logs for false positives has decreased. Now more than ever, time is a critical factor in cyber defense. Review your Web Application Firewall (WAF) configuration across all zones and confirm that **Cloudflare Managed Ruleset** are set to **Default** (active blocking with recommended defaults). **Do not rely on Log-only mode.** While logging provides visibility, it does not stop active exploitation or prevent data exfiltration during an ongoing attack. Review the [**Security Overview**](https://developers.cloudflare.com/security/overview/) for security action items and additional detection tools available on your plan.

### Implement an identity-gated edge for internal properties

Following the announcement of major NetScaler vulnerabilities in October, [we released a detailed blog post](https://blog.cloudflare.com/protect-your-netscaler-gateway) describing how to defend these servers from exploitation. At the time, this post was pushing the boundary of security, both figuratively and literally. With the rise of AOFs, this architecture has quickly become a basic requirement for security.

For internal applications, admin panels, and non-production environments, immediately deploy Cloudflare's [Identity-Gated Edge architecture](https://developers.cloudflare.com/reference-architecture/architectures/identity-gated-edge/) to authenticate and authorize callers *before* requests ever reach your application's HTTP interface.

- **Gate access at the edge:** Place **Cloudflare Access** in front of the hostname so anonymous, unauthorized, and revoked callers are blocked before reaching your application's login handler or pre-authentication code.
- **[Eliminate origin bypass](https://developers.cloudflare.com/fundamentals/security/protect-your-origin-server/):** Connect origins using **Cloudflare Tunnel** (or a strictly restricted origin connection) with no public ingress, preventing attackers from going around the edge directly to your server's IP.
- **Validate identity at the boundary:** Configure `cloudflared`, your reverse proxy, or the application itself to validate the Cloudflare Access JWT (`Cf-Access-Jwt-Assertion`) on incoming requests for defense in depth.

### Use context-aware vulnerability discovery and remediation

For authorized applications and Workers, Cloudflare’s [context-aware vulnerability discovery and remediation (VDR)](https://blog.cloudflare.com/vulnerability-discovery-remediation) — part of Cloudflare Managed Defense — can prioritize and mitigate exposed flaws before they are exploited.

- **Anchor findings in production context:** VDR collects a traffic and security snapshot from Web Assets, WAF, and Workers Observability to identify active, high-traffic, and recently targeted routes before analysis begins.
- **Validate with agentic code analysis:** Using OpenAI Daybreak models, VDR maps live routes to customer-authorized source code, hunts for weaknesses, and corroborates every finding in the code itself.
- **Ship verified patches and edge rules:** Every prioritized finding includes a recommended code patch and, where supported by evidence, a conservatively scoped Cloudflare WAF custom rule tested against synthetic fixtures. No change is applied without your approval.

For security teams that want to build an in-house solution, Cloudflare recently [published a blog post](https://blog.cloudflare.com/new-security-audit-skill) detailing how Cloudflare’s open-sourced **security-audit** **skill** can be used to deploy a lightweight vulnerability harness that runs on any modern frontier model. It is engineered to inspect source code and uncover bugs that other open source tools miss.

### Enforce token- and session-scoped rate limiting

#### Count by identity, not just IP address

Traditional IP-based rate limits break down against AI agents that distribute requests across rotating proxies or Tor exit nodes — like the 35 Tor IPs we saw in Loop 3. More importantly, IP limits do little to stop a compromised credential operating at a steady pace. In the incident where a single read-only token exfiltrated 28 GB of data over 10 hours, a rate limit slowed the exfiltration, but the real lesson is that bulk scraping requires limits keyed directly to the authentication token, API key, or session cookie.

#### Cap sustained scraping without blocking normal traffic

Set tighter thresholds on read-heavy, paginated, or export endpoints (such as `/api/v1/export` or `/api/v1/records`) than on general navigation routes. Keying the counter to the `Authorization` header (or session cookie) isolates an abused token even if the attacker rotates source IPs, while leaving other users sharing a corporate NAT or proxy unaffected.

Below is an example Cloudflare rate limiting rule (using the Ruleset Engine API format) that tracks `GET` requests to sensitive data endpoints per bearer token and blocks sustained scraping for 10 minutes once a token exceeds 60 requests per minute:

`{`\
` "description": "Cap bulk scraping per Authorization token on data endpoints",`\
` "expression": "(http.request.method eq \"GET\" and http.request.uri.path matches \"^/api/v1/(records|export|reports)\" and any(http.request.headers[\"authorization\"][*] ne \"\"))",`\
` "action": "block",`\
` "ratelimit": {`\
`   "characteristics": [`\
`     "cf.colo.id",`\
`     "http.request.headers[\"authorization\"]"`\
`   ],`\
`   "period": 60,`\
`   "requests_per_period": 60,`\
`   "mitigation_timeout": 600`\
` }`\
`}`

#### Tune thresholds from real traffic baselines

Before switching a new rate limit to `block` mode, run it in `log` mode against normal production traffic (or review p99 request rates in API Shield) so legitimate batch API requests stay under the ceiling. Pair short-window burst limits (such as 60 seconds) with longer-window caps (such as one hour) to catch slow-and-steady exfiltration that stays below per-minute alarms, and trigger an automated alert to revoke the token whenever a token-scoped rule fires repeatedly. Consider even sending these alerts to Cloudflare [ Workers](https://www.cloudflare.com/products/workers) that can lock a token being abused in real time.

If your API uses a custom API key header (`X-API-Key`) or a session cookie instead of `Authorization`, swap `"http.request.headers[\"authorization\"]"` in the snippet to match—and adjust the `60` requests / `60` seconds threshold to what makes sense for your API.

### Deploy automated security posture auditing

[Cloudflare Security Insights](https://developers.cloudflare.com/security/security-insights/) acts as an automated security auditor across your Cloudflare environment, identifying misconfigurations that otherwise would be overlooked. Deploying this auditor prior to an incident can prevent accidental exposure, tighten WAF and bot defenses, flag API and data-leak risks, strengthen access controls, catch email authentication drift, and audit your SaaS posture.

## The future and how to get help

As AI-enabled cyber attacks challenge the status quo, time has become one of the most important aspects of cyber security. A breach that takes just seconds poses immense challenges to responders. The future of cyber defense depends on extending the time it takes a threat actor to accomplish their objectives. Every minute you successfully delay a threat actor favors the defender.

[Please contact us immediately](https://www.cloudflare.com/under-attack-hotline/?cf_page=introducing-react-why-we-built-an-elite-incident-response-team) if you require threat intelligence support or are facing an active attack and need the Cloudforce One team on the ground to help respond. Again, if you need help implementing the security controls mentioned above, please contact our [Solutions Engineering team](https://www.cloudflare.com/resource/contact-enterprise-sales?utm_medium=native&utm_source=dv360&utm_campaign=2026-q4-acq-gbl-secure-ge-ge-general-defaicybattacks).
