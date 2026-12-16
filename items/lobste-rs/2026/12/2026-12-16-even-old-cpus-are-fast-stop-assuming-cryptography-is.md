---
title: Even old CPUs are fast. Stop assuming cryptography is expensive
link: https://xpil.eu/even-old-cpus-are-fast-stop-assuming-cryptography-is-expensive/
source: lobste-rs
published: 2026-12-16T09:04:45Z
updated: 2026-12-16T09:04:45Z
first_seen: 2026-12-16T18:51:15.470109892Z
authors:
- xpil.eu via nathell
labels:
- branżowe
- cryptography
- encryption
- english
- performance
- post-quantum
summary: Comments
content: extracted
html: 2026-12-16-even-old-cpus-are-fast-stop-assuming-cryptography-is.html
---

[https://xpil.eu/iBlgY](https://xpil.eu/iBlgY)

I recently came across an article by Sylvain Kerkour entitled [Modern CPUs are fast, don't listen to cryptographic advice from 2015](https://kerkour.com/crypto-fast-cpu). The premise is straightforward: modern processors are sufficiently powerful that some of the traditional performance arguments against stronger cryptography no longer hold water.

The author provides a handful of benchmarks to support his argument. Interesting stuff, but it made me wonder: how modern does a modern CPU actually need to be?

As it happens, I have a reasonably powerful yet almost ancient workstation under my desk. So I decided to run a few benchmarks of my own.

## The guinea pig

The machine is an tiny little black box sitting under my desk, with the following specifications:

- 2 × Intel Xeon Gold 6134
- 16 physical cores, 32 logical CPUs
- 192 GB of RAM
- Ubuntu Linux
- OpenSSL 4.0.3

The Xeon Gold 6134 was released in 2017. In other words, the silicon doing the heavy lifting will be a decade old in about a month.

All the tests were performed using the standard `openssl speed` command. No custom compilation, no exotic compiler flags, no GPU acceleration, no hand-crafted assembly. Just the version of OpenSSL supplied with the operating system.

## AES: the price of an extra 128 bits

Let's start with symmetric encryption.

```
openssl speed -evp aes-128-gcm -aead
openssl speed -evp aes-256-gcm -aead
```

The results, in MB/s, on a single CPU core:

| Block size | AES-128-GCM | AES-256-GCM | Throughput loss |
| ---------- | ----------- | ----------- | --------------- |
| 2 B        | 4.02        | 3.95        | 1.7%            |
| 31 B       | 56.98       | 55.26       | 3.0%            |
| 136 B      | 237.86      | 226.79      | 4.7%            |
| 1 KiB      | 1,435.43    | 1,300.08    | 9.4%            |
| 8 KiB      | 4,134.25    | 3,279.09    | 20.7%           |
| 16 KiB     | 4,792.27    | 3,668.56    | 23.4%           |

Unlike Kerkour's x86 benchmark, where AES-256 actually came out slightly ahead of AES-128, my results show a measurable performance penalty, particularly for larger blocks. This is hardly surprising. AES-128 performs ten encryption rounds, whereas AES-256 performs fourteen. As the block size increases, the fixed overhead of each operation becomes relatively less significant, and the extra rounds become more apparent. Still, we are talking about nearly 3.7 gigabytes of authenticated encryption per second, on a single core of a processor released in 2017.

Unless you are designing something with rather unusual throughput requirements, this is unlikely to be your bottleneck.

## Throwing more cores at the problem

Since my PC has sixteen physical cores and thirty-two hardware threads, it would be rude not to use them.

```
openssl speed -evp aes-256-gcm -aead -multi 16
openssl speed -evp aes-256-gcm -aead -multi 32
```

Here are the aggregate results, again in MB/s:

| Block size | 1 worker | 16 workers | 32 workers |
| ---------- | -------- | ---------- | ---------- |
| 2 B        | 3.95     | 64.77      | 112.45     |
| 31 B       | 55.26    | 890.48     | 1,594.42   |
| 136 B      | 226.79   | 3,664.15   | 6,354.14   |
| 1 KiB      | 1,300.08 | 18,735.72  | 27,831.96  |
| 8 KiB      | 3,279.09 | 43,154.45  | 53,600.63  |
| 16 KiB     | 3,668.56 | 51,768.24  | 56,301.75  |

There is an interesting little subplot here concerning Hyper-Threading. The throughput improvement when going from sixteen to thirty-two workers is heavily dependent on the block size:

```
    2 B  ██████████████████    73.6%
   31 B  ████████████████████  79.1%
  136 B  ██████████████████    73.4%
  1 KiB  ████████████          48.5%
  8 KiB  ██████                24.2%
 16 KiB  ██                     8.8%
```

With larger blocks, the physical cores are presumably already keeping their relevant execution units sufficiently busy, leaving progressively less room for simultaneous multithreading to improve things. I did not explicitly pin the workers to individual physical cores, so this is not a controlled SMT experiment, but the pattern is quite pronounced.

The headline figure is nevertheless rather amusing: **56.3 GB/s of AES-256-GCM throughput.**

That's roughly 450 gigabits per second. At that rate, encrypting a terabyte of data would take less than eighteen seconds.

But would it, really?

My storage subsystem would have a few things to say about it, as would the memory subsystem and whatever application was orchestrating the whole operation. OpenSSL is repeatedly processing relatively small buffers, not streaming terabytes of actual data. Which, incidentally, is precisely the point. In many real-world scenarios, something else becomes the bottleneck long before cryptography does.

## Elliptic curves: bigger is not necessarily slower

This is where things start getting slightly counterintuitive.

```
openssl speed ecdsap384 ecdsap521
openssl speed ecdhp384 ecdhp521
```

| Operation          | P-384 (ops/s) | P-521 (ops/s) | Throughput loss |
| ------------------ | ------------- | ------------- | --------------- |
| ECDSA signing      | 4,039.6       | 3,259.5       | 19.3%           |
| ECDSA verification | 1,787.5       | 1,706.6       | 4.5%            |
| ECDH               | 2,417.6       | 2,750.6       | -13.8%          |

Interesting! On this particular combination of hardware and software, P-521 is actually **faster** than P-384 when performing an ECDH shared secret derivation. We go from approximately 192 bits of classical security to approximately 256 bits, and the CPU rewards us by finishing the operation sooner.

One possible contributing factor is the rather elegant mathematical structure of the prime underlying P-521:

\\(p = 2^{521} - 1\\)

This is a Mersenne prime. Modular reduction with such a prime can be implemented particularly efficiently. P-384 also uses a prime designed to facilitate efficient arithmetic, although its structure is somewhat more complicated. Without examining and profiling the actual OpenSSL implementation, I cannot establish exactly what causes the performance inversion. But at least I can measure it.

Out of curiosity, I extended the benchmark to include a few other popular curves.

```
openssl speed ecdhp256 ecdhp384 ecdhp521 ecdhx25519 ecdhx448
```

| Curve  | Classical security | Operations/s | Latency  |
| ------ | ------------------ | ------------ | -------- |
| P-256  | 128 bits           | 15,997       | 62.5 µs  |
| X25519 | 128 bits           | 26,977       | 37.1 µs  |
| P-384  | 192 bits           | 2,413        | 414.5 µs |
| X448   | 224 bits           | 4,499        | 222.3 µs |
| P-521  | 256 bits           | 2,697        | 370.8 µs |

Note: a second benchmark confirmed the earlier result, with less than 2% variation for either P-384 or P-521.

Poor old P-384 finds itself in a rather unfortunate position. Both X448 and P-521 offer higher theoretical classical security while outperforming it on my machine. X25519, meanwhile, is ridiculously fast. The relationship between cryptographic strength and computational cost is clearly not a particularly straightforward one. The mathematical design of an algorithm and the quality of its implementation matter at least as much as the size of its parameters.

## And then came the quantum stuff

I must admit that, before running the next benchmark, I had a vague assumption that post-quantum cryptography would be computationally expensive. I had never actually measured it, which, considering the subject of this article, is slightly embarrassing.

OpenSSL supports ML-KEM, a lattice-based key encapsulation mechanism standardised by NIST in 2024, in three parameter sets.

Let's see what happens.

```
openssl speed mlkem512 mlkem768 mlkem1024
```

| Algorithm   | Key generations/s | Encapsulations/s | Decapsulations/s |
| ----------- | ----------------- | ---------------- | ---------------- |
| ML-KEM-512  | 24,269            | 37,593           | 24,952           |
| ML-KEM-768  | 16,106            | 27,835           | 18,311           |
| ML-KEM-1024 | 10,976            | 20,706           | 13,785           |

Those numbers are considerably larger than I expected.

Converted into the time domain:

| Algorithm   | Key generation | Encapsulation | Decapsulation | Total    |
| ----------- | -------------- | ------------- | ------------- | -------- |
| ML-KEM-512  | 41.2 µs        | 26.6 µs       | 40.1 µs       | 107.9 µs |
| ML-KEM-768  | 62.1 µs        | 35.9 µs       | 54.6 µs       | 152.6 µs |
| ML-KEM-1024 | 91.1 µs        | 48.3 µs       | 72.5 µs       | 211.9 µs |

Now, comparing ECDH with ML-KEM is not entirely straightforward. They are different cryptographic mechanisms, involving different operations on either side of the connection.

However, we can compare the combined CPU time required for all three ML-KEM operations against the time required for just one ECDH shared secret derivation.

```
CPU time (µs) - shorter is better

X25519           ███                             37
P-256            █████                           63
ML-KEM-512       ████████                       108
ML-KEM-768       ███████████                    153
ML-KEM-1024      ███████████████                212
X448             ████████████████               222
P-521            ███████████████████████████    371
P-384            ██████████████████████████████ 415
```

Note that this comparison is deliberately generous to classical cryptography. It excludes ECDH key generation and the shared secret derivation that must be performed by the other participant. And yet, even under these conditions, the strongest variant of ML-KEM outperforms P-384, P-521 and X448. My almost ten-year-old CPU can generate an ML-KEM-1024 key pair, encapsulate a shared secret and decapsulate it in roughly one five-thousandth of a second of combined CPU time.

So much for computationally expensive post-quantum cryptography.

## There is no free lunch

The price we pay for ML-KEM becomes more apparent when we look at the amount of data being exchanged.

| Algorithm   | Public key | Ciphertext |
| ----------- | ---------- | ---------- |
| ML-KEM-512  | 800 B      | 768 B      |
| ML-KEM-768  | 1,184 B    | 1,088 B    |
| ML-KEM-1024 | 1,568 B    | 1,568 B    |

An X25519 public key, by comparison, occupies a grand total of 32 bytes.

This is where things like network latency, packet fragmentation, MTU limits, memory requirements and protocol design enter the picture. The CPU may be perfectly happy with the new algorithms, but the rest of the infrastructure still needs to accommodate them. There are also considerations around interoperability, implementation maturity, side-channel resistance and certification. And, of course, benchmarking key encapsulation tells us nothing about the performance of post-quantum digital signatures. Nor should we confuse larger elliptic curves with quantum resistance. A sufficiently capable quantum computer running Shor's algorithm would threaten P-521 just as fundamentally as it would threaten P-256.

Cryptography is a complicated business, and a few performance benchmarks are not sufficient grounds for making sweeping architectural decisions. They are, however, quite sufficient grounds for questioning some old assumptions.

## A quick thought experiment

Imagine a hybrid key establishment mechanism combining X25519 and ML-KEM-768 for maximum resilience. Based on above benchmarks, the combined CPU time across both participants would look roughly like this:

| Operation                            | CPU time     |
| ------------------------------------ | ------------ |
| Two X25519 shared secret derivations | 74.2 µs      |
| ML-KEM-768 key generation            | 62.1 µs      |
| ML-KEM-768 encapsulation             | 35.9 µs      |
| ML-KEM-768 decapsulation             | 54.6 µs      |
| **Subtotal**                         | **226.8 µs** |

This is not a complete handshake benchmark. It excludes X25519 key generation, authentication, key derivation and other protocol overheads. Nevertheless, we are talking about a fraction of a millisecond of CPU time for the listed cryptographic operations. Compare that with the time it takes a packet to travel from Ireland to a server somewhere in continental Europe. Or the time it takes a typical web application to execute a database query.

Suddenly, the cryptography doesn't look particularly expensive.

## Conclusion

Kerkour's article argues that modern CPUs are fast and that cryptographic advice from 2015 deserves revisiting. I'd go one step further: even some decidedly unmodern CPUs are fast enough to make many of those historical performance considerations largely irrelevant. My workstation, based on processors released in 2017, can perform authenticated AES-256 encryption at over 56 GB/s, derive thousands of elliptic curve shared secrets per second per core, and perform tens of thousands of individual post-quantum cryptographic operations per second per core.

Stronger cryptography is not always slower. Post-quantum cryptography is not necessarily computationally expensive. And the fastest algorithm is not necessarily the one with the smallest parameters.

None of this means that we should blindly choose the largest available cryptographic parameters. AES-128 and X25519 remain perfectly sensible choices in many contexts. Security, compatibility, bandwidth, implementation quality and the actual threat model all deserve consideration. But if CPU performance is your principal argument against stronger cryptography, perhaps it's worth spending five minutes with `openssl speed` before making that argument.

[https://xpil.eu/iBlgY](https://xpil.eu/iBlgY)

Arranging connections…
