---
title: 'Project Quantum Leap: Cloudflare will be fully post-quantum in 2027'
link: https://blog.cloudflare.com/project-quantum-leap/
source: blog-cloudflare-com
published: 2026-12-03T12:13:29Z
updated: 2026-12-03T12:13:29Z
first_seen: 2026-12-14T05:33:32.626430465Z
authors:
- JP Aumasson
- Mari Galicer
- Sharon Goldberg
- John Graham-Cumming
labels:
- cryptography
- post-quantum
- post-quantum cryptography
- security
summary: Cloudflare spent almost a decade helping push the industry to post-quantum cryptography. Now that AI-accelerated research has made the move to post-quantum even more urgent we’ve moved our deadline to be fully post-quantum from 2029 to 2027.
content: extracted
html: 2026-12-03-project-quantum-leap-cloudflare-will-be-fully-post-quantum.html
remote_preview:
  url: https://blog.cloudflare.com/_emdash/api/media/file/01M8XW5ACYZGC7G61ZND6QJ3T2.01M8XW5AWP5A00KPWV22ZYWQX8.png
---

Ten years ago, and just two years after having dramatically improved security on the Internet by [rolling out Universal SSL](https://blog.cloudflare.com/introducing-universal-ssl/), Cloudflare decided that the future was post-quantum and that, given our scale, we had a responsibility to be part of leading the process of helping build a post-quantum Internet. Our first blog post on post-quantum encryption, [announcing open-source post-quantum code](https://blog.cloudflare.com/sidh-go/), dates to 2017. Seven years ago we wrote about [our experiments with Google on post-quantum TLS](https://blog.cloudflare.com/the-tls-post-quantum-experiment/). Four years ago, [we allowed our customers to enable post-quantum encrypted TLS](https://blog.cloudflare.com/experiment-with-pq/) on their domains and [upgraded Cloudflare Tunnel to support post-quantum encryption](https://blog.cloudflare.com/post-quantum-tunnel/). Three years ago we made [post-quantum encryption available to all customers](https://blog.cloudflare.com/post-quantum-cryptography-ga/), for free. You can read the full ten-year history of Cloudflare’s leadership, research and industry experimentation via [our many blog posts on the subject](https://blog.cloudflare.com/tag/post-quantum/).

We’ve also played a large role in standardizing post-quantum cryptography through [Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) which are vital to the coming full post-quantum transition. You can read more about [our work on them here](https://blog.cloudflare.com/bootstrap-mtc/) and our push to [build a post-quantum certificate authority](https://blog.cloudflare.com/pq-ca-with-mtcs).

Part of Cloudflare’s promise to our customers and to the Internet at large is that we believe our motto: helping build a better Internet. Our promise is to always be ahead of what’s coming next. That’s one reason we started our post-quantum efforts so long ago and why [73% of browser-generated connections](https://radar.cloudflare.com/post-quantum) to Cloudflare are post-quantum encrypted today.

Earlier this year we announced we planned to be fully post-quantum by 2029. We are accelerating that plan to complete the work next year, 2027.

When we started upgrading to post-quantum cryptography in 2016, the reason was quantum computers. AI-accelerated research has given us a second reason, and a reason to move faster. Our own analysis of the risk over recent months, and yesterday’s [joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) from the National Security Agency, the Cybersecurity and Infrastructure Security Agency, and the Office of the National Cyber Director, have led us to bring the date forward.

The joint statement says that new discoveries “impact the security of some cryptography currently in use.” Its current assessment is that recent advances “do not present an immediate and widespread threat to that cryptography.” It also says the government has further accelerated the move to post-quantum cryptography, and that industry and government need to “expeditiously upgrade our digital infrastructure.” For us, that means moving every system that depends on RSA or elliptic curve cryptography (together, sometimes called classical cryptography) to post-quantum cryptography, two years sooner than we’d planned. But we’re ready to do it.

In 2019, we began the migration of TLS to [post-quantum encryption](https://blog.cloudflare.com/towards-post-quantum-cryptography-in-tls/), upgrading the protocol that secures connections to websites. In 2022, we started collaborating on redesigning the WebPKI, the system of certificates browsers use to check a site’s identity, around [post-quantum certificates](https://blog.cloudflare.com/bootstrap-mtc/). Today, [73% of human connections](https://radar.cloudflare.com/post-quantum) to Cloudflare’s network use post-quantum encryption. But those connections still use classical certificates to prove who’s on the other end. We’ve also been working on fixing that.

Encryption protects *what* you send. Authentication proves *who* you’re talking to. We upgraded encryption first, and that was deliberate. Someone can record encrypted traffic today and store it until they find a way to break it, so traffic that has to stay private for years needs post-quantum encryption now. Authentication is different. Breaking it in the future doesn’t expose conversations that have already happened. So authentication could come second, as long as it was done before anyone could break it. AI-accelerated research changed that, and replacing all systems across the Internet could take years. So we’re hitting the gas on post-quantum authentication.

But we can’t do this alone.

Most cryptographic connections involve more than one party. That’s why we will be working with the broader ecosystem of standards bodies, third-party vendors, and open-source software to upgrade with us and help protect the Internet.

This is our new timeline:

|                 |                                                                                                                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Done by end of… | Milestone                                                                                                                                                                          |
| 2026            | All key system components (like our internal certificate authority) support post-quantum cryptography, unblocking the migration for the rest of the company.                       |
| Q1 2027         | Cloudflare is ready to issue post-quantum MTC certificates, to support the WebPKI and our future Certificate Authority.                                                            |
| Q2 2027         | Internal and customer-facing interfaces all support post-quantum JWT tokens and post-quantum encrypted and authenticated TLS and SSH.                                              |
| 2027            | All Cloudflare products and their internal infrastructure are fully post-quantum. Cloudflare will mandate that critical vendors use post-quantum cryptography to protect our data. |

## How you can use Cloudflare to make the post-quantum transition

If you use Cloudflare there are a lot of options that help get you post-quantum ready. We invested in post-quantum cryptography early, so your traffic can be protected today, even if you haven't started migrating yourself. Cloudflare acts as a protective layer in front of your traffic. Connections between your visitors and Cloudflare use post-quantum encryption now, before your own servers support it.

**Connections to sites that use Cloudflare**: We’ve deployed post-quantum encryption on the visitor-to-Cloudflare connection by default since 2022. You can also see how much traffic to your domain is post-quantum encrypted on the [Cloudflare dashboard](https://blog.cloudflare.com/post-quantum-visibility/).

**Connections between Cloudflare and origin servers**: The connection from Cloudflare to origins already supports [post-quantum encryption](https://blog.cloudflare.com/automatic-key-exchange-for-origins/) and [post-quantum authentication with private CA](https://blog.cloudflare.com/post-quantum-authentication-to-origins/). For origin servers that are not yet ready to move to post-quantum cryptography, you can instead put your origin server behind [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/), which tunnels your connection over post-quantum encryption today, and with post-quantum authentication soon.

**Enterprise networking:** [Cloudflare One](https://www.cloudflare.com/sase/), our SASE platform, supports [post-quantum key agreement](https://blog.cloudflare.com/post-quantum-sase/) on every on-ramp and off-ramp, including [IPsec](https://blog.cloudflare.com/post-quantum-ipsec/). We are in the process of adding support for post-quantum certificates in Cloudflare One.

**Infrastructure access**: For administrative access to servers using post-quantum encryption, you can use [Access](https://www.cloudflare.com/products/access/) for Infrastructure SSH. This product is also being upgraded to support post-quantum client certificates.

## How we’re accelerating

The migration for TLS certificates is well underway with a PKI redesign with [Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) (MTCs) — we ran and concluded a successful [pilot with Chrome](https://blog.cloudflare.com/pq-ca-with-mtcs/) earlier this year.

The next step is to have MTCs available to the whole Internet. To meet this goal, Cloudflare is accelerating our MTC project, and shifting our internal deadlines to be ready as early as possible, both from a technical and compliance standpoint. We plan to [issue our first MTCs](https://blog.cloudflare.com/pq-ca-with-mtcs/) in early 2027, which, [as all](https://blog.cloudflare.com/post-quantum-crypto-should-be-free/) \
[post-quantum](https://blog.cloudflare.com/post-quantum-crypto-should-be-free/)\
[upgrades](https://blog.cloudflare.com/post-quantum-crypto-should-be-free/), will be free. Traffic for hostnames proxied through Cloudflare will be protected with post-quantum certificates.

Upgrading all our systems to post-quantum cryptography is an effort of massive size and scope. To ensure that our work is deep and thorough, we’re proceeding in an orderly fashion but with great urgency. As we’ve done in the [past](https://blog.cloudflare.com/code-orange-fail-small-complete/) (e.g. when Cloudflare has had an outage) every team in the company will be part of the effort to ensure that all our systems are upgraded to post-quantum cryptography.

## Cloudflare is here for you

Our commitment to post-quantum security remains the same as it has been since we began this journey in 2016: your traffic behind Cloudflare will be protected from evolving threats. Because we believe that everyone deserves to be protected with the safest cryptography, our implementation of post-quantum cryptography has always been provided at [no additional cost](https://blog.cloudflare.com/post-quantum-crypto-should-be-free). Post-quantum encryption is already widely deployed throughout our network, we’re actively deploying post-quantum authentication (certificates and tokens) across our platform, and we will launch our post-quantum certificate authority early next year.
