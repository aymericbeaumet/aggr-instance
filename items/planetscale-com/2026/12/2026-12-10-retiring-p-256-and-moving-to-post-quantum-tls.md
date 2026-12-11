---
title: Retiring P-256 and moving to post-quantum TLS
link: https://planetscale.com/blog/retiring-p-256-post-quantum-tls
source: planetscale-com
published: 2026-12-10T00:00:00Z
updated: 2026-12-10T00:00:00Z
first_seen: 2026-12-11T01:55:14.121272709Z
authors:
- Travis Cole
- Nick Van Wiggeren
labels:
- engineering
summary: 'How PlanetScale is responding to the NSA''s post-quantum advisory: retiring P-256 first, then adopting post-quantum key exchange and certificates.'
content: extracted
html: 2026-12-10-retiring-p-256-and-moving-to-post-quantum-tls.html
remote_preview:
  url: https://planetscale.com/assets/retiring-p-256-post-quantum-tls-social-B09cLx92.png
---

On December 2, 2026, the NSA published [*Immediate Actions to Push Toward Post-Quantum* (PP-26-4956)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF), urging organizations to accelerate the transition to stronger classical and post-quantum cryptography. The advisory sets no precise deadlines and gives no specific threat level. It specifically flags elliptic curves other than P-384 and P-521, which includes P-256 and X25519. It asks for TLS 1.3 with post-quantum key exchange where available, allows hybrid key exchange, and sets RSA-3072 as the minimum, with a footnote that allows RSA-2048 roots for legacy support.

Storing and retrieving your data both reliably and safely is our utmost priority. This is how PlanetScale is responding, including measures we have already had in place and the improvements we are driving towards in the coming weeks and months.

If you just want to know what to do as a customer, [jump to the end](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#what-customers-need-to-do).

## [Our view of the threat](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#our-view-of-the-threat)

There are actually two distinct threats here:

- **A classical break of P-256.** We treat P-256 as at risk of a classical, non-quantum break. Cryptographers call an algorithm "broken" when it is weaker than expected, not only when it exposes operational systems ([Schneier](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)). We are moving away from P-256, and from X25519 used on its own, as a precaution. When used for key exchange, recorded traffic could be decrypted after a break. When used for certificates, an attacker could impersonate a server, while past traffic remains secure, even if recorded.

- **A future quantum computer.** The risk here is "record now, decrypt later": storing encrypted traffic today to decrypt it when a quantum computer with sufficient compute exists. Hybrid post-quantum key exchange (`X25519MLKEM768`) protects against this. A quantum attack on a certificate enables impersonation only after such a computer exists, so post-quantum certificates are less urgent.

## [What is in place](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#what-is-in-place)

Our public database endpoints have offered hybrid post-quantum key exchange (`X25519MLKEM768`) to supporting clients since September of 2026. More info is available in our [security documentation](https://planetscale.com/docs/security). Clients whose TLS stack offers the hybrid by default, such as Go 1.24+, negotiate `X25519MLKEM768` automatically. Some MySQL client libraries do not, which we cover below.

## [Retiring P-256](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#retiring-p-256)

Our first priority is fully retiring P-256 from all systems. This process is already underway. We will work towards eliminating all P-256 public endpoints first, then from there on all internal systems, prioritizing key exchange before certificates. Where a client supports it, we prefer P-384.

Moving MySQL clients from P-256 to P-384 needs no change on the customer's side. Removing P-256 entirely will affect clients that support only P-256, and we will not break P-256-only clients. Instead, we will measure where it is still in use amongst customer databases, notify affected parties, and work with them on upgrades before fully removing P-256.

### [MySQL key exchange](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#mysql-key-exchange)

MySQL client libraries differ. `libmysqlclient` 8.0.34 through 9.1, including 8.4 LTS and the latest 8.0, offers only P-256, P-384 and P-521, and gets P-256 key exchange on our MySQL endpoints today. This includes the `mysql` CLI and `mysqldump` from those versions and drivers built with these, such as Ubuntu's Python `mysqlclient` and Ruby `mysql2` packages. We plan to move these clients to P-384 by default, with no change by the customer.

To get post-quantum key exchange today, use a 26.7 or later client built with OpenSSL 3.5 or later. Oracle plans the same support for 8.4 LTS in 8.4.14, in January 2027 ([Oracle](https://blogs.oracle.com/mysql/mysql-and-post-quantum-cryptography-what-dbas-should-do-now)). Clients that support only P-256 keep working until we deprecate P-256.

### [Postgres key exchange](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#postgres-key-exchange)

`libpq` uses OpenSSL's defaults. On OpenSSL 3.5 or later, it uses hybrid post-quantum key exchange (`X25519MLKEM768`). On older versions it is X25519. Drivers that use the system's OpenSSL behave in this way also.

Our Postgres endpoints also accept `SecP384r1MLKEM1024` and choose P-256 only for a client that offers neither a hybrid nor X25519, only NIST curves. We plan to move those clients to P-384, as with MySQL, with no change by the customer.

### [Database endpoint certificates](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#database-endpoint-certificates)

Our database endpoints already offer hybrid post-quantum key exchange to clients that support it. That protects the data in transit. Their certificates, which prove the server's identity, use P-256 keys today. We are moving them to P-384 keys until post-quantum certificates are available.

### [Website certificates](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#website-certificates)

Our website offers hybrid post-quantum key exchange to browsers that support it. Its certificates, which prove the site's identity, use P-256 keys today. We will move them to post-quantum certificates as they become available in 2027.

### [Internal systems](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#internal-systems)

This same work is under way inside our network.

## [Post-quantum](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#post-quantum)

We're adopting post-quantum options where possible today without breaking customer functionality. However, there are a few places where we have ecosystem and customer dependencies:

- **Certificates.** No public certificate authority issues post-quantum certificates yet. New certificate formats, with the most likely being Merkle Tree Certificates, are expected in early 2027, with no firm date. We will adopt them when available.

- **MySQL clients.** `libmysqlclient` users get hybrid post-quantum key exchange only by upgrading or switching drivers. This will require customer coordination.

- **Older runtimes.** Clients on OpenSSL older than 3.5 or Go older than 1.24 do not get the hybrid. Again, this requires customer coordination.

## [RSA-2048](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#rsa-2048)

Our view differs from the advisory, which sets RSA-3072 as the minimum. We see no credible evidence that RSA-2048 is broken.

## [What customers need to do](https://planetscale.com/blog/retiring-p-256-post-quantum-tls#what-customers-need-to-do)

- **Supported drivers and runtimes:** Nothing.
- **MySQL client library (`libmysqlclient`) users:** Nothing for the P-384 step. For hybrid post-quantum key exchange, upgrade to MySQL 26.7+, 8.4.14+, or 9.7.5+ ([when available](https://blogs.oracle.com/mysql/mysql-and-post-quantum-cryptography-what-dbas-should-do-now)), with OpenSSL 3.5+, or switch to a driver that supports the hybrid.
- **Older runtimes:** Upgrade to OpenSSL 3.5+ or Go 1.24+ to get hybrid post-quantum key exchange. For `libmysqlclient` 8.0.34 through 9.1, upgrading OpenSSL is not enough; see the MySQL item above.
- **TLS 1.3:** We will measure TLS 1.2 usage first, then raise the minimum to TLS 1.3 when it is safe to do so with no customer impact.
- **Pinned keys:** Do not pin keys or CAs. Use your system's root certificate store. We re-key certificates during renewal and cannot provide advance notice of key or CA changes.

We will share updates as this work progresses.
