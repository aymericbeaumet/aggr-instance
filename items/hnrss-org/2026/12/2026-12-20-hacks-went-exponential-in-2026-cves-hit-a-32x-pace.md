---
title: Hacks went exponential in 2026 – CVEs hit a 32x pace
link: https://www.petervijeh.com/projects/hacks-and-outages
source: hnrss-org
published: 2026-12-20T23:18:37Z
updated: 2026-12-20T23:18:37Z
first_seen: 2026-12-21T06:10:17.767310068Z
authors:
- p-s-v
content: extracted
html: 2026-12-20-hacks-went-exponential-in-2026-cves-hit-a-32x-pace.html
remote_preview:
  url: https://petervijeh.com/projects/hacks-and-outages/opengraph-image?9bba3c7e651d00a4
  alt: Hacks went exponential in 2026 — CVEs hit a 32x pace — while single outages now cost billions
---

In July 2024, a routine CrowdStrike update crashed 8.5 million Windows machines and cost Fortune 500 companies an estimated $5.4 billion. Five months earlier, a ransomware attack on Change Healthcare stalled pharmacy and hospital billing across the United States and cost UnitedHealth Group $3.09 billion. Incidents like those make it feel like software and security are both getting worse every year.

Ten years of public data through late 2026 split that claim in two. Hacks climbed in both frequency and dollar damage — and 2026 is on pace to set new records for US breaches, ransomware, and published vulnerabilities. Software and infrastructure outages moved differently: individual data centers went down less often for five straight years, while shared cloud choke points and cyberattacks on critical utilities kept pushing single-event bills higher.

## Hacks are happening more often and costing far more, with 2026 accelerating

