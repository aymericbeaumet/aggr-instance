---
title: How to get P-384 certificates from Let's Encrypt
link: https://sslboard.com/blog/p384-certificates-lets-encrypt.md/
source: hnrss-org
published: 2026-12-11T15:14:40Z
updated: 2026-12-11T15:14:40Z
first_seen: 2026-12-15T16:59:40.556443350Z
authors:
- weddpros
content: extracted
html: 2026-12-11-how-to-get-p-384-certificates-from-let-s-encrypt.html
remote_preview:
  url: https://sslboard.com/images/blog/p384-acme/hero-overview.jpg
---

**TL;DR:** Let’s Encrypt already issues ECDSA P-384 certificates. Your ACME client just has to ask for one, and in most clients that is a single setting. Certbot, acme.sh, lego and instant-acme switched their default to P-384 in the first ten days of December 2026, so an upgrade may be enough. Caddy, Traefik, nginx’s own ACME module, uacme, Node’s acme-client and cert-manager still need the setting. Go’s autocert, rustls-acme and the Let’s Encrypt commands in Quarkus and WildFly can’t do it at all.

Two announcements on the same day set this off. On December 3, 2026, Google said Chrome will stop trusting certificate authority keys on ECDSA P-256 from March 15, 2027, and added that it “strongly encourage\[s\] website operators to migrate their own server’s keys away from ECDSA P-256”. The same day, Let’s Encrypt asked every ACME client that requests ECDSA certificates to “default to requesting 384 bit certificates”.

The first part is a hard deadline for CA keys. The second is about your key, and it has no date attached. You can still do it this week, because it costs one line of configuration and a renewal.

## What changes and what doesn’t

Let’s Encrypt’s ECDSA intermediates and roots are already P-384. Since its new hierarchy went live, an ECDSA certificate comes from YE1 or YE2, which chain to Root YE, then ISRG Root X2, then the RSA root ISRG Root X1. No CA key on that path is P-256, so a Let’s Encrypt certificate is not affected by Chrome’s March 15 rule, whatever key you asked for.

