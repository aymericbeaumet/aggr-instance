---
title: Elliptic curve cryptography
link: https://planetscale.com/blog/elliptic-curve-cryptography
source: planetscale-com
published: 2026-12-11T00:00:00Z
updated: 2026-12-11T00:00:00Z
first_seen: 2026-12-11T17:58:19.438938184Z
authors:
- Ben Dicken
labels:
- engineering
summary: The internet is built on elliptic-curve cryptography. You should know how it works.
content: extracted
html: 2026-12-11-elliptic-curve-cryptography.html
remote_preview:
  url: https://planetscale.com/assets/elliptic-curve-cryptography-social-tIurtLjU.png
---

The internet is freaking out over security right now. But you. You are different! Instead of panicking, you're going to use this jolt of security urgency to educate yourself on how things actually work, and proceed to make yourself secure. How does symmetric-key cryptography work? And then what is public-key crypto? Let's learn, together.

Us humans are a talkative bunch. We like to communicate, and we spend a lot of time doing so on low bandwidth channels like typing and talking. Sometimes, this is out in public. 2000 years ago this was in places like the Roman forum.

Today, it's X dot com (nice) and Hacker News comments (yuck).

But the majority of digital communications is private. Writing letters to your penpal. Direct messages. Work slack. We'd like to be able to communicate with others in a private, secure way, *even in the face of adversaries who want to peek at what we're saying*.

This is **cryptography**. The study of how two or more people can communicate privately. More specifically, there are three-subcategories to think about here:

1. Can I communicate **confidentially**? As in, only the intended recipients can see the message.
2. Is the message delivered with **integrity**? The message received was not tampered with.
3. Can I verify who sent me this message? Is it **authentic**?

To help frame the problem, let's consider three pals: Alicia, Robert, and Evangeline. Alicia wants to send Robert a message that nobody else can see. Evangeline is actively trying to intercept and read the message.

The **plaintext** is the original message (human-readable, in this case) whereas the **ciphertext** is the obfuscated version of the message, used in transit. A **cipher** is the algorithm used to convert plaintext to ciphertext (and back), which typically requires a **key**, which one must know to participate in communication.

