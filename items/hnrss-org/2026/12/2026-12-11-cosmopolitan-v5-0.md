---
title: Cosmopolitan v5.0
link: https://github.com/jart/cosmopolitan/releases/tag/5.0.0
source: hnrss-org
published: 2026-12-11T23:10:41Z
updated: 2026-12-11T23:10:41Z
first_seen: 2026-12-12T09:22:56.184573371Z
authors:
- rowbin
content: extracted
html: 2026-12-11-cosmopolitan-v5-0.html
remote_preview:
  url: https://opengraph.githubassets.com/b3017e5138184f8a9d45ea7f7abecb0b2816711b1fb98a0cc122421270415a79/jart/cosmopolitan/releases/tag/5.0.0
  alt: Cosmopolitan Libc makes C/C++ a build-once run-anywhere language, like Java, except it doesn't need an interpreter or virtual machine. Instead, it reconfigures stock GCC and Clang to output a POSIX...
---

[Cosmopolitan Libc](https://justine.lol/cosmopolitan/index.html) makes C/C++ a build-once run-anywhere language, like Java, except it doesn't need an interpreter or virtual machine. Instead, it reconfigures stock GCC and Clang to output a POSIX-approved polyglot format that runs natively on Linux + Mac + Windows + FreeBSD + OpenBSD 7.3 + NetBSD + BIOS with the best performance and reliability.

This release elevates the quality of cosmo significantly. For starters,\
 it fixes one of our most embarrassing historical quirks, of using errno\
 values that are symbolic rather than constants. Therefore our changes to\
 the C/C++ language for switching on `case symbol:` will no longer be\
 necessary and will be removed in the next release. We now have thread\
 scalable malloc() and realloc() functions, thanks to our new restartable\
 sequence dlmalloc wrapper and clever cosmo\_mremap() tricks across OSes.\
 APIs like open\_memstream() are now available. Our fscanf() impl is now\
 outstandingly perfect and POSIX conformant. On Windows we have much\
 better path handling and a true vfork() implementation. The C11 threads\
 API is now available. The clock\_gettime() function now polyfills quirks\
 with BSD OSes calling the monotonic clock boottime. The APE executable\
 format now has better defined notes for BSD OSes. It's no longer needed\
 to morph the binary at startup to support TLS on some OSes, since we now\
 rewrite the GCC/Clang outputted assembly code, to replace TLS operations\
 with function calls to libc that get the TLS value at runtime very fast.\
 Another huge and significant improvement, is that we now have a proper\
 reliable fcntl file lock implementation for windows, needed by SQLite.

- [`a520dc7`](https://github.com/jart/cosmopolitan/commit/a520dc7b7eab5cda8fbd7eb6245d66cf59005b13) Upgrade to GCC 16.2 and LLVM 23
- [`adc7a32`](https://github.com/jart/cosmopolitan/commit/adc7a323a365228068cafcd7260189de232cd2c0) Add pure-DSP audio-to-MIDI transcriber ([#1538](https://github.com/jart/cosmopolitan/pull/1538))
- [`6d26dd2`](https://github.com/jart/cosmopolitan/commit/6d26dd25c8a03c32661c4cb5545b96aa69e7af2d) Implement fexecve on NetBSD and Windows ([#1531](https://github.com/jart/cosmopolitan/pull/1531))
- [`aefad27`](https://github.com/jart/cosmopolitan/commit/aefad27c09ffda64c6ac64bd69f758e9f9c7b91d) Add bootstrap binary for elf2pe
- [`b0cebef`](https://github.com/jart/cosmopolitan/commit/b0cebefd8efcbe0f9bf6d62041cd8db503bcc07f) Fix GetProgramExecutableName() on NetBSD ([#1529](https://github.com/jart/cosmopolitan/pull/1529))
- [`34fa4ed`](https://github.com/jart/cosmopolitan/commit/34fa4edae8c5c2bd09b8544a50c9e5f4f888dac1) Update Fexecve to try execveat first on Linux ([#1528](https://github.com/jart/cosmopolitan/pull/1528))
- [`c7c9916`](https://github.com/jart/cosmopolitan/commit/c7c9916eb8ceaa5062c917d1fea5efb0ee6b49b4) Fix (f)execve tests under landlock make ([#1527](https://github.com/jart/cosmopolitan/pull/1527))
- [`88848af`](https://github.com/jart/cosmopolitan/commit/88848afdff11d04081fbdaa2a7e2d34366dc4941) Fix bugs in ctl
- [`e0c68ba`](https://github.com/jart/cosmopolitan/commit/e0c68ba56b5a14ce87d7eb8386b5dc9cc2c7a0a7) Import some bug fixes from Musl Libc
- [`bc6f307`](https://github.com/jart/cosmopolitan/commit/bc6f307aa545f5fdfd5a3fd9bfae02f177f2db5d) Update MaxMind library
- [`7bc687d`](https://github.com/jart/cosmopolitan/commit/7bc687dbc4aff2a2183efc5bbc90ffb28a817342) Fix warning with my Emacs config
- [`1bc2a45`](https://github.com/jart/cosmopolitan/commit/1bc2a45f4aa561ee6ea87f72d74abed55e8423fd) Make process initialization go faster
- [`6ad44a1`](https://github.com/jart/cosmopolitan/commit/6ad44a10c203907aa20d507c5d213a35b3191f31) Remove dated and incomplete romanize example
- [`9607bee`](https://github.com/jart/cosmopolitan/commit/9607bee4b27d73838787449457b6ee54c0ddea05) Make Plinko more hackable
- [`2143d61`](https://github.com/jart/cosmopolitan/commit/2143d61dfa480f8560c7481f306b78451813e861) Improve POSIX conformance of freopen()
- [`fdea248`](https://github.com/jart/cosmopolitan/commit/fdea2482ddc32c5b31d1b14e52dba27381ce2a41) Rewrite `fexecve` for better zipos & APE handling ([#888](https://github.com/jart/cosmopolitan/pull/888))
- [`c7d64e1`](https://github.com/jart/cosmopolitan/commit/c7d64e1b8b7eb64b37ff0839cc767bd2ba761ae8) fix(execve-sysv): on shell fallback always terminate argv even when argc == 0 ([#1525](https://github.com/jart/cosmopolitan/pull/1525))
- [`977d101`](https://github.com/jart/cosmopolitan/commit/977d10172c999c472ef4e08f49d24de0e55be6d6) fix: include \_\_program\_executable\_name in stack mapping even if argc == 0 ([#1519](https://github.com/jart/cosmopolitan/pull/1519))
- [`3293fad`](https://github.com/jart/cosmopolitan/commit/3293fad0a9eac7865c019be98fb993eeb933405e) cleanup remnants of kErrnoNames ([#1507](https://github.com/jart/cosmopolitan/pull/1507))
- [`0368456`](https://github.com/jart/cosmopolitan/commit/036845632f29034161a6d7f33b3b12bfe36f2e55) Fix bug with complex math
- [`4a47191`](https://github.com/jart/cosmopolitan/commit/4a47191f510c7254a65f525400e39109ddf61262) Make qsort not depend on malloc
- [`a831042`](https://github.com/jart/cosmopolitan/commit/a831042ecaadf8ddb3b7581164966a12972da950) Clean up some code
- [`b4b5af4`](https://github.com/jart/cosmopolitan/commit/b4b5af498fdb2af88a42da973571790cd9134d74) Support C11 threads API
- [`18e3a2e`](https://github.com/jart/cosmopolitan/commit/18e3a2e7ceaab103c00822b2c09854b792d280e2) Improve invalid lock timestamp checking
- [`bc37215`](https://github.com/jart/cosmopolitan/commit/bc372151779381da12f30ff515356365341f92b2) Fix EINTR bug in pthread\_cond\_timedwait
- [`7e35bc8`](https://github.com/jart/cosmopolitan/commit/7e35bc854f3cdda95b4984381565ff447df2b7cd) Fix past timestamp lock bug on Windows and XNU
- [`6eb8da2`](https://github.com/jart/cosmopolitan/commit/6eb8da23d490cb1bb8a91182417918e183dedf10) Fix NetBSD lock signal bug
- [`0b80275`](https://github.com/jart/cosmopolitan/commit/0b802752994f5cc454028f387911b2c405526e78) Introduce pthread\_mutex\_clocklock()
- [`ee883ea`](https://github.com/jart/cosmopolitan/commit/ee883eabb307f12aa6f723b35a0cc4276b5323cf) Introduce nsync\_mu\_timedlock
- [`7666e63`](https://github.com/jart/cosmopolitan/commit/7666e63ef9d57bf12f9f31385b2a4fc3efab8bbf) Fix issue with RLIMIT\_NOFILE on Windows
- [`60734c7`](https://github.com/jart/cosmopolitan/commit/60734c784a9b47ac956db9b2dbd985d953fde3be) Improve smoothsort
- [`deb866e`](https://github.com/jart/cosmopolitan/commit/deb866efd59d375cefd094cb0f355fc9bd952b74) Remove openmp\_test
- [`ad16ba5`](https://github.com/jart/cosmopolitan/commit/ad16ba54600631d80e25632c2b69238fc2142167) Add llround, llroundf, and llroundl
- [`db04142`](https://github.com/jart/cosmopolitan/commit/db041429eddefffef04378992b11b8ea3d5b8469) Increase turfwar queue size
- [`eedf7d2`](https://github.com/jart/cosmopolitan/commit/eedf7d2db6e5ee0e228862690339c166a3f003a7) Add some headers and stubs ([#1474](https://github.com/jart/cosmopolitan/pull/1474))
- [`9ba2b50`](https://github.com/jart/cosmopolitan/commit/9ba2b50805cae693631c15aed8576c8f6c6f6faa) Set PF\_INET = 2 on Windows ([#1441](https://github.com/jart/cosmopolitan/pull/1441))
- [`7ecf16e`](https://github.com/jart/cosmopolitan/commit/7ecf16e3068eb950052d98a44ebb6e7da207e012) Remove conflicting defines in windowsesque.h ([#1467](https://github.com/jart/cosmopolitan/pull/1467))
- [`db617bf`](https://github.com/jart/cosmopolitan/commit/db617bfd58ff5c7df35f0fc8a4d4d6bde425060a) Update lsqlite3 documentation link comments ([#1428](https://github.com/jart/cosmopolitan/pull/1428))
- [`9b1285b`](https://github.com/jart/cosmopolitan/commit/9b1285b915c765a3b0a6c6796fdb3d8f0083fa3b) Update onError in definition.lua ([#1442](https://github.com/jart/cosmopolitan/pull/1442))
- [`b444b3a`](https://github.com/jart/cosmopolitan/commit/b444b3a6e0d442162f800142a349371386b374c6) Fix regressions in strcasechr, wcschr, strchr16
- [`b0fdf97`](https://github.com/jart/cosmopolitan/commit/b0fdf97054e13f4ad5292d0d4e5cfdf72cbc743a) Syntax highlight .inc files
- [`2f78645`](https://github.com/jart/cosmopolitan/commit/2f786453ee82b2f179baff32a94f15544aa81469) Fix VSCode
- [`694ef1a`](https://github.com/jart/cosmopolitan/commit/694ef1aa8bbf386af95ba09bc2081e511566961c) Remove optlinux from github actions
- [`bc0fc70`](https://github.com/jart/cosmopolitan/commit/bc0fc702fefc4c405a979053ad986a6d691973a0) Remove more miniaudio.h ifdefs
- [`bea62f3`](https://github.com/jart/cosmopolitan/commit/bea62f363161a77ede3f3e8d0e7765bbaccfa94b) Upgrade miniaudio to v0.11.23
- [`dee2527`](https://github.com/jart/cosmopolitan/commit/dee25272f111f63c127175b2d54f19a6dc0505bd) Use --std=gnu17 for cosmocc ([#1452](https://github.com/jart/cosmopolitan/pull/1452))
- [`5ddb5c2`](https://github.com/jart/cosmopolitan/commit/5ddb5c2adad79407fb800fce47f389611f90a511) Make improvements
  - Open flags (e.g. O\_CREAT) are now constants
  - Error numbers (e.g. EINVAL) are now constants
  - Signal numbers (e.g. SIGINT) are now constants
  - fcntl() file locks now work properly on Windows
  - Significantly improve Windows path handling code
  - Implement true vfork() on Windows and make fork() faster
  - Implement scanf %\[charset\] support and improve conformance
  - Introduce $COSMOSDRIVE so you can use Windows 11 dev drives
  - Fix stdio seek/tell bug and make stdio locks faster and safer
  - Change TLS ABI to use tlscc wrapper that inserts function calls
  - Make malloc() faster on all platforms using new cosmo\_shard() api
  - Make malloc() fast like tcmalloc on Linux using restartable sequences
  - Improve fsync() and fdatasync() polyfills so they abstract robustness
  - Fix CLOCK\_BOOTTIME and CLOCK\_MONOTONIC on XNU so it reflects uptime
  - Fix bugs in Windows overlapped code that could possibly cause crash
  - Fix bugs in Windows signal code that could possibly cause crash
  - Make symlinks with multiple components work right on Windows
  - Add FreeBSD ELF note to remove SIGBUS issue and other quirks
  - Support symlinks on Windows under non-administrator accounts
  - Make kisdangerous() scalable by adding radix trie to mmap()
  - Make large realloc() operations zero-cost on all platforms
  - Fix bugs in readdir() on Windows where d\_reclen wasn't set
  - Make all system call wrappers memory safe (raises EFAULT)
  - Fix bugs in poll() and select() on Windows with 64+ fds
  - Fix bug in madvise() on Windows that could cause crash
  - Support WUNTRACED, SIGSTOP, and SIGCONT on Windows
  - Increase x86 image base from 0x400000 to 0x4200000
  - Introduce -msysv and -mtinylinux flags to cosmocc
  - Fix issues with siglongjmp() on XNU and NetBSD
  - Make pthread\_barrier\_wait() work correctly
  - Make clock\_gettime() faster on FreeBSD ARM
  - Support file mode bits better on Windows
  - Improve performance of string libraries
  - Raise EILSEQ when creating evil paths
  - Fix std::terminate to not use malloc
  - Modernize more c11 and c23 features
  - Make pthread\_once() exception safe
  - Support RLIMIT\_CPU on Windows
  - Introduce HACL\* cryptography
  - Introduce cosmopolitan make
  - Introduce fasterzip program
  - Introduce open\_memstream()
  - Introduce dedupe program
  - Introduce arc4random()
  - Introduce f2fs support
- [`f1dc5cf`](https://github.com/jart/cosmopolitan/commit/f1dc5cff44cfad5d11ce8e652d4070716a167909) Make redbean probe for port on bind failure ([#1451](https://github.com/jart/cosmopolitan/pull/1451))
- [`f1e83d5`](https://github.com/jart/cosmopolitan/commit/f1e83d52403060d674161944e849b51f95707c9a) Add IPv6 support to getifaddrs() on Linux ([#1415](https://github.com/jart/cosmopolitan/pull/1415))
- [`2fe8338`](https://github.com/jart/cosmopolitan/commit/2fe8338f92804e5d18dff5c5aa89409fa67cb472) Better mtimes for github workflow build cache ([#1421](https://github.com/jart/cosmopolitan/pull/1421))
- [`4ca513c`](https://github.com/jart/cosmopolitan/commit/4ca513cba2cc8f00b0ab96805496a187a9f68c5c) Add C++ to README ([#1407](https://github.com/jart/cosmopolitan/pull/1407))
- [`455910e`](https://github.com/jart/cosmopolitan/commit/455910e8f261961a84063e5a4213d8f935153480) Make more shared\_ptr fixes ([#1401](https://github.com/jart/cosmopolitan/pull/1401))
- [`9c68bc1`](https://github.com/jart/cosmopolitan/commit/9c68bc19b57155b8627852aba3b6c8d766206579) Cache .cosmocc and o for github workflows ([#1400](https://github.com/jart/cosmopolitan/pull/1400))
- [`66d1050`](https://github.com/jart/cosmopolitan/commit/66d1050af64c175f232d5bcb643741662fa1477f) Correctly implement weak\_ptr assignment/copy/moves ([#1399](https://github.com/jart/cosmopolitan/pull/1399))
- [`fbc4fcb`](https://github.com/jart/cosmopolitan/commit/fbc4fcbb71cf2a54d1c2a4adab5d11af53b1c3f4) Get GDB working
- [`afc986f`](https://github.com/jart/cosmopolitan/commit/afc986f741ffa937f318c2ed536f979ffa8651c6) Fix shared\_ptr::owner\_before ([#1390](https://github.com/jart/cosmopolitan/pull/1390))
- [`5eb7cd6`](https://github.com/jart/cosmopolitan/commit/5eb7cd664393d8a3420cbfe042cfc3d7c7b2670d) Add support for getcpu() system call to pledge() ([#1387](https://github.com/jart/cosmopolitan/pull/1387))
- [`a8ed4fd`](https://github.com/jart/cosmopolitan/commit/a8ed4fdd098b4be27ead8fc14d40c8dc7ef77491) Add NetBSD evbarm and fix segfault ([#1384](https://github.com/jart/cosmopolitan/pull/1384))
- [`7b69652`](https://github.com/jart/cosmopolitan/commit/7b696528543a8d7272281dc18ad88240466d58fa) Add -k OSNAME flag to apelink ([#1383](https://github.com/jart/cosmopolitan/pull/1383))
- [`b235492`](https://github.com/jart/cosmopolitan/commit/b235492e715df777bd14424dc1b7f9cd0605b379) Add usertrust certificate ([#1382](https://github.com/jart/cosmopolitan/pull/1382))
- [`fc81fd8`](https://github.com/jart/cosmopolitan/commit/fc81fd8d1605ab36e4bf5922cdb0bffa7045683b) Support additional architectures in apelink ([#1381](https://github.com/jart/cosmopolitan/pull/1381))
- [`38930de`](https://github.com/jart/cosmopolitan/commit/38930de8e08f9de989f3fb06b1cc79f3e977b965) Make tool for replacing ELF strings ([#1344](https://github.com/jart/cosmopolitan/pull/1344))
- [`0e557d0`](https://github.com/jart/cosmopolitan/commit/0e557d041dbd928bc7e6223af4b1d49e085dcc68) Check downloaded gcc/clang checksums ([#1367](https://github.com/jart/cosmopolitan/pull/1367))
- [`1d676b3`](https://github.com/jart/cosmopolitan/commit/1d676b36e637196b0313a06f8fc54bacb3e3592e) Make cosmoranlib executable ([#1366](https://github.com/jart/cosmopolitan/pull/1366))
- [`10a92ce`](https://github.com/jart/cosmopolitan/commit/10a92cee94b1c72a8957dd4e2297f0e4498fedd1) Support building cosmocc on MacOS ([#1365](https://github.com/jart/cosmopolitan/pull/1365))
- [`42a9ed0`](https://github.com/jart/cosmopolitan/commit/42a9ed01318707894a719ef5858a675ccb0be4fb) Adds some NT functions ([#1358](https://github.com/jart/cosmopolitan/pull/1358))
- [`12cb066`](https://github.com/jart/cosmopolitan/commit/12cb0669fb0b5300788b57f358dda85932e4b8c8) Clarify unix.mapshared versus file locks ([#1355](https://github.com/jart/cosmopolitan/pull/1355))
- [`7f6a7d6`](https://github.com/jart/cosmopolitan/commit/7f6a7d6fffa6bb605611b5b76ff269b876cf2b82) Fix sigaction example code ([#1363](https://github.com/jart/cosmopolitan/pull/1363))
- [`21968ac`](https://github.com/jart/cosmopolitan/commit/21968acf99c2f8de5d0cc879c627568db49e0982) Standard make path ([#1353](https://github.com/jart/cosmopolitan/pull/1353))
- [`98861b2`](https://github.com/jart/cosmopolitan/commit/98861b23fccabe552c1bc3b4082aa2991d615001) Make some style fixes to prng code
- [`dab6d7a`](https://github.com/jart/cosmopolitan/commit/dab6d7a345bf3b6a8c60b697e28c1ba2653f6a47) Resolve multiple definition of \_\_sig (fixes [#1346](https://github.com/jart/cosmopolitan/issues/1346)) ([#1352](https://github.com/jart/cosmopolitan/pull/1352))