![The Let's Encrypt chain for an ECDSA certificate. ISRG Root X1 is RSA 4096; ISRG Root X2, Root YE and the YE1 or YE2 intermediate are ECDSA P-384. Chrome's March 15 rule checks these CA keys and none is P-256. The only key left to choose is your own certificate's, P-256 or P-384, and Google asks you to move it off P-256.](https://sslboard.com/images/blog/p384-acme/lets-encrypt-p384-chain.svg)

The key that is still P-256 on most servers is the one at the bottom: the certificate key your ACME client generated. Let’s Encrypt signs whatever the client sends in its certificate request, and it accepts RSA 2048, 3072 and 4096 and ECDSA P-256 and P-384. It refuses everything else, including P-521 and Ed25519, even though some clients offer them.

So “getting a P-384 certificate” really means telling your client to generate a P-384 key. P-384 is the curve in the NSA’s CNSA 1.0 suite, which is what Google points to for CAs. Every mainstream TLS library has supported it for years.

If you use another ACME CA, check its chain as well. At some CAs the key type you request decides which intermediate signs the certificate, and not every CA has moved its ECDSA intermediates off P-256.

## Every client at a glance

| Client                                                                                 | Setting for P-384                                                   | Default in December 2026       |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------ |
| [Certbot](https://sslboard.com/blog/certbot-p384-certificate.md/)                     | `--key-type ecdsa --elliptic-curve secp384r1`, or both in `cli.ini` | P-384 from 5.11.0              |
| [Caddy](https://sslboard.com/blog/caddy-p384-key-type.md/)                            | `key_type p384`                                                     | P-256                          |
| [Traefik](https://sslboard.com/blog/traefik-p384-keytype-ec384.md/)                   | `keyType: EC384`                                                    | RSA 4096                       |
| [acme.sh](https://sslboard.com/blog/nginx-p384-certificate-acme.md/)                  | `--keylength ec-384`                                                | P-384 from 3.1.8               |
| [nginx ACME module](https://sslboard.com/blog/nginx-p384-certificate-acme.md/)        | `key=ecdsa:384`                                                     | P-256                          |
| [uacme](https://github.com/ndilieto/uacme)                                            | `-t EC -b 384`                                                      | RSA 3072                       |
| [lego](https://sslboard.com/blog/go-p384-certificates-certmagic-lego.md/)             | `--key-type ec384`, `certcrypto.EC384`                              | P-384 from v5.9.0 (CLI)        |
| [CertMagic](https://sslboard.com/blog/go-p384-certificates-certmagic-lego.md/)        | `KeyType: certmagic.P384`                                           | P-256                          |
| [Go autocert](https://sslboard.com/blog/go-p384-certificates-certmagic-lego.md/)      | Not possible                                                        | P-256, fixed                   |
| [Node acme-client](https://sslboard.com/blog/nodejs-p384-certificate-acme-client.md/) | `"P-384"`                                                           | RSA 2048                       |
| [instant-acme](https://sslboard.com/blog/rust-p384-certificate-instant-acme.md/)      | `finalize()`, or your own CSR                                       | P-384 from 0.8.6               |
| [certon](https://sslboard.com/blog/rust-p384-certificate-instant-acme.md/)            | `key_type(KeyType::EcdsaP384)`                                      | P-256                          |
| [rustls-acme](https://sslboard.com/blog/rust-p384-certificate-instant-acme.md/)       | Not possible                                                        | P-256, fixed                   |
| [acme4j](https://sslboard.com/blog/java-p384-certificate-acme4j.md/)                  | `KeyPairUtils."secp384r1"`                                          | None, your code passes the key |
| [Quarkus](https://sslboard.com/blog/java-p384-certificate-acme4j.md/)                 | Not possible                                                        | RSA 2048, fixed                |
| [WildFly](https://sslboard.com/blog/java-p384-certificate-acme4j.md/)                 | Not possible                                                        | RSA 2048                       |
| [cert-manager](https://sslboard.com/blog/cert-manager-p384-ecdsa.md/)                 | `privateKey: {algorithm: ECDSA, size: 384}`                         | RSA 2048                       |

Each link goes to a short post with the exact configuration and the traps for that client. If your stack is not listed, look for a setting called key type, key algorithm, curve or key length. It is nearly always there.

## A new setting is not a new key

Most clients only read the key setting when they order a certificate. Change it today and your server keeps the old P-256 key until the next renewal, which for a 90-day certificate can be two months away. Three settings also keep the old key across renewals on purpose: Certbot’s `reuse_key`, Caddy’s `reuse_private_keys` and cert-manager’s `rotationPolicy: Never`. uacme does the same by default: it keeps `private/<name>/key.pem` until you delete it or renew once with `-k`, which needs uacme 1.8.0 or later.

![A flow from setting P-384 in the ACME client, to the next issuance, to a check on key reuse. With key reuse on, the old P-256 key is kept. With it off, a new P-384 key and certificate are issued, which then have to be loaded on every endpoint.](https://sslboard.com/images/blog/p384-acme/key-changes-at-renewal.svg)

So the job has three steps. Change the setting, force one renewal so you don’t wait for the next one, and make sure every server that answers for the name loaded the new certificate. One forced renewal per name is well inside Let’s Encrypt’s limit of five certificates per identical set of names every seven days.

## Things that catch people

- **Two certificates per name.** Plenty of servers run an RSA certificate next to an ECDSA one. Moving the ECDSA one to P-384 leaves the RSA one alone, which is fine. Just don’t count the job as done after looking at one of them.
- **More than one server per name.** Behind a load balancer, a CDN or a dual-stack DNS record, each address can serve a different certificate. A config change on one box does not reach the others.
- **Small embedded clients.** Some TLS libraries for small devices can be built without P-384. If you serve devices like that, keep an RSA certificate alongside the ECDSA one.
- **Keys your CA refuses.** acme.sh, nginx’s module, acme-client and cert-manager accept P-521, and Caddy and cert-manager offer Ed25519. Let’s Encrypt refuses both, so the order fails.

## Check what every endpoint serves

The setting lives in a config file. Visitors get whatever certificate each server actually sends, and that is where a rollout goes wrong: a forgotten staging host, the IPv6 address on a second load balancer, the RSA certificate nobody touched.

[Run a free SSLBoard scan](https://sslboard.com/scan/) once the renewals are through. It finds every hostname under your domain in Certificate Transparency logs, connects to each one on every IPv4 and IPv6 address with both ECDSA and RSA, and reports the key each endpoint served and every CA key in its chain. Anything still on P-256 shows up by name, and the [Chrome P-256 check](https://sslboard.com/chrome-p256-check/) covers the CA side of the March 15 deadline.

## Sources

- Chrome Security Team, [Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/), December 3, 2026
- Let’s Encrypt, [Cryptographic Algorithm Plans and Recommendations](https://letsencrypt.org/2026/12/03/crypto-algorithms/), December 3, 2026
- Let’s Encrypt, [Chains of Trust](https://letsencrypt.org/certificates/), updated November 11, 2026
- Let’s Encrypt, [Integration Guide](https://letsencrypt.org/docs/integration-guide/), accepted key types
- Let’s Encrypt, [Rate Limits](https://letsencrypt.org/docs/rate-limits/)