[Kerckhoffs's principle](https://en.wikipedia.org/wiki/Kerckhoffs%27s_principle) is a simple but important thing to keep in mind with how nearly all modern encryption is designed. It basically says, a cryptographic system should be secure even if everything about the system is known publicly, *except for the private key*. This holds true for the modern internet. All the algorithms like RSA are public info, but that doesn't make them unsecure. The things that makes them secure are the private keys, held by the communicators, and the fact that, in theory, the algorithms are mathematically sound such that they cannot be broken (foreshadowing: this might not be true anymore).

## [Symmetric keys](https://planetscale.com/blog/elliptic-curve-cryptography#symmetric-keys)

**Symmetric key** encryption (SKE) has been around for 1000s of years, and we also use it on the internet. Here, the same "key" is held by all members of the private comms, and is what's used to both encrypt and decrypt messages.

The quintessential example of SKE from ancient Rome is the Caesar cipher. When sent, all messages have their characters rotated N positions through the alphabet. When received, they are rotated back N characters to decrypt. If both sides of the communication know N and nobody else does, messages remain safely encrypted.

That's the intro example shown in every intro crypto class for the past 100 years. It's also very easy to break.

The main issue is that there are only 26 possible shifts, so attackers could just try all 26 pretty quickly.

However, even if there were somehow thousands of possible keys, the other big problem is that encrypting text with a caesar cipher retains the pattern of the original message.

In English, there are many patterns to text that this doesn't hide. 4-letter words are more common than 8-letter words. Some character pairs like "ae" or "sh" appear way more often than "zr" or "lp." Some letters show up more than others.

We can visualize how we can leverage the fact that "some letters show up more than others" by building a bar-chart of English letter frequency, along with message letter frequency, then use the pattern to find the likely shift key.

The Caesar cipher changes the letters, making the message unreadable, but it preserves all the patterns. A good encryption scheme leaves no patterns behind. Encrypting should appear to an eavesdropper like random noise.

## [XOR](https://planetscale.com/blog/elliptic-curve-cryptography#xor)

Another simple, but much more digitally-relevant example is XOR encryption. XOR (⊕) combines bits with the following rules

In other words, produce 0 if the two input bits are the same, 1 if not. When applied to sequences of bits, which is what we use to represent messages, you pair up each of the bits:

There's a cool little trick with ⊕. When you have a message P, and any other sequence of bits with the same length K:

We can use this for encryption!

If Alicia and Robert both know the same key, and nobody else does, it can be used to encrypt and decrypt messages where only they can see.

The bits being encrypted can represent anything: ASCII text, mp3 audio, or even a PNG image. Here's a bitmap image of Alicia's portrait. You can see that when we XOR it with a random key, we produce something unrecognizable.

Without the key, the ciphertext is just static. XOR the ciphertext with the key a second time, and Alicia is back. We get a 1:1 reproduction of the original message.

Often we have really long messages, and messages of many lengths. We don't want a unique key for every length, so the obvious move is to pick some size, say 128 bits, then repeat it for the length of the input message. For a 256-bit (32 character) text message, we XOR the message with the key repeated twice. For a 1MB image file, we XOR all its contents over thousands of key repetitions.

But there's a catch: repeating the key repeats its pattern. As we saw with the caesar cipher, leaking patterns is bad! If Alicia's portrait is 128 pixels wide, a repeated 128-bit key lines up with the rows which can leak info.

Compare that with a key stream key, which generates a pseudo-random sequence of bits based on the key, which therefore avoids repeating key patterns.

Moderns ciphers often don't don't repeat the key. They use it to generate a sequence of bits as long as the message with no pattern.

This is the foundation of how real, modern cryptography standards work, like AES. AES is the security cipher that encrypts most traffic on the internet. When you visit a site with `https://`, it's using AES. Sending messages on Signal or WhatsApp? Also AES!

Stopping here sounds like a neat solution. The encryption algorithm is simple. We can increase security by making keys longer (128 bit -> 192 bit -> 256 bit). Attackers can't get at the messages.

The challenge is, how do two parties send each other the key for communicating in the first place? We can't use AES unless we have a matching key, but we can't send the matching key without first having encryption!

## [Public-key cryptography](https://planetscale.com/blog/elliptic-curve-cryptography#public-key-cryptography)

Solving this requires a way to initiate a conversation and *exchange keys* over the *public* internet, but where the two communicating parties are the only ones to arrive at the final, secret key. Once we exchange these two keys securely, we can proceed with secure communications using AES.

This is **public-key cryptography**. It lets Alicia exchange private keys with Robert using a public key exchange.

This feels like it shouldn't be possible. Thankfully, the math maths and it really can be done.

The math is really cool, but to help with the mental model, here's how the flow of the exchange works.

To begin the exchange, Alicia and Robert both choose long random numbers, `a` and `b`. In X25519, the public-key exchange standard used by most web browsers, these are 256 bit values.

We will use these numbers along with an elliptic curve to generate public keys. An elliptic curve is the line (set of points) on an (x,y) plane that are plotted by an equation of the form:

The interesting things about these curves is that, since the y is squared, functions like this are always mirrored on the x axis. When (x, y) exists on the curve, (x, -y) will too. You can create some fun looking curves with this.

Another interesting fact about these curves: Pick any two points on this curve. Draw a line through them. There will (almost) always be exactly one other point where that straight line intersects the curve.

Take that 3rd intersection and flip it on the X axis, and we get R.

Though it isn't what you're used to, we use the "+" symbol to refer to this operation, where we can take points P and Q and "add" them together, flip the axis, and get R. It's not quite the same as regular integer addition, but it's a sensible operator name to use since it follows the rules we're used to in additions (PEMDAS, anyone?). Such as:

- Order does not matter. P + Q = Q + P
- Grouping doesn't matter. (P + Q) + R = P + (Q + R)

We need the X-axis flip to make the second rule be true, plus it's important for how the key exchange works.

BTW, it might seem like we're off on a weird math tangent right now. Hang tight, this should all start clicking soon.

We also need a way to "+" a point P on the lines with itself, P + P. But when your two points are at the exact same spot on the curve, it doesn't produce a line for that third intersection.

Instead, we use the [tangent line](https://en.wikipedia.org/wiki/Tangent) (warning trigonometry ahhhhhghh!?)

This also unlocks multiplication of points. 4P is computed by P + P + P + P.

We NEED multiplication here, because the secret keys Alicia and Robert chose, `a` and `b`, need to be multiplied by `G`, which is a point on the elliptic curve. But `a` and `b` are HUGE, 256 bit numbers. This would mean an insane number of "+" operations if we had to do multiplication in this way.

Thankfully, there is a shortcut.

`P + P = 2P`. Then we can do `2P + 2P = 4P`. `4P + 4P = 8P`, and so on! Each step doubles the result but is only a single addition. Now the number we are multiplying by is likely not a power of two, but we can combine them smartly to arrive at the exact multiplication we need. For example, `13P = 8P + 4P + P`. Doing this is still "slow" relative to regular integer addition and multiplication, but something a modern computer can do in microseconds.

ONE MORE THING. On computers, we typically want to do all this math with integers, not floats, due to issues with precision and representation. We will also limit the range of outputs by modulusing all outputs of the additions we do by a large prime number. For example's sake, we'll use a small one, 97. After all the integerifying and modulusing, the output space starts to look less like a curve and more like a random scattering of points. But the underlying math is based on the elliptic curve.

Now, finally, we can explain how the exchange works between Alicia and Robert. Let's looks specifically from Alicia's perspective.

We choose some well-known starting point on the curve, `G` For X25519, the starting point is always `x = 9`. Alicia generates a large random number `a`, then compute `A = aG`.

Going forward to arrive at `A` is fast. It takes at most a few hundred addition operations to do the multiplication. Here's an example showing the multiples of G (G, 2G, 3G, …) in this space with mod 97.

However, if all one has is `A` and the publicly-known starting point `G`, it is *extremely slow* to reverse the math to determine `a`. The best *publicly* known algorithm for reversing this as of early 2026 takes ~2¹²⁶ steps. There is no computer, or even building full of servers, that can compute this faster than hundreds of thousands of years.

This math makes the out-in-public exchange of secrets between Alicia and Robert possible:

1. Alicia computes `A = aG`, sends `A` to Robert
2. Robert computes `B = bG`, sends `B` to Alicia
3. Alicia computes `aB`. Robert computes `bA`.

`aB` results in the same point as `bA`, which we will call `Q`. Now Alicia and Robert both have `Q`. Evangeline only ever saw `G` (publicly known), `A` (sent publicly to Robert) and `B` (sent publicly to Alicia). But since she never saw `a` or `b`, she can't compute `Q`, short of attempting to run an algorithm that would take a million years to complete. Or, does it? Read on till the end...

The math and algorithm just described is X25519. This is used all across the internet to initialize communication between two parties. In X25519, the large prime number we divide all the math by is 2²⁵⁵ − 19 (where the 25519 comes from!). The curve function is fixed at `y² = x³ + 486662x² + x`, with a starting point x = 9 (this is G). The large prime, the curve function, and the `x = 9` are all public information. The things that are private are the big random numbers each party in the communication generates.

The exchange is done to give each communicator a shared secret, which then is used to generate matching AES keys. After this process completes, AES is used for further back-and-forth messaging, since it's more efficient at encryption.

## [Who am I talking to?](https://planetscale.com/blog/elliptic-curve-cryptography#who-am-i-talking-to)

Paying attention? There's one big problem with the system we just built for exchanging secrets.

Robert received `A` from Alicia, but he has no proof it came from her!

Evangeline could intercept Alicia's message, and do the full key exchange cycle, pretending to be Robert. She could then do the same with Robert, pretending to be Alicia. Now, unbeknownst to them, she intercepts all of their communication!

X25519 solved **confidentiality** but not **authenticity**. Alicia needs a way to prove that she is the sender.

Thankfully we solve this based on the same elliptic curve math, applied slightly differently.

Alicia picks her secret `a` and publishes `A = aG`, like before. `a` and `A` are kept for the long run. She uses this for all private communications with both Robert and anyone else. `A` becomes her public key that published to the world world, `a` is her private key, known only by her.

To sign a message M, proving it came from her, Alicia must:

1. Pick a fresh secret number `r` and computes `R = rG`.
2. Computes `S = r + h·a`, where `h` is a hash of the message along with `R` and `A`.

The "signature" which proves she's the sender is `R` and `S`, which both get sent with the message.

Robert can compute `h`, since it's made from values he has access to: `h = H(R ‖ A ‖ M)`. Then he checks: does `SG = R + hA`?

If Alicia signed it, it does.

`a` and `r` never had to be sent over the wire, so those are still secure and only known by Alicia. Evangeline only sees them multiplied by `G` which is hard to undo mathematically.

We went a little fast here, but this is **Ed25519**. It uses the same elliptic curve as X25519, applied to signing instead of exchanging. This is the thing that lives goes in your `~/.ssh/id_ed25519` file when doing key generation.

As said before, after we've exchanged secrets *and* verified authenticity, we can keep communicating with the simpler and faster AES.

## [Math, Quantum, and AI](https://planetscale.com/blog/elliptic-curve-cryptography#math-quantum-and-ai)

For years (decades?) the Math and CS communities thought this to be secure. But time marches on... is this still true?

The [NSA recently announced](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) something potentially problematic. AI companies privately disclosed new findings that make some widely-used forms of cryptography weaker than originally thought. [Anthropic](https://www.anthropic.com/news/joint-statement-cryptography), [Cloudflare](https://blog.cloudflare.com/project-quantum-leap), and others agree.

The basis of security for an algorithm like Ed25519 is that the only known algorithms for reversing `aG` to get `a` are so slow that nobody would ever even attempt it.

The posts from the NSA and others organizations in the know are all purposefully vague. Based on their statements, and doing a bit of reading between the lines, it's possible that the discoveries involve faster algorithms for reversing one or more common cryptography algorithms.

It's early, but [at least one expert thinks](https://words.filippo.io/nsa-advisory/) that 256-bit elliptic curves like [P-256](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm#Curves) are what's most impacted. P-256 is not the same as Ed25519, but some of the math and key sizing is similar, so X25519 and Ed25519 are likely affected too. AES, on the other hand, seems unaffected at this point, so long as the proper secure version is used.

In the meantime, we should all be [upgrading to post-quantum crypto](https://cheatsheetseries.owasp.org/cheatsheets/Post_Quantum_Cryptography_Cheat_Sheet.html) to maintain future-proof security.

You can read more about [PlanetScale's plans for post-quantum cryptography](https://planetscale.com/blog/retiring-p-256-post-quantum-tls).

If you want the worlds best Postgres and MySQL database, [try it now](https://auth.planetscale.com/sign-in).
