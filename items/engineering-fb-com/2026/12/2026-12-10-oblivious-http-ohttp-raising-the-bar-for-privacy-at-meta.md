---
title: 'Oblivious HTTP (OHTTP): Raising the Bar for Privacy at Meta'
link: https://engineering.fb.com/2026/12/10/security/oblivious-http-ohttp-raising-the-bar-for-privacy-at-meta/
source: engineering-fb-com
published: 2026-12-10T18:00:32Z
updated: 2026-12-10T18:00:32Z
first_seen: 2026-12-11T01:55:14.121272709Z
labels:
- security & privacy
summary: 'As part of our ongoing commitment to enhancing privacy across our products and services, we use Oblivious HTTP (OHTTP) for select features in WhatsApp and Messenger. OHTTP is used to separate a user’s identity from the requests they make on WhatsApp and Messenger to help ensure that no single party — including Meta and third [...] Read More... The post Oblivious HTTP (OHTTP): Raising the Bar for Privacy at Meta appeared first on Engineering at Meta.'
content: extracted
html: 2026-12-10-oblivious-http-ohttp-raising-the-bar-for-privacy-at-meta.html
remote_preview:
  url: https://engineering.fb.com/wp-content/uploads/2026/12/OHTTP-at-Meta.png
---

- As part of our ongoing commitment to enhancing privacy across our products and services, we use Oblivious HTTP (OHTTP) for select features in WhatsApp and Messenger.
- OHTTP is used to separate a user’s identity from the requests they make on WhatsApp and Messenger to help ensure that no single party — including Meta and third parties — can link their identity to their request.
- We’re sharing insights into our OHTTP implementation, how it works, and efforts we’re taking going forward.