US data compromises tripled between 2016 and 2025, rising from 1,099 to 3,322 in the [Identity Theft Resource Center](https://www.idtheftcenter.org/wp-content/uploads/2026/01/2025-ITRC-Annual-Data-Breach-Report.pdf) tally. The 2026 pace is even faster: in the first nine months of 2026, [ITRC tracked 3,064 compromises](https://idtheftcenter.onpodium.com/episodes/the-weekly-breach-breakdown-podcast-1266-breaches-few-answers-inside-the-q3-data-fog-s7e32) and over 573 million victim notices — more than double all of 2025 — with Q3 alone jumping 50% year-over-year to 1,266 breaches.

Dollar losses reported to the [FBI Internet Crime Complaint Center](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf) rose faster than complaint volume, climbing from $1.45 billion in 2016 to $20.88 billion in 2025 as annual complaints crossed one million for the first time. That pushes the average reported loss per complaint from under $5,000 a decade ago to roughly $20,700. Ransomware volume hit a new quarterly high in Q3 2026 as well, with [Comparitech logging 2,627 attacks](https://www.comparitech.com/news/ransomware-roundup-q3-2026-stats-on-attacks-ransoms-and-active-gangs/) (nearly 29 per day, up 61% year-over-year).

| Year       | US compromises (ITRC)  | FBI IC3 complaints | FBI IC3 losses  | Global avg breach cost (IBM) |
| ---------- | ---------------------- | ------------------ | --------------- | ---------------------------- |
| 2016       | 1,099                  | 298,728            | $1.45B          | $4.00M                       |
| 2017       | 1,506                  | 301,580            | $1.42B          | $3.62M                       |
| 2018       | 1,175                  | 351,937            | $2.71B          | $3.86M                       |
| 2019       | 1,278                  | 467,361            | $3.50B          | $3.92M                       |
| 2020       | 1,107                  | 791,790            | $4.20B          | $3.86M                       |
| 2021       | 1,859                  | 847,376            | $6.90B          | $4.24M                       |
| 2022       | 1,798                  | 800,944            | $10.30B         | $4.35M                       |
| 2023       | 3,202                  | 880,418            | $12.50B         | $4.45M                       |
| 2024       | 3,152                  | 859,532            | $16.60B         | $4.88M                       |
| 2025       | 3,322                  | 1,008,597          | $20.88B         | $4.44M                       |
| 2026 (YTD) | 3,064 (through Sep 30) | report due 2027    | report due 2027 | $4.99M                       |

## 2026 breach costs, vulnerability exploits, and the CVE surge

For an ordinary mid-sized breach, [IBM and Ponemon Institute's 2026 report](https://assets.ibm.com/adobe/assets/urn:aaid:aem:21111142-1251-4369-86fb-57b82f5bb108/original/as/Cost%20of%20a%20Data%20Breach%20Report%202026.pdf) put the global average at a record $4.99 million, up 25% from $4.00 million in 2016, while US breach costs climbed to $11.50 million. Meanwhile, [Verizon's 2026 Data Breach Investigations Report](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds) found that exploiting software vulnerabilities (31%) surpassed stolen credentials as the top breach entry point for the first time in 19 years, and third-party supply-chain breaches jumped 60% to 48% of all breaches.

Published vulnerabilities on [CVE.org](https://www.cve.org/) climbed from 6,457 in 2016 to 48,149 in 2025, then surged to 122,172 through December 2026. Much of that jump reflects how bugs get counted rather than suddenly worse code: more vendors gained CVE-issuing authority, the Linux kernel began assigning CVEs to most security fixes in 2024, and AI scanning tools flooded maintainers with reports in 2026.

## Individual data centers go down less often, yet cloud choke points hit harder

Outage frequency tells the opposite story when measured per facility. In the [Uptime Institute 2026 Annual Outage Analysis](https://datacenter.uptimeinstitute.com/rs/711-RIA-145/images/2026.AnnualOutageAnalysis.pdf), 50% of operators reported an impactful outage over the past three years, down from 78% in 2020 for five straight years of decline. Cloud insurer [Parametrix](https://www.parametrixinsurance.com/in-the-news/critical-cloud-outage-events-down-in-2025-but-outage-risk-remains-significant) similarly logged a 28% drop in critical cloud downtime hours in 2025. Yet 57% of operators said their last major outage cost over $100,000, and one in five reported a single bill above $1 million.

Outages still feel worse because millions of companies share the same cloud regions, CDNs, and security agents. [ControlPlane's Cloud Outage Tracker](https://controlplane.com/blog/post/cloud-outage-tracker) recorded 21 major cloud outages across AWS, Azure, Google Cloud, Oracle Cloud, and Cloudflare through November 2026 (median duration 5h 50m; configuration or deployment changes caused 27% of all 83 tracked incidents since 2020). In 2026 alone, drone strikes impaired two AWS Middle East regions for 268+ days, Oracle Cloud Ashburn had a 39-hour disruption, Azure West US 2 went down for 22 hours, and a Google Cloud London power fault disrupted Royal Mail, Revolut, HSBC, and Lloyds Bank.

| Incident             | Date     | Duration      | What broke                                | Published loss or reach                       |
| -------------------- | -------- | ------------- | ----------------------------------------- | --------------------------------------------- |
| Dyn DNS DDoS         | Oct 2016 | \~3 hours     | Mirai botnet flooded managed DNS          | Twitter, Netflix, Reddit, GitHub disrupted    |
| AWS S3 us-east-1     | Feb 2017 | 4h 17m        | Mistyped debug command removed servers    | Thousands of sites plus AWS status page       |
| Fastly CDN           | Jun 2021 | 49m to 95%    | Customer config hit dormant deploy bug    | 85% of Fastly network returned errors         |
| Meta backbone        | Oct 2021 | \~6 hours     | Maintenance command severed BGP routes    | Facebook, Instagram, WhatsApp offline         |
| Southwest Airlines   | Dec 2022 | 10 days       | Crew scheduling software overwhelmed      | $825M loss in SEC filing; 16,700 flights cut  |
| CrowdStrike Falcon   | Jul 2024 | Hours to days | Faulty config update crashed Windows      | 8.5M devices; $5.4B Fortune 500 est. loss     |
| AWS us-east-1 DNS    | Oct 2025 | \~15 hours    | Internal DNS error broke DynamoDB         | $500M–$650M US est.; ~30% of 7,000+ providers |
| Cloudflare Bot Mgmt  | Nov 2025 | 5h 46m        | Permissions change doubled feature file   | Global traffic-routing software crashed       |
| AWS Middle East      | Mar 2026 | 268+ days     | Drone strikes damaged UAE & Bahrain sites | Two regions impaired; some data unrecoverable |
| Oracle Cloud US East | Mar 2026 | 39h 16m       | Two back-to-back Ashburn incidents        | Longest completed 2026 cloud outage           |
| Azure West US 2      | May 2026 | 22h 06m       | Regional power and cooling failure        | Extended US West Coast service outage         |
| Google Cloud London  | Oct 2026 | \~6 hours     | Data-center power failure                 | Royal Mail, Revolut, HSBC, Lloyds disrupted   |

## Hack-caused outages on critical infrastructure, from US utilities to Iran

The line between a hack and an infrastructure outage has largely vanished. Across 2024 to 2026, state-linked groups and ransomware operators repeatedly disrupted healthcare billing, banking networks, municipal water systems, and power-grid equipment in both the United States and abroad. Most of these attacks did not cause nationwide blackouts, yet they forced utilities onto manual controls, wiped bank endpoints, or stalled regional services for days.

| Target & sector                       | Date     | Suspected actor              | What happened                                                                                            |
| ------------------------------------- | -------- | ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| Change Healthcare (US, health)        | Feb 2024 | ALPHV/BlackCat ransomware    | Stalled US pharmacy & hospital claims for weeks; $3.09B cost and $9B+ in provider loans                  |
| Bank Sepah & Nobitex (Iran, finance)  | Jun 2025 | Predatory Sparrow            | Wiper hit state-owned Bank Sepah online banking & ATMs; $90M+ burned at Nobitex exchange                 |
| Poland energy grid (Poland, power)    | Dec 2025 | Sandworm / Electrum (Russia) | DynoWiper hit 30+ wind/solar farms & a heat plant serving ~500k people; telemetry disrupted, no blackout |
| Iran state bank cards (Iran, finance) | Jun 2026 | Unattributed                 | Cyberattack disrupted card and payment services across major state banks                                 |
| Minnesota water utilities (US, water) | Jul 2026 | CyberAv3ngers (Iran-linked)  | Exploited exposed PLCs at 30+ municipal water systems, forcing manual controls                           |
| UK power generator (UK, power)        | Aug 2026 | Iran-linked hackers          | Shut down a small locally connected British power generator for four days                                |

Iran's own critical infrastructure has been under steady cyber pressure throughout 2025 and 2026. [The Observatory tracks 142 public critical-infrastructure cyber incidents targeting Iran](https://www.16sectors.org/countries/iran) through December 2026, concentrated heavily in banking and telecommunications. During the June 2025 conflict, [Predatory Sparrow deployed wiper malware against state-owned Bank Sepah](https://cyberlaw.ccdcoe.org/wiki/Predatory_Sparrow%E2%80%99s_operations_against_Iranian_financial_cyber_infrastructure_\(2025\)) and burned over $90 million in crypto holdings at Nobitex. In June 2026, another intrusion disrupted card and payment processing at major state banks, alongside cellular disruptions in Tehran and a breach of maritime satellite provider Fanava. Outside Iran, [CERT Polska documented](https://cert.pl/en/posts/2026/01/incident-report-energy-sector-2025/) how Russia-linked attackers struck both IT networks and physical substation relays at over 30 Polish renewable energy sites in December 2025.

## Could AI make a Stuxnet-style power-grid attack trivial?

Short answer: no — AI makes small, opportunistic utility hacks much easier, while a Stuxnet-class physical grid takedown remains far from trivial. In November 2026, industrial-security firm [Dragos tested frontier AI models](https://www.dragos.com/blog/frontier-ai-industrial-control-systems) across seven live operational-technology (OT) cyber ranges and device firmware assessments. With minimal context, the models mapped OT networks, wrote working industrial-protocol tools against live devices, and found previously unknown vulnerabilities — a real speedup in reconnaissance and exploit development.

Dragos's evaluators still had to steer the models, filter plausible false positives, and recover from accidental device crashes. More fundamentally, writing malware is not the binding bottleneck for taking down a national power grid. As a [July 2026 US power-grid risk analysis](https://www.matthewvandermerwe.com/grid/) notes, utilities restore software-only blackouts in hours to days unless attackers physically destroy hard-to-replace equipment like high-voltage transformers. Causing a prolonged, wide-area blackout requires simultaneous access and operational coordination across dozens to hundreds of segmented utilities, proprietary substation hardware, and physical-process engineering — capabilities AI chatbots do not hand to an amateur. The immediate AI risk is not a lone hacker building Stuxnet; it is cheaper, faster intrusion against smaller, internet-exposed water plants and local power generators.

How probable is an AI-enabled widespread power-grid blackout, and when could AI make one possible? Security researchers split the answer by scale. Localized, AI-assisted disruptions of individual substations, municipal utilities, or small local generators are already probable over the next one to two years because models already automate OT reconnaissance and exploit discovery against exposed controllers. A widespread, multi-day national blackout remains low probability in peacetime because top-tier states that can already coordinate multi-utility attacks face strong retaliation risks. Meanwhile, autonomous agents capable of running sustained, multi-utility OT campaigns without expert teams do not exist yet, making that a late-2020s risk unless utilities leave legacy controls online.

## The most devastating cyberattacks possible today — and next

If an attacker wants maximum economic or physical damage today, a Hollywood power-grid worm is not the only route — or even the costliest one. Insurers, intelligence agencies, and incident responders converge on four distinct attack classes that are either achievable now or crossing into reach over the next few years. What links them is concentration: hitting one shared software pipeline, clearing rail, or lifeline utility cascades faster than defenders can isolate it.

| Attack class                           | Status               | How it cascades                                                                                                 | Observed or modeled ceiling                                    |
| -------------------------------------- | -------------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Payment & clearing rail compromise     | Possible today       | Malicious update or wiper inside financial clearing software freezes cards, payroll, and interbank lending      | $3.5T 5-year global loss ($1.1T US) in Lloyd's scenario        |
| Poisoned security, OS, or cloud update | Possible today       | Hijacked vendor update ships a wiper or boot-loop instead of a bug, blocking remote recovery                    | 8.5M devices bricked in CrowdStrike's accidental test case     |
| Pre-positioned lifeline disruption     | State-capable today  | Simultaneous disruption of water, power, and telecoms disables hospital HVAC, cooling, and generation           | Nationwide cascading failure across hospitals and data centers |
| AI-driven zero-day mass exploitation   | Emerging (2026–2028) | Autonomous agents find and exploit flaws in VPNs, firewalls, hypervisors, and exposed PLCs before patches exist | Tens of thousands of organizations hit in hours                |

In pure dollar terms, financial settlement sits at the top. A systemic risk scenario published by [Lloyd's of London and the Cambridge Centre for Risk Studies](https://assets.lloyds.com/media/b4ca7c71-2ad8-4b2e-96fe-007a33264f19/Lloyd's%20Futureset%20-%20Major%20cyber%20attack%20DL%20takeaway%20-%20Final.pdf) estimated that a major cyberattack infiltrating global payment-clearing software would cause $3.5 trillion in five-year global economic losses, including $1.1 trillion in the United States. The second class is already proven by accident: CrowdStrike's July 2024 content update knocked out 8.5 million Windows machines in one morning. A hostile wiper pushed through an endpoint-security, cloud, or identity-provider update channel could hit the same scale with no automated way to push a fix.

For physical disruption, US intelligence and [NJCCIC threat assessments](https://www.cyber.nj.gov/threat-landscape/nation-state-threat-analysis-reports/china-linked-cyber-operations-targeting-us-critical-infrastructure) flag pre-positioned state intrusions like China-linked Volt Typhoon and Salt Typhoon inside US telecom, energy, water, and transit networks. Knocking out water pressure across major utilities cascades within 24 hours into hospital cooling, pharmaceutical production, water-cooled data centers, and thermal power plants. Finally, the fastest-emerging threat is AI-automated zero-day mass exploitation. As autonomous agents compress vulnerability discovery and exploit creation from weeks to hours, one unpatched flaw in widely deployed firewalls, VPNs, or industrial controllers can hit thousands of targets before defenders even receive an advisory.

Every dataset here has blind spots: expanded state breach-notice laws inflate ITRC counts, FBI IC3 relies on voluntary complaints, IBM excludes mega-breaches above roughly 100,000 records, and both private outages and wartime cyber operations are under-reported. Even with those caveats, the ten-year trade-off is clear: centralized cloud and security platforms made ordinary days far more reliable than in 2016, while turning single upstream configs and exposed industrial controllers into billion-dollar failure points.

## At a glance

Question

Have hacks and software or system outages grown more frequent and severe from 2016 through 2026, and how does AI change grid risk

Sources

ITRC (through Q3 2026), FBI IC3, Verizon DBIR 2026, IBM/Ponemon 2026, Comparitech, CVE.org, Uptime Institute 2026, Parametrix, ControlPlane, CERT Polska, NATO CCDCOE, The Observatory, Dragos, Lloyd's of London, NJCCIC

Result

Hacks rose in count (3x US breaches by 2025, 3,064 in Q1–Q3 2026) and losses (14x FBI IC3 dollars). Per-site data-center outages fell for five straight years, while shared cloud failures and critical-infrastructure cyberattacks grew more disruptive; AI speeds up OT recon and small utility hacks, not Stuxnet-scale grid destruction

Limits

Expanded state breach-notice laws, voluntary IC3 reporting, IBM's non-random sample, undisclosed private outages, and wartime attribution fog
