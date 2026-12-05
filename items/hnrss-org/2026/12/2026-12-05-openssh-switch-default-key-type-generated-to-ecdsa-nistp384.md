---
title: 'OpenSSH: "switch default key type generated to ECDSA NISTP384"'
link: https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8
source: hnrss-org
published: 2026-12-05T12:51:07Z
updated: 2026-12-05T12:51:07Z
first_seen: 2026-12-05T18:54:22.074425343Z
authors:
- throw0101d
summary: 'https://www.undeadly.org/cgi?action=article;sid=202612051219... https://web.archive.org/web/20261205154533/https://www.undea... Comments URL: https://news.ycombinator.com/item?id=50772977 Points: 376 # Comments: 177'
content: extracted
html: 2026-12-05-openssh-switch-default-key-type-generated-to-ecdsa-nistp384.html
remote_preview:
  url: https://opengraph.githubassets.com/d56e23d470abcdd8daf4f01d75a0b1e6abfb5b078bf445023dfdb45da1b868c7/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8
  alt: 'markus@ OpenBSD-Commit-ID: c5bfb4c2067444ca95dd72cc4fd8ddd6e12a15c4'
---

| Original file line number | Diff line number | Diff line change                                                          |
| ------------------------- | ---------------- | ------------------------------------------------------------------------- |
| ``  `@@ -1,4 +1,4 @@`     |                  |                                                                           |
| `1`                       |                  | `-  /* $OpenBSD: ssh-keygen.c,v 1.512 2026/11/29 09:21:40 djm Exp $ */`   |
|                           | `1`              | `+  /* $OpenBSD: ssh-keygen.c,v 1.513 2026/12/03 08:40:32 djm Exp $ */`   |
| `2`                       | `2`              | `/*`                                                                      |
| `3`                       | `3`              | `* Author: Tatu Ylonen <ylo@cs.hut.fi>`                                   |
| `4`                       | `4`              | `* Copyright (c) 1994 Tatu Ylonen <ylo@cs.hut.fi>, Espoo, Finland`        |
| ``  `@@ -67,7 +67,7 @@`   |                  |                                                                           |
| `67`                      | `67`             | `#include "ssh-pkcs11.h"`                                                 |
| `68`                      | `68`             | `#endif`                                                                  |
| `69`                      | `69`             |                                                                           |
| `70`                      |                  | `-  #define DEFAULT_KEY_TYPE_NAME "ed25519"`                              |
|                           | `70`             | `+  #define DEFAULT_KEY_TYPE_NAME "ecdsa"`                                |
| `71`                      | `71`             |                                                                           |
| `72`                      | `72`             | `/*`                                                                      |
| `73`                      | `73`             | `* Default number of bits in the RSA and ECDSA keys.  These value can be` |
| ``  `@@ -78,7 +78,7 @@`   |                  |                                                                           |
| `78`                      | `78`             | `* Management Part 1 rev 4 section 5.6.1.`                                |
| `79`                      | `79`             | `*/`                                                                      |
| `80`                      | `80`             | `#define DEFAULT_BITS		3072`                                              |
| `81`                      |                  | `-  #define DEFAULT_BITS_ECDSA	256`                                       |
|                           | `81`             | `+  #define DEFAULT_BITS_ECDSA	384`                                       |
| `82`                      | `82`             |                                                                           |
| `83`                      | `83`             | `#define KEY_COMMENT_MAX		(NI_MAXHOST + 1024)`                            |
| `84`                      | `84`             |                                                                           |
|                           |                  |                                                                           |