Meta is committed to continually strengthening user privacy across our products and services. Privacy enhancing technologies (PETs) like the [Anonymous Credential Service (ACS)](https://engineering.fb.com/2022/03/30/security/de-identified-authentication-at-scale/) already provide robust protections for user data. While privacy has always been fundamental, we continually explore ways to further enhance these protections as privacy expectations and product innovation evolve — especially in scenarios where user *unlinkability* and *non-targetability* are desired.

[Oblivious HTTP (OHTTP)](https://datatracker.ietf.org/doc/rfc9458/) represents a significant advancement in this direction. OHTTP adds another layer of privacy protection, reducing the ability of any single party — including Meta or third-party intermediaries — to directly link a user’s identity to the contents of their requests.

## The Privacy Challenge

At Meta, we aim to protect user privacy by, among other things, minimizing the exposure of IP addresses to Meta’s infrastructure. IP addresses can be used to re-identify users even when other direct identifiers are removed. We also aim to protect user privacy by preventing the third-party relay from seeing request contents and metadata. Some request contents, including headers and connection identifiers, can enable user profiling and re-identification.

Furthermore, we’re raising the bar for user privacy with features such as Meta’s [Private Processing](https://engineering.fb.com/2025/04/29/security/whatsapp-private-processing-ai-tools/) by treating non-targetability as a core design requirement. Non-targetability means an attacker should not be able to target a particular user for compromise without attempting to compromise the entire Private Processing system. This means that Meta and WhatsApp do not know which user initiated the request while it is being routed. This prevents them from directing a particular user’s request to specific hardware. This process uses anonymous credentials for authentication such that no identifiable information is included in the requests during the establishment of a session. It also requires preventing Meta from giving individual users distinct configuration data, cryptographic keys, or endpoints that could link their identity to their requests.

## How OHTTP Works

OHTTP follows the now-published IETF standard ([RFC 9458](https://datatracker.ietf.org/doc/rfc9458/)) to provide per-message privacy protections, and the high-level flow is as follows:

1. **Request Encryption:** Users build an HTTP message with their request and encode it in [binary format](https://www.rfc-editor.org/rfc/rfc9292). They then encrypt it to Meta’s server using hybrid public key encryption ([HPKE](https://www.rfc-editor.org/rfc/rfc9180.html)).
2. **Third-Party Relay Routing:** The encrypted request is sent through a third-party OHTTP relay. The relay sees the source IP address and the headers of the outer HTTP message that do not contain any direct user identifiers. It can also observe other metadata such as the sizes and timing of encrypted requests and responses, but it cannot read the contents of the encrypted request.
3. **Request Decryption:** Meta’s server receives the request from the relay and cannot see the user’s source IP address; the request appears to come from the relay instead. It decrypts the request before processing it and follows a similar procedure to encrypt the response back to the user.

![](https://engineering.fb.com/wp-content/uploads/2026/12/OHTTP-at-Meta-image1-e1796837384569.jpg)

Routing requests through a third-party OHTTP relay hides the user’s IP address from Meta’s infrastructure. The protocol is built on modern cryptographic standards, as defined by the IETF, and supports advanced features like streaming responses, which allow for efficient delivery of large, real-time data without sacrificing privacy. Note that here users first obtain anonymous credentials from [ACS](https://engineering.fb.com/2022/03/30/security/de-identified-authentication-at-scale/) through an authenticated connection. They then use these credentials to authenticate subsequent OHTTP requests without revealing their identity.

## Scalability and Implementation Challenges

Scaling OHTTP to billions of users brings unique challenges, but our implementation introduces several innovations to address them:

- For performance, we optimize how requests are routed from the third-party relay to our servers. We also use Chunked OHTTP — an extension of the OHTTP protocol that supports chunked message encoding and streaming of responses. This allows us to break down large HTTP messages into smaller chunks that can be processed and transmitted incrementally, improving latency and resource utilization for content-heavy AI interactions such as the [Private Processing features](https://engineering.fb.com/2025/04/29/security/whatsapp-private-processing-ai-tools/) mentioned above.
- On the security front, we use a single public endpoint to help limit the relay’s ability to infer which products or features users are accessing, and ensure that request headers expose no information beyond what is needed to route the request.
- To support non-targetability, users fetch configurations and cryptographic keys directly from a single endpoint hosted by a third-party provider. This approach is intended to prevent Meta from distributing user-specific configurations and keys. Meta includes a signature so users can verify that the material came from Meta and has not been altered.

## Use Cases: Private Processing Deep Dive

OHTTP already powers a range of privacy-sensitive features across Meta’s products. Below, we take a closer look at how Private Processing uses OHTTP alongside ACS to support *non-targetability*.

1. Users first fetch the OHTTP and ACS key configurations from the third-party provider. To verify that the key configuration was distributed by Meta, users verify the included signature that was generated using a Meta-owned key.
2. Users then authenticate themselves through an authenticated connection and obtain anonymous credentials from ACS. These anonymous credentials can be presented later for authentication without revealing the actual user identity. They can only be used a limited number of times before they expire and need to be refetched.
3. Subsequent requests using the feature (e.g., for summarizing a user’s unread WhatsApp messages) are proxied through the third-party OHTTP relay to Meta’s OHTTP gateway. To break down the steps in detail:
   - The user creates an InnerHTTP request and includes the ACS credential as part of the headers.
   - This InnerHTTP request is encrypted using HPKE and wrapped in the OuterHTTP request that’s then sent to the third-party OHTTP relay.
   - The third-party OHTTP relay forwards this request over a point-to-point connection to Meta’s OHTTP gateway. This consequently hides the original source IP address of the user from Meta.
   - Meta’s OHTTP gateway decrypts the HPKE-encrypted request within Meta-operated infrastructure and validates the ACS credential before forwarding the request to the Private Processing feature handler.
4. Responses received from the feature handler are encrypted back to the user and proxied through the third-party OHTTP relay in a similar way. Note that we use Chunked OHTTP for incremental delivery, which improves the overall user experience.

![](https://engineering.fb.com/wp-content/uploads/2026/12/OHTTP-at-Meta-image2-e1796837295727.jpg)

In addition to Private Processing on WhatsApp, OHTTP is used in a number of privacy-sensitive features across WhatsApp and Messenger. Most recently, it’s used in Messenger’s [Advanced Browsing Protection](https://engineering.fb.com/2026/03/09/security/how-advanced-browsing-protection-works-in-messenger/), helping warn users about potentially malicious links while protecting the privacy of those checks. These efforts reflect Meta’s ongoing commitment to privacy innovation, as seen in related work on the ACS and in industry-wide discussions on privacy-preserving technologies.

The use of OHTTP as a privacy building block extends across the industry — Google employs OHTTP relays in Chrome’s [k-anonymity server](https://developer.chrome.com/blog/oblivious-http-for-k-anon-server-with-fastly), [Safe Browsing](https://developers.google.com/safe-browsing/ohttp/reference), and its [Private AI Compute](https://services.google.com/fh/files/misc/private_ai_compute_technical_brief.pdf) framework. Apple leverages OHTTP in [Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/) to shield device identity from its server-side infrastructure. These examples illustrate OHTTP’s use across the industry as a practical mechanism for separating direct identifiers from request content.

## Meta’s Future Plans for OHTTP

As we continue developing new products with a privacy-first approach at Meta, we expect to support additional features over time. To better position ourselves for this growth, we are undertaking a few major efforts to further improve the OHTTP infrastructure:

- As part of [Meta’s broader post-quantum migration](https://engineering.fb.com/2026/04/16/security/post-quantum-cryptography-migration-at-meta-framework-lessons-and-takeaways/), we’re preparing to support hybrid post-quantum HPKE in OHTTP, to help protect encrypted requests against future quantum attacks.
- We’re enabling OHTTP as a native option supported by our end-to-end infrastructure on clients and gateways, allowing smooth onboarding of new use cases with simple opt-in APIs for enhanced privacy.
- Adding network hops to increase privacy can affect latency and reliability. We worked with providers to reduce end-to-end round-trip time (RTT) by leveraging GeoFeed and internet peering. We are investing in broader use of a multi-provider architecture across apps.

## Acknowledgments

*There are so many people within and outside Meta who have made this deployment possible. We would like to thank everyone who has participated in and is contributing to this project, including Oded Argon, Hani Damlaj, Amar Khan, Fredrik Korsback, Jacob Steinebronn, and Sandarsh Srivastava.*
