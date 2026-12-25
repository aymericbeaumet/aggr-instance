---
title: A full 0-click AirDrop chain from a TLS bug
link: https://calif.io/research/airdrop
source: hnrss-org
published: 2026-12-24T21:42:31Z
updated: 2026-12-24T21:42:31Z
first_seen: 2026-12-25T02:59:20.569368609Z
authors:
- tech234a
content: extracted
html: 2026-12-24-a-full-0-click-airdrop-chain-from-a-tls-bug.html
remote_preview:
  url: https://calif.io/og/airdrop.jpg
---

A full 0-click AirDrop chain from a TLS bug, plus a second attack using stolen device credentials.

![AirDrop Me If You Can poster showing a pilot in glasses holding a phone in an airport terminal, with a plane taking off and a traveler in the background](https://calif.io/poster.41db8641.jpeg)

A few days ago, Apple fixed [CVE-2026-114015](https://support.apple.com/en-us/150281) which allows an attacker to man-in-the-middle TLS connections and intercept network traffic. Kudos to the researchers at Substrate, OpenAI, Anthropic, and Katherine Joan Leaver. For this bug, most people are thinking about how it can be used to read plaintext data. At Calif, we tend to think differently. We researched other attack paths and concluded that *it can also be abused for 0-click attacks via AirDrop, even if the security setting is set to “Contacts Only”*. Since we are a bunch of overachievers and have bugs to spare, we also developed it into a full 0-click chain for iOS 27.3. You can watch the Calif-style video demo below.

[YouTube video](https://www.youtube.com/watch?v=m-ISd0yRGlQ)

Here is a brief description of the video. You see our test phone, an iPhone 18 Pro on iOS 27.3 with AirDrop set to Contacts Only. A laptop sends it a Christmas card. The laptop does not have any key that belongs to the owner of the phone. Nobody touches the phone after the settings screen. The card is a PDF, and as you can imagine, it is not a harmless one.

![The five-stage exploit chain from AirDrop impersonation to kernel code execution](https://calif.io/demo-chain-overview.b591cd86.png)

What the recording shows is a complete 0-click chain, five links long:

1. The TLS bug lets the laptop pass as the phone's owner.
2. Because of that, AirDrop accepts the PDF and opens it.
3. The PDF exploits the viewer that opened it.
4. A second stage gets out of the sandbox of the viewer.
5. A kernel exploit then takes over the phone.

The snow that starts falling over the home screen is drawn by our code. The last three links are our own exploits for iOS 27.3 and we won't describe them here. They are in the video because a PDF that merely opens looks like a nuisance, and it isn't one. Any exploit that needs its victim to open a document gets that for free from the first two links, thus turning a 1-click attack into a 0-click attack.

In this blog, we will share our investigation into the attack and explain how the chain works. We will release technical details of the other bugs in the future.

Oh yeah, we also provide indicators of compromise (IoCs) for this attack for unified logs and sysdiagnose. See the [detection section](https://calif.io/research/airdrop#finding-out-whether-it-happened-to-you-indicators-of-compromise) for details. Costin and Mateusz: you are welcome.

## Technical bug details

We diffed the iPhone 18 Pro firmware of 27.3 (24C69) against 27.3.1 (24C101) with ipsw. Most of that was waiting for the two downloads. Only a few dozen libraries in the shared cache changed, most of them WebKit and its relatives. One of the others is libboringssl:

```
libboringssl.dylib   583.62.1 -> 583.62.2
```

libboringssl.dylib is [BoringSSL](https://boringssl.googlesource.com/boringssl/) plus a thick layer of Apple’s glue code that connects Google's BoringSSL library to Network.framework on one side and to Security.framework on the other. Apple publishes [Security](https://github.com/apple-oss-distributions/Security) and the old [coreTLS](https://github.com/apple-oss-distributions/coreTLS).

Only one function in the glue code changed: `boringssl_helper_copy_certificates_from_CRYPTO_BUFFERs`. Figure 1 shows the pseudo-code for the diff (the reconstruction is ours and the variable names are guesses).

A `CRYPTO_BUFFER` is how BoringSSL holds a certificate when it doesn't want to parse it, a reference-counted blob of bytes. This function walks the list of blobs the peer sent and turns each one into a `SecCertificateRef`. That is the type that the rest of the system works with.

```
 for (size_t i = 0; i < sk_CRYPTO_BUFFER_num(buffers); i++) {
     CRYPTO_BUFFER *buffer = sk_CRYPTO_BUFFER_value(buffers, i);
     SecCertificateRef cert = SecCertificateCreateWithBytes(kCFAllocatorDefault,
         CRYPTO_BUFFER_data(buffer), CRYPTO_BUFFER_len(buffer));
     if (cert == NULL) {
+        if (i == 0) {
+            os_log_error(log, "Failed to extract certificate #%zu", (size_t)0);
+            CFRelease(certificates);
+            return NULL;
+        }
         os_log_error(log, "Failed to extract certificate #%zu", i);
         continue;
     }
     CFArrayAppendValue(certificates, cert);
     CFRelease(cert);
 }
```

*Figure 1: Pseudo-code of the patch*

In the diagram, X is the malformed certificate, V is the valid certificate that follows it, and I is an intermediate certificate.

![The vulnerable certificate conversion drops the malformed leaf, while the patched version aborts](https://calif.io/bssl-loop.e11697c4.png)

The leaf is the peer's own certificate, and it is certificate number 0. In the old code, if certificate number 0 disappears from the list, certificate number 1 moves into its place. Everybody downstream then calls that one the leaf. The patch makes a parse failure fatal at position 0 and leaves the other positions alone.

## Who reads the first certificate

By the time the leaf is dropped, BoringSSL has already used it. Apple runs BoringSSL in what upstream calls buffers mode (`TLS_with_buffers_method`), in which the library does no X.509 validation at all and leaves it to whoever installed the verify callback. But a handshake can't run without the peer's public key, because the peer signs the handshake and that signature has to be checked against something. So even in buffer mode BoringSSL opens the first certificate a little, with this function:

*upstream BoringSSL, [ssl/ssl\_cert.cc](https://boringssl.googlesource.com/boringssl/+/44fd7610cb31e1be32736ed9028073f446cc6976/ssl/ssl_cert.cc)*

```
static bool ssl_cert_skip_to_spki(const CBS *in, CBS *out_tbs_cert) {
  CBS buf = *in;

  CBS toplevel;
  if (!CBS_get_asn1(&buf, &toplevel, CBS_ASN1_SEQUENCE) ||
      CBS_len(&buf) != 0 ||
      !CBS_get_asn1(&toplevel, out_tbs_cert, CBS_ASN1_SEQUENCE) ||
      // version
      !CBS_get_optional_asn1(
          out_tbs_cert, nullptr, nullptr,
          CBS_ASN1_CONSTRUCTED | CBS_ASN1_CONTEXT_SPECIFIC | 0) ||
      // serialNumber
      !CBS_get_asn1(out_tbs_cert, nullptr, CBS_ASN1_INTEGER) ||
      // signature algorithm
      !CBS_get_asn1(out_tbs_cert, nullptr, CBS_ASN1_SEQUENCE) ||
      // issuer
      !CBS_get_asn1(out_tbs_cert, nullptr, CBS_ASN1_SEQUENCE) ||
      // validity
      !CBS_get_asn1(out_tbs_cert, nullptr, CBS_ASN1_SEQUENCE) ||
      // subject
      !CBS_get_asn1(out_tbs_cert, nullptr, CBS_ASN1_SEQUENCE)) {
    return false;
  }

  return true;
}
```

Look at the second argument of those calls. `nullptr` means "I don't want the contents". The function checks that there is an INTEGER where the serial number goes and four SEQUENCEs after it, and steps over them. After that comes the public key, and that one is parsed properly. The signature on the certificate isn't looked at and neither is anything behind it.

Apple Security's parser, `SecCertificateParse`, reads the whole certificate and gives up at the first thing it doesn't like. A serial number that is too long is such a thing:

*Apple Security, [OSX/sec/Security/SecCertificate.c](https://github.com/apple-oss-distributions/Security/blob/main/OSX/sec/Security/SecCertificate.c)*

```
__Require_Quiet(tbsCert.serialNum.data != NULL &&
                tbsCert.serialNum.length >= 1 &&
                tbsCert.serialNum.length <= 37, badCert);
```

![BoringSSL reads the public key from the leaf while Security.framework parses the entire certificate](https://calif.io/bssl-leaf-anatomy.19a02050.png)

So put your own key into a certificate, damage it somewhere BoringSSL steps over, and send somebody else's genuine certificate right behind it. The handshake signature is checked against your key. Then the function above throws your certificate away. The name that everybody reads afterwards is the name of the other person. We went through every caller of the function. We were looking for a place where the key that BoringSSL used is compared with the certificate that survives. We didn't find one. The only call to `SSL_get0_peer_pubkey` in the library is in the branch for raw public keys. Raw public keys are a different feature, and AirDrop's old transport doesn't use it.

We keep writing "peer" because nothing in that function knows whether the other side is a server or a client. It converts whatever chain it was handed. The advisory talks about servers. Therefore everybody tested servers. We haven't seen anybody try it with a client certificate.

## The old stack got this right

Before libboringssl there was coreTLS, and coreTLS is open source. This is its version of the same conversion:

*Apple coreTLS, [coretls\_cfhelpers/tls\_helpers.c](https://github.com/apple-oss-distributions/coreTLS/blob/main/coretls_cfhelpers/tls_helpers.c)*

```
while (cert) {
    require((certData = CFDataCreateWithBytesNoCopy(
        kCFAllocatorDefault, cert->derCert.data, cert->derCert.length,
        kCFAllocatorNull)), out);
    require((cfCert = SecCertificateCreateWithData(
        kCFAllocatorDefault, certData)), out);
    CFArrayAppendValue(array, cfCert);
    CFReleaseNull(cfCert);
    CFReleaseNull(certData);
    cert = cert->next;
}
```

Every conversion goes through `require`. One certificate that doesn't parse takes the whole list with it. Somebody rewrote this loop for the new library and made it more forgiving.

## AirDrop's idea of who you are

Our test phone had AirDrop set to Contacts Only, because that is the default. The phone switched to it by itself when we signed it into iCloud. In this mode the phone answers people in its address book and stays invisible to everybody else. It has to decide on the spot and without a server. AirDrop is supposed to work in a tunnel. Researchers at TU Darmstadt took the protocol apart [years ago](https://www.usenix.org/conference/usenixsecurity19/presentation/stute) and their description still fits. iOS 27 added a second transport on top of QUIC. The phones we tested still answer the old one. The old one is all we used.

![AirDrop transfer sequence showing mutual TLS, Discover, Ask, and Upload](https://calif.io/airdrop-transfer.0b21dac9.png)\
*The blue box is where this bug lives (we left out a retry and most of the fields).*

Both sides present a certificate in that handshake. It is not a certificate for a hostname. It is issued for an Apple Account. This is the one from our test phone, and we have removed everything that identifies the account:

```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number: <16 bytes>
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: C=US, O=Apple Inc., OU=Apple Certification Authority,
                CN=Apple Application Integration Certification Authority
        Validity
            Not Before: Dec 22 21:28:47 2026 GMT
            Not After : Dec 23 21:28:47 2027 GMT
        Subject: CN=com.apple.idms.appleid.prd.<account identifier, 46 characters>
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
        X509v3 extensions:
            X509v3 Basic Constraints:
                CA:FALSE
            X509v3 Extended Key Usage:
                TLS Web Client Authentication, TLS Web Server Authentication
            X509v3 Key Usage: critical
                Digital Signature, Key Agreement
```

Apple issued it when we signed the phone into iCloud, and it's good for a year. The subject is an opaque identifier. The certificate can't tell the receiver which of its contacts is on the other side. That information is in a second object, the validation record, which the sender puts into its first request. It is a few kilobytes of data signed by Apple. It contains the same account identifier and hashes of the email addresses and phone numbers that Apple has verified for the account.

The record is a signed container, and the signer is a certificate that Apple calls AppleIDValidationRecordSigning05. Inside it is a small property list. This is the one from our test phone, again without the values that identify the account:

```
<dict>
    <key>Version</key>
    <integer>2</integer>
    <key>altDsID</key>
    <string>(account identifier, 46 characters)</string>
    <key>encDsID</key>
    <string>(the same 46 characters)</string>
    <key>SuggestValidDuration</key>
    <integer>2592000</integer>
    <key>ValidAsOf</key>
    <date>2026-12-22T21:40:19Z</date>
    <key>ValidatedEmailHashes</key>
    <array>
        <string>(SHA-256 of an email address, 64 hex characters)</string>
    </array>
    <key>ValidatedPhoneHashes</key>
    <array/>
</dict>
```

The account identifier is the same one that is in the subject of the certificate. The record is valid for 30 days (2,592,000 seconds). There is nothing in it that refers to a certificate, a key or a device. It only names the account.

The receiving side is a daemon called sharingd. The first thing it does with a new AirDrop connection, still inside the handshake, is pull the account identifier out of the leaf certificate (its log calls it the `altDSID`) and see whether that is the phone's own account or one it has looked up for somebody in the address book. Anything else gets a TLS alert. That is why a stranger never even learns the name of the phone. The record is checked later, when the first request comes in. sharingd verifies Apple's signature on it, compares the identifier with the one in the certificate, and then searches the address book for an email address or phone number whose hash is in the record. We can't create such a record ourselves, because only Apple can sign it. We don't have to. We send a real one.

If the identifier is the phone's own, the address book isn't consulted at all. The sender is then another device of the same person. iOS trusts such a device much more than a contact.

![AirDrop trust levels for a stranger, a contact, and the owner](https://calif.io/ad-ladder.19a220fb.png)\
*What a phone in Contacts Only does, depending on who it thinks is asking. If you really are in somebody's address book you don't need a bug for the dashed arrow.*

## A certificate that is broken enough

To pass as somebody else we first need the certificate that will be thrown away. It has to contain our own key, BoringSSL has to be able to find that key, and Apple Security must not be able to parse it. We took an ordinary self-signed certificate and damaged it in thirteen different ways. Nothing has to be signed again afterwards. The signature on the first certificate is one of the things BoringSSL skips.

| Certificate damage                 | Apple Security validation |
| ---------------------------------- | ------------------------- |
| serial number of 40 bytes          | rejects                   |
| version field says 4               | rejects                   |
| extension list present but empty   | rejects                   |
| notBefore is not a date            | rejects                   |
| extra field at the end of the tbs  | rejects                   |
| serial number of zero bytes        | rejects                   |
| a BOOLEAN that is 01 instead of ff | rejects                   |
| no signature at all, just the tbs  | rejects                   |
| same extension twice               | accepts                   |
| version 1, but with extensions     | accepts                   |
| negative serial number             | accepts                   |
| empty issuer and subject           | accepts                   |
| unknown signature algorithm        | accepts                   |

Apple Security accepted five of the thirteen without complaint. We settled on the long serial number.

For the server direction the chain behind it would be a website's. For AirDrop it is one certificate, the account certificate of the person we want to be.

![BoringSSL verifies the handshake with the first certificate while sharingd reads the identity in the second](https://calif.io/certificate-readers.12d4e174.png)\
*The orange box is our certificate and the only one BoringSSL opens. sharingd never sees it.*

## "Found same account match"

The test phone is a lab device that had never been signed into iCloud before. After we had signed it in, we obtained its certificate and record in one of the ways described further down. The first thing we tried was to connect to the phone as its owner. The phone logged "Found same account match" for a connection from our laptop.

The log below is from the run in the video, on iOS 27.3, with timestamps and process IDs cut:

```
sharingd(libboringssl.dylib) <Error>:  boringssl_helper_copy_certificates_from_CRYPTO_BUFFERs(167) Failed to extract certificate #0
sharingd <Notice>: Found same account match
sharingd <Notice>: Matching altDSID found <private> - accepting connection
sharingd(libboringssl.dylib) <Notice>: boringssl_context_certificate_verify_callback(2528) Certificate verification result: OK
sharingd <Notice>: Sender trusted, finish DISCOVER
sharingd <Notice>: Received ASK request
sharingd <Notice>: Ask request START
sharingd <Notice>: Ask request END - Accept {didAutoAccept: <private>, shouldExtractMedia: <private>}
sharingd <Notice>: Received UPLOAD request
sharingd <Notice>: Decompression succeeded <private>
sharingd <Notice>: Opening autoOpen URLs {...}
sharingd <Notice>: Opening with chosen app <private>
```

The first line comes from the function in the diff. It complains about certificate number 0 and continues. Sixteen milliseconds later sharingd has compared the account in the certificate that it now believes to be the leaf with its own account. They match. "Ask request START" and "END - Accept" are 0.2 milliseconds apart. The whole transfer takes a little under five seconds, and most of that time is our laptop being slow.

The last two lines are the ones that matter most to us. A file from your own device isn't only accepted without a prompt. It gets opened, in whatever app handles the type. A PDF is opened in the PDF viewer. Normally an attacker with a PDF exploit has to convince the victim to open the file. Here the phone opens it without being asked.

We saw the same on a second phone, an iPhone 15 Pro on iOS 27.2.1. The one thing that stops it is Lockdown Mode. With Lockdown Mode on, a file from your own account is not accepted automatically and the phone shows the ordinary prompt. The phone still believes that the request comes from one of your own devices, though. It does not ask for a pairing code. The prompt shows the device name that the sender chose. That can be the name of your own iPad.

A contact is treated differently from the owner. When we present the certificate and record of an account that the phone has saved in its address book, the laptop shows up in the phone's AirDrop sheet under People, with the name from the address book. A file we send raises the usual prompt under that name, and iOS 27 does not ask for a pairing code. A contact never gets the automatic acceptance.

## How an attacker gets the certificate and the record

For all of this to work, the attacker needs the certificate and the validation record of an account that the victim's phone trusts. Neither of them is a secret, and there are several ways to get them.

The first way is to be one of the victim's contacts. A contact only has to send a single request, the DISCOVER request from the picture of the AirDrop transfer above. The phone presents its certificate in the TLS handshake and answers the request with its own record. The contact never has to send a file. The phone therefore shows nothing on its screen.

![An AirDrop contact receives the victim’s certificate and validation record during discovery](https://calif.io/discover-exchange.f419b109.png)\
*The two orange arrows are everything the attacker needs from the victim.*

This is how AirDrop lets your contacts recognise you. It has always worked like that. So everybody you have saved in your address book can collect your certificate and your record when they are near you. Until 27.3.1 that was all they needed in order to come back as you. So the next time you meet a friendly stranger in a bar, think twice before you add their contact details to your address book.

The second way is to pose as one of the victim's contacts. For this the attacker needs the certificate and record of one account, and this bug. He can then send that same discovery request to every phone that has this account saved. Each of them answers with its own certificate and record.

The third way is one of the victim's own devices. Every device has its own certificate. All of them have the same account name. The receiver only compares the account. We took the certificate and record from a phone that was already on 27.3.1 and presented them to a phone on 27.3. The phone on 27.3 accepted them as its owner and opened the file.

There is at least one more way. It needs neither a place in the address book nor any tap from the victim. A stranger who only crosses your path can use it. It is a separate bug that has nothing to do with TLS, and it still works on 27.3.1. We're reporting it to Apple and will write about it once it's fixed.

## If one of your devices is hacked

Everything above needs the bug in the TLS library. This part does not, and iOS 27.3.1 does not fix it.

The key material that a device uses for AirDrop has three parts, and all three are stored on the device:

| part              | where it is stored           | how it is protected                                                                                                           | valid for |
| ----------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------- |
| certificate       | keychain                     | it is not secret, the phone sends it to other devices                                                                         | one year  |
| private key       | keychain                     | encrypted, readable after first unlock by `sharingd` and others in the `com.apple.sharing.appleidauthentication` access group | one year  |
| validation record | preferences file of sharingd | file permissions: mobile (mode 0600); app sandbox                                                                             | 30 days   |

The private key is an ordinary RSA key with 2048 bits. It is not in the Secure Enclave, and it is not marked as a key that can't be exported. A process that is allowed to use the key is also allowed to copy it.

We tested this on our phone with iOS 27.3. We used one of our own exploits to run code inside sharingd, asked the keychain for the private key, and got it. Then we read the validation record from the preferences file.

The attacker does not have to use the record that is already on the phone. Code inside sharingd can ask Apple for a new one. The record on our phone was a day old. We called the function that requests a new record. Less than a minute later sharingd had a record with the date of that minute. This record is valid for another 30 days. We found no limit in the phone's code on how often this can be done.

The 30 days are a hard limit. We set the clock of the second phone five weeks ahead and tried again with the same key, certificate and record. The phone treated the laptop as a stranger. When we set the clock back, it accepted the file again. So the stolen material works for 30 days after the date of the record. After that the attacker needs a new record.

With the private key, the certificate and the record, our laptop is a real device of the account. We connected to a second phone of the same account, and this phone was on iOS 27.3.1. It accepted a PDF from the laptop without asking and opened it. Then we sent it a PDF with an exploit for 27.3.1, and it accepted and opened that one too.

[YouTube video](https://www.youtube.com/watch?v=dVNeWEJqo0I)

The second video shows this on the phone with iOS 27.3.1. You see the version of the phone. Then the Christmas card arrives from the laptop and opens by itself, and the exploit in it runs.

You should realise what this means. If one of your devices is hacked, the attacker can jump from it to all your other devices. He sends each of them a PDF, and they open it automatically. This attack does not use the bug in the TLS library at all, because it uses the stolen key. It also works when every one of your devices is on iOS 27.3.1.

## Finding out whether it happened to you / Indicators of compromise

`Failed to extract certificate #0` is logged at error level. It therefore ends up in the unified log. The sharingd lines that follow it end up there too. We wanted to know whether these lines survive. The next morning we pulled a log archive from the test phone. It contained every forged session of that night. The oldest one was nine and a half hours old:

```
E  sharingd(libboringssl.dylib)  boringssl_helper_copy_certificates_from_CRYPTO_BUFFERs(167) Failed to extract certificate #0
Df sharingd                      Found same account match
Df sharingd                      Ask request END - Accept
```

We haven't seen an ordinary AirDrop transfer produce the first line. A sysdiagnose that has it right before an accepted transfer is worth a closer look. The account identifiers are masked as `<private>`.

An attempt against a patched phone is visible too. When we send the same chain to a phone on 27.3.1, the new branch in the patched function rejects it. The phone logs this before it closes the connection:

```
E  sharingd(libboringssl.dylib)  boringssl_helper_copy_certificates_from_CRYPTO_BUFFERs(169) Failed to extract certificate #0
E  sharingd(libboringssl.dylib)  boringssl_session_set_peer_verification_state_from_session(504) Unable to extract cached certificates from the SSL_SESSION object
E  sharingd(libboringssl.dylib)  boringssl_context_certificate_verify_callback(2538) boringssl_session_set_peer_verification_state_from_session failed
E  sharingd(libboringssl.dylib)  boringssl_context_handle_fatal_alert(2843) write alert, level: fatal, description: certificate unknown
```

If you find the line `Failed to extract certificate #0` in the log of your phone, check the following lines for evidence of an attempted attack. On 27.3.1 the next lines show that the phone sent a fatal alert and the attempt failed. On 27.3 and older versions the next lines show a match. In the worst case they show that a transfer was accepted.

## What you can do

Update to iOS 27.3.1. Update every device on your account, not only your phone. One weak device endangers all the others:

- A patched phone can still leak its identity to an attacker, who then uses it against an unpatched phone.
- An unpatched phone can be broken into to steal the key material, which then allows the same attack against patched phones.

If you can't update a device, turn AirDrop off on it. Set it to Receiving Off. Contacts Only does not protect you from this bug.

Updating does not help if an attacker already has the private key of one of your devices, because then nothing is forged. Receiving Off still helps in that case.

Lockdown Mode also helps. With Lockdown Mode on, your phone does not accept a file automatically. It asks you first. But the forged identity still works. The request can look like it comes from your own device or from one of your contacts. Do not accept an AirDrop request that you did not expect.
